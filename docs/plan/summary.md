# Plan — summary

## Active new-development roadmap

Start at [the standalone repository contract](../00-repo-contract.md), then
follow **[phase 21 — greenfield development](phase-21-greenfield-development.md)**.
That is the sole active roadmap for the copied documentation.
Schemas/architecture/fixtures describe a brand-new project, not old-tree
refactoring, migration or adoption. Second docs-only review is pending;
version selections are test targets, not runtime-certified releases.
Public interface: thin Go `mk`; Just is developer build/check tooling only.
Subsequent priority: uniform contracts → reusable profiles → reliable lifecycle
→ explicitly ephemeral TTL; the
[shared feature/test strategy](../specs/features-and-testing.md) owns stages,
test layers and approved-release policy. Phase 21 is the sole delivery roadmap;
no implementation or executed acceptance is implied.

## Historical phases and backlog

Everything below (phases 00–20, their completion claims and pending tasks)
is retained historical context, not a prerequisite or active new-build backlog.
Do not execute its old-tree modification/adoption instructions for the new build.
`docs/troubleshooting/` remains useful operational experience and diagnostic/
recovery reference; it is preserved, not superseded by this roadmap.

## OVH bastion split

One mutualized standalone bastion serving many clusters. Full story in
`../decisions/ADR-01-ovh-bastion-split.md`. Follow-up consolidation
in the implementation: jump-only Kubernetes (`ADR-02`: guards + deleted public
branches) and the
single-resource merge (`vms` + `private_cluster`, state-mv note in
`moved.tf`) — both offline-validated.

| Phase | File | Status |
|---|---|---|
| P0 shared IPAM | `phase-00-ipam.md` | offline done; authenticated no-op evidence not retained |
| P1 bastion skeleton | `phase-01-skeleton.md` | offline done |
| P2 hot-attach multi-NIC | `phase-02-hotattach.md` | offline done; live acceptance in P5 |
| P3 cluster decoupling | `phase-03-decoupling.md` | offline done; authenticated migration proof remains in P5 |
| P4 day-2 + recipes | `phase-04-day2.md` | offline done; partial live observation, acceptance in P5 |
| P5 live validation | `phase-05-live.md` | partial observations; G5/G6 require explicit approval |
| P6 close-out | `phase-06-closeout.md` | partial offline docs; exit pending P5 |

## OVH Talos

Additive workstream for a new Talos mode on disposable OVH infrastructure.
Scope: OVH Talos is planned and non-gating for initial rebuild; libvirt Talos
remains experimental/opt-in, and Azure has no supported Talos capability.
The gates below are retained for that optional work, not baseline blockers.
Existing `default`, K3s, and RKE2 installations are non-regression references
only, never test subjects; no state surgery or paid operation is part of the
offline phases.

| Phase | File | Status |
|---|---|---|
| TO0 contract + decisions | `phase-07-contract-decisions.md` | pending |
| TO1 offline contracts | `phase-08-offline-contracts.md` | pending |
| TO2 image + network boot | `phase-09-image-network.md` | pending |
| TO3 bootstrap + management | `phase-10-bootstrap-management.md` | pending |
| TO4 authenticated no-apply regression | `phase-11-plan-regression.md` | pending |
| TO5 paid scratch deployment | `phase-12-experimental-live.md` | blocked on explicit approval |
| TO6 lifecycle/security proof | `phase-13-lifecycle-proof.md` | blocked on TO-G5 and explicit approval |
| TO7 documentation closeout | `phase-14-closeout.md` | pending |

## Uniform project-first layout

| Phase | File | Status |
|---|---|---|
| Layout umbrella and migration gates | [phase-15-project-first-layout.md](phase-15-project-first-layout.md) | approved contract + ADR + documentation complete; runtime pending |
| Live input implementation | [phase-16-live-inputs.md](phase-16-live-inputs.md) | planned; Azure/libvirt `clusters` approved; deployment identity/mapping approval still blocks implementation |
| Local operational data implementation | [phase-17-local-operational-data.md](phase-17-local-operational-data.md) | planned; project-bound native identity approved; actual mappings/adapters and storage/recovery review pending |

## Shared multi-backend

| Phase | File | Status |
|---|---|---|
| Five target roots × S3/GitLab/local | [phase-18-multi-backend.md](phase-18-multi-backend.md) | planned; 15 combinations; legacy adoption starts with four existing roots, Azure bastion is new; backend parity pending |

Target contract: [shared backend spec](../specs/backends.md); rationale:
[ADR-04](../decisions/ADR-04-shared-backend-selection.md). Current OVH supports
S3/local; Azure/libvirt remain implicit local. GitOps and runner transport are
out of scope across active architecture, plans and acceptance gates.

## Documentation-only rebuild readiness

| Phase | File | Status |
|---|---|---|
| Self-contained schemas, interfaces and acceptance | [phase-19-rebuild-readiness.md](phase-19-rebuild-readiness.md) | corrections proposed for six review blockers; maintained B0 test targets selected, second docs-only review and immutable/runtime evidence pending; no runtime acceptance |

## Azure standalone SSH jump VM

| Phase | File | Status |
|---|---|---|
| Azure source split, new jump root and private nodes | [phase-20-azure-jump-vm.md](phase-20-azure-jump-vm.md) | jump/API/identity/managed NAT contracts approved, no cloud operation approval; implementation, migration review and executed acceptance pending |

Decision: [ADR-06](../decisions/ADR-06-azure-standalone-jump-vm.md).
The new root does not authorize state/resource renames, backend migration or
paid operations; original layout migration need not wait for new infrastructure.

## Remaining backlog (non-split, OVH focus)

- [ ] First-controller etcd backup/restore recovery (`just replace` refuses it meanwhile)
- [ ] OVH block-storage create/attach lifecycle (NFS and object-storage
      attachment by key are implemented)
- [ ] First-boot DNS race: move base packages out of `packages:` into `runcmd`
      (or set subnet `dns_nameservers`) so cloud-init's early package install
      runs after DNS converges — see `../troubleshooting/ovh-cloud-init-dns-race.md`
- [ ] `converge` recipe: accept a repo-root-relative KEY path (currently resolves
      relative to `providers/ovh/bastion/`, so operators must pass an absolute path)

## Parking lot (not active backlog)

- Additional Ansible post-provisioning playbooks (define a concrete use case first)
- Bastion stop/shelve lifecycle instead of deletion
- VPN as a possible future bastion replacement
- Golden-image baking/CI/region strategy
