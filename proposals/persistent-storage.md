# RFC: Persistent Confidential Volumes for CoCo

## Summary

Today a CoCo pod can protect its container images and its scratch space, but it cannot keep data across restarts without exposing that data to the host. This RFC proposes **persistent confidential volumes**: block volumes whose key and plaintext never leave the attested guest, used through an ordinary PVC and `volumeMount`, on both bare-metal Kata and Peer Pods.

Several people have already built parts of this in different directions. This RFC tries to bring that work together rather than start from scratch. It does three things:

1. It states the requirements we share, and splits the problem into five parts (section 1).
2. It summarizes related work and defines the requirements and interfaces for all five parts (section 2).
3. It lists the work as items that become sub-issues, grouped into two milestones (section 3).

### Terms used in this RFC

- **Guest**: the confidential VM that runs the pod. **Host**: everything outside it, which we do not trust.
- **PVC** and **CSI driver**: in Kubernetes a pod asks for storage with a PersistentVolumeClaim (PVC). A CSI driver is the plugin that creates and attaches the real disk. **Backing CSI** means the driver the user already runs, such as Ceph, Longhorn or EBS.
- **CDH** (Confidential Data Hub): the CoCo component inside the guest that handles secrets and encrypted storage.
- **Trustee / KBS**: the CoCo service that verifies attestation and releases keys to the guest.
- **DAV** (Direct-Assigned Volume): a Kata feature that hands a block device to the guest together with a small JSON file, `mountInfo`, so that the guest (not the host) mounts it.
- **Peer Pods**: the pod VM runs as a separate cloud VM, created by cloud-api-adaptor (CAA).
- **LUKS2**, **dm-integrity**, **dm-verity**: standard Linux tools for disk encryption, integrity of writable disks, and integrity of read-only disks.

## 1. Background and Requirements

### 1.1 Where we are today

CoCo already protects two kinds of storage: container images pulled inside the guest ([#123](https://github.com/confidential-containers/confidential-containers/issues/123)), and ephemeral volumes such as `emptyDir` ([#247](https://github.com/confidential-containers/confidential-containers/issues/247)). In the current implementation, both use CDH to encrypt a block device inside the guest with a key that is thrown away, so the data disappears with the pod.

This is fine for scratch data, but not for databases, model weights or checkpoints. For persistent data, users have a few choices today, and each gives something up:

- Share a host directory into the guest with virtio-fs. The host then sees every file in plaintext, and CoCo configurations disable this by default (`shared_fs = none`).
- Build your own custom solution with sidecar helpers, custom podvm image etc. This works, but every user builds it again, and the platform (for example agent policy) cannot see or check it.

### 1.2 Requirements

1. **Key and plaintext stay in the guest.** The host only sees ciphertext. The key comes from Trustee after attestation, and never passes through the host, the CSI driver or any Kubernetes object.
2. **Integrity, not only encryption.** Both the data and the metadata that says how to open the disk must be authenticated. The [Trail of Bits analysis of LUKS2 in confidential VMs](https://blog.trailofbits.com/2025/10/30/vulnerabilities-in-luks2-disk-encryption-for-confidential-vms/) shows what can go wrong otherwise.
3. **Fail closed.** Fail closed. If an attempt to open an existing volume fails, the guest must reject the mount without formatting or reinitializing the device. Initialization requires explicit authorization that the guest can trust; a missing or invalid on-disk header does not grant that authorization.
4. **Pre-provision and dynamic provision.** *he guest must support opening a prepared confidential volume without recreating it ( *pre-provision* ), and initializing a new confidential volume when explicitly authorized ( *dynamic provision* ). The requested operation must be explicit, not inferred from how the backing block device was provisioned.
5. **Transparent to the application.** The workload sees a normal filesystem. No sidecar and no application change.
6. **Portable across bare-metal Kata and Peer Pods.** Both environments can open the same prepared volume.
7. **No patch per storage backend.** There are too many CSI drivers to change them one by one.

### 1.3 Non-goals

- **Rollback and freshness.** A malicious host can replace a volume with an older copy that is still valid. Detecting this needs state kept outside the disk, which could fit naturally with a KBS plugin. It is **not covered in this issue**, and will be handled in the attestation sub-issue (3.8).
- **Read-write-many and writer fencing.** Volumes have a single writer. Kubernetes access modes are enforced outside the guest, so a malicious host could attach one disk to two guests. We protect confidentiality and detect tampering, but we cannot guarantee availability.
- **Online resize and snapshots.** Resize can be a future work. Snapshots is out of scope.
- **Key lifecycle** (create, rotate, revoke). Key lifecycle management is out of scope, we assume a single constant encryption key per volume.
- **Non-block storage** such as NFS and SMB.

### 1.4 User stories

For deployment on CoCo or **Peer Pods**, the common setup is that the user deploys **Trustee** to manage the **volume root keys**, and configures the **remote attestation and key-release policies** for the environments allowed to use them.

The target user experience is to create and use **persistent confidential volumes** on bare-metal CoCo and **Peer Pods**, and to move volumes between them using existing storage import and export workflows.

1. **Create and reuse a volume on CoCo (dynamic provision).** A database user wants to request a new **confidential volume** through YAML, have it created automatically, and mount it through their **Pod YAML**. They want to move it between pods without losing data or exposing it to the host.
2. **Move a volume between projects.** A CoCo user wants to export an existing **confidential volume** as an **encrypted volume file**, then import and open it in another project so that the new workload can continue using the data.
3. **Move a volume from CoCo to Peer Pods.** A CoCo user wants to export an **encrypted volume file** and import it into cloud storage, then run their workload with **Peer Pods** using the same volume data without converting the disk format or re-encrypting it.
4. **Bring Peer Pods data back to CoCo.** A **Peer Pods** user wants to export a **confidential volume** containing data produced by their workload as an **encrypted volume file**, then import and open it in a trusted local CoCo environment for further inspection and analysis.
5. **Create and reuse a volume on Peer Pods (dynamic provision).** A cloud user wants to request a new **confidential volume** through YAML for a **Peer Pods** workload, read and write application data, and keep using that data when the pod is replaced.
6. **Prepare encrypted volumes before deployment (pre-provision).** A user wants to package data into an **encrypted volume file** in a trusted preparation environment and store the root key in **Trustee**. They then want to import and open the prepared volume on CoCo or **Peer Pods** without recreating it.
7. **Maintain a volume without CoCo.** A data owner wants to use an authorized **volume root key** to open an exported volume in a trusted environment, so that they can inspect, analyze and modify the data with their usual local tools.

Export and migration are offline operations: users stop writes and unmount the volume before exporting it. The export preserves the encrypted data and the authenticated metadata needed to open it, but does not include the **volume root key**. The destination must be authorized to access the key; for CoCo and **Peer Pods**, key release is controlled by **Trustee**. Moving the file does not grant access to its contents.

### 1.5 How we split the problem

It helps to look at persistent confidential storage as five black boxes, each with a clear input and output.

```text
                  +-------------------+
  Pod, PVC  ----> | A. Delivery       | --- block device + volume description ---+
                  +-------------------+                                          |
                                                                                 v
                  +-------------------+                                 +------------------+
  volume    ----> | B. Volume format  | --- volume data + metadata ---> | C. Volume setup  | --> filesystem
  settings        +-------------------+                                 | runtime + guest  |     in the container
                                                                        +------------------+
                  +-------------------+                                    ^           ^
                  | D. Key release    | ----------- key -------------------+           |
                  +-------------------+                                                |
                  +-------------------+                                                |
                  | E. Guest-side     | ----------- authorization ---------------------+
                  | volume            |
                  | authorization     |
                  +-------------------+
```

| Box | Input → output | Requirements |
|---|---|---|
| **A. Volume delivery** | Kubernetes volume request → a backing block device and a non-secret volume description for the runtime | Section 2.2 |
| **B. Portable confidential volume format** | Volume settings and optional initial content → a portable encrypted volume that CDH can open using authenticated metadata | Section 2.3 |
| **C. Runtime integration and guest volume opening** | Backing device, volume description, opening metadata, key, and authorization → a mounted filesystem in the container | Section 2.4 |
| **D. Attestation-based key release** | Guest attestation evidence and a volume key request → an authorized key release to the guest | Section 2.5 |
| **E. Guest-side volume authorization** | Workload, volume, mount path, and requested operation → an authorization decision enforced by the guest | Section 2.6 |

## 2. Related Work and Functional Requirements

### 2.1 Related work

| Work                                                                                                                                                                                                                                                                                                                                                                                                          | Summary                                                                                                                                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **DAV** in Kata ([design](https://github.com/kata-containers/kata-containers/blob/main/docs/design/direct-blk-device-assignment.md)), with the reference driver [`csi-kata-directvolume`](https://github.com/kata-containers/kata-containers/tree/main/src/tools/csi-kata-directvolume)                                                                                                                       | A CSI driver (or `kata-ctl direct-volume add`) writes a `mountInfo.json`, and Kata mounts the device inside the guest. It is the main Kata channel today for passing per-volume information from host to agent, so several of the options below build on it.                                                                                                                                               |
| **Confidential persistent block storage** by @noeljackson ([kata-containers#13638](https://github.com/kata-containers/kata-containers/issues/13638), [#13795](https://github.com/kata-containers/kata-containers/pull/13795), [guest-components#1648](https://github.com/confidential-containers/guest-components/pull/1648), [#1715](https://github.com/confidential-containers/guest-components/pull/1715)) | The user declares the volume in a pod annotation, genpolicy puts it into the measured agent policy, and CDH opens the disk with a manifest and key from Trustee. It shares the guest-side work (box C) with this RFC and already covers much of box E. It differs on box A (a pod annotation instead of a CRD) and on box B (the information on how to open the disk is kept in Trustee, not on the disk). |
| **Block passthrough via webhook** by @rophy ([kata-containers#12842](https://github.com/kata-containers/kata-containers/issues/12842))                                                                                                                                                                                                                                                                        | A webhook turns a filesystem PVC into a block PVC and rewrites `volumeMounts` into `volumeDevices`. It works with unchanged CSI drivers.                                                                                                                                                                                                                                                                   |
| **Kata prototypes** by @manuelh-dev ([CRD](https://github.com/manuelh-dev/kata-containers/tree/mahuber/csi-kata-crd-prototype), [annotation](https://github.com/manuelh-dev/kata-containers/tree/prototype/runtime-rs-volume-device-mount))                                                                                                                                                                   | Working prototypes of two delivery options in Kata. The CRD prototype is the expected starting point for 3.2, and the annotation prototype shows that the annotation route needs little code.                                                                                                                                                                                                              |
| **Peer Pods CSI** by @bpradipt and @mohammedadnan21 ([`caa-csi-block-driver`](https://github.com/confidential-devhub/caa-csi-block-driver), [#378](https://github.com/confidential-containers/confidential-containers/issues/378), CAA [#3155](https://github.com/confidential-containers/cloud-api-adaptor/pull/3155))                                                                                       | Creates cloud disks and attaches them to peer pod VMs, with LUKS support through CDH already in CAA. Peer Pods must create disks through the cloud API, so it needs its own driver. A move into the CoCo organization has been proposed.                                                                                                                                                                   |
| **confidential-disk-format** ([repo](https://github.com/Xynnn007/confidential-disk-format))                                                                                                                                                                                                                                                                                                                   | A survey of existing disk formats, a draft Confidential Disk Format (CDF), a library, a CLI and a demo CSI driver. Input for box B.                                                                                                                                                                                                                                                                        |
| **Sidecar setups** in downstream products. Experience shared from @burgerdev, @magowan, @Rohit-Singh43-1 and @SantoshMadhukar-K                                                                                                                                                                                                                                                                               | A helper container that opens dm-crypt or dm-verity. It works today, but is built per workload. Also, they need additional image pull, to handle resource overhead, privileged container, and is hard to make work for third-party k8s resources                                                                                                                                                                                                                                                                                                           |

### 2.2 Volume delivery (box A)

**Requirements.**

- Obtain a backing block device without mounting its filesystem on the host. For pre-provisioned volumes, the storage backend or external tools write the prepared encrypted image to the device.
- Reuse compatible backing CSI drivers and preserve the publish and unpublish lifecycle. On Kata, provide a device or a reference the runtime can resolve, register it with DAV using the OCI mount source as the registration key for `mountInfo.json`, and remove the registration on unpublish.
- Workloads use ordinary PVCs and `volumeMounts`. We should consider that an existing Helm chart that exposes a storage class setting can select confidential storage through that setting, without changing its templates or requiring the workload deployer to create extra delivery resources.
- **Deliverable:** Working block-device delivery on bare-metal Kata and Peer Pods, including the non-secret volume description and DAV registration on Kata.

**Follow-up.** The box A sub-issue (3.2) evaluates delivery options, including a CRD and a CSI proxy, against these requirements. It specifies who manages the volume lifecycle, how the selected path resolves the backing device, and any `runtime-rs` changes it needs.

### 2.3 Portable confidential volume format (box B)

**Requirements.**

- Protect data integrity for both read-only and writable volumes. An exported volume and its associated metadata must be usable on Kata and Peer Pods without format conversion or re-encryption, subject to authorization at the destination.
- The guest must authenticate the opening metadata, including the volume header where applicable, before unlocking the volume or configuring its mapping. Both operations must use that same verified metadata.
- Support preparing a volume in a trusted environment and opening it later without recreating it. The export must not contain the volume root key.
- **Deliverable:** A documented portable volume format and preparation workflow, with CDH support for initializing and opening volumes in that format.

**Follow-up.** The box B sub-issue (3.3) selects the format, metadata authentication mechanism, and preparation workflow. It evaluates existing formats and tools first and identifies any gaps that require a new layout or tooling.

### 2.4 Runtime integration and guest volume opening (box C)

**Requirements.**

- Document and test the Kata DAV registration contract, including registration without CSI through `kata-ctl direct-volume add/remove` (3.1). The shim matches the OCI mount source to the registered `mountInfo.json`, attaches the backing device, and passes the guest-side device reference and confidential volume description to kata-agent in `Storage`.
- The kata-agent identifies confidential volume requests, resolves the guest device, and calls CDH. Kata and Peer Pods use the same CDH operation semantics.
- **Deliverable:** A working runtime-to-guest path from a DAV registration on Kata, or an attached device on Peer Pods, through CDH to a mounted filesystem in the container, with cleanup on close or failure.

**Follow-up.** The box C sub-issue (3.4) defines the exact `Storage` fields and dispatch rules, the versioned agent–CDH request and response, and which component performs each mount and cleanup step.

### 2.5 Attestation-based key release (box D)

**Requirements.**

- Trustee/KBS releases the key only after the guest satisfies the key-release policy. Before opening or initializing a volume, the guest obtains the key reference from a trusted binding to the intended volume.
- Release the key to the guest without exposing it to the host, CSI driver, or Kubernetes objects.
- **Deliverable:** Integration with the existing Trustee/KBS and Kbc flow so CDH can retrieve the intended volume's key after successful attestation and policy checks (3.4).

### 2.6 Guest-side volume authorization (box E)

**Requirements.**

- The guest must verify authorization for the workload, volume, target path, and requested operation. Host-provided volume descriptions and key release are not authorization. The guest must verify explicit authorization before initializing the device; missing disk metadata does not grant it.
- Reject requests that lack authorization, including a host-added volume or an initialization request for a volume the workload is only allowed to open.
- Reject a non-confidential volume when it's expected to be a confidential one.
- **Deliverable:** A guest-enforced authorization mechanism for mounting, opening, and initializing volumes, with CI coverage for denied requests in Milestone 2.

**Follow-up.** The box E sub-issue (3.9) defines the authorization source and enforcement design.

## 3. Roadmap

The work is split into the items below. Each item becomes its own sub-issue. The two milestones after the list say what is delivered when.

### Work items

- [ ] **3.1 Kata DAV registration and tests (box C).** Document the registration contract and test ordinary block-device delivery using `kata-ctl` and the reference driver `csi-kata-directvolume`.
- [ ] **3.2 Box A: Select and implement a delivery path.** Compare the alternatives against the delivery requirements. Implement ordinary device delivery, including DAV registration and removal on Kata and any required backing device resolution.
- [ ] **3.3 Box B: Specify and support the portable volume format.** Document the format, metadata authentication, and preparation workflow. Implement format support in CDH, reusing existing formats and tools where possible.
- [ ] **3.4 Box C: Implement runtime-to-guest volume opening.** Implement the Kata path from DAV lookup through the shim–agent–CDH interfaces to mounting and cleanup. Box D can be implemented in this step.
- [ ] **3.5 Deliver confidential volume descriptions (box A).** Extend the selected delivery path to pass the non-secret volume description to the runtime.
- [ ] **3.6 Integrate Peer Pods.** Use the shared CDH volume operations and portable format with the Peer Pods device delivery path.
- [ ] **3.7 CI for confidential volumes in Kata.** Cover both pre-provision and dynamic provision.

- [ ] **3.8 Box E: Design and implement guest-side volume authorization.** Select an authorization mechanism and enforce it for the workload, volume, mount path, and requested operation.

### Milestones

**Milestone 1: Functional integration and CI.**
A user can run a pod with a persistent confidential volume, on bare-metal Kata and on Peer Pods, with both pre-provisioned and dynamically provisioned volumes, and CI shows that it works (Peer Pods tests run in the cloud-api-adaptor pipeline).

This covers 3.1 to 3.7, without guest-side volume authorization (box E). CI verifies that opening and initializing are separate operations and that an open failure never falls back to initialization. This milestone does not protect against unauthorized requests from a malicious host.

**Milestone 2: Guest-side volume authorization and CI.**
Implement box E: the guest enforces authorization for the workload, volume, mount path, and requested operation. CI verifies that the guest rejects a host-added volume that the workload is not authorized to mount, and rejects an attempt to initialize a substituted blank disk when the workload is authorized only to open the volume.

## Acknowledgements

This RFC builds on ideas, prototypes and reviews from many people in the CoCo and Kata communities. Thanks to (in alphabetical order) @bpradipt, @burgerdev, @EmmEff, @fidencio, @fitzthum, @kailun-qin, @magowan, @manuelh-dev, @mateo-moon, @mkulke, @mohammedadnan21, @mythi, @noeljackson, @Rohit-Singh43-1, @rophy, @SantoshMadhukar-K, @snir911, @sprt, and @stevenhorsman.

## References

Community discussion

- Storage solution from IBM on s390x, community meeting on Oct 29, 2026 [recording](https://zoom.us/rec/share/YzI982HQRLAxdh6N1NtMUS7xoaU893NB5_h1T72TNupvoDApqfa2bQjCwL0bJjSl.WMPQqEHd1bDsbNrI)
- Persistent Confidential Volumes for CoCo, community meeting on Oct 22, 2026 [slides](https://docs.google.com/presentation/d/1sJDtpXXZNiIo2b4snRsR99o_pj6PI3XigPw-fwdEZac/edit?hl=zh-cn&slide=id.p#slide=id.p) and [recording](https://zoom.us/rec/share/bSpEh191Wj1wpx2WyS-ZzEu66EjRqJqv6Ssk5JDJyyXPBVYTLIZS4K7_YKYBlu0.1aPzf-63LbiTc3j9)
- Storage Discussion on CoCo meeting Oct 15, 2026 [recording](https://zoom.us/rec/share/tnmomoMX0T9Ir03C0yW0X_sUXu0QfCchMJAFLuYbP5osBbEC8rH2qDXTz63j5p_j.R8ZVAn4ayo0cxLYV)

Existing CoCo storage work

- [confidential-containers#123](https://github.com/confidential-containers/confidential-containers/issues/123): [RFC] Trusted storage proposal for CoCo
- [confidential-containers#247](https://github.com/confidential-containers/confidential-containers/issues/247): [RFC] Trusted Ephemeral Data Storage for CoCo

Kata Containers

- [Direct-Assigned Volume design](https://github.com/kata-containers/kata-containers/blob/main/docs/design/direct-blk-device-assignment.md)
- [`csi-kata-directvolume`](https://github.com/kata-containers/kata-containers/tree/main/src/tools/csi-kata-directvolume): reference CSI driver for DAV
- [kata-containers#14208](https://github.com/kata-containers/kata-containers/pull/14208): tests: extend direct-volume DAV test coverage
- [kata-containers#12842](https://github.com/kata-containers/kata-containers/issues/12842): Proposal: block volume passthrough via admission webhook
- [kata-containers#14179](https://github.com/kata-containers/kata-containers/pull/14179): RFC: propose composing Initdata from CRDs
- Kata delivery prototypes: [CRD](https://github.com/manuelh-dev/kata-containers/tree/mahuber/csi-kata-crd-prototype), [annotation](https://github.com/manuelh-dev/kata-containers/tree/prototype/runtime-rs-volume-device-mount)

Confidential persistent block storage

- [kata-containers#13638](https://github.com/kata-containers/kata-containers/issues/13638): [RFC] Confidential persistent block storage
- [kata-containers#13795](https://github.com/kata-containers/kata-containers/pull/13795): docs: propose confidential persistent storage for Kata
- [guest-components#1648](https://github.com/confidential-containers/guest-components/pull/1648): cdh: add crash-safe persistent LUKS volumes
- [guest-components#1715](https://github.com/confidential-containers/guest-components/pull/1715): cdh: propose confidential persistent volumes
- [longhorn-manager#5090](https://github.com/longhorn/longhorn-manager/pull/5090): feat(csi): add Kata confidential direct volumes

Peer Pods

- [`caa-csi-block-driver`](https://github.com/confidential-devhub/caa-csi-block-driver): CSI block driver for cloud-api-adaptor
- [confidential-containers#378](https://github.com/confidential-containers/confidential-containers/issues/378): New repo creation for CSI block driver for cloud-api-adaptor
- [cloud-api-adaptor#3155](https://github.com/confidential-containers/cloud-api-adaptor/pull/3155): Add LUKS encryption support for cloud volumes via CDH

Disk format

- [confidential-disk-format](https://github.com/Xynnn007/confidential-disk-format): survey of existing formats and the draft Confidential Disk Format (CDF)
- [Vulnerabilities in LUKS2 disk encryption for confidential VMs](https://blog.trailofbits.com/2025/10/30/vulnerabilities-in-luks2-disk-encryption-for-confidential-vms/), Trail of Bits, Oct 2025
