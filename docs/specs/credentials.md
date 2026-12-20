# Project-bound authentication and identity verification

Normative new-development contract. Native login may be used **only
after verifying it matches the selected project and role**. Missing credentials,
wrong account/subscription/project, ambiguous identity or unsupported proof
stops the operation. Do not silently try another account, profile, role or
backend. No password/env file is required when verified native authentication
works. This contract does not create credentials or grant permissions.

## 1. Non-secret expected identity

`live/<project>/identity.json` is the project-owned, version-controlled expected
identity manifest, separate from provider tfvars and `backend.json`.
It contains no secrets, shell code or executable commands.
Provider tfvars remain desired infrastructure; backend JSON remains backend
configuration/destination only. Local credential material remains under
`.local/credentials/projects/<project>/<provider>/{execution,observation}.env`.
The manifest is mandatory for authenticated operations; credential env files
are conditional on the explicitly selected source.

Schema version 1:

| Field | Type / meaning |
|---|---|
| `version` | Integer 1 |
| `providers` | Object keyed by `azure`, `ovh`, `libvirt`; only providers used by this project need entries |
| `providers.<provider>.expected` | Provider-specific object below |
| `providers.<provider>.roles` | Object keyed by `execution` / `observation`; missing requested role fails, never inherits another |
| Each role binding | `{ source: "native" or "role_env", profile?: string, principal?: string }`; explicit source, no ordered fallback list |
| `backends` | Object keyed by `<provider>/<stack>/<instance>`, for the selected deployment's independent backend binding |
| Each backend binding | `{ expected: object, roles: object }`; roles use the same binding shape, not implicit cloud-auth reuse |

`native` means the deliberately selected native login/profile/socket or supplied
environment identity. `profile`, when present, selects a provider-supported
native profile; unsupported selectors fail. `role_env` reads only the selected
provider/role env path and constructs a scoped child environment; an absent or
invalid file fails rather than falling back to native login. Backend `role_env`
uses that same selected role file's backend-native keys, with separate expected
backend verification. This does not equate cloud and backend principals.
`principal`, if present, must equal the authenticated subject/credential
identifier as established by the adapter, never a self-asserted env string.

Provider expected fields:

| Provider | Required expected fields | Verification |
|---|---|---|
| Azure | `tenant_id`, `subscription_id` (strings) | Read authenticated native context/token metadata; match both and any bound principal, pin subscription on execution; never run `az account set` to repair a mismatch implicitly |
| OVH | `endpoint`, `account`, `service_name`, `openstack_project_id` (strings) | Verify OVH authenticated account and authorized project at the selected API endpoint; verify OpenStack token's scoped project independently; use the approved project mapping, not display-name equality |
| libvirt | `uri` (string); `socket` (string) required for local socket mode | Match canonical URI/authority and actual socket/remote target, permissions and trusted SSH host identity where applicable; not a cloud-account check |

All expected identifiers are nonempty. OVH service and OpenStack project IDs
are separately named; no undocumented equivalence is assumed. A credential
without permission to establish the required identity cannot pass just because
a provider variable names the right project.
libvirt remote URI must not disable verification. Local socket paths must resolve
to the approved endpoint; do not fall back from remote to local hypervisor.

Backend expected object:

| Backend type | Fields | Verification boundary |
|---|---|---|
| S3 | `type: "s3"`, `credential_id: string`, optional `account: string` | Match authenticated STS principal/account when supported, otherwise the approved selected non-secret access-key identifier plus authenticated destination access; inability to establish the configured binding fails, not an invented STS guarantee on S3-compatible services |
| GitLab HTTP | `type: "gitlab"`, `credential_id: string`, `principal: string` | Match supported authenticated token/subject metadata and target GitLab project/state endpoint; unsupported token introspection/ambiguous subject must fail, not assume all token kinds expose identity/scopes |
| Local | `type: "local"`, `path: string`, `workspace_dir: string` | Match canonical authoritative filesystem destinations from backend config and local ownership/access; no remote account inference |

`credential_id` is an approved non-secret provider credential identifier,
never a secret access key or token. Verify declared token scopes/permission
metadata when the service exposes them and check only the access needed for
the requested operation. An identity match or successful read does not prove
write/lock permission. Unsupported identity/scope verification is a reported
adapter gap, not permission to bypass the gate or perform destructive probes.
Backend destination/HTTPS origin/bucket/key/workspace/state-name authority must
separately match the resolved `backend.json` and approved mapping. File names,
cloud subscription and token possession do not establish backend authority.

## 2. Loading and operation boundary

1. Resolve the project/provider/stack/instance, operation and required role.
   Parse the manifest strictly: reject duplicate/unknown fields, unsupported
   version/provider/source, null/empty required identities, unsafe paths and
   alias/tuple ambiguity. Never execute `live/` content.
2. Select exactly the named role/source/profile. Conflicting explicit identity
   selectors or partial mixed credential sets fail; do not merge unrelated
   role-env and ambient authentication. Non-auth settings cannot override
   frozen tuple, subscription or backend destination.
3. Perform the smallest supported authenticated identity/read check and compare
   expected authority before init/plan/apply/SSH-driven cloud work. Pin the
   verified identity to the command; protect against profile/context change
   between preflight and use. Do not mutate login defaults to make checks pass.
4. On mismatch, missing credentials, expired session, unknown subject or missing
   role: stop before lifecycle mutation, workspace creation or backend writes.
   Diagnostics identify a field/status, not tokens, state or credential dumps.

Execution and observation remain separate selections. Observation never falls
back to execution or an ambient administrator identity not explicitly bound
to that observation role. The same native session may be explicitly bound to
both roles only if reviewed; that does not make its permissions read-only.
Enforce read-only operation routing, and document actual privilege rather than
infer least privilege from `observation.env`.
Offline resolve/status/fmt checks load no credentials and make no identity
network requests. Authenticated state reads remain highly sensitive.
Verify the identity actually used: pure SSH/kubectl operations bind the selected
node/API, local client identity and trusted server/cluster endpoint; they do not
require an unrelated cloud password/login unless they also call cloud APIs.
Cloud/backend lifecycle commands must prove their own account/authority before
use. No operation may borrow another project's artifact or login implicitly.

Role env files are trusted owner-only data (0600 under 0700 directories).
Parse allowlisted native assignments without `eval`, `source`, command
substitution or shell expansion; duplicate/unsupported assignments fail.
Preserve native `OVH_*`, `OS_*`, Azure and backend auth mechanisms without
inventing local passwords. Parse trusted native credentials as data, never
automatically execute OpenRC/shell content from deployment inputs.
An ignored file, shell variable or native cache is not trusted merely because
its name looks project-specific.

## 3. Safe manifest fragment and fixtures

This Azure-only fragment uses synthetic identifiers and native auth; it creates
no env/password-file requirement. Backend binding is supplied separately when
an operation accesses state; omitting it cannot silently borrow cloud identity.

```json
{
  "version": 1,
  "providers": {
    "azure": {
      "expected": {
        "tenant_id": "00000000-0000-0000-0000-000000000001",
        "subscription_id": "00000000-0000-0000-0000-000000000002"
      },
      "roles": {
        "execution": { "source": "native" },
        "observation": { "source": "native" }
      }
    }
  },
  "backends": {}
}
```

| ID | Offline fixture | Required result |
|---|---|---|
| C1 | Matching native Azure tenant/subscription with no role env files | Pass identity gate, no password-file demand or account switch |
| C2 | Wrong/expired native login; missing requested role; role-env selected but missing file (separate cases) | Fail before lifecycle/backend command; never try execution/another cached profile |
| C3 | Matching cloud identity but foreign S3 bucket/GitLab origin or local state path | Backend authority mismatch fails independently |
| C4 | OVH account/project mismatch or OpenStack token scoped elsewhere; libvirt wrong URI/socket/host trust | Fail the corresponding provider identity gate; no local/remote substitution |
| C5 | Backend token kind cannot establish required identity/scopes; read succeeds but locking denied | Unsupported/insufficient capability blocks requested operation; no permission claims from file name or read success |
| C6 | Secret sentinels, duplicate JSON/env keys, executable env payload and concurrent profile switch | No secret stdout/logs/arguments, no execution of payload, reject ambiguity/context change |

Fixtures are specified, not implemented/executed. Real identity mappings,
supported introspection adapters, least-privilege grants and protected backup/
retention policies need operator review/evidence; no actual credentials or
state were inspected to define this contract.

## 4. Deployment-secret channel

Target cluster roots support exactly one local input channel, distinct from
provider/backend authentication. Keep the backend schema unchanged. The sole
public selector is
`DEPLOYMENT_SECRETS=selected` on an explicit `mk` execution command. Omitted means no
explicit deployment secrets; any value other than `selected` fails. It selects
only `.local/credentials/projects/<project>/<provider>/deployments/<stack>/<instance>/secrets.json`.
No arbitrary path, profile fallback or bastion secret input is supported.
File and ancestors must be owner-controlled, non-symlink, 0600/0700, ignored
and persistent/protected; missing selected file blocks. Offline status does
not load it. Native cloud auth still independently proves expected identity.

Exact JSON schema: `{ "version": 1, "secrets": { ... } }`. Only these keys in
`secrets` are allowed for azure/libvirt/ovh `clusters`:
`k3s.token`, `rke2.token` (each represented as an object `k3s`/`rke2` containing
only `token: string`), and root `ansible_pull_token: string`.
All supplied strings must be nonempty and non-null; omitted keys mean no
override, `{}` is allowed. Reject duplicate/unknown fields and both distribution
tokens in one deployment; token must match effective root Kubernetes mode.
Pull token requires a configured public `ansible.pull` block. No nested
`ansible.pull.token` channel, arbitrary root object, storage/provider credential
or private-key field is accepted. Provider input contracts accept these three
mapped values; this channel does not add unsupported storage secrets.

Synthetic example only:

```json
{
  "version": 1,
  "secrets": {
    "k3s": { "token": "SENTINEL_TEST_ONLY" },
    "ansible_pull_token": "SENTINEL_PULL_ONLY"
  }
}
```

Strictly parse/freeze public tfvars first, rejecting nonempty nested tokens or
root ansible_pull_token in public files. Deep-copy the selected full typed
`k3s`/`rke2` block, replace only token
bytes and preserve every nested public option; add pull token only as its root
override. Reject attempts to alter public fields instead of silently merging.
Generate one protected JSON var-file at
`.local/artifacts/projects/<project>/<provider>/<stack>/<instance>/runtime-secrets.tfvars.json`,
atomic 0600 under 0700 directories, passed **after** public tfvars by path.
Remove that regenerable file on completion/failure; original secrets.json
persists. Do not normalize/trim token bytes. No shell evaluation or secret argv.
Reject ambient `TF_VAR_k3s`, `TF_VAR_rke2`, `TF_VAR_ansible`,
`TF_VAR_ansible_pull_token` whenever present (even if equal), and token-bearing
role-env assignments; no competing whole-object replacement/precedence.
Unset native provider inputs are not an excuse to borrow administrator auth.

These are deployment secrets, never role credentials. State, user-data and
saved plans **may contain their bytes** despite sensitive annotations; protect
those stores/readers rather than claim no state exposure. Target diagnostics,
root outputs, live files and jump transfers must not disclose these values.
SB8 tests exact bytes and nested-option preservation, conflicting TF_VAR and
unknown secret-field rejection, and no sentinel in public diagnostics/live/jump.
Fixtures do not claim state/plan absence of secrets.
