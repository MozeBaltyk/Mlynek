# libvirt provider contract

Implement `providers/libvirt/` for the logical `libvirt/clusters` stack.
Inputs/outputs: [schema](schema.md). Shared behavior:
[baseline](../baseline.md), [bootstrap](../bootstrap-interface.md),
[CLI](../cli.md). All paths are new-build deliverables.

## 1. Connection

Use verified native local `qemu:///system` or remote `qemu+ssh://` access,
with expected URI/socket/host binding per [credentials](../credentials.md).
Never disable host verification or fall back from remote to local hypervisor.
Host toolchain/KVM/storage permissions must be supplied by the operator;
the application must not install system packages or change group memberships.

## 2. Network and addresses

Support nat/route managed networks or an explicitly supplied bridge;
DHCP and static modes follow schema checks. Protected direct or optional jump
SSH is allowed, not world-open administration. No dedicated libvirt jump root.
Per-role static IP/MAC lists are explicit, unique and in-subnet.
Inventory selects explicit static IP, resolved guest IP, then verified DNS;
ambiguity/missing reachability fails. NAT/private addressing is not firewall proof.

## 3. Nodes and images

Per-role CPU/RAM/root disk and structured extra disks apply to every role,
including standalone VMs. Allocate stable disk identities, preserve existing
filesystems and validate mount readiness. Support role and serial naming;
serial successors may rename if prior-role counts change, so reviewed plans
must expose that risk. Cloud-init ISO carries shared user/network config.
Pool path is `<factory_root_path>/<cluster.id>/pool`, CPU host-passthrough.
Image source/digest and B0 host/guest versions need verified setup.

## 4. Artifacts

Generate protected local inventory/config/SSH keys/kubeconfig where applicable.
No GitOps mode, runner transport or secret root outputs.

## 5. Lifecycle

Default VM-only has zero controllers/workers; no invalid controller indexing.
Mixed standalone VMs are default nonmembers. Replacement targets exactly
`libvirt_domain.vms[NAME]` after approval; first-controller restore needs
supported backup/restore, not automatic reinstall. Local file recovery never
replays provisioning or formats disks.

## 6. Acceptance

LV1–LV6, N4, shared SB1–SB10/R1–R7/CL/C and all three backends.
Default/K3s/RKE2 single/HA/mixed/manual cases gate initial implementation.
No fixture statement claims real host isolation or compatibility.

## 7. Backends

Explicit S3/GitLab/local, initialization receipt and missing-state rules follow
[backends](../backends.md); no implicit local default.

## 8. Experimental Talos boundary

Talos is optional/experimental and does not gate the initial build.
If implemented, use Talos API/credentials and management endpoints, not SSH or
cloud-init kubeconfig retrieval. No SSH/join-token generation in this mode.
Experimental schema is separate; its unverified version/artifact assumptions
must not be treated as supported production behavior.
