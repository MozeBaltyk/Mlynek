# Deployment backend contract

Implement uniform backend behavior for every new root. Backend authority is
separate from provider credentials. No prior repository/state/identity map is
required; old-deployment adoption is outside this build scope.

## 1. Scope and identity

| Source root to create | Provider/stack | Owner | Choices |
|---|---|---|---|
| providers/azure/clusters/ | `azure/clusters` | Cluster incl. API/NAT/peering | `s3`, `gitlab`, `local` |
| providers/azure/bastion/ | `azure/bastion` | Standalone shared jump | `s3`, `gitlab`, `local` |
| providers/libvirt/ | `libvirt/clusters` | Domains/network/storage | `s3`, `gitlab`, `local` |
| providers/ovh/clusters/ | `ovh/clusters` | Cluster/gateway/API/storage | `s3`, `gitlab`, `local` |
| providers/ovh/bastion/ | `ovh/bastion` | Shared jump/attachment ports | `s3`, `gitlab`, `local` |

**Five roots × three = 15 cells.** No additional NAT/libvirt-jump root.
Logical case-sensitive identity is project/provider/stack/instance, independent
of native workspace. Once initialized, exact state authority/address/workspace
cannot change without explicit operational reinitialization/migration gates.

## 2. Declarative definition

Canonical tracked non-secret file:
`live/<project>/<provider>/<stack>/<instance>/backend.json`.
No credentials, provider tfvars or executable content. Required version1 schema:

| Field | Type / meaning |
|---|---|
| `version` | integer1 |
| `type` | string s3/gitlab/local |
| `workspace` | Explicit nonempty native workspace; GitLab exactly default |
| `config` | Exactly one type-specific object below |

S3 config requires bucket, region, endpoint (verified HTTPS), key,
workspace_key_prefix strings, encrypt:true, use_lockfile:true.
Optional compatibility booleans skip_credentials_validation,
skip_region_validation, skip_requesting_account_id, skip_metadata_api_check,
use_path_style default false. No TLS bypass.
GitLab config requires base_url (HTTPS origin, no embedded auth/query/fragment),
positive integer gitlab_project_id, nonempty state_name string.
Local config requires repository-relative path/workspace_dir strings under
selected tuple's authoritative state directory. All strings nonempty.

Reject unknown/duplicate fields, wrong types, credential material, unsafe paths,
symlink escapes and contradictory options before invocation. Canonicalize local
paths from repository root; never interpret relative paths from module cwd.
No ambient backend override/implicit default. Operator explicitly chooses
addresses; inventory checks full effective address/workspace for duplicate owners
across projects/providers. For S3 include named-workspace prefix rules; for
local compare canonical file; for HTTP compare canonical decoded endpoint/name.
Remote ownership/occupancy requires independently authenticated proof beyond
this checkout's inventory.

## 3. Generated material and initialization

Tuple scope is `projects/<project>/<provider>/<stack>/<instance>`.

| Under .local/ | Role |
|---|---|
| backends/<scope>/backend.tfbackend | Generated non-secret partial config |
| backends/<scope>/data/ | TF_DATA_DIR cache, disposable only with receipt retained |
| backends/<scope>/identity.json | Persistent initialized identity receipt |
| backends/<scope>/state/ | Authoritative local state, not cache |
| backends/<scope>/backups/<operation-id>/ | Protected recovery state/metadata |
| backends/<scope>/migration.json | Restartable future backend-change journal |
| plans/<scope>/<plan-id>/ | Sensitive saved plan plus identity metadata |

Local config path is `.local/backends/<scope>/state/default.tfstate`,
workspace_dir `.local/backends/<scope>/state/workspaces`. Named workspace files
follow OpenTofu's native layout; do not copy authority into independently writable
containers. Generate ignored partial backend declaration per root; metadata,
declaration, config and receipt must agree.
Fingerprint covers tuple, canonical non-secret config, effective address,
workspace and relevant tool/backend-format versions, excluding credentials.
Directories0700, files/cache/state/plans/receipt0600. No Git/report/CI/jump upload.

### Explicit initialization

Target command: selected tuple `mk backend-init create|existing`; mode mandatory.
Resolve fresh tuple directly from public files/root whitelist, no legacy map.
Both require verified selected execution backend identity, destination ownership
and the root operation lock. Neither authorizes cloud resource creation, state
overwrite, import or backend migration.

Create proves authenticated destination absence and unique ownership before init.
S3 checks the effective default key/named prefix+workspace key, not workspace
listing alone; local checks exact resolved file. Empty serialized state is
occupied. HTTP does authenticated GET on exact state endpoint:200 occupied,
404 absent only after independent authenticated target project access/ownership
proof; masked unauthorized404, network/auth ambiguity blocks.
No occupancy PUT/DELETE/lock request. Reject occupied destination or prior receipt.
Initialize backend, explicitly create requested S3/local named workspace **only
here**, select default without workspace new default; HTTP never named workspace.
No fabricated empty state/lineage or initial apply. Before first approved state
write recheck absence under backend locking; preflight alone cannot prevent races.

Existing mode proves real authoritative state ownership/lineage/serial by
protected authenticated read, initializes/selects only its existing workspace.
Missing/foreign state/workspace fails; do not create or reinterpret as fresh.
This resumes a deployment created by this system; old-repository adoption is
not part of the command. Changed state address uses future migration, not existing.

Publish identity.json atomically only after successful checks, exact fields:
version:1; tuple:{project,provider,stack,instance}; fingerprint:canonical-context
SHA-256; origin:create/existing; status:awaiting_first_state/state_bound;
lineage:null/actual string; serial:null/actual integer. Create publishes awaiting;
existing publishes bound. Receipt survives cache cleanup, never fabricates
infrastructure success. Only matching create receipt permits absent state
pending first approved write. Bind actual lineage/serial atomically when written;
after bound, state loss always blocks, never downgrade to awaiting.
Crash before receipt publication leaves incomplete init; explicit reconciliation
must establish authority before retry, never overwrite occupancy.
No context/status/plan/deploy automatically calls initialization or repairs a
missing receipt. Tool/config fingerprint change requires explicit reviewed
reinitialization; address change requires migration.

| ID | Offline fixture | Assertion |
|---|---|---|
| BI1 | Fresh S3/local, default/named each | Exact address, deliberate create, persistent awaiting receipt/no fake state; first fixture write binds actual lineage |
| BI2 | Every cell occupied/foreign/ambiguous auth/duplicate owner | Reject create without overwrite; HTTP GET and separate access proof, no mutation |
| BI3 | Existing missing state/workspace; bound then lost state | Nonzero, no workspace new/empty replacement/receipt downgrade |
| BI4 | Fresh HTTP default; named and masked404 negatives | Default awaiting allowed; named rejects before init; masked404 blocked |
| BI5 | Fresh tuple, resumed deployment, interrupted init | No legacy-map dependency; exact initialized identity preserved; crash ambiguity blocks |

## 4. Backend-specific guarantees

### S3

Verified TLS, encryption, native use_lockfile=true; never lifecycle lock=false.
Buckets/permissions provisioned separately; versioning and protected backups
required for shared operations. Use selected native AWS_* environment/profile
authentication, never HCL credentials. Default effective key is config.key;
named workspace key is workspace_key_prefix/workspace/key.

### GitLab-managed state

HTTP address is `<base_url>/api/v4/projects/<gitlab_project_id>/terraform/state/<encoded_state_name>`,
lock/unlock address appends /lock, lock_method POST, unlock_method DELETE.
Encode state_name once as UTF-8 URL path segment; distinguish literal `%`
from encoded slash/dot normalization. One endpoint per tuple, default native
workspace only. No workspace new instance or shared endpoint container.
Verified TLS/auth via selected TF_HTTP_USERNAME/TF_HTTP_PASSWORD only;
context-bound HTTP URL/method env cannot override config.

### Local

Protected authoritative files/backups outside disposable cache. File locking
protects cooperating same-filesystem processes, not multiple laptops or
distributed synchronization. No remote-outage fallback. Filesystem loss needs
protected recovery, never empty reinitialization.

## 5. Concurrency, roles and observation

Backend state reads can reveal all stored secrets, including sensitive outputs.
Run locally with protected memory/files and explicit authority, never jump.
Serialize each root from check/render/workspace selection through command/init/
validation/failure cleanup using exclusive OS lock
`.local/backends/locks/<provider>-<stack>.lock`, bounded wait and sanitized busy
failure. Independent roots may run concurrently. All entrypoints participate;
root metadata serialization is distinct from backend distributed state locking.
Never automatic force-unlock or deletion of remote lock/journal on process exit.

Execution/observation sources follow [credentials](credentials.md).
Offline status loads no secrets/network. Authenticated report is explicit and
read-only, no PUT/DELETE/state lock for observation. Lock-taking plan uses
execution identity; missing permissions never borrow administrator privilege.

## 6. Future operational migration, acceptance and recovery

This governs later backend changes of deployments created by this system,
not moving an old repository into a new build.
Freeze writers; approve source/destination identities and auth, protected backups,
destination ownership/emptiness. Never overwrite occupied state, auto-answer
prompts or use unattended force-copy. Journal failures; block further lifecycle.
Compare actual lineage/resource addresses/IDs/count/outputs in protected checks.
Serial changes must be explained/nonregressing, not forced byte equality.
Require separately approved no-cloud-change plan; no key rotation/replacement/
provisioner replay. Retain protected sources/backups until sign-off.
HTTP default-only moves require one explicit endpoint mapping per source
workspace; no assumed whole-container migration.

Saved plans bind tuple/backend fingerprint, workspace, source/input/tool/provider
versions, lineage/serial and expiry. Any change invalidates reuse.
Acceptance uses all15 cells, BI1–BI5, auth/encoding/collision/lock/isolation/
staleness/interrupted-journal cases from [acceptance](rebuild-acceptance.md).
Real remote contention/auth roundtrips are separately approved integration.

Before destination writes rollback restores only verified configuration.
After writes identify latest authority on both sides; reverse migration needs
approval/backups. Never restore stale snapshots over newer state, delete evidence,
reset initialized identities or force-unlock automatically.
