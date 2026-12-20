# Local operational data implementation plan

> Historical old-tree relocation plan, retained as context. Do not execute it
> for the standalone build; use [phase 21](phase-21-greenfield-development.md).

> **For agentic workers:** Implement task-by-task with `executing-plans` or
> `subagent-driven-development`. This document authorizes planning, not execution.

**Goal:** Move credentials, generated artifacts, backend material and saved plans
under `.local/` without changing infrastructure identity or operational access.

**Status:** Pending; consumes completed [phase 16](phase-16-live-inputs.md)
context and identity map. Project-bound native authentication is approved;
adapter implementation, real identity mappings and storage/recovery review remain.

**Architecture:** Reuse the resolver; do not add a second project-discovery
scheme. Migrate one approved tuple at a time with protected copies and a
restartable journal, then switch all producers/consumers coherently. Backend
configuration relocation is distinct from state/backend migration.
Target tuples use Azure/OVH `clusters`/`bastion` and libvirt `clusters`.
Current Azure maps to clusters; the new jump root/source split is separately
gated in [phase 20](phase-20-azure-jump-vm.md). Neither tuple naming nor this
original four-root file migration creates new infrastructure/state.

**Tech stack:** Existing Python standard library, Bash, Just, OpenTofu and
provider-native authentication; no provider/version changes.

**Spec:** [Repository contract](../00-repo-contract.md#layout),
[ADR-03](../decisions/ADR-03-project-first-layout.md).
Parent/status: [phase 15](phase-15-project-first-layout.md).

**Backend boundary:** consume the tuple-scoped storage roles and filenames in
the [shared backend spec](../specs/backends.md#3-generated-material-and-initialization).
Expose initialized backend fingerprint to saved-plan metadata. This phase
relocates current operational material only; [phase 18](phase-18-multi-backend.md)
implements backend parity/selection separately. GitOps and runner transport
are out of scope, not migration tasks or acceptance gates.

Existing experimental libvirt Talos artifacts must be preserved if such a
deployment is migrated; this compatibility duty does not require Talos in the
initial rebuild. OVH Talos remains planned/non-gating, with Azure Talos outside
supported scope. Separate optional Talos checks from required baseline results.

Network scope is settled: OVH/Azure private controllers/workers, libvirt
protected direct or optional jump access. File relocation does not implement
Azure private networking or approve current public-IP transport. Keep the
network/bootstrap change and reviewed migration/rollback separate; the chosen
SSH jump VM in phase 20 reuses local key/host-trust/recovery contracts.

**Approved security change:** [ADR-05](../decisions/ADR-05-bastion-jump-host-only.md)
and [local recovery](../specs/local-recovery.md) prohibit sensitive bastion
copies. Preserve local credential bytes/identity, **not** legacy remote secret
replicas or insecure SSH flags. InfraFactory/OpenTofu, backend access and
recovery stay on the workstation. The approved
[credential contract](../specs/credentials.md) permits matching native identities,
requires no password/env file when native access works, and forbids silent
account/role/backend fallback.

## Constraints and review focus

- Credentials: `.local/credentials/projects/<project>/<provider>/{execution.env,observation.env}`.
- Artifacts: `.local/artifacts/projects/<project>/<provider>/<stack>/<instance>/`
  with applicable `.key.private`, `.key.pub`, `hosts.ini`, `ansible.cfg`,
  `kubeconfig`; also preserve existing `.token`, `talosconfig` and other
  inventoried generated material rather than silently dropping it.
- Backend material and saved plans: `.local/backends/` and `.local/plans/`,
  isolated by approved deployment identity. Never put secrets in `live/`.
- Credential role names express intent, not IAM enforcement. An
  `observation.env` with administrator credentials is not read-only access.
- Preserve key/kubeconfig bytes, resource addresses, workspace, cloud
  project/account and backend type/keys/locking.
- Review focus: ambient privileged credentials; cross-project collisions;
  interrupted copies; symlink/path escape; local-file path replacements and
  stale saved plans. All have offline assertions below.

## Exact change surface

| Files | Planned change |
|---|---|
| Phase-16 `scripts/deployment-context.py`; approved `live/<project>/deployment-map.json` | Consume existing tuple/map; switch operational paths only after verified migration |
| `justfile`; `providers/azure/justfile`; `providers/libvirt/justfile`; `providers/ovh/justfile`; `providers/ovh/clusters/justfile`; `providers/ovh/bastion/justfile` | Role selection, mapped artifacts/backends, saved-plan handling and complete workflow |
| `scripts/env-status.sh`; `scripts/report.sh`; `scripts/ovh/config-status.py`; `scripts/ovh/check-gateway-egress.sh`; `scripts/sync-guests-info.sh`; `scripts/ovh/backend.sh`; `scripts/ovh/s3-check.py` | Authentication, backend status, bastion sync and consumers |
| `providers/azure/variables.tf`; `providers/azure/keys.tf`; `providers/azure/ansible.tf`; `providers/azure/output.tf`; `providers/libvirt/variables.tf`; `providers/libvirt/keys.tf`; `providers/libvirt/ansible.tf`; `providers/libvirt/talos.tf`; `providers/libvirt/output.tf` | Pass resolved artifact path rather than derive legacy env path; correct SSH/kubeconfig output commands |
| `providers/ovh/clusters/variables.tf`; `providers/ovh/clusters/topology.tf`; `providers/ovh/clusters/keys.tf`; `providers/ovh/clusters/ansible.tf`; `providers/ovh/clusters/output.tf`; `providers/ovh/bastion/variables.tf`; `providers/ovh/bastion/keys.tf`; `providers/ovh/bastion/templates.tf`; `providers/ovh/bastion/main.tf`; `providers/ovh/bastion/output.tf` | Artifact roots, served-cluster public keys, readiness probe/converge paths and outputs |
| `providers/shared/modules/ssh-keys/{main,variables,outputs}.tf`; `providers/shared/modules/ansible-artifacts/{main,variables,outputs}.tf`; `providers/shared/modules/talos-cluster/{main,variables,outputs}.tf`; `providers/shared/inventory/hosts.tpl`; `providers/shared/ansible/{converge_bastion,fetch_kubeconfig,reconciliate_tls,check_cloudinit,local,validate}.yml`; `ansible/roles/bastion_converge/{defaults/main,tasks/main}.yml` | Preserve shared addresses; audit path consumers and implement approved jump/recovery security without key rotation or bootstrap replay |
| `.gitignore`; `env/OVH/example/.env.example`; `env/OVH/example/openrc.sh.example`; `env/OVH/example/backend.s3.tfbackend`; four phase-16 tfvars templates | Ignore coverage, safe auth/backend examples and path overrides |
| `scripts/tests/ovh-backend-test.sh`; `scripts/tests/ovh-config-status-test.py`; `scripts/tests/ovh-s3-check-test.py`; phase-16 tests | Regression fixtures and assertions |
| `README.md`; `providers/README`; `docs/00-repo-contract.md`; `docs/architectures/00-general.md`; `docs/architectures/ovh/{01-compute,03-network}.md`; `docs/specs/baseline.md`; `docs/specs/{azure,libvirt,ovh}/provider.md`; `docs/specs/ovh/bastion-split.md`; `docs/procedures/{ovh-backend,ovh-bastion,ovh-cluster}.md` | Implemented usage, backup/recovery and phase-16 bridge retirement |

Brace groups above enumerate exact existing files, not permission for unrelated
refactors. Keep shared module `env_path` compatibility where sufficient; avoid
renaming resources or module blocks to make the terminology prettier.

### Task 1 — Implement approved identity policy and review local storage

**Files:** Update this plan and approved phase-16 map; safe template files above.
**Output:** Approved policy implemented with a reviewed per-project manifest and per-tuple
source/destination/identity inventory (no credential or state contents).

- [ ] Assign lifecycle/backend-init/plan/deploy/replace/destroy/bootstrap/converge/
  sync operations to execution; env/report/backend-status/config diagnostics
  to observation. Explicitly classify gateway inspection, SSH, Ansible and
  Kubernetes checks; network reads are not necessarily low privilege.
  Offline resolve/discover must load no credentials.
- [ ] Remove the existing env-status S3 PUT/DELETE probe from ordinary
  observation. Remote read checks must be explicit, offline backend status
  secret-free; any write probe requires opt-in execution-role diagnostics.
  Add stub assertions before changing callers, following the shared spec.
- [x] Record approved identity policy: selected project defines expected
  account/subscription/URI and role source in `live/<project>/identity.json`.
  Existing native login/profile/socket is allowed only after a match; missing/
  mismatched/ambiguous identity stops, no fallback or account switch.
- [ ] Implement exact manifest/source/binding checks from the credential spec.
  `native` uses only the explicitly bound verified native identity;
  `role_env` requires its selected file and cannot fall back to ambient auth.
  Reject conflicting/partial credential sets and freeze context for execution.
  Account for AWS session/profile, OS_CLOUD and Azure CLI cache context changes;
  verify backend authority independently of cloud account and never print secrets.
- [ ] Define role files as trusted, owner-only shell env assignments: reject
  commands/substitutions, parse supported assignments without `eval`/`source`,
  fail on duplicates/unsupported syntax and validate allowed variable names.
  Convert legacy executable OpenRC explicitly; do not silently source it.
  Existing `TF_VAR_*`, `OS_*`, `AWS_*`, OVH and Azure inputs stay provider-native.
- [ ] Do not require password/env files for a verified native/CLI/socket source.
  Missing observation binding fails even with valid execution/admin credentials;
  explicitly shared reviewed native identity is not a read-only IAM guarantee.
  If identity/scope cannot be established for an adapter, fail closed and report
  the unsupported capability; do not silently substitute execution.
- [ ] Use the shared spec's backend subpaths and Task 5 saved-plan schema;
  approve actual state consumers, retention/backup/access policy and any
  existing shared-workspace path exceptions before adoption.

### Task 2 — Add fail-closed loader and restartable copy tooling

**Create:** `scripts/credential-context.py`, `scripts/migrate-local-layout.py`,
`scripts/tests/local-layout-test.py`, `scripts/tests/credential-context-test.py`.
**Modify:** resolver, justfiles, observation/execution scripts from the table.

**Interfaces (proposed):** `credential-context.py run --role execution|observation
--project P --provider V --stack S --instance I -- COMMAND ARGS...` runs a child
without printing credentials. `migrate-local-layout.py inventory|copy|verify
--project P --provider V --stack S --instance I [--dry-run]` consumes the frozen
map. Inventory/dry-run produce paths/status only and write nothing.

- [ ] Add failing tests and **new** `just test-local-layout` covering loader,
  migration, artifact callers, backend and saved-plan fixtures using only
  fake credentials, fake state and stubbed external commands.
- [ ] Implement C1–C6: matching native identity succeeds without env files;
  missing observation binding or selected role-env file
  fails even with valid execution/ambient administrator credentials; wrong
  project, unreadable/unsafe-permission file, malformed assignment and
  unapproved profile fail before any provider command.
- [ ] Protect directories at `0700`, credentials/private artifacts/plans/state/
  journals at `0600`; public keys may retain `0644` under protected directories.
  Use `umask 077`, no shell tracing, redact subprocess errors; sentinel secret
  fixtures must never appear in logs, status, exceptions or command arguments.
- [ ] Migration copies to exclusive staging files, verifies in-process digests,
  then atomically publishes; never overwrite a differing destination. Record
  stages in `.local/backends/projects/<project>/<provider>/<stack>/<instance>/layout-migration.json`
  without secret values. Reject symlink source/destination components and
  resolved paths outside allowed source/project roots; test dangling links,
  renamed parents and destination races without following hostile links.
- [ ] Test interruption after copy/before publication/before consumer switch:
  rerun resumes or fails safely, verified same-content destinations are
  idempotent, divergent files block, and dry-run leaves the whole fixture
  byte-for-byte unchanged. No deletion of old sources in this task.

### Task 3 — Switch artifact producers and every operational consumer

**Files:** Provider/shared Terraform, Ansible, output, script and root recipe
rows above; `scripts/tests/local-layout-test.py`.

**Interface:** Resolver returns absolute `artifact_dir` and served-cluster
artifact directories from the full tuple. Root module input **proposed**
`artifact_dir` feeds existing shared `env_path`; mapped legacy paths remain
available only while migration is explicitly incomplete, not as existence
fallback. If modules are externally consumed, retain an explicit compatibility
input/default and test it; repository migrated callers always supply context.

- [ ] Write failing stub/render tests for key/token/inventory/config/kubeconfig/
  talosconfig producers, SSH output commands, root check/ping/play, bastion
  readiness/converge/public-key overrides and sync. Cover libvirt Talos and
  applicable Azure/OVH manual modes.
- [ ] Copy existing keys and kubeconfigs **byte-for-byte**, verify private/public
  key pairing without logging key content, and preserve ownership/modes.
  Do not regenerate keys, refetch/rewrite kubeconfig endpoints or rotate tokens.
  Inventory/config path changes are reviewed separately; compare protected
  artifact manifests in-process without publishing secret hashes.
- [ ] Pass the resolved path to all producers and consumers, preserving shared
  resource addresses, `tls_private_key.global_key` and token resources.
  Check path-bearing null-resource triggers: a changed path must not silently
  rerun cloud bootstrap/convergence. Test any compatibility defaults.
- [ ] Bastion served-cluster lookup uses the same project's
  `.local/artifacts/projects/<project>/ovh/clusters/<instance>/.key.pub`;
  retain explicit public-key overrides and cluster-before-bastion ordering.
  Preserve approved instance/workspace/map-key relationships from phase 16.
- [ ] Replace full-directory sync with explicit allowlisting of public SSH
  authorization keys and minimal non-secret jump configuration only; no
  workstation inventory/config, private keys, kubeconfigs/talosconfigs,
  tokens, credentials, state or plans on the bastion. Current whole-directory
  `rsync --delete` violates ADR-05 and is not preserved behavior.
  Verify host identities on both hops, explicitly select local client keys
  and disable agent forwarding. Assert sentinel exclusion, exact authorized
  destinations and no cross-project deletion; do not copy all files and filter
  only known secret names.
- [ ] Implement protected local key recovery and inventory/config rendering,
  plus mode-gated local kubeconfig fetch per R1–R7 in the recovery contract.
  Read state without printing/logging secrets; preserve key bytes and verify
  trusted public identity. Missing state key fails, never generates/recreates.
  Do not add sensitive root outputs or replay bootstrap/apply for recovery.
- [ ] Inventory any pre-existing bastion secret copies and request explicit
  cleanup/exposure-assessment approval. Never automatically delete the only
  surviving key/backup; local protected backups and independent bastion/backend
  access are recovery prerequisites.
- [ ] State gate: if a reviewed plan proposes `local_file`/
  `local_sensitive_file` deletion/replacement, key rotation, provisioner replay,
  or cloud replacement due to paths, **stop and obtain operator approval**.
  Copying files does not update Terraform state; do not promise a full no-op.
  Present a bounded local-file reconciliation and rollback proposal separately;
  no automatic state edits or apply are allowed by this plan.

### Task 4 — Relocate backend configuration without changing state identity

**Files:** `scripts/ovh/backend.sh`, provider justfiles, backend examples,
backend-status consumers and `scripts/tests/ovh-backend-test.sh`;
new migration tooling from Task 2.

**Target paths:** use the [shared spec](../specs/backends.md#3-generated-material-and-initialization)
under `.local/backends/projects/<project>/<provider>/<stack>/<instance>/`.
Existing shared workspace state containers remain explicitly mapped until
approved migration; do not duplicate authoritative state per instance.
Backup/journal directories are protected and never bastion-synced.

- [ ] Extend stub tests before edits. Current OVH config comes from
  `env/OVH/<project>/backend.s3.tfbackend`, cache from
  `.local/tofu-data/ovh/<project>/<stack>`, local state from
  `.local/backend-state/ovh/<project>/<stack>`, backups from
  `.local/backend-backups/`; Azure/libvirt may use
  `providers/<provider>/terraform.tfstate.d` and default workspace state.
  Inventory initialized metadata, lineage/serial/workspace and lock markers.
- [ ] Copy **configuration** and adjust readers first. Preserve OVH S3
  `cluster.tfstate` / `bastion.tfstate`, workspace prefixes `clusters` /
  `bastions`, bucket/endpoint, `use_lockfile = true`, and selected workspace.
  Cached absolute paths/fingerprints require explicit verification; never
  mistake a relocated cache for authorization to reinitialize fresh state.
- [ ] Separate actual local-state relocation or backend reinitialization into
  an operator-approved, backed-up maintenance step. Freeze writers, verify
  recoverable backups and current lineage/serial, record exact old/new paths,
  and review existing `ovh::backend-migrate` /
  `ovh::bastion-backend-migrate` capabilities before extending them.
  A path rename is not permission to execute either recipe.
- [ ] Assert status/check never migrate, create a workspace, use local state on
  S3 failure, force-unlock or rewrite remote keys. Stub a failed/interrupted
  migration: marker blocks all lifecycle writes until explicit recovery;
  resume/rollback uses current authoritative state, never stale backup restore.
- [ ] Switch configured local-state paths only after separately approved
  migration verification. Preserve an explicit legacy path while blocked;
  phase 17 cannot be called fully migrated until that gate closes.

### Task 5 — Saved plans

**Create:** `scripts/saved-plan.py`, `scripts/tests/saved-plan-test.py`.
**Modify:** root/provider justfiles and resolver metadata.

**Proposed interface:** `.local/plans/projects/<project>/<provider>/<stack>/<instance>/<plan-id>/`
contains `plan.tfplan` and protected `identity.json`. A plan metadata validator
consumes context, source revision plus dirty-tree digest, input digest,
tool/provider versions, backend identity/fingerprint, workspace, state lineage/serial and
creation time; these are protected metadata, not public reports.

- [ ] Define maximum plan age and retention in Task 1. Add **new**
  `just plan-save` and `just plan-check PLAN_ID` only after that approval;
  ordinary existing `just plan` remains an unsaved review operation.
  `plan-check` never applies. No apply-saved shortcut is required.
- [ ] Test rejection of wrong context/backend/fingerprint/workspace, changed inputs/source/
  versions/state, expired plans, missing metadata, symlink escape and incomplete
  writes. Saved plans contain sensitive data: mode `0600`, no Git, stdout
  JSON dump, CI upload or bastion sync; atomic publication only after success.

### Task 6 — Acceptance, documentation and retirement gate

**Files:** Documentation row, `.gitignore`, phase-16/17 tests and plan index.

- [ ] Capture pre-change baseline failures/dependencies independently. Run
  **proposed** `just test-local-layout`, `just test-live-layout` and
  `just test-layout-regression`. Assert no real CLI/network/cloud access;
  fake fixtures cover all four existing provider roots and the `providers/README`
  default/K3s/RKE2/HA matrix plus existing libvirt Talos behavior.
  Do not require live plans in offline tests.
- [ ] Run existing `just validate` for Azure/libvirt/OVH clusters and
  `just ovh::bastion-validate` for bastion with approved contexts, only when
  tool/provider dependencies are present. These init providers; report
  unavailable dependencies without system installation.
- [ ] Optional **separately approved** authenticated acceptance: existing
  `just plan` and `just ovh::bastion-plan` in the same initialized identities,
  plus observation-role state/status checks. Require zero cloud changes and
  stable key/kubeconfig bytes; classify local-file effects at Task 3's approval
  gate. Verify actual observation permissions by allowed reads/denied writes
  using safe provider policy review or approved probes, not destructive tests.
  SSH/Ansible/kubectl checks are opt-in, not ordinary tests.
- [ ] Update operator recovery/permissions/precedence guidance and retire the
  phase-16 bridge only for verified tuples. Check tracked-file allowlists/
  ignore behavior, documentation links and `git diff --check`. Confirm no
  generated files appear under `live/` or provider source.
- [ ] Remove old operational copies only after operator sign-off, protected
  retention/rollback period and verification that no callers reference them.
  Individually inventoried cleanup only: no recursive `env/` deletion.

## Expected impact, rollback and completion

No intended cloud, resource-address, workspace or remote backend-key changes.
Local-file resource changes are possible and explicitly gated, not hidden under
a “no-op” claim. No apply/destroy, paid action, state surgery or backend migration
approval is implied.

Rollback before switching consumers discards only verified staging copies.
After switch, revert path consumers/map stage and restore protected original
artifacts/credentials only if still authoritative; preserve newer credentials,
keys, kubeconfigs and state rather than overwriting them. Interrupted backend
work requires its dedicated recovery gate; do not mix it with file rollback.

Complete only when all approved tuples use target storage, permissions and
explicit roles, collision/restart/rollback tests pass, sensitive outputs stay
redacted, and state/cloud identity is verified. Record offline acceptance and
authenticated adoption separately; neither substitutes for the other.
