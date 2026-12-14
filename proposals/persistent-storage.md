# RFC: Persistent Confidential Volumes for CoCo

## Summary

Today a CoCo pod can protect its container images and its scratch space, but it cannot keep data across restarts without exposing that data to the host. This RFC proposes **persistent confidential volumes**: block volumes whose key and plaintext never leave the attested guest, used through an ordinary PVC and `volumeMount`, on both bare-metal Kata and Peer Pods.

Several people have already built parts of this in different directions. This RFC tries to bring that work together rather than start from scratch. It does three things:

1. It states the requirements we share, and splits the problem into five parts (section 1).
2. It compares the existing work, and proposes a choice for the two parts where the options differ most: how the disk reaches the guest, and what the disk looks like (section 2).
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
6. **Same on bare-metal Kata and Peer Pods**, ideally with the same bytes on disk.
7. **No patch per storage backend.** There are too many CSI drivers to change them one by one.

### 1.3 Non-goals

- **Rollback and freshness.** A malicious host can replace a volume with an older copy that is still valid. Detecting this needs state kept outside the disk, which could fit naturally with a KBS plugin. It is **not covered in this issue**, and will be handled in the attestation sub-issue (3.8).
- **Read-write-many and writer fencing.** Volumes have a single writer. Kubernetes access modes are enforced outside the guest, so a malicious host could attach one disk to two guests. We protect confidentiality and detect tampering, but we cannot guarantee availability.
- **Online resize and snapshots.** Resize can be a future work. Snapshots is out of scope.
- **Key lifecycle** (create, rotate, revoke). Key lifecycle management is out of scope, we assume a single constant encryption key per volume.
- **Non-block storage** such as NFS and SMB.

### 1.4 User stories

For deployment on CoCo or **Peer Pods**, the common setup is that the user deploys **Trustee** to manage the **volume root keys**, and configures the **remote attestation and key-release policies** for the environments allowed to use them.

The target user experience is that both bare-metal CoCo and **Peer Pods** can create, read, write, import and export **persistent confidential volumes**, using a compatible disk format so that volumes can move between the two environments.

1. **Create and reuse a volume on CoCo (dynamic provision).** A database user wants to request a new **confidential volume** through YAML, have it created automatically, and mount it through their **Pod YAML**. They want to move it between pods without losing data or exposing it to the host.
2. **Move a volume between projects.** A CoCo user wants to export an existing **confidential volume** as an **encrypted volume file**, then import and open it in another project so that the new workload can continue using the data.
3. **Move a volume from CoCo to Peer Pods.** A CoCo user wants to export an **encrypted volume file** and import it into cloud storage, then run their workload with **Peer Pods** using the same volume data without converting the disk format or re-encrypting it.
4. **Bring Peer Pods data back to CoCo.** A **Peer Pods** user wants to export a **confidential volume** containing data produced by their workload as an **encrypted volume file**, then import and open it in a trusted local CoCo environment for further inspection and analysis.
5. **Create and reuse a volume on Peer Pods (dynamic provision).** A cloud user wants to request a new **confidential volume** through YAML for a **Peer Pods** workload, read and write application data, and keep using that data when the pod is replaced.
6. **Prepare encrypted volumes before deployment (pre-provision).** A user wants to use the **volume creation tool** and a root key in a trusted preparation environment to package data into an **encrypted volume file**, and store the root key in **Trustee**. They then want to import and open the prepared volume on CoCo or **Peer Pods**, without recreating it.
7. **Maintain a volume without CoCo.** A data owner wants to use a standalone **volume tool** and an authorized **volume root key** to open an **encrypted volume file** in a trusted environment, without running CoCo or **Peer Pods**, so that they can inspect, analyze and modify the data with their usual local tools.

Export and migration are offline operations: users stop writes and unmount the volume before exporting it. The **encrypted volume file** preserves the data and the authenticated metadata needed to open it, but does not include the **volume root key**. The destination must be authorized to access the key; for CoCo and **Peer Pods**, key release is controlled by **Trustee**. Moving the file does not grant access to its contents.

### 1.5 How we split the problem

It helps to look at persistent confidential storage as five black boxes, each with a clear input and output.

```text
                  +-------------------+
  Pod, PVC  ----> | A. Delivery       | --- block device + volume description ---+
                  +-------------------+                                          |
                                                                                 v
                  +-------------------+                                 +------------------+
  volume    ----> | B. Format         | --- bytes on the disk --------> | C. Guest opener  | --> filesystem
  settings        +-------------------+                                 |   (CDH + agent)  |     in the container
                                                                        +------------------+
                  +-------------------+                                    ^           ^
                  | D. Trust          | ----------- key -------------------+           |
                  +-------------------+                                                |
                  +-------------------+                                                |
                  | E. Guest-side     | ----------- authorization ---------------------+
                  | volume            |
                  | authorization     |
                  +-------------------+
```

| Box | Input → output | Status in this RFC |
|---|---|---|
| **A. Delivery** | Kubernetes objects → a block device plus a non-secret *volume description* inside the guest | Proposal in 2.2 |
| **B. Format** | Volume settings → bytes on the disk, and a tool to create, open and inspect them | Proposal in 2.3 |
| **C. Guest opener** | Device + description + key → a mounted filesystem (CDH and kata-agent) | To implement. The *volume description* is the contract between A, B and C |
| **D. Trust** | Attestation evidence → key release. Also key management and rollback protection | Later, in its own sub-issue (3.8) |
| **E. Guest-side volume authorization** | Workload, volume, mount path, and requested operation be filtered by an authorization decision enforced by the guest | To implement in Milestone 2 (section 3) |

A and B are the two questions presented to the community, because they decide the **major** engineering directions. They are not the whole architecture. C is where A and B meet, so it is the shared piece of work. D and E are cross-cutting: their design is mostly independent of the choices for A and B, although some details will depend on them.

A and B are also independent of each other. Any delivery mechanism can carry any format, as long as the volume description is well defined.

## 2. Related Work and Options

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

### 2.2 Delivery options (box A)

Delivery is how a block device, together with a non-secret description of it, gets into the guest. We compared the options at the Oct 22 community meeting ([recording](https://zoom.us/rec/share/bSpEh191Wj1wpx2WyS-ZzEu66EjRqJqv6Ssk5JDJyyXPBVYTLIZS4K7_YKYBlu0.1aPzf-63LbiTc3j9), [slides](https://docs.google.com/presentation/d/1sJDtpXXZNiIo2b4snRsR99o_pj6PI3XigPw-fwdEZac/edit)). All options end in the same guest-side path (box C). They only differ in how the disk and its description arrive.

| Option | How it works | Main drawback |
|---|---|---|
| **Per-CSI adapter** | Each existing CSI driver is changed to skip the host mount and write a `mountInfo` for Kata (for example [longhorn-manager#5090](https://github.com/longhorn/longhorn-manager/pull/5090)). | Every driver needs its own change, which does not scale. |
| **New confidential CSI** | One new CSI driver creates the disk itself and writes the `mountInfo`. | It has to support disk creation for every storage backend. (It is still the right answer for Peer Pods, where disks come from the cloud API.) |
| **Annotation** | The user provides a block PVC and writes the mount details into a pod annotation. Kata reads the annotation. | Users write a JSON value by hand, there is no hook for volume lifecycle events, mismatch between the container spec and it's actual shape, and annotations are hard to manage at scale. |
| **Webhook rewrite** | A webhook automatically turns a filesystem PVC into a block PVC, rewrites `volumeMount` into `volumeDevice`, and adds the annotation. | The pod that runs differs from what the user wrote (for example in `fsGroup` behavior), which makes problems harder to debug. Also, somewhat incompatible with out-of-band policy generation. |
| **CRD (proposed)** | The user keeps a normal block PVC from the backing CSI. A `KataVolume` object links it to a second PVC that the pod mounts. A webhook adds the block PVC to the pod, and a small driver writes the `mountInfo` when the volume is published. | We need to maintain a CRD, a webhook, a small driver and some runtime-rs changes. |

**Proposal: use the CRD.** We think it gives the best balance: no storage driver has to change, users do not write JSON, volume lifecycle events are kept, and the webhook only adds the backing volume instead of rewriting what the user wrote. The annotation route is not excluded and can live in the same repository, because the guest side does not care which one produced the description.

On Peer Pods, the Peer Pods CSI stays the backing driver: it creates and attaches the cloud disk, and the CRD sits on top and adds the description.

### 2.3 Format options (box B)

The format decides what is on the disk. It should describe itself (profile, size, key location hint, where the header is), support writable and read-only volumes with integrity, work with any delivery option, and come with a tool to create and inspect volumes.

- **LUKS2 with a policy token.** LUKS2 is the whole image. A token in the LUKS2 header carries an HMAC and the settings. The guest checks the HMAC with a key from the KBS.
- **Confidential Disk Format (CDF).** A GPT partition table holds a small *contract* partition, stored in cleartext but authenticated with a MAC (volume ID, profile, generation, optional key hint), and the data partitions. Encrypted data is stored as LUKS2 with a detached header, and read-only volumes get an extra dm-verity partition. Only this outer layout is new.

| | LUKS2 token | Confidential Disk Format (CDF) |
|---|---|---|
| Open metadata is authenticated | Yes (HMAC in the token) | Yes (MAC over the contract) |
| Resists header replacement | Yes (detached header) | Yes (detached header named in the contract) |
| Clear meaning | Weaker: a volume without encryption still looks like LUKS | Stronger: finding the parts, the contract and the data are separate layers |
| Read-only volumes (dm-verity) | Awkward | Natural |
| Size and complexity | Smaller, simpler for CDH | Extra partitions and a GPT parser |
| Performance and user experience | About the same | About the same |

**Proposal: use the Confidential Disk Format (CDF).** Its layers are clearer, it supports read-only volumes naturally (which matters for protecting model weights), and the disk describes itself through an authenticated contract. The cost is somewhat more code than LUKS2 alone, which we think is acceptable. We also propose that the volume description passed to CDH carries a version, so that CDH can support other formats later if needed.

### 2.4 Proposed direction

- **Delivery**: DAV as the channel, with a `KataVolume` CRD that produces the `mountInfo`.
- **Format**: the Confidential Disk Format (CDF), with a tool to create and inspect volumes.
- **Guest side**: one CDH implementation, shared by every delivery option.
- **Drivers**: `csi-kata-directvolume` stays a Kata reference driver, and CoCo gets its own reference driver in the new repository.
- **Order**: two milestones, described in section 3.

## 3. Roadmap

The work is split into the items below. Each item becomes its own sub-issue. The two milestones after the list say what is delivered when.

### Work items

- [ ] **3.1 Kata: DAV interface and tests.** Improve the DAV interface, the reference driver `csi-kata-directvolume` and their test coverage, first for ordinary (not yet confidential) volumes.
- [ ] **3.2** `KataVolume` **CRD to call Kata DAV interface.** Land the CRD, the webhook, the small driver in CoCo. If needed, runtime-rs support in Kata, first for ordinary (not yet confidential) volumes.
- [ ] **3.3 Portable confidential volumes: requirements and interface.** Define the requirements for a portable encrypted volume, including authentication of the metadata needed to open it, and specify the semantics of creating, opening, and closing it. Prefer existing formats and tools where possible. Evaluate the on-disk layout and any additional tooling in a follow-up.
- [ ] **3.4 CDH: format support and interface changes.** Open an existing volume and initialize a new one, through a versioned interface.
- [ ] **3.5** `KataVolume` **CRD: confidential support.** Add the confidential settings (profile, key location) to the CRD.
- [ ] **3.6 Peer Pods CSI integration.** Make the Peer Pods CSI use the same volume description and format as bare metal.
- [ ] **3.7 CI for confidential volumes in Kata.** Cover both pre-provision and dynamic provision.
- [ ] **3.8 CDH and Trustee: attestable design.** Not expanded here. It should cover the attestation-based key delivery and volume mounting ensurance. It has its own sub-issue and does not belong to the milestones below.

For item 3.3, 3.6 (and probably 3.5), it's proposed to have a new confidential storage code repository under confidential-containers org.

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
