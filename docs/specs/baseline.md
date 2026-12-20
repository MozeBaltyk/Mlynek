# Provider baseline

Normative requirements for a new implementation. Start at the
[repository contract](../00-repo-contract.md); implement the
[greenfield roadmap](../plan/phase-21-greenfield-development.md).
No previous repository, deployment, tests or state is an input.
The public interface is the thin Go [mk CLI](cli.md); Just serves developer
build/check/test workflows only. OpenTofu retains graphs/plans/state and
SSH/Ansible remain runtime tools, not replaced by Go. No initial Terragrunt.

## 1. SSH and secrets

Generate one RSA 4096-bit client keypair per applicable deployment, storing
private material only in protected local artifacts. Accept explicit existing
operator public keys for jump authorization; private counterparts stay local.
Use strict host verification and local identities on every hop; no forwarded
agent, disabled verification or entire-directory transfer.
Jump hosts forward only: no provisioning runner, provider/backend credentials,
cluster client private keys, tokens, state, plans or kubeconfigs.
[Credentials](credentials.md) defines native project-bound auth and the single
protected deployment-secret channel. Talos does not use SSH/join-token generation.

## 2. Compute topology

Separate `infra.masters`, `workers`, `vms` objects control counts and sizing.
Counts are nonnegative integers; workers require at least one controller.
Default role naming is recommended for stable scaling; serial naming remains
an explicit option on OVH/libvirt with renaming risk described in their schemas.
VM-only uses mode `default`, zero masters/workers and at least one VM.
Standalone VMs **never inherit Kubernetes membership**; exact effective-mode
and disabled-userdata rules are in [bootstrap](bootstrap-interface.md#effective-mode-and-membership).
Azure/libvirt support requested extra-disk allocation, stable device identity
and preservation; OVH block-disk attachment is outside the initial supported
extension, while managed NFS/object-storage attachment is included.

## 3. Cloud-init

Shared templates implement `default`, `k3s`, `rke2`, username/public key,
optional packages/upgrades, disks/NFS, Kubernetes options and optional pull.
Create them under `providers/shared/cloud-init/<mode>/`; this is a deliverable
path, not an existing file prerequisite. Exact interfaces, deadline/success
criteria and SB1–SB10 live in [bootstrap](bootstrap-interface.md).
Explicit secrets never enter committed tfvars. Generate a default cluster
token once and retain it in protected state/artifacts; recovery cannot rotate it.
Pinned releases/artifact requirements follow [dependencies B0](dependencies.md#selected-baseline-b0).

## 4. Ansible integration

Generate local inventory with CONTROLLERS, WORKERS, VMS and K8S_CLUSTER groups,
explicit per-host transport, known-hosts and local identity paths.
No global proxy captures standalone VMs using a different route.
Kubernetes poststeps prove intended distribution/role and API/node readiness,
reconcile SANs with controlled rolling changes, and fetch a protected local
kubeconfig. Disabled user-data means manual installation must be proved, not
silently treated as success. Default-only deployments skip Kubernetes steps.

## 5. Outputs and identity

Every cluster root returns `cluster_nodes` with ordered `controller_ips`,
`worker_ips`, `vm_ips`. Provider output schemas define aliases/details.
Addresses mean selected administrative endpoints, not automatic Internet
exposure. Jump, API and NAT service addresses are not node public IPs.
Return a non-secret local-use `kubeconfig_command` hint only where applicable;
structured connection metadata, not executable output strings, drives recovery.
Never add private-key/token/kubeconfig root outputs.

## 6. State security

Each of five roots supports explicit `s3|gitlab|local`; no default fallback.
State and saved plans can contain secrets. Protect storage/backups/readers,
use backend-native locking and serialize commands that share root-local
initialization metadata. [Backends](backends.md) defines deliberate first
initialization, missing-state failure, future backend migration and recovery.
No pre-existing deployment adoption is required or included.

## 7. Acceptance

The [shared feature/test strategy](features-and-testing.md) owns stages,
test layers, maturity/evidence status and operator-approved release qualification.
The fixture definitions below and in standalone acceptance retain their IDs.

### Initial rebuild capability boundary

| Provider | Required modes | Talos |
|---|---|---|
| libvirt | default, k3s, rke2 | Experimental opt-in, non-gating |
| OVH | default, k3s, rke2 | Planned, non-gating |
| Azure | default, k3s, rke2 | Unsupported |

GitOps is excluded. Mode scope and the five-root × three-backend matrix are
independent. Single-controller+worker, three-controller HA+worker, VM-only,
mixed standalone and manual-userdata cases are required offline fixtures.
Mocks do not demonstrate production HA or live isolation.

### Network security scope and acceptance

OVH/Azure controllers/workers are private-only, with SSH through their explicit
standalone jump hosts. libvirt supports protected direct or optional jump access,
not world-open administration. Jump empty destination lists deny forwarding.
Private addresses alone do not prove isolation; routing, filtering, verified
SSH identity and allowed/denied network observations must agree.

Azure uses independent jump networking, cluster-owned two-way peering,
restricted public Standard API LB with original-client/probe filtering and
stable TLS identity, plus cluster-owned managed NAT Gateway and a distinct
outbound public IP completed before node boot. NAT cost is part of the design,
not authorization to provision. No public controller/worker IP or jump NAT.
OVH uses native gateway/FIP/LB constructs; do not copy them into Azure.
Workload ingress is separately source-restricted, never enabled by inference.

| ID | Synthetic fixture | Required assertion |
|---|---|---|
| N1 | OVH/Azure private controller+worker, separate standalone VM | No controller/worker public NIC association; separately scoped jump/LB/NAT/VM addresses allowed |
| N2 | Explicit jump, source rules and forwarding destinations | No public SSH bypass/world-open rule; empty destinations deny on both providers; missing trust/route/authorization blocks |
| N3 | Node outbound and separate API/workload policies | Downloads can work without public node IPs; NAT introduces no inbound administrative forwarding |
| N4 | libvirt protected direct and optional jump variants | Both work with restrictive routing/firewalls and verified SSH; no public IP or additional root required |
| N5 | Azure private nodes with intentionally public-node inventory adapter | Reject wrong transport/output adapter; never restore public node IPs as fallback |

Provider details: [Azure](azure/provider.md), [OVH](ovh/provider.md),
[libvirt](libvirt/provider.md). Complete fixture bundle, new recipes and
separate offline/live evidence gates: [acceptance](rebuild-acceptance.md).
These documents specify development requirements, not already executed tests.
