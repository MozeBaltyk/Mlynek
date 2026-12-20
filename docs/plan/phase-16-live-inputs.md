# Live inputs implementation plan

> Historical old-tree plan. Its maps/adoption/modify-existing tasks do not
> apply to the standalone build; [phase 21](phase-21-greenfield-development.md)
> is the sole active roadmap.

> **For agentic workers:** Implement task-by-task with `executing-plans` or
> `subagent-driven-development`. This document authorizes planning, not execution.

**Goal:** Resolve every deployment from project-first declarative inputs without
changing its resources, workspace, backend, credentials, or artifact location.

**Status:** Pending; stack names approved, remaining Task 1 identity/mapping
decisions block implementation.

That mapping gate applies to **legacy adoption**, not fresh tuples. The
[explicit initialization contract](../specs/backends.md#explicit-initialization)
resolves greenfield tuples directly from canonical inputs and the approved
root whitelist. No optional legacy map may block or silently remap them.

**Architecture:** One resolver owns the project/provider/stack/instance tuple.
An explicit migration map connects it to existing operational identity. Phase 16
must run independently: credentials, keys, inventories, backend material and
plans remain at their mapped legacy locations until [phase 17](phase-17-local-operational-data.md).

**Tech stack:** Existing Bash, Python standard library, Just and OpenTofu;
no dependency additions or provider upgrades.

**Spec:** [Repository contract](../00-repo-contract.md#layout),
[ADR-03](../decisions/ADR-03-project-first-layout.md).
Parent/status: [phase 15](phase-15-project-first-layout.md).

**Backend extension boundary:** [phase 18](phase-18-multi-backend.md) consumes
this resolver and map. Reserve `backend_definition_path` for the canonical
per-instance `backend.json` in the [shared spec](../specs/backends.md); phase 16
continues to resolve the mapped legacy backend, not implement selection parity.
GitOps is out of scope and is not an input consumer or acceptance gate here.

Talos references preserve existing opt-in libvirt deployment routing only;
they do not require implementing experimental Talos for the initial rebuild.
OVH Talos remains planned/non-gating and Azure Talos outside supported scope.
Required initial modes follow the [baseline](../specs/baseline.md#initial-rebuild-capability-boundary).

Network target requires private controllers/workers on OVH/Azure; libvirt
permits protected direct or optional jump access. This path-only phase does
not implement Azure's pending protected access design or remove node public
IPs. Legacy routing/output compatibility tests are not proof of target network
acceptance; track N1–N5 in phase 19. The selected Azure jump VM/new root is
separate work in [phase 20](phase-20-azure-jump-vm.md), not a requirement to
provision new infrastructure before this original layout phase completes.

**Security boundary:** [ADR-05](../decisions/ADR-05-bastion-jump-host-only.md)
supersedes any instruction to preserve full-artifact bastion sync. Input-path
compatibility does not approve sensitive transfers. All InfraFactory/OpenTofu
and recovery run on the workstation; only public authorization keys and
allowlisted minimal non-secret jump configuration may reach the bastion.
Path-only tests can stub legacy behavior as an observed defect, not accept it
as target behavior; security remediation is gated in phase 17.

## Constraints and review focus

- Preserve OpenTofu `>= 1.10.0, < 2.0.0`, Just `>= 1.0.0` and all existing
  `providers.tf` constraints. This is path orchestration, not a module upgrade.
- Target inputs: `live/<project>/README.md` and
  `live/<project>/<provider>/<stack>/<instance>/terraform.tfvars`.
  Providers are exactly `ovh`, `azure`, `libvirt`; OVH stacks remain
  `clusters` and `bastion`; Azure targets `clusters`/`bastion`, libvirt `clusters`.
  The current Azure single root maps to `azure/clusters`; its reviewed future
  source move/new jump root are phase-20 work, never a resource/state rename.
- Neither the directory name nor a CLI alias may rename `cluster.id`, cloud
  project/account, `var.infra_provider`, `var.project`, resource addresses,
  workspace, state key or backend.
- No secrets in `live/`. Retain ignored `env/` operational directories and
  backups; do not recursively delete `env/` after moving its tracked inputs.
- Highest-risk cases: duplicate instance/workspace names; missing/ambiguous
  mappings; symlink escapes; secrets in legacy tfvars; implicit new state.
  Their assertions are assigned below, not deferred to live acceptance.

## Current source inventory

| Exact affected files | Responsibility |
|---|---|
| `justfile`; `providers/azure/justfile`; `providers/libvirt/justfile`; `providers/ovh/justfile`; `providers/ovh/clusters/justfile`; `providers/ovh/bastion/justfile` | Context, tfvars, workspace and lifecycle dispatch; root post-check paths; OVH multi-stack workflow |
| `scripts/env-status.sh`; `scripts/report.sh`; `scripts/ovh/config-status.py`; `scripts/ovh/check-gateway-egress.sh`; `scripts/sync-guests-info.sh`; `scripts/ovh/backend.sh` | Discovery/preflight, observation, artifact transport and backend identity; preserve mapped operational paths |
| `providers/azure/variables.tf`; `providers/libvirt/variables.tf`; `providers/ovh/clusters/topology.tf`; `providers/ovh/bastion/keys.tf`; `providers/ovh/bastion/templates.tf` | Audit legacy artifact derivation and bastion public-key lookup; do not relocate in this phase |
| `providers/azure/providers.tf`; `providers/libvirt/providers.tf`; `providers/ovh/clusters/providers.tf`; `providers/ovh/bastion/providers.tf`; `providers/shared/modules/ssh-keys/main.tf`; `providers/shared/modules/ansible-artifacts/main.tf`; `providers/shared/modules/talos-cluster/main.tf` | Identity/authentication and artifact-producer non-regression references; no planned resource edits |
| `env/AZ/tfvars.example`; `env/KVM/tfvars.example`; `env/OVH/example/clusters/tfvars.example`; `env/OVH/example/bastion/tfvars.example`; `.gitignore` | Safe canonical templates and trackability rules |
| `scripts/tests/ovh-config-status-test.py`; `scripts/tests/ovh-backend-test.sh`; `scripts/tests/ovh-s3-check-test.py` | Existing regression tests; currently no root test recipe |
| `README.md`; `providers/README`; `docs/00-repo-contract.md`; `docs/architectures/00-general.md`; `docs/architectures/ovh/01-compute.md`; `docs/architectures/ovh/03-network.md`; `docs/specs/baseline.md`; `docs/specs/azure/provider.md`; `docs/specs/libvirt/provider.md`; `docs/specs/ovh/provider.md`; `docs/specs/ovh/bastion-split.md`; `docs/procedures/ovh-cluster.md`; `docs/procedures/ovh-bastion.md`; `docs/procedures/ovh-backend.md` | Update executable examples only when implemented; retain phase-17 runtime exceptions |

### Task 1 — Approve names and freeze the identity map

**Files:** Proposed new `live/<project>/deployment-map.json`,
`live/<project>/README.md`; update this plan with approved names/schema.

**Interface proposal (not a decision already made):** A versioned, tracked,
non-secret JSON map per project. Entries keyed by provider/stack/instance carry
`module`, `workspace`, `legacy_provider`, `legacy_project` (nullable),
`legacy_env`, `legacy_artifact_dir`, `legacy_execution_env` (nullable),
`legacy_openrc` (nullable), `backend_identity` and `backend_definition_path`
(nullable until backend adoption).
Backend identity records type, config path, local state path or remote
bucket/key/workspace prefix, never access keys. Paths are repo-relative; no shell
fragments. Map values are configuration, never executable code.

- [ ] Produce a name-only inventory of legacy tfvars and consumer paths; inspect
  sensitive values only in-process. Record an identity baseline without dumping
  state, tfvars, environment, keys or kubeconfigs.
- [x] Record approved Azure/libvirt stack name `clusters`; preserve OVH
  `clusters`/`bastion`, existing source roots and resource/state/workspace names.
  Later ADR-06 adds target `azure/bastion` and a separately gated Azure source
  split; do not treat it as a legacy bastion mapping or silently create state.
- [ ] Obtain operator approval for project assignment
  of **each** legacy deployment, instance-to-workspace mapping, map schema/file
   location, and legacy CLI compatibility. Do not assign everything to one example project or
  equate a repository project with an OVH service ID.
- [ ] Detect mappings sharing the same effective backend address/workspace,
  even across modules. Preserve a single existing owner; block a second owner.
  Supporting a new independent state is a separate approved provisioning task.
- [ ] Pin the selected legacy `.env`/OpenRC paths, or explicit CLI/socket/ambient
  authentication mode, per provider. No search through other projects.
  This temporary bridge does not introduce execution/observation roles.
  It does not override the approved project-bound native identity rule:
  use the [credential manifest](../specs/credentials.md) during target adoption,
  never infer identity from a legacy path or require a password file for native auth.
- [ ] Output: approved map plus a collision/blocked-deployment list and redacted
  before-identity record. If any decision is unresolved, stop before Task 2.

### Task 2 — Build one read-only context resolver and its offline checks

**Create:** `scripts/deployment-context.py`,
`scripts/tests/deployment-context-test.py`. **Modify:** `justfile`.

**Interfaces (proposed):** `deployment-context.py resolve --root ROOT --project P
--provider V --stack S --instance I` emits a JSON object with `context`,
`module_dir`, `tfvars_path`, `workspace`, `artifact_dir`, mapped auth/backend
identity, `backend_definition_path` and `layout_version`. `discover --root ROOT --project P` emits
sorted complete tuples only. Diagnostics contain paths/reasons, not values;
invalid/missing context exits 2. No shell `eval` of JSON.

- [ ] Add failing tests, then introduce **new** recipe
  `just test-live-layout` to run the resolver/caller/ignore tests in
  disposable repository fixtures with stubbed tofu, cloud CLIs, SSH, rsync and
  kubectl. No network, state access or real credential loading.
- [ ] Implement path-safe nonempty components (`[A-Za-z0-9._-]+`, excluding `.`
  and `..`), provider/stack whitelist and resolved-path boundary checks.
  Reject symlinked inputs/maps escaping their project, traversal, missing
  tfvars/map entries, duplicate entries and conflicting ENV/INSTANCE aliases.
- [ ] Test discovery of `example-project/ovh/clusters/example-cluster` and
  `example-project-2/ovh/clusters/example-cluster` returns
  distinct tuples and tfvars. Execution of colliding legacy state mappings
  fails before calling tofu; distinct mapped identities succeed.
- [ ] Add **new** `just context` (resolve only) and `just contexts` (discover
  only). Assert file hashes, workspace markers and command logs unchanged:
  no mkdir, secret sourcing, init, workspace creation, sync or cloud invocation.
  Missing/ambiguous selection never falls back to default project or input.

### Task 3 — Switch CLI callers, preserving the legacy operational bridge

**Files:** All six justfiles and six scripts in the first two inventory rows;
tests in Task 2 and `scripts/tests/ovh-config-status-test.py`.

**Interface:** Public context uses `PROJECT`, lower-case `PROVIDER`, `STACK`,
`INSTANCE`. Proposed compatibility accepts `AZ/KVM/OVH`, `ENV`, `BASTION_ENV`
only when they resolve to exactly one approved tuple, and reports deprecation.
Existing `NAME` target and `STALE` semantics are unchanged.

- [ ] Write failing stub tests for every entry point: root
  `env/report/validate/plan/deploy/replace/destroy/check/ping/play/sync-info`,
  direct provider/stack recipes, OVH bootstrap/converge/backend/gateway paths.
  Include root untargeted deploy orchestration versus targeted cluster-only
  behavior; no real mutating command runs in tests.
- [ ] Route input selection/discovery and OVH cross-stack preflights through
  the resolver. Pass the approved **legacy** workspace and `TF_VAR_project`
  where required, not the new path component. Keep artifact-derived module
  locals, key lookup, output commands and credential/backend paths legacy.
  Resolve the bastion independently in the same project.
- [ ] Replace `workspace select || workspace new` for migrated existing
  deployments with verified selection: missing workspace/backend fails closed.
  Do not auto-init or create state during context/dry-run/plan dispatch.
- [ ] Add only the minimum mapped legacy credential bridge needed to remove
  secrets from inputs (Task 4). Existing native variables remain supported;
  no unapproved new credential precedence or role switching.
- [ ] Assert exact stub `-var-file`, module, backend and workspace identity
  matches the baseline, while all SSH/Ansible/kubeconfig/sync paths still point
  to the mapped old artifacts. Changing project cannot select another
  project's credentials, state, bastion or artifacts.
  A correct legacy path is not permission to sync its whole directory:
  reject secret transfers under ADR-05 and keep the compliant-workflow gate
  open until phase-17 remediation.

### Task 4 — Move safe inputs and templates

**Files:** Template/ignore rows above; new approved `live/` files.
**Create tests:** `scripts/tests/live-inputs-test.py`, included by `test-live-layout`.

**Interface:** One canonical tfvars file per tuple; templates remain the
existing safe examples, not real project material.

- [ ] Add failing tests for uniform file paths and ignore rules across all
  four existing roots. Add synthetic target `azure/bastion` tuple/schema
  coverage without claiming a deployed input/state or requiring phase-20 runtime.
  Add a narrow `.gitignore` exception for target tfvars; keep
  `.local/`, credentials, keys, state, plans and generated files ignored.
  Verify with fixture-based `git check-ignore` and a staged-file allowlist.
- [ ] Before copying legacy inputs, implement a value-redacting secret check:
  detect provider secret fields, nested K3s/RKE2 and ansible-pull tokens,
  private-key/credential material and literal passwords. Report only
  path + field + failure status, including malformed files; use secret-bearing
  synthetic fixtures and assert sentinel values never reach stdout/stderr.
  A heuristic scan alone is not clearance: operator reviews the input schema.
- [ ] Extract any real secrets to the approved ignored **legacy** execution
  env bridge, using existing sensitive `TF_VAR_*` inputs where available;
  add a minimal sensitive root override if a nested secret lacks one. Name
  exact affected provider variables/templates in the execution diff before
  editing; preserve effective input values and block on unresolved cases.
  Never commit/move secret-bearing tfvars into `live/`.
- [ ] Copy reviewed inputs and add project READMEs with tuple/source/template
  references. Remove only individually inventoried obsolete input files after
  backup and parity; never delete their sibling ignored artifact directories.
  Tests assert those directories and key bytes remain untouched.

### Task 5 — Validate and document the independent phase boundary

**Files:** Documentation inventory row, plan status/index; tests from Tasks 2–4.

- [ ] Before edits, record baseline test failures and missing dependencies
  separately from migration failures. Existing `just validate` performs
  `tofu init -backend=false` and may download providers; it is not the offline
  context suite. Do not install dependencies or silently skip failing cases.
- [ ] Run **proposed** `just test-live-layout`; require all assertions above
  green offline. Add **new** `just test-layout-regression` wrapping existing
  `scripts/tests/ovh-backend-test.sh`, `ovh-config-status-test.py` and
  `ovh-s3-check-test.py`; note config-status tests require installed tofu.
  Stub state/cloud APIs; keep pre-existing failures separately recorded.
- [ ] Run existing validation recipes when dependencies are available:
  `PROVIDER=AZ just validate`, `PROVIDER=KVM just validate`,
  `PROJECT='<approved-project>' PROVIDER=OVH just validate`,
  `PROJECT='<approved-project>' just ovh::bastion-validate`.
  After CLI migration supply approved `PROJECT/STACK/INSTANCE`; legacy
  aliases above are compatibility checks, not permission to infer context.
- [ ] Update guidance to show target inputs **and legacy operational paths**.
  Audit path references against the inventory; do not claim phase 17 complete.
  Run `git diff --check` and verify all changed documentation links.
- [ ] Optional, separately approved authenticated acceptance: with each
  existing initialized deployment selected, run existing `just plan` (and
  `just ovh::bastion-plan` for bastion), using the approved context. Preserve
  full-plan evidence securely and compare resource addresses, cloud account,
  workspace and backend identity with baseline. Require no infrastructure
  changes; unrelated drift is a blocker to classify, not migration acceptance.

## Acceptance, impact and rollback

The legacy offline migration matrix covers Azure/libvirt single roots and OVH
clusters/bastion, duplicate instance names across projects, VM-only/default,
K3s, RKE2 and the existing libvirt Talos mode. Add synthetic target Azure
bastion resolution coverage separately. Test routing/schema behavior, not unsupported
provider capabilities. No live cloud plan is required by the ordinary suite.

Phase 16 is independently runnable when every active entry point consumes
`live/` inputs, uses explicit mapping, and retains exact legacy operational
identity/locations; no phase-17 loader or artifact directory is required.
Authenticated adoption is separately gated on reviewed no-op plans.

Expected infrastructure/state impact: none. Local-file deletion/replacement,
SSH rotation or cloud replacement in a plan stops adoption for operator review.
No apply, destroy, backend migration, imports or state surgery is authorized.
Rollback consumers and restore reviewed old input files from protected backups;
keep ignored operational files and current state untouched. Never restore an
old state snapshot over a newer one. Retire the bridge only in phase 17.
