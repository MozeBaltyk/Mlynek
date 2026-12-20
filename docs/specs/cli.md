# Public CLI contract

Implement a thin Go `mk` binary in the new repository. It directly invokes
OpenTofu, SSH, Ansible and observation clients as needed; it never invokes Just.
Just exposes developer build/fmt/lint/unit/offline tests only, not public
deployment wrappers. No earlier command implementation or alias is required.
[CLI decision](../decisions/ADR-07-go-public-cli.md) records the tradeoffs.

## 1. Context and selectors

Canonical syntax:

```text
mk --project PROJECT --provider PROVIDER --stack STACK --instance INSTANCE COMMAND [OPTIONS]
```

Selectors precede COMMAND and are explicit on every deployment command.
`mk contexts --project PROJECT` is the discovery exception; `mk --help`,
`mk COMMAND --help` and `mk version` require no context or credentials.
Do not silently consume PROJECT/PROVIDER/STACK/INSTANCE environment defaults.
Provider IDs azure/ovh/libvirt are lower-case; stack whitelist is
azure/ovh clusters or bastion, libvirt clusters. Components are nonempty
`[A-Za-z0-9._-]+`, excluding "."/".."; reject traversal/symlink escapes.
Resolve directly to the root and canonical live tuple files from the
[contract](../00-repo-contract.md#layout), not a legacy map.
No ENV/BASTION_ENV/default project or ambient account inference is needed.
Cloud resource id is a separate desired field, not silently rewritten by tuple.

## 2. Public signatures

The table omits the four required selectors. Uppercase operands are positional;
`[OPTIONS]` are optional. Unknown/duplicate flags, extra operands and invalid
booleans fail before auth, subprocesses or filesystem mutation.

| Command | Required behavior |
|---|---|
| `mk context` / `mk status` / `mk env` | Equivalent offline selected context/status; no auth/network/mkdir/init/cache repair |
| `mk contexts --project PROJECT` | Enumerate complete public tuples, no secret access |
| `mk backend-init MODE` | MODE create/existing mandatory; exact [initialization](backends.md#explicit-initialization), not implicit plan/deploy setup |
| `mk backend-status` | Offline fingerprint/receipt check; remote state inspection requires explicit report |
| `mk backend-migrate FROM TO` | Reserved future operational backend change, not initial implementation; fail unsupported until reviewed identities/backups/approval are implemented |
| `mk validate` | Functional selected-root validation; approved setup supplies plugins, backend disabled; no claim network-free unless isolated |
| `mk plan [--name NAME] [--operation OP] [--stale=true]` | Save protected review plan; OP deploy (default), foundation, converge, replace or destroy; no apply |
| `mk deploy --plan PLAN_ID [APPROVAL]` | Apply matching reviewed deploy plan to selected root; never automatic other-root deployment |
| `mk foundation --plan PLAN_ID [APPROVAL]` | Approved cluster network/ports/keys/outbound foundation before SSH-dependent node flow |
| `mk converge --plan PLAN_ID [APPROVAL]` | Approved bastion public-key/NIC/destination reconciliation; existing independently authorized access required |
| `mk replace NAME --plan PLAN_ID [APPROVAL]` | Reviewed one-VM replacement with first-controller/datastore/dependency guards |
| `mk destroy --plan PLAN_ID [--stale=true] [APPROVAL]` | Reviewed selected-root teardown; strict boolean true alone skips refresh, never ownership/lock/dependency guards |
| `mk report` | Explicit authenticated observation/state-read boundary; only allowlisted non-secret metadata emitted |
| `mk check` | Selected local kubeconfig, TLS-verified API/node observation; no SAN/restart/recovery/apply |
| `mk ping` | Verified selected local inventory/SSH connections; no credential recovery or apply |
| `mk play PLAYBOOK [-- ARGS...]` | Selected local config/inventory, approved repository playbook path, mutation classification/authorization |
| `mk recover KIND` | KIND key/config/kubeconfig; protected local [recovery](local-recovery.md), no apply/rotation |

`--name` is allowed for deploy/replace plans only; replace requires it.
`--stale=true|false` is allowed only on destroy plans/execution and must match
the saved plan. Omitted means false. NAME must match the saved target.
PLAN_ID is an opaque validated identifier under selected `.local/plans/`,
never an arbitrary path. Plan output gives a sanitized summary, PLAN_ID and
review fingerprint, not secrets or raw plan contents.

Example deliberate first init:

```sh
mk --project example-project --provider azure --stack clusters --instance example-cluster backend-init create
```

Initialization authorizes only selected backend metadata operations, not
infrastructure creation. `mk validate` is functional validation; proposed
`just fmt`, `just lint`, `just test` and `just test-rebuild-offline` are developer
checks. There is no public `mk fmt` or `mk test-rebuild-offline`.
Dependency downloads are separate reviewed setup, never implicit offline setup.

## 3. Stack ordering and lifecycle

No cluster command implicitly selects/deploys/destroys a shared jump root.
The operator explicitly selects each tuple: initialize jump, create approved
jump with public authorization/deny-empty destinations, independently pin trust,
prepare cluster foundation/keys/network/addresses, then explicitly converge
reviewed public keys/destinations on jump, then approved node deploy/poststeps.
Go enforces these handoff prerequisites and ordering, not a generic stack DAG.
Azure cluster input jump.ref names its paired tuple exactly. OVH endpoint and
served-instance inputs are reviewed consistently within the selected project.
Neither root reads another's credentials/state or needs node boot to obtain
public-key/NIC handoffs. Foundation finishes NAT/gateway/DNS before boot.

`foundation` is an explicit staged resource graph operation, not a status side
effect or arbitrary partial apply hidden in deploy. Implement its allowed
resource set/dependencies per provider topology and assert no node boot/poststep
before required handoffs; any plan/apply still needs approval.
NAME allows only safe names present in selected root. Replacement targets are
Azure azurerm_linux_virtual_machine.vms[NAME], OVH
openstack_compute_instance_v2.vms[NAME], libvirt libvirt_domain.vms[NAME].
Do not treat targeted execution as dependency-complete proof. First Kubernetes
controller blind replacement fails; approved backup/restore is separate.
Teardown checks jump-owned cluster attachments and all served dependencies,
and never silently destroys a shared jump while removing one cluster.

Interactive mutations show exact tuple, backend authority, operation and
impact, then require explicit confirmation. Noninteractive plan execution
requires both `--yes` and `--review-fingerprint FINGERPRINT` (the APPROVAL
options above). Neither alone authorizes execution. Bind the fingerprint to
saved plan bytes, operation/target/stale mode, tuple, backend/workspace identity,
source/input/dependency-lock digests, tool/provider versions and observed state
lineage/serial; mismatch or
stale review blocks. An underlying approved saved-plan apply may be
noninteractive; never auto-approve a newly generated unreviewed apply/destroy.
Mutating playbooks require interactive impact/confirmation in the initial CLI;
reject noninteractive mutations until a separately reviewed playbook approval
contract exists, rather than inventing an OpenTofu plan for Ansible.
Backend initialization's mandatory create/existing operand follows its separate
metadata-only authorization contract, not infrastructure apply approval.
Reject overrides of protected inventory/config,
credential or connection policy through pass-through arguments.

## 4. Failure and security semantics

Resolve/validate selectors/public inputs before auth/backend invocation.
Missing required credential/role/state/init/host trust or authority mismatch
returns nonzero, no fallback account/login/privilege/backend/workspace creation.
Existing state disappearing after initialization never becomes fresh create.
Only explicit create receipt allows awaiting first-state handling.
Observation does not substitute execution credentials or write backend probes.
Deployment secrets use only DEPLOYMENT_SECRETS=selected and the typed protected
channel; no secret values in args/logs or entire TF_VAR object clobbering.

Run subprocesses with argument arrays, never shell-string evaluation. Supply
only command-specific allowlisted environment and protected secret channels;
do not inherit unrelated provider/backend credentials or log raw argv/env.
Sanitize/redact child diagnostics including failures. Preserve strict host
verification, per-hop keys and no agent forwarding. Operation locks cover the
whole selected-root command path from mutable preflight through poststeps and
artifact publication, not just tofu apply; native state locking is independent
and still mandatory. Offline context/status does not acquire/write lock files.
Read-only remote operations follow the backend reader/writer contract.

Exit 0 means the requested operation completed; no fixed numeric failure
taxonomy beyond nonzero for required failed/blocked operations. Child failure
must remain failure (preserve its exit code when safely available), with
sanitized field/stage diagnostics. Forward cancellation/signals to the child
process tree using supported platform handling, wait for termination and
release operation locks safely; cancellation is nonzero, never successful
partial completion. Never force-unlock native state as cancellation cleanup.
Normalize OpenTofu plan's documented detailed-exitcode "changes present" result
to successful plan review, not a child failure; actual plan errors remain nonzero.
Status distinguishes ready/blocked/incomplete without exposing secrets;
an unmet required prerequisite is nonzero, not a successful skip.

Help explains operands, context and destructive effects with readable examples.
`mk version` reports build and supported configuration schema versions.
Check explicit version fields where defined by input schemas; reject unsupported
schema versions before effects. Do not invent version fields for tfvars or a
generic upgrade framework. Binary/config compatibility is a deliberate schema
check, not a silent conversion or old-repository migration.
Recovery never installs authorization, resets trust, applies, restarts services
or invents missing private keys. There is **no artifact sync command**.
JSON output and shell completion are optional future work, not initial gates.

CL1 checks typed parsing, help, every command/selector/tuple and exact stub
invocation, unknown flags/duplicates/unsupported versions and no implicit init;
CL2 foundation/convergence/boot/teardown ordering, whole-operation lock
contention, approval/plan binding and failure propagation;
CL3 wrong identity/missing state/receipt/trust failure before mutation;
CL4 no full-directory sync/admin artifacts on either jump provider, subprocess
argv/environment boundaries, secret redaction, cancellation/exit propagation.
These are new fixture requirements, not claims about existing execution.
