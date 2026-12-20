# Phase 19 — documentation-only rebuild readiness

> Historical review/work record. Scope has been corrected to standalone
> new development; [phase 21](phase-21-greenfield-development.md) is the sole
> active roadmap. Old-state preservation/adoption and source-comparison tasks
> below are not requirements for that build. Review findings 1–6 are carried
> into the normative specs; second docs-only review remains pending.

## Goal and status

Make a copy of `docs/` sufficient to implement equivalent approved behavior in
an empty repository. **Partial documentation coverage; not rebuild-ready.** This phase
does not recover resource ownership: state, credentials, real inputs and keys
need separate protected backups.

Preserved decisions: OVH/Azure/libvirt scope, shared `s3|gitlab|local` backend
target, project-first `live/` and persistent operational `.local/` layout.
GitOps is excluded. No runtime edits, infrastructure operations or migrations
are authorized by this phase.

## Filled in this pass

- [x] [OVH standalone bastion schema](../specs/ovh/bastion-schema.md):
  root/nested fields, defaults, null behavior, checks vs hard failures,
  output shapes, deterministic addresses and disposable fixture expectations.
- [x] [Dependency manifest](../specs/dependencies.md): root/shared provider
  constraints, tool floor, prerequisite services and explicit unpinned gaps.
- [x] Record actual sensitive-sync behavior separately from desired policy.
- [x] Resolve transfer policy: [ADR-05](../decisions/ADR-05-bastion-jump-host-only.md)
  approves jump-only, no administrative credentials/execution on bastion.
- [x] Specify protected [local recovery](../specs/local-recovery.md),
  non-secret connection metadata, aliases/groups, mode-gated fetch and R1–R7.
- [x] Define a capability-to-contract-to-fixture-to-gate matrix without
  claiming execution evidence.
- [x] Record Talos boundary: libvirt experimental, OVH planned/non-gating,
  Azure outside supported mode scope; preserve optional design/isolation gates.
- [x] Fill [Azure output reference](../specs/azure/provider.md#9-output-schema-reference)
  and AZ-O1–AZ-O3 fixture expectations.
- [x] Complete [Azure current input reference](../specs/azure/inputs.md):
  all 16 root variables, nested catalog/roles/disks/NFS/Kubernetes/pull fields,
  exact defaults/null/validation limits and AZ-I1–AZ-I6 schema fixtures.
  Source-only protection/evaluation gaps are labeled, not prescribed targets.
- [x] Complete [libvirt current schema](../specs/libvirt/schema.md) and
  [OVH cluster schema](../specs/ovh/cluster-schema.md): all root variables,
  nested fields/defaults/nulls, validation vs check/evaluation distinctions,
  storage/output shapes and LV1–LV6/OC1–OC7 fixtures.
- [x] Specify current [shared bootstrap/artifact interfaces](../specs/bootstrap-interface.md)
  and [CLI signatures/context/order](../specs/cli.md), including SB1–SB8 and
  CL1–CL4 expectations; source flaws remain distinguished from target gates.
- [x] Resolve [project-bound native authentication](../specs/credentials.md):
  non-secret expected-identity manifest, optional selected role-env credentials,
  independent provider/backend authority, no account/role fallback and C1–C6.
- [x] Record Azure/libvirt stack `clusters` and unchanged OVH `clusters`/`bastion`;
  update target source-root/backend mappings without renaming deployed identity.
- [x] Record [network scope and current-provider evidence](../specs/baseline.md#network-security-scope-and-acceptance):
  mandatory private controllers/workers on OVH/Azure; libvirt protected direct
  or optional jump access. Specify N1–N5 offline expectations without claiming
  current Azure public-IP behavior complies; the selected jump transport is
  specified below and remains unimplemented.
- [x] Resolve Azure transport as a standalone SSH jump VM; add
  [bastion inputs/outputs/lifecycle and AB1–AB6](../specs/azure/bastion.md),
  [architecture](../architectures/azure/00-overview.md),
  [ADR-06](../decisions/ADR-06-azure-standalone-jump-vm.md) and
  [phase 20](phase-20-azure-jump-vm.md). Target backend matrix expands to five
  roots × three; four existing-root adoption coverage remains distinct.
- [x] Resolve Azure API as OVH-equivalent restricted public L4 endpoint;
  [Azure-native contract](../specs/azure/endpoints.md) defines Standard LB,
  separate client/probe policy, private join endpoints, stable TLS/output/
  kubeconfig and AE1–AE6. Runtime and fixture execution remain pending.
- [x] Resolve managed [Azure NAT outbound](../specs/azure/outbound.md):
  cluster-owned gateway/separate public IP, exact owned-subnet associations and
  pre-boot ordering, AN1–AN6, no external egress prerequisite/sixth root.
- [x] Define target safe disk/per-host SSH adapters and current Azure disk/
  attachment, blind-formatting and NFS false-success gaps without preserving
  those bugs as desired behavior.
- [x] Add [blank-root acceptance](../specs/rebuild-acceptance.md): concrete
  synthetic bundle/state-reader/backend grid and required future
  `just test-rebuild-offline` gate, independent of original test files.

These are documentation deliverables, not successful implementation/live gates.
Current source is provenance, not proof that its behavior is safe or approved.

Documentation validation performed: scoped diff whitespace checks, local
link/anchor checks and Markdown fence checks. No actual state/secrets were
read; no recovery, secret-canary, provider or live fixture was executed.
Source-name coverage checks account for all 63 variables and 23 root outputs
across the four existing roots, plus both shared modules' input names.
Comment-stripped K3s/RKE2/pull declarations match across the three cluster
roots. These are structural/reference checks, not behavioral acceptance.

## Capability / spec / fixture / acceptance matrix

### First independent review follow-up

First docs-only review completed with six blockers. This revision proposes
deterministic corrections; **second docs-only review is still required**.

| Finding | Documentation correction / exact fixtures | Status |
|---|---|---|
| 1 — cluster jump binding missing | Azure input `jump` schema/null/ownership checks and complete AB7 two-root handoff | Spec corrected; second review pending |
| 2 — greenfield init undefined | Backend `create|adopt`, persistent identity state machine, fresh tuple resolution independent of legacy maps; BI1–BI5 | Spec corrected; second review pending |
| 3 — standalone inherits cluster mode | Effective membership and disabled-userdata semantics; SB9 for every provider | Spec corrected; runtime adapters remain absent |
| 4 — no bounded target proof | Fixed stage/total monotonic budgets, intended unit and TLS/API/node health; SB10 fake-clock/error cases | Spec corrected; no live timeout/compatibility evidence |
| 5 — secret overlay optional/undefined | One tuple-scoped deployment-secret selector/schema/channel and conflict rules; SB8 | Spec corrected; actual state/plan secret exposure remains protected, not denied |
| 6 — runtime versions unselected | Operator approved maintained baseline; dependency B0 selects exact tool/hypervisor/Kubernetes targets, image/device assumptions and DV1–DV3 | Spec selection corrected; second review, immutable setup manifest and runtime compatibility evidence pending |

Minor corrections: provider-specific Azure /28-valid fixture addresses,
deny-empty forwarding on both jump providers (N2/AB1), and independent
preinstalled authorization/host-trust prerequisites (R4). Current insecure
full-directory synchronization remains unremediated source behavior.

“Specified” means fixture contents and expected results are written, not run.
“Missing” blocks a standalone rebuild claim; historical phase summaries do not
substitute for retained evidence.

| Capability | Contract | Fixture and expected result | Evidence / status |
|---|---|---|---|
| OVH standalone bastion and cluster attachment | [Split](../specs/ovh/bastion-split.md), [schema](../specs/ovh/bastion-schema.md) | B1–B7 in schema: standalone outputs, reserved IP/NIC/PermitOpen, invalid inputs and ambiguous catalog rejection | Specified from variables/resources/checks; new fixtures not executed; live attach/detach gates remain in [phase 5](phase-05-live.md) |
| OVH/Azure/libvirt `default`, K3s, RKE2 | [Baseline](../specs/baseline.md), provider schema links above | AZ-I/O, LV1–LV6, OC1–OC7 plus single/HA/VM-only behavioral fixtures | Current input/output references now filled for four existing roots; complete versioned mode/target-adapter evidence and fixture execution remain open |
| Shared node/bootstrap/artifact interfaces | [Shared interface](../specs/bootstrap-interface.md), [local recovery](../specs/local-recovery.md) | SB1–SB8: exact inputs, private join/SANs, safe disks/mixed SSH/secret overlay, retries/replacement | Current contracts/target deltas specified; implementation, versioned artifacts, preservation/health evidence pending |
| Five target roots × S3/GitLab/local | [Backend spec](../specs/backends.md), [phase 18](phase-18-multi-backend.md) | 15 combinations: tuple isolation, explicit selection, locking, interrupted migration, no outage fallback | Four existing roots need adoption evidence; Azure bastion is new independent state; parity/test implementation pending |
| Project-first inputs and operational storage | [Contract](../00-repo-contract.md#layout), [credentials](../specs/credentials.md), phases 16/17 | Two synthetic projects remain isolated; expected identity is non-secret, no generated secrets in live; C1–C6 native/role-env checks | Generic identity policy approved; actual legacy mappings, secure adapter implementation and storage/permission evidence pending |
| OVH/Azure private Kubernetes nodes | [Network scope](../specs/baseline.md#network-security-scope-and-acceptance) | N1–N3/N5: no public node address/NIC association, restricted SSH routes/firewall, separate egress/API policy, private-path bootstrap/metadata | Required target; Azure jump/API selected but current public-node implementation violates target; remediation/executed evidence pending |
| Azure standalone jump VM and cluster-root move | [Azure bastion spec](../specs/azure/bastion.md), [phase 20](phase-20-azure-jump-vm.md) | AB1–AB6: independent birth, explicit peering/forwarding, secret/host-trust rejection, source-move identity, three new-root backend cases | Architecture/required fields/output/lifecycle specified; no new root implemented, migrated, provisioned or tested |
| libvirt protected direct or optional jump access | [Network scope](../specs/baseline.md#network-security-scope-and-acceptance), [libvirt](../specs/libvirt/provider.md#2-network-and-addresses) | N4: direct host/private/VPN and optional jump fixtures, restricted sources/routes and verified SSH; no public-IP or bastion requirement | Scope approved; host controls and fixture execution still require evidence; private/NAT addressing alone is not proof |
| Public CLI routing/order and sensitive sync | [Contract](../00-repo-contract.md#artifacts-and-orchestration), [ADR-05](../decisions/ADR-05-bastion-jump-host-only.md) | Stubbed command trace and recovery R3/R4: no secret/admin artifacts on bastion; strict verification and no agent forwarding | Transfer policy approved; current sync violates it; routing completeness/remediation and executed canary evidence pending |
| Protected local access recovery | [Local recovery](../specs/local-recovery.md) | R1–R7: exact key bytes, trusted identity, no sensitive stdout, canonical inventory, local fetch, missing-key and circular-access failure | Source establishes conditional state recoverability, not deployed key availability; target fixtures specified, not implemented/executed |
| libvirt Talos | [libvirt scope](../specs/libvirt/provider.md#8-experimental-talos-boundary) | Optional experimental fixtures, separate from required baseline suite | Experimental/opt-in, non-gating for initial rebuild; wiring exists, no blanket live proof |
| OVH Talos | [Contract decision phase](phase-07-contract-decisions.md) and follow-on phases | Retain planned isolated fixtures and five unresolved design gates | Planned/non-gating for initial rebuild; no implementation or live support claim |
| Azure Talos | [Azure scope](../specs/azure/provider.md#7-acceptance) | No required fixture | Outside current supported mode scope; no implementation evidence |
| Azure outputs | [Output reference](../specs/azure/provider.md#9-output-schema-reference) | AZ-O1–AZ-O3: address lists/aliases, absent controllers and mode-gated command | Historical record; normative new-build shapes now live in that schema |
| Azure current input schema | [Input reference](../specs/azure/inputs.md) | AZ-I1–AZ-I6: full defaults, invalid role relationships/required fields/RKE2/NFS and evaluation failures | All root/nested current fields documented; tests not executed. Current secret markers, untrusted discovery and VM-only master lookup are gaps, not desired behavior |
| Azure OVH-equivalent API | [Endpoint contract](../specs/azure/endpoints.md) | AE1–AE6: restricted public LB, original client vs probe rules, private join, stable SAN/local kubeconfig, VM-only omission | Decision/contracts specified from OVH norms and Azure platform/provider references; runtime and live evidence pending |
| Azure managed node outbound | [NAT contract](../specs/azure/outbound.md) | AN1–AN6: distinct static SNAT IP, correct owned subnets, association-before-boot, no inbound widening/fallback, ordered teardown | Provisioning design/cost acknowledged; no operations authorized or executed; current Azure has no managed NAT implementation |
| Docs-only blank-root rebuild gate | [Acceptance contract](../specs/rebuild-acceptance.md) | Concrete fixture bundle, protected state reader, all 15 backend cells, linked provider/SB/CL/C/R/N/AB/AE/AN cases | Self-contained fixture/gate definitions written; runner absent, required cells not executed; independent docs-only review still pending |
| Project-bound cloud/backend/native identity | [Credential contract](../specs/credentials.md) | C1–C6: matching native no env file, mismatch/missing identity stops, separate backend destination, URI/socket proof, no secrets/fallback | Approved generic rule; identity manifests/adapters are target interfaces, not existing runtime guarantees or inferred IAM grants |
| GitOps | [Contract](../00-repo-contract.md#artifacts-and-orchestration) | No fixture or gate | Excluded |

## Resolved decision: sensitive artifact destination

Observed source behavior:

* `scripts/sync-guests-info.sh` iterates every cluster artifact directory in the
  project and runs `rsync -a --no-owner --no-group --delete` on its **entire**
  contents to `/mnt/guests-info/<instance>/` on the standalone bastion.
  There is no file allowlist. It can transfer `.key.private`, `.token`,
  kubeconfig and any other file present. Credentials/tfvars outside those
  directories are not selected, but no filter protects accidental files inside.
* Transport uses the bastion private key and SSH; current options disable
  host-key checking and known-host persistence. Remote preparation uses sudo
  to create/chown the destination. Destination ownership is the bastion login
  user; permissions follow archive transfer, not a separate confidentiality policy.
* `providers/ovh/justfile` calls this after `cluster-deploy` (targeted or
  untargeted) and swallows sync failure with `|| true`. The full `provision`
  flow is preflight → cluster bootstrap → bastion deploy → require generated
  bastion key → converge → cluster-deploy → best-effort sync.
* Root `sync-info` calls the script without that failure suppression.
  Its “allowlisted non-secret” comment is inaccurate.

**Approved:** the bastion only authenticates SSH clients and forwards allowed
connections. No InfraFactory/OpenTofu execution, provider/backend credentials,
cluster client private keys, kubeconfigs/talosconfigs or tokens there.
Only public authorization keys and explicitly allowlisted minimal non-secret
jump configuration may cross; no whole-directory sync, no forwarded SSH agent,
and mandatory host verification on both hops. Administration and recovery run
locally. [ADR-05](../decisions/ADR-05-bastion-jump-host-only.md) owns the decision;
the [recovery contract](../specs/local-recovery.md) owns metadata and fixtures.

State may recover a generated key only if the corresponding resource/key was
stored; root outputs do not automatically export it. Inventory/config can be
rendered locally, and K3s/RKE2 kubeconfig can be fetched locally with existing
authenticated node access/elevation. Talos needs its API credentials.
State/key extraction must not print secrets or trigger apply/recreation.
Implementation, historical-copy cleanup approval and executed fixture evidence
remain pending; this docs decision changes no running system.

## Resolved decision: Talos capability boundary

Approved: libvirt Talos remains experimental/opt-in; OVH Talos is planned and
non-gating for initial rebuild. Azure has no supported Talos implementation
and is not added to scope. Required initial modes remain `default`, K3s, RKE2.
The five OVH design gates and useful Talos contracts remain intact for optional
work; experimental-source presence does not prove live acceptance.

## Resolved decision: Azure/libvirt stack naming

Approved paths are
`live/example-project/azure/clusters/<instance>/terraform.tfvars` and
`live/example-project/libvirt/clusters/<instance>/terraform.tfvars`.
OVH retains `clusters` and `bastion`. Later ADR-06 adds Azure `bastion` and a
reviewed Azure cluster-root move, preserving existing resource/workspace/state
identity. libvirt has no new required root; no implicit backend adoption occurs.

## Resolved decision: private-node scope

OVH and Azure require private Kubernetes controllers/workers. OVH retains its
standalone SSH jump host. libvirt permits protected direct access or an optional
jump host, not world-open SSH; direct access may be from the host/private network
without any public node IP. Every jump host retains the forwarding-only,
no-administrative-credentials/runner boundary.

The later Azure jump decision adds a new root and source split, not resource/
state/workspace renaming or implicit migration.
Standalone VM exposure, outbound connectivity, API/LB public/private policy
and workload ingress remain separate. Azure's current per-node public IPs,
readiness/inventory and output transport are a known target gap. N1–N5 specify
topology/policy acceptance; no deployment or fixture execution is claimed.

## Resolved decision: Azure protected access

Selected: a standalone SSH jump VM, with independent `azure/bastion` state and
target `providers/azure/{clusters,bastion}/` split. See ADR-06 and the bastion
spec for exact explicit network/peering ownership, required image/size/public
key/source inputs, non-secret handoffs, independent birth and strict local
ProxyJump/host verification. No operator credentials, runner or whole-directory
sync on the jump host. Root movement and new infrastructure are not implemented.

## Resolved decision: Azure Kubernetes API exposure

Reproduce the existing normative OVH design through Azure-native equivalents:
Standard/static public L4 LB on 6443 to private controllers, explicitly
restricted operator sources, TCP health probes, stable LB-IP/operator-DNS TLS
identity and workstation-local kubeconfig. SSH remains on the jump path;
K3s/RKE2 join uses first-controller private 6443/9345 respectively.
No API tunnel/jump credential storage, node public NIC or TLS bypass.
Azure source-preserving client flows and platform probes require separate
NSG/guest firewall rules; OVH object types, insecure caller discovery and probe
timeout fields are not blindly copied. AE1–AE6 specify acceptance, not proof.
Workload ingress/outbound connectivity remain separate policies.

## Resolved decision: project-bound native identity

The selected project defines expected account/subscription/URI and role binding
in non-secret `live/<project>/identity.json`, under the credential contract.
Existing native login is permitted only after matching that expected identity;
missing/expired/mismatched/ambiguous identity stops, never switches account or
falls back. Native mode needs no password/env file. Explicit role-env mode
uses only its selected protected file and cannot fall back if it is absent.
Execution/observation stay separate; observation never inherits execution.

Backend authority is validated independently from cloud identity: exact
destination plus supported authenticated principal/credential identity and
operation capabilities. S3-compatible services and GitLab token kinds do not
all expose equivalent introspection; unsupported/ambiguous proof is an adapter
gap that fails closed. libvirt verifies the actual URI/socket/host, not a
fictional cloud account.
The source-only OVH env/OpenRC loading behavior remains a migration reference,
not the approved target. No actual identity manifest or credential is created
for an existing deployment by this documentation.

## Resolved decision: Azure private-node outbound ownership

The standard target provisions cluster-owned managed NAT Gateway and a distinct
static outbound public IP, associated only with owned node subnets before VM
boot/cloud-init. No public controller/worker NICs, jump routing, external egress
prerequisite or new root. NAT is not a destination firewall or inbound admin
service; unsupported forced external routes fail rather than bypass it.
See the NAT contract for source-IP impact, outputs, ordering and AN1–AN6.
Added cost is acknowledged but no paid operation is authorized.

## Remaining checklist, in dependency order

- [x] Resolve the transfer decision, reconcile relevant target artifact-flow
  rules and specify positive/negative local recovery/canary fixtures.
- [ ] Implement and execute transfer/recovery fixtures; approve cleanup of
  historical remote copies separately, preserving protected local backups.
- [x] Classify every Talos provider/mode combination without reopening the
  approved three-provider/backend/layout scope.
- [x] Resolve the original Azure/libvirt stack name `clusters`; later ADR-06
  adds Azure bastion and the reviewed future source split, not resource/state/
  workspace renames or an implemented move.
- [x] Resolve private-controller/worker scope: OVH/Azure required, libvirt
  protected direct or optional jump; N1–N5 expectations specified.
- [x] Select Azure standalone SSH jump VM and specify its required core
  transport/source/ownership interfaces plus AB1–AB6.
- [x] Resolve Azure API exposure and specify stable API endpoint/SAN/kubeconfig
  interfaces and AE1–AE6 integration expectations.
- [x] Approve generic project-bound native/role-env selection policy and C1–C6.
- [ ] Approve real deployment identity mappings, supported verification adapters,
  operation grants and storage/backup/retention evidence; never infer from names.
- [x] Complete Azure current root/nested inputs and outputs, with safe schema/
  output fixtures and explicit target divergences.
- [x] Complete current OVH cluster/libvirt field/default/null/validation/output
  references and safe fixtures. No live/provisioning acceptance implied.
- [x] Specify current renderer/node and artifact inputs, canonical ordering/
  first-controller/join/disk identifiers, current retry/failure and replacement
  behavior with SB1–SB8. Existing gaps and target data-safety/SSH/secret-overlay adapters remain explicit.
- [x] Record current CLI signatures/context/targets/order/teardown and unsafe
  legacy side effects, with target identity/backend/artifact boundaries.
- [x] Resolve Azure outbound ownership and define exact resources/derived
  inputs/outputs and AN1–AN6 without public-node fallback.
- [x] Define blank-root fixture contents/acceptance without old tests.
- [x] Obtain first independent docs-only review and record six blockers above.
- [x] Record maintained-baseline approval and specification-selected B0/DV1–DV3.
- [ ] Obtain second independent docs-only review for complete target coverage,
  internally consistent interfaces, version prerequisites and evidence labels.
- [ ] Finish target adapters, versioned upstream artifact/compatibility manifests,
  tested total retry/failure bounds, executable CLI/bootstrap/provider fixtures
  and intended-distribution health evidence.
- [ ] Fill dependency version/reproducibility gaps and per-capability fixture
  data; record actual offline results separately from live evidence.

## Fresh-build sequence and gates

The [blank-root acceptance contract](../specs/rebuild-acceptance.md) owns the
sequence, concrete fixtures, required new `just test-rebuild-offline` recipe and
evidence rules. That recipe is **not implemented here**. Existing `just validate`
may initialize/download providers and is not a replacement for a network-free
fixture gate; current signatures remain in the CLI reference.

Documentation exit remains pending independent review using only generic docs:
every required row needs unambiguous contracts/prerequisites/fixture expectations
and honestly classified gaps. Runtime exit separately requires implemented
checks and actual evidence; mocks do not prove live security/version behavior.
No stage authorizes paid tests or existing state/resource migration, which need
their own approvals, protected backups and identity mapping.
