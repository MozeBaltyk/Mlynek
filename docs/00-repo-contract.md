# Repository contract — standalone new development

**Start here after copying `docs/` into an empty repository.** These documents
specify a new InfraFactory implementation. No old source tree, personal notes,
existing tests, state, credentials or deployed resource mappings are required.
Create the source/configuration paths described here; they are deliverables,
not references to files that must already exist.

Build scope: [baseline](specs/baseline.md). Architecture:
[general](architectures/00-general.md). One active implementation roadmap:
[phase 21](plan/phase-21-greenfield-development.md). Pass/fail and fixture
contents: [standalone acceptance](specs/rebuild-acceptance.md).
Feature stages, test layers and approved-release qualification:
[features and testing](specs/features-and-testing.md).
Historical phases/decisions/procedures are context, not competing implementation
instructions. `docs/troubleshooting/` retains operational experience and useful
diagnostic/recovery lessons: preserve it, and consult applicable lessons without
requiring the old source tree.

## Toolchain

Use OpenTofu `>=1.10.0,<2.0.0` and Just `>=1.0.0`; selected B0 test-target
versions, provider constraints and immutable setup requirements are in
[dependencies](specs/dependencies.md). A selected version is not a claim of
tested runtime compatibility. Do not silently substitute Terraform.
The public runtime interface is the thin Go `mk` CLI. Just is for developer
build/format/lint/unit/offline-acceptance workflows only, never deployment
wrappers. Use matching developer recipes for repository checks; implement missing
recipes through the roadmap, never pretend a recipe or binary already exists.
OpenTofu, SSH and Ansible remain runtime dependencies; Go is builder-only.
There is no initial Terragrunt dependency.

## Dependency direction

```text
desired inputs -> provider infrastructure -> normalized nodes
               -> shared bootstrap -> local artifacts -> validation
```

Provider modules own cloud/hypervisor resources. Shared modules consume typed
nodes, not raw cloud resources. No reverse state/credential dependency.
Workstation orchestration owns credentials, backend operations and SSH/API
clients. Jump hosts only forward approved node SSH destinations.

## Providers

| Provider | Stack | Source root to create |
|---|---|---|
| azure | clusters | `providers/azure/clusters/` |
| azure | bastion | `providers/azure/bastion/` |
| ovh | clusters | `providers/ovh/clusters/` |
| ovh | bastion | `providers/ovh/bastion/` |
| libvirt | clusters | `providers/libvirt/` |

All five roots implement S3, GitLab HTTP and local backends: **15 cells**.
No NAT, GitOps or libvirt-bastion root. Required cluster modes are default,
K3s and RKE2. Talos is experimental on libvirt, planned on OVH, unsupported on
Azure and not an initial acceptance gate. GitOps is excluded.

## Layout

```text
live/<project>/README.md
live/<project>/identity.json
live/<project>/<provider>/<stack>/<instance>/terraform.tfvars
live/<project>/<provider>/<stack>/<instance>/backend.json
.local/credentials/projects/<project>/<provider>/{execution,observation}.env
.local/credentials/projects/<project>/<provider>/deployments/<stack>/<instance>/secrets.json
.local/artifacts/projects/<project>/<provider>/<stack>/<instance>/
.local/backends/
.local/plans/
providers/shared/modules/
providers/shared/cloud-init/
providers/shared/ansible/
providers/shared/inventory/hosts.tpl
cmd/mk/main.go
internal/
tests/rebuild/
justfile
```

Go source lives in `cmd/mk/` and small responsibility-based `internal/` packages,
not in the built executable. The proposed `just build` writes the ignored
`.local/bin/mk`; examples use `mk` after the operator puts that binary in PATH
or obtains an approved compatible distribution. No binary is assumed present.

`live/` is evolving, version-controlled **non-secret desired configuration**.
`identity.json` supplies expected account/project/backend authority; tfvars
describe infrastructure, backend.json describes state destination only.
`.local/` is ignored, protected, persistent operational storage, not wholly
temporary. Credentials, keys and authoritative local state need backups.
Only explicitly regenerable caches/configuration may be discarded.
Generated state/cache/plan identities and paths follow [backends](specs/backends.md).
No runtime `env/` tree or deployment-map.json is needed.
Logical identity is the case-sensitive tuple project/provider/stack/instance;
it is independent of native workspace and cloud resource name.

## Endpoints

Keep node_address, bootstrap_endpoint, management_endpoint and kubernetes_endpoint
distinct. Private controllers/workers and protected jump SSH are mandatory on
OVH/Azure; libvirt allows protected direct or optional jump SSH.
Azure [jump](specs/azure/bastion.md), [API](specs/azure/endpoints.md) and
[managed NAT](specs/azure/outbound.md) specify independent ownership/addresses.
The API is a restricted public L4 endpoint, not a tunnel URL or public node IP.

## Artifacts and orchestration

Private client keys, tokens, configs, state/plans and provider/backend credentials
stay workstation-local. Only approved public authorization keys and minimal
non-secret jump configuration cross to a jump host; no directory sync.
Strict known-host verification, local per-hop identities and no agent forwarding
are mandatory. Canonical key filenames are `.key.private` and `.key.pub`.
Recovery only extracts existing material when actually available; it never
applies, rotates, recreates resources or adds sensitive root outputs.
[Recovery](specs/local-recovery.md) defines connection metadata and trust.

The [CLI](specs/cli.md) specifies `mk`: Go owns shared context/auth/backend
adapters, operation locks, explicit cross-stack sequencing, status and recovery.
It invokes OpenTofu/SSH/Ansible directly, never Just. OpenTofu owns resource
graphs, plans and state; typed provider/shared modules own infrastructure logic.
No parallel shell lifecycle engine, custom planning DSL, generic plugin system
or replacement dependency engine is required.
Native login/profile/socket authentication is allowed without mandatory env
files/passwords only when expected project/role identity matches.
No account switch, privilege escalation or local-backend fallback.
[Credentials](specs/credentials.md) separates auth and deployment secrets.

## Workflow

Never edit main; preserve unrelated dirty work. Do not modify the host/system.
Use the smallest relevant validation via project recipes. Never commit or
perform paid/cloud/destructive operations without explicit authorization.
Future backend migration, replacement and state recovery require identity,
backup, review and approval; copying this documentation authorizes none.
New development is not an old-deployment migration/refactor.
Reusable profiles and ephemeral TTL cleanup follow uniform contracts and
reliable lifecycle, as future milestones in phase 21, not initial acceptance.

## Docs map

| Path | Authority |
|---|---|
| `00-repo-contract.md` | Entry point, layout and scope |
| `specs/` | Normative fields, defaults, constraints, lifecycle and fixtures |
| `architectures/00-general.md` and linked provider architecture | Component ownership and flow |
| `plan/phase-21-greenfield-development.md` | Sole active development roadmap |
| `plan/summary.md` | Roadmap index and historical phase boundary |
| `decisions/`, earlier plans/procedures | Historical context unless a spec restates the requirement |
| `troubleshooting/` | Retained operational lessons and diagnostic/recovery reference; preserve useful experience |
| `notes/` | User-owned personal notes; never normative, never edited by agents |

Keep generic examples (`example-project`, reserved documentation public IPs,
example.invalid), no calendar dates, client identities or checkout paths.
One topic has one authoritative spec; link rather than duplicate it.
Provider schema tables and common field contracts govern the implementation;
language/provider errors must not replace deliberate validation at trust boundaries.
No claim of documentation readiness before the requested second docs-only review.
