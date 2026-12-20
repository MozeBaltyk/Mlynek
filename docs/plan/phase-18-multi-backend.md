# Multi-backend implementation plan

> Historical old-tree integration plan. The new build follows
> [phase 21](phase-21-greenfield-development.md) and the normative backend spec;
> no legacy bridge/adoption is required.

## Goal, status and dependencies

**Pending implementation.** Implement [the shared backend spec](../specs/backends.md)
for Azure clusters/bastion, libvirt clusters and OVH clusters/bastion ×
`s3|gitlab|local`: five target roots, 15 combinations.
Decision: [ADR-04](../decisions/ADR-04-shared-backend-selection.md).
No backend parity is claimed today.
Approved target labels are `azure/clusters`, `azure/bastion`, `libvirt/clusters`,
`ovh/clusters`, `ovh/bastion`; see the spec's source-root mapping.
[ADR-06](../decisions/ADR-06-azure-standalone-jump-vm.md) adds the Azure jump
root, with infrastructure/source split owned by [phase 20](phase-20-azure-jump-vm.md).
Legacy adoption still covers four existing roots; Azure bastion has no legacy
state. Backend parity does not itself provision a VM or prove node isolation.

Depends on [phase 16](phase-16-live-inputs.md) tuple resolution/live inputs
and [phase 17](phase-17-local-operational-data.md) role loading, protected
storage and saved-plan identity. Neither predecessor implements parity or
implicitly switches backends. GitOps is out of scope.
Identity verification follows [credentials](../specs/credentials.md): the
selected native/role-env backend binding must match expected authority and
resolved destination, independently of cloud login. No mandatory credential
env file for native mode; no implicit privilege/identity fallback.
Their original four-root layout migrations do not wait for the fifth root or
this parity phase. Backend mock tests can synthesize the fifth root before its
implementation; real new-root initialization follows explicit supported choice
and ownership, never import of cluster resources.

[ADR-05](../decisions/ADR-05-bastion-jump-host-only.md) keeps backend credentials,
state reads and InfraFactory/OpenTofu execution on the workstation, never the
bastion. Backend read access can expose every secret in state; it is not a
non-secret observation role. [Local recovery](../specs/local-recovery.md)
requires independently authorized backend/bastion access, protected backups,
no sensitive stdout and no implicit init/apply or key regeneration. Backend
parity does not guarantee every external key/generated file is recoverable.

Use existing Bash/Python standard library/Just/OpenTofu constraints; do not
upgrade providers, add dependencies, provision backend services or change
resource/module addresses to implement this work.

## Change surface

| Existing files | Work |
|---|---|
| `justfile`; `providers/azure/justfile`; `providers/libvirt/justfile`; `providers/ovh/justfile`; `providers/ovh/clusters/justfile`; `providers/ovh/bastion/justfile` | Uniform explicit backend lifecycle and serialized dispatch |
| `scripts/ovh/backend.sh`; `scripts/env-status.sh`; `scripts/report.sh`; `scripts/ovh/config-status.py`; `scripts/ovh/s3-check.py` | Delegate shared backend identity; separate offline status, remote reads and write probes |
| `providers/azure/providers.tf`; `providers/libvirt/providers.tf`; `providers/ovh/clusters/providers.tf`; `providers/ovh/bastion/providers.tf`; `.gitignore` | Audit backend declarations/tool constraints; ignore generated partial declarations consistently |
| `scripts/tests/ovh-backend-test.sh`; `scripts/tests/ovh-config-status-test.py`; `scripts/tests/ovh-s3-check-test.py`; `env/OVH/example/backend.s3.tfbackend` | Preserve legacy behavior through explicit compatibility tests and examples |
| Phase-16 `scripts/deployment-context.py`, deployment maps and live project READMEs; phase-17 `scripts/credential-context.py`, `scripts/saved-plan.py` and tests | Extend existing interfaces, not parallel discovery/auth/plan systems |
| `README.md`; `providers/README`; contract, architecture, provider specs, backend procedure and plan index | Publish actual implemented capabilities only after validation |

**Proposed new files:** `scripts/backend-context.py`,
`scripts/tests/backend-context-test.py`,
`scripts/tests/backend-integration-test.py`; per-tuple `backend.json` only
after reviewed adoption. Generated paths/schema come solely from the spec.
No real credentials/state fixtures in tests.

## Task 1 — Freeze adoption boundaries

- [ ] Inventory each root's backend declaration, generated file, workspace
  cache, state addresses and command callers without dumping secrets/state.
  Distinguish shared legacy workspace containers from per-instance endpoints.
- [ ] Confirm phase-16/17 interfaces expose tuple, module, native workspace,
  legacy/backend definition source, role and protected operational paths.
  Add `backend_definition_path`, `backend_fingerprint` and effective address
  to the existing resolver/plan identity, not a second map.
- [ ] Approve each legacy tuple's exact source/destination, destination auth,
  ownership and retention/recovery policy. Pending tuples keep their explicit
  legacy stage. New deployments require explicit backend choice.
  Schema is settled by the spec; real identity mappings are operator decisions.

## Task 2 — Tests first: complete offline contract matrix

- [ ] Add failing tests and **new proposed** `just test-backends` wrapping
  the new suite plus affected legacy regression suites. Use temporary repo
  fixtures, fake state/credentials, stub tofu/HTTP/S3 and no cloud/network.
  Do not call existing `just validate` as an offline backend test: it may
  download providers.
- [ ] Extend synthetic-state fixtures with recovery R2/R3/R7: missing key or
  wrong identity fails closed, secret sentinels never reach stdout/logs/bastion,
  and unavailable independent access never triggers init/apply, credential
  transfer or authorization changes. Fixtures do not grant paid/live approval.
- [ ] Cover all **15** target root/backend combinations from the spec's five
  rows, including default/K3s/RKE2/
  optional experimental libvirt Talos routing without implying unsupported
  cluster capabilities. OVH Talos stays planned, Azure Talos is outside current
  scope, and initial rebuild acceptance does not require either Talos deployment
  or closure of its design gates. Backend parity remains required independently.
  Assert identical backend choice semantics regardless of cloud provider.
  Distinguish the four existing-root adoption cases from the new Azure bastion
  cases; do not simulate moving any cluster resource into bastion state.
- [ ] Assert duplicate instances across projects/providers are isolated;
  alias conflicts, malformed/unknown/duplicate JSON, symlink escapes, effective
  address collisions, percent-encoding collisions and credential fields fail.
- [ ] Assert HTTP always uses native `default`, one endpoint per tuple,
  POST/DELETE lock methods and verified HTTPS; named workspace rejection must
  precede init. Assert S3 encryption/native locks cannot be disabled and local
  authority never falls back from remote failure.
- [ ] Assert missing init, changed fingerprint/address, unexpected legacy state,
  backend alias mismatch and interrupted journal block before any mutation.
  Existing operation missing a workspace must not call `workspace new`.
- [ ] Run concurrent stub processes against one root with two contexts:
  backend check → selection → command (also init/validation/migration) cannot
  interleave; independent roots may proceed. Test failure/termination releases
  OS locks without clearing remote locks/journals; bounded busy result.
- [ ] Assert sentinel secrets never enter JSON/config/arguments/logs/reports;
  selected observation never falls back to execution/ambient auth.
  Offline status loads no credentials; remote observation performs no
  PUT/DELETE/lock request; write probes require explicit execution opt-in.
- [ ] Assert saved-plan context/fingerprint/workspace/input/source/version/
  lineage/serial/age changes and incomplete publication reject reuse.
  Simulate migration interruption, occupied destinations and protected backups;
  verify no state/key deletion or resource apply command occurs.

## Task 3 — Implement one backend lifecycle

- [ ] Implement the spec's mandatory explicit `backend-init create|adopt`
  interface and BI1–BI5, including persistent initialized identity markers.
  The prohibition on automatic workspace creation below permits creation only
  inside deliberate greenfield create, never existing/plan/deploy dispatch.

- [ ] Implement `backend-context.py check|status|init|migrate` using the
  existing resolver and role loader. Status is offline by default; expose
  remote read diagnostics explicitly. Render only allowlisted partial config,
  generated root declaration and tuple-scoped cache/identity metadata.
- [ ] Route every root/provider/stack entrypoint and state reader through
  the shared root-level operation lock; hold it through the complete command.
  Preserve backend-native state locks separately. Reject `-lock=false`;
  no automatic force-unlock, reconfigure or workspace creation.
- [ ] Retain `scripts/ovh/backend.sh` as a thin compatibility dispatcher if
  callers need it; match legacy defaults/keys/prefixes/workspaces exactly.
  Legacy `BACKEND` must agree with resolved identity; no silent fallback.
- [ ] Extend the existing justfiles with **new proposed** uniform
  `just backend-init MODE` (`create|adopt` mandatory), `just backend-status`, `just backend-migrate FROM TO`
  dispatch; keep existing `ovh::backend-*` / `ovh::bastion-backend-*` aliases
  mapped safely. Explicitly classify execution versus observation recipes.
- [ ] Update env-status/S3 diagnostic behavior to read-only by default;
  move PUT/DELETE probe behind a clearly labeled explicit execution-role option.
  Bind phase-17 saved plans to the finalized backend fingerprint.

## Task 4 — Controlled state adoption, separate from layout migration

- [ ] Add dry-run inventory/recovery reporting before any migration support.
  Freeze all writers, verify source identity and recoverable protected backups,
  destination ownership/emptiness and least-privilege backend credentials.
  Stop on foreign/occupied state; never auto-answer overwrite prompts.
- [ ] Implement restartable journal and approved migration paths. HTTP
  named-workspace sources require one explicit destination mapping each;
  do not rely on an all-workspace transfer to a default-only backend.
- [ ] Compare lineage, resource IDs/addresses/count/outputs in protected
  assertions; serial changes must be explained, monotonic/no-loss, not forced
  to byte equality. Block lifecycle after partial transfers until reviewed
  recovery establishes authoritative state.
- [ ] Require separately approved reviewed `just plan` / bastion-plan in
  adopted contexts: no backend-induced cloud diff, SSH rotation, replacement
  or provisioner replay. Never apply, delete old state/config, or regenerate
  keys as part of migration. Invalidate pre-migration saved plans.

## Task 5 — Validation and acceptance

- [ ] Run **proposed** `just test-backends`, phase-16 `test-live-layout`,
  phase-17 `test-local-layout` and `test-layout-regression`; record pre-existing
  failures separately. Offline tests must never contact real services.
- [ ] With dependencies available run existing `just validate` per provider
  and `just ovh::bastion-validate` in approved contexts; report missing tools
  without installing anything. Check formatting with project recipes where
  available, documentation links and `git diff --check`.
  Azure's future split/root validation commands are phase-20 deliverables;
  until implemented, report that gap rather than claim five-root validation.
- [ ] Separately approved disposable S3/GitLab integration through **new
  proposed** `just test-backends-integration`: actual auth/read/write/lock/
  unlock roundtrips, two clients contending for the same state, denied
  observation writes and failure recovery. Remote resources, credentials,
  cleanup ownership and costs must be approved first; no deployed cloud
  stacks as test subjects. Integration success is not legacy adoption.
- [ ] Update capabilities/procedures only for validated behavior. Track offline
  parity, disposable remote evidence and each legacy tuple's authenticated
  adoption separately. Retain protected sources/backups until sign-off.

## Expected impact and recovery

No intended infrastructure or resource-address change. Configuration generation,
cache relocation and state-address changes can still affect authority and are
not a blanket no-op. No apply/destroy/import/state surgery, paid tests or
backend migration is authorized by this plan.

Before destination writes, restore only verified configuration/cache metadata.
After any write, freeze both ends and identify the newest authoritative state;
approve a protected reverse migration if needed. Never roll config back to a
stale state, overwrite newer state with backups, auto-delete sources or
force-unlock. An incomplete journal blocks operation until reviewed recovery.
