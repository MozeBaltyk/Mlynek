# Architecture — standalone InfraFactory

Normative architecture for a new repository. Scope/layout:
[contract](../00-repo-contract.md). Development order:
[greenfield roadmap](../plan/phase-21-greenfield-development.md).
Paths below are components to build, not dependencies on an earlier checkout.

## Components and dependency direction

```text
operator workstation
  live/ desired tuple + expected identity + backend definition
     -> mk (Go): strict context/auth/backend boundary + explicit sequencing
     -> provider root (cloud/hypervisor resources)
     -> normalized node map
     -> shared cloud-init/readiness + per-host SSH/Ansible
     -> protected local artifacts, report/check/recovery

  local SSH client -- verified jump --> private cluster node
  local kubectl   -- verified TLS --> restricted public API LB
  private node    -- owned gateway/NAT --> package/image services
```

The jump is not a workstation or runner. It receives only reviewed public keys,
exact forwarding destinations and minimal non-secret NIC/sshd policy.
Provisioning and all private client identities remain local.

## CLI and developer tooling

`cmd/mk/main.go` is a small entry point. Start with `internal/cli` for typed
arguments/help, `internal/context` for tuple/schema validation, `internal/auth`
for project-bound identity adapters, `internal/backend` for destination
rendering/receipts/operation locks, `internal/lifecycle` for explicit
plan/review/handoff sequencing, and `internal/exec` for subprocess cancellation,
environment filtering and redacted diagnostics. Keep status/recovery with their
owning context/backend/lifecycle code until a separate package is justified.
These are responsibilities, not a generic plugin framework or mandatory
interface hierarchy; share small concrete helpers rather than five engines.

Go owns orchestration, not infrastructure business logic. OpenTofu owns each
root's resource graph, planning and state; shared/provider HCL and Ansible own
resource/bootstrap behavior. `mk` invokes those tools directly with argument
arrays, never Just or a second lifecycle engine in shell scripts.
Operation locks span preflight through poststeps/artifact publication; backend
state locks remain independent. [CLI](../specs/cli.md) owns approval, exit,
signal and compatibility semantics.

Source is `cmd/mk/main.go` plus `internal/`; build output is ignored
`.local/bin/mk`. The proposed developer `just build` creates that output with
Go's build tooling. Developer `just fmt`, `just lint`, `just test` and
`just test-rebuild-offline` cover formatting, static checks, unit and isolated
acceptance. No developer recipe wraps public deployment commands. Distributed
binaries need OpenTofu/SSH/Ansible as applicable, not a Go runtime or Just.
Prefer Go standard-library parsing/process/testing; choose a parser dependency
only if demonstrated complexity justifies it. No initial Terragrunt dependency.
[ADR-07](../decisions/ADR-07-go-public-cli.md) records this boundary.

## Root ownership

| Root | Ownership / boundary |
|---|---|
| azure/clusters | Cluster resource group/VNet/subnet/NICs/VMs/disks/DNS, node NSGs, both directions of approved jump peering, API LB and cluster NAT |
| azure/bastion | Independent jump network/subnet/public IP/NIC/NSG/VM and forwarding policy; no cluster state or peering ownership |
| ovh/clusters | Private network/subnet, reserved node ports/VMs, native gateway/FIP/API LB, optional managed NFS/buckets |
| ovh/bastion | Shared jump VM/public endpoint and per-cluster attached NICs, public-key/forwarding policy; does not own cluster networks |
| libvirt/clusters | Domains, pool/volumes/cloud-init media and managed NAT/route network, or attachment to an explicitly supplied bridge |

Each root has independent state/backend and explicit non-secret handoffs.
All support S3/GitLab/local; no remote-state credential sharing or resource
cycles. Azure NAT remains in clusters, not a sixth root.

## Workstation boundaries

Resolve project/provider/stack/instance from explicit selectors and public files,
without a legacy map. Verify provider and backend authorities independently.
Native login/profile/socket is allowed only if its expected binding matches.
Observation never borrows execution/admin identity. Offline context/status
loads no secrets and invokes no network operation.

`live/` holds evolving non-secret desired inputs; `.local/` is ignored,
protected and persistent. State, backups, plans and keys are sensitive;
only declared caches/rendered configs are regenerable.
[Backends](../specs/backends.md) owns initialization receipts and state safety;
[credentials](../specs/credentials.md) owns auth and secret overlay merging.

## Shared modules

Create `providers/shared/modules/` with provider-neutral IPAM, ssh-keys,
cloudinit-renderer and ansible-artifacts modules. Provider adapters allocate
resources, stable disk selectors and actual addresses, then supply the typed
[bootstrap interface](../specs/bootstrap-interface.md).
Keep shared templates/playbooks in `providers/shared/cloud-init/` and
`providers/shared/ansible/`, inventory template in
`providers/shared/inventory/hosts.tpl`; do not duplicate them in Go or binaries
without an explicit packaging decision that preserves one source of truth.
Kubernetes join uses the first controller's private address, not the public
API frontend. Standalone VMs are never agents by inheritance.
Generate inventory/config locally with per-host transport, no insecure global
ProxyCommand. Missing trust, device, route, required package or health proof
is a bounded failure, not a fallback or successful skip.

## Provider architecture

* [Azure](azure/00-overview.md): standalone jump, cluster-owned peering,
  restricted API Standard LB, cluster-owned managed NAT before node boot.
* OVH: cluster network first, shared jump hot-attached through owned ports;
  deterministic private IPAM, native gateway/FIP/Octavia API path.
  Exact topology/fields: [provider](../specs/ovh/provider.md) and
  [jump](../specs/ovh/bastion-split.md).
* libvirt: protected direct or optional jump access; explicit host
  URI/bridge/pool trust and stable device identity.
  [Provider](../specs/libvirt/provider.md) and [schema](../specs/libvirt/schema.md).

Earlier OVH compute/storage/network writeups and `troubleshooting/` preserve
implementation experience. Consult relevant diagnostic/recovery lessons;
no old path/source artifact is a normative dependency of this architecture.

## Lifecycle and acceptance

Explicit backend create precedes plans; absent state is allowed only with
a matching first-initialization receipt, never after state binding.
Approved execution prepares foundation/public identities/destinations/outbound
before node boot and SSH-dependent poststeps. Each shared jump survives removing
one cluster; teardown checks served dependencies.

Recovery reads selected existing material locally with independent trust and
no apply/rotation/recreation. A first-controller replacement needs verified
distribution backup/restore, not blind rejoin. Future backend migration is a
separate guarded operational feature, not an old-repository build prerequisite.

The [acceptance contract](../specs/rebuild-acceptance.md) defines synthetic
inputs, case IDs, all 15 backend cells, intended health and failure evidence.
The [shared strategy](../specs/features-and-testing.md) owns feature stages,
offline/unit/contract/tool-integration/live layers and release qualification.
Neither architecture nor mock tests claim live permissions/filtering/compatibility.

## Subsequent evolution, not initial acceptance

The [feature stages](../specs/features-and-testing.md#1-feature-stages) own
profiles and independent ephemeral cleanup constraints. These are future
milestones, not complete schemas or initial acceptance gates. The architecture
above keeps core lifecycle safety mandatory and the jump forwarding-only;
later reliability evidence does not defer those requirements.
