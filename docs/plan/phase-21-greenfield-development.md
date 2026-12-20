# Phase 21 — standalone greenfield development

## Goal and authority

Build InfraFactory in an empty repository from the copied generic `docs/`.
This is the sole active roadmap. Phases 00–20 record earlier work and reviews,
not tasks to modify/adopt an old tree. No old source/tests/templates, deployment
mapping, runtime `env/`, existing state or private notes are prerequisites.
Entry: [repository contract](../00-repo-contract.md). Architecture:
[general](../architectures/00-general.md).

## Scope and progress

Five roots, three backends, default/K3s/RKE2, local secure administration;
the [baseline](../specs/baseline.md) fixes scope. No GitOps, cloud execution,
deployed upgrade or old-state adoption is authorized.

- [x] Reuse detailed schemas and agreed jump/API/NAT/auth/backends designs.
- [x] Specify AB7 cluster/jump binding, BI1–BI5 explicit initialization,
  SB9 standalone membership, SB10 bounded bootstrap, SB8 secret channel.
- [x] Record maintained B0 version selection as test targets, not certification.
- [x] Choose thin Go `mk` public CLI; Just developer-only, no initial Terragrunt.
- [x] Specify staged features and layered testing with operator-approved releases
  in the [shared strategy](../specs/features-and-testing.md); no execution implied.
- [ ] Complete requested second docs-only review of the greenfield normative path.
- [ ] Implement and execute the deliverables below in the new repository.

Documentation checks and unresolved evidence are reported separately from
implementation acceptance. No implementation or live pass is implied here.

Documentation handoff: contract, architecture, provider schemas and shared
CLI/bootstrap/auth/backend/recovery/acceptance now define the fresh-build path.
Historical phases are separated; troubleshooting/engineering lessons retained.
No remaining product choice is required for this pass. Second docs-only review,
verified setup artifacts and implementation/live evidence remain outstanding.

## Ordered deliverables and gates

| Step | Deliverables to create | Specification / pass-fail gate |
|---|---|---|
| 1 — Go foundation/vertical fixture | `cmd/mk/main.go`, small `internal/` packages; typed parser/context/help/version; five module directories; protected `.local/`, non-secret `live/`; developer justfile build/fmt/lint/unit/offline recipes, output `.local/bin/mk`; one end-to-end fake-client fixture | [Contract](../00-repo-contract.md), [CLI](../specs/cli.md): tuple/root/schema checks; unknown/duplicate/path/symlink conflicts fail before auth or mkdir; subprocess argv/environment, exit/cancellation/redaction; no installed binary assumed |
| 2 — schemas/local/auth | Typed provider inputs/outputs, identity manifest loader, execution/observation adapters, protected per-tuple deployment-secret loader | [Azure inputs](../specs/azure/inputs.md), [OVH schemas](../specs/ovh/cluster-schema.md), [libvirt schema](../specs/libvirt/schema.md), [credentials](../specs/credentials.md): schema fixtures, C1–C6 and SB8; no account/privilege fallback or public secret values |
| 3 — backends | Shared renderer/operation locks, deliberate init receipt and first-state transition, protected state/backup/plan storage, S3/HTTP/local adapters | [Backends](../specs/backends.md): all 15 cells, BI1–BI5, default/named workspace rules, occupancy and missing-state rejection; no infrastructure apply |
| 4 — shared modules | IPAM, key generation, normalized node/cloud-init renderer, disk/NFS adapters, per-host inventory/SSH, bounded readiness and local fetch | [Bootstrap](../specs/bootstrap-interface.md), [recovery](../specs/local-recovery.md): SB1–SB10/R1–R7, fake-clock failure and secret canaries; no formatting reused disks or wrong-distribution fallback |
| 5 — provider roots | Azure cluster/jump ARM resources; OVH cluster/jump native resources; libvirt network/storage/domain resources and delivery adapters | Provider [Azure](../specs/azure/provider.md), [OVH](../specs/ovh/provider.md), [libvirt](../specs/libvirt/provider.md): schema/catalog/resource graph/output fixtures, VM-only and mixed roles, no undeclared shared resources/circular state reads |
| 6 — network/bootstrap | Restricted jump forwarding, explicit trust/authorization ordering, API TLS identity and native probes, managed node outbound before boot, intended membership poststeps | N1–N5, [AB1–AB7](../specs/azure/bastion.md), [AE1–AE6](../specs/azure/endpoints.md), [AN1–AN6](../specs/azure/outbound.md), SB9/SB10; deny-empty jump, private nodes, distinct API/jump/NAT addresses |
| 7 — lifecycle/recovery CLI | Go shared orchestration; safe saved-plan/review confirmation boundaries, whole-operation locks independent of state locks, explicit stack ordering/convergence and local-only recovery | [CLI](../specs/cli.md), [recovery](../specs/local-recovery.md): CL1–CL4/R1–R7, direct runtime tools not Just; no duplicate script engine, secret sync, implicit init/recovery apply, unsafe controller replacement or shared jump teardown |
| 8 — acceptance | Self-contained fixture factory and developer `just test-rebuild-offline`; protected evidence; developer fmt/lint/unit checks and functional `mk validate`/reviewed `mk plan` | [Acceptance](../specs/rebuild-acceptance.md): all five roots × three backends, missing/failed/blocked required cases nonzero; no network/operator material offline; B0/DV1–DV3 separate modeled versions from verified artifacts |
| 9 — integration/release qualification | Real-tool/backend/SSH/Ansible checks, approved disposable live provider tests, coverage/evidence record and cleanup inventory; proposed developer recipes to create | [Shared strategy](../specs/features-and-testing.md#3-coverage-and-release-qualification): every required provider/mode, real backend adapter and representative live root; paid Azure/OVH release or relevant infrastructure-change tests need explicit execution approval, bounded budget/duration and preauthorized scoped cleanup |

Implement a coherent vertical fixture before expanding each matrix. Tests and
templates are new deliverables defined by the linked contracts, not old files
to recover. Preserve public field shapes and failure semantics while sharing
provider-neutral logic; do not make five copies of the renderer/backend loader.

## Dependency and evidence boundary

B0 selects tool/provider/guest/Kubernetes test targets. Exact cloud image IDs,
package revisions, publisher-verified artifacts/digests and dependency locks
must be supplied in separately approved setup; missing evidence blocks real
execution, not documentation authoring. Compatibility is not live-certified.
An offline mock does not prove identity permissions, packet filtering, TLS,
SNAT, HA or recovery on real infrastructure.

After docs review and offline implementation, separately authorize dependency
setup, authenticated no-apply plans, then disposable paid acceptance/teardown.
Use [troubleshooting lessons](../troubleshooting/ovh-cloud-init-dns-race.md)
as retained operational guidance; the directory's experience is preserved,
not a requirement to have the old code.

## Evolution and recovery

Greenfield init never adopts old deployed state. Once a new deployment exists,
future backend changes require exact identities, protected backups, writer
freeze, occupancy/lineage checks and explicit migration approval per the backend
spec. Rollback must not select stale state or regenerate lost identities.
Infrastructure replacement/destroy needs reviewed impact and separate authority.

## Subsequent product milestones

Priority: **uniform contracts → reusable profiles → reliable lifecycle →
ephemeral TTL**, under the authoritative
[feature stages](../specs/features-and-testing.md#1-feature-stages).
Steps 1–8 establish core and offline gates; step 9 qualifies real integrations
and releases. Later reliability work extends, never defers, core safety.
Profiles and ephemeral cleanup need detailed design and stage-specific fixtures
before implementation, not immediate Go TTL code or a new core gate.
Their desired scope and evidence remain separate; no implemented defaults or
executed tests are claimed. Talos remains experimental/nonblocking; platform
apps and GitOps remain excluded.
