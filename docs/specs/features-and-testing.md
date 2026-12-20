# Feature stages and testing strategy

This is the authoritative shared strategy for standalone new development.
[Baseline](baseline.md) owns supported scope, the linked field/security specs
own behavior, and [standalone acceptance](rebuild-acceptance.md) owns existing
fixture contents and IDs. This document owns stages, test layers, qualification
policy and evidence semantics; it does not duplicate those fixtures.
The [sole roadmap](../plan/phase-21-greenfield-development.md) orders delivery.
No earlier source, tests, state or private notes are prerequisites.

## 1. Feature stages

Core comes first: thin Go `mk` is the public CLI; Just is developer-only and
OpenTofu is the resource/state engine. Core requires uniform provider schemas,
verified provider/backend credentials, safe initialization/lifecycle/recovery,
five roots (Azure clusters/bastion, OVH clusters/bastion, libvirt clusters),
all 15 root × `s3|gitlab|local` cells and default/K3s/RKE2 cluster modes.
Azure/OVH nodes are private and jump-only; jumps hold no secrets and run no
provisioning. Azure requires managed NAT and a source-restricted public native
API LB. libvirt permits protected direct or optional jump access.

Next come reusable non-secret profiles with explicit override precedence and
no secret inheritance. Reliable lifecycle is mandatory in core; subsequent
work extends repeated-run/interruption evidence before ephemeral automation.
Finally, an explicitly selected ephemeral profile defaults to six hours.
Ordinary clusters have no TTL. Its cleanup executor must persist independently
of laptop, disposable cluster and forwarding-only jump. It uses exact
project/provider/stack/instance and authority binding, operation/native state
locks, bounded retries and alerts. Shared resources remain protected.
Remote backends need authoritative access; local state must be owned by the
persistent executor, not copied from a laptop. There is no laptop deletion SLA
and no default destruction of all clusters.

Profiles and TTL are future, preliminary acceptance scope, not complete schemas,
current defaults or new core gates. Their detailed schema, scheduler and
authorization design must precede implementation; no TTL Go code is required
now. Initial scope excludes Terragrunt, GitOps/platform-app deployment and an
independent state-free destructive API sweeper. Libvirt Talos is experimental,
OVH Talos planned, Azure Talos unsupported; none gates core qualification.

### Feature register and maturity

Track desired scope separately from demonstrated maturity:
`specified → implemented → offline-verified → integration-verified`.
Implemented means code exists, not that it passed. Offline verification requires
the applicable static/unit/contract gates; integration verification requires
the applicable real-tool and live-provider gates. Record scope/versions for
each transition, not a blanket product badge. Per-layer/cell results are
`not executed`, `passed`, `failed`, `blocked` or `skipped (optional)`; these
results are not substitutes for maturity.

All entries below are **specified, not executed**. Each implementation entry
must retain normative links, positive and negative cases, acceptance gate and
evidence reference/status. Existing fixture IDs remain unchanged.

| Feature / desired stage | Normative behavior and positive/negative fixtures | Acceptance gate |
|---|---|---|
| CLI, identity, five roots / core | [CLI CL1–CL4](cli.md#4-failure-and-security-semantics), [credentials C1–C6](credentials.md#3-safe-manifest-fragment-and-fixtures), [provider schema cases](rebuild-acceptance.md#4-capability--fixture--acceptance) | Correct tuple/schema/identity and exact subprocess calls; reject invalid inputs, wrong role, unsafe paths and credential fallback |
| Backend parity and initialization / core | [Backends BI1–BI5](backends.md#explicit-initialization), [15-cell fixtures](rebuild-acceptance.md#3-complete-backend-grid) | Every cell offline; real adapter/lock gates below; reject occupied/foreign/missing bound state and silent local fallback |
| Topology/bootstrap/storage / core | [SB1–SB10](bootstrap-interface.md#4-self-contained-fixtures), [membership cases](bootstrap-interface.md#effective-mode-and-membership), [baseline modes](baseline.md#initial-rebuild-capability-boundary) | Intended distribution/membership/readiness, stable preserved disks; reject wrong distribution, unsafe devices and unproved manual installation |
| Private network/jump/API/outbound / core | [N1–N5](baseline.md#network-security-scope-and-acceptance), [AB1–AB7](azure/bastion.md#6-offline-fixtures-and-endpoint-integration), [AE1–AE6](azure/endpoints.md#5-standalone-offline-fixtures), [AN1–AN6](azure/outbound.md#5-standalone-fixtures) | Modeled ownership/order and real allowed/denied network observations; no public node bypass, insecure trust or secret transfer |
| Safe lifecycle/recovery / core | [CL1–CL4](cli.md#4-failure-and-security-semantics), [R1–R7](local-recovery.md#6-offline-acceptance-fixtures) | Review-bound mutations, safe cancellation/locks, local exact-material recovery; reject unauthorized replacement/destroy or recovery rotation |
| Reusable profiles / next, preliminary | Stage constraints above; future positive explicit override/composition and negative secret inheritance/invalid override cases | Specify schema first, then unit/contract merge fixtures through real `mk`; no core gate now |
| Ephemeral expiry/cleanup / later, preliminary | Stage constraints above; future positive expiry/retry and negative wrong-tuple/shared-resource/lock cases | Specify policy first, then fake-clock/race fixtures and independent-executor integration; no core gate now |
| Talos / experimental or planned only | [Provider mode boundary](baseline.md#initial-rebuild-capability-boundary); future opt-in healthy and rejected unsupported-provider cases | Separate experimental evidence; optional skip never certifies support |

## 2. Test layers

Tests invoke the actual `mk` interface and shared implementation. Fixtures may
replace external boundaries, never implement a second lifecycle engine.
Use small native tests and existing project conventions, not an arbitrary
coverage percentage or a mandatory large testing platform.

### Every-change offline static checks

Run Go formatting, vet or appropriate static checks; OpenTofu formatting and
validation for every required root using separately provisioned, pinned plugins.
No automatic plugin/tool download, cloud access or dependency installation is
part of offline checks. Missing required dependencies are blocked/nonzero.
Check script syntax, cloud-init structure, Ansible syntax and documentation
links/anchors/fences/embedded data where those artifacts exist. A check for an
artifact not yet delivered is not evidence that the planned feature passed.

### Go unit checks

Cover parser/flags, tuple and safe paths, identity/role verification, redaction,
subprocess arguments/signals/exit states, operation locks and concurrency;
run relevant race checks. Once profiles are designed/implemented, add precedence
and merging cases; once TTL is designed/implemented, use a fake clock for
expiry boundaries, retries, cancellation and competing cleanup races. Future
cases do not require premature profile/expiry implementation in core.

### Hermetic contract checks

Use the [fixture bundle](rebuild-acceptance.md#2-minimal-fixture-bundle) and all
15 backend/root cells, with provider input/output and positive/negative schema
cases. Cover rendered templates/disks/mixed membership, subprocess argv,
signals/exit states, lifecycle order, missing auth, backend outage,
cancellation, locking and concurrent callers. Isolate native account caches,
SSH agent and mock sockets; missing mocks must fail, never reach real clients.
Contract checks model resource/network boundaries; they do not prove actual
isolation. The synthetic state reader is not a production backup or proof of
OpenTofu state compatibility.

### Real-tool integration

Separately exercise real OpenTofu configuration and state lifecycle, native
backend semantics and lock contention using each S3, GitLab HTTP and local
adapter, plus real SSH/Ansible interoperability. Mock HTTP responses alone do
not verify S3/GitLab adapter behavior. Controlled disposable local services or
an approved test environment may avoid paid clouds, but require explicit setup,
versions and isolation; they are not hermetic/offline checks.

### Live-provider end-to-end

Using approved disposable infrastructure, verify:

- Account/backend authority; positive allowed paths and negative denied paths,
  actual private-node isolation with no public node bypass, protected direct
  libvirt or verified jump access as selected.
- Host verification, no agent forwarding/admin credential transfer, native
  API/LB health probes and TLS identity/audience, managed outbound/package access.
- Intended distribution readiness, API and exact role/membership; default/VM-only
  does not falsely require Kubernetes.
- Persistent state and credential integrity, repeat-run idempotency without
  unexpected replacements, separately authorized replacement/destroy, and
  local artifact recovery without key rotation or lifecycle replay.

Required fixture families are single-controller+worker, three-controller
HA+worker, VM-only, mixed standalone VMs and disabled-userdata with proved manual
installation. Include scaling/disk preservation where relevant to the provider.
The detailed [acceptance cases](rebuild-acceptance.md#4-capability--fixture--acceptance)
remain authoritative; modeled quorum is not live HA evidence.

## 3. Coverage and release qualification

Offline checks run on every change and cover every required matrix combination.
Live tests need not run the full Cartesian product on every change. Before
claiming support, exercise every required provider/mode, each real backend
adapter (S3/GitLab/local), and every target root live with a representative valid
backend. Shared-adapter evidence and pairwise/risk-based selection are acceptable
only with a recorded cross-layer coverage argument mapping requirements to
tested cells and explaining gaps. Untested combinations cannot inherit a
blanket verified claim. Changes to a shared layer invalidate affected evidence
unless the qualification review records why it still applies.

The approved policy is **approved releases**: real paid Azure/OVH tests qualify
releases or relevant infrastructure changes, with explicit operator approval
for the particular execution. Agreement to this strategy, a documentation
change or a CI trigger is not that approval. Require:

- Controlled runner environment, constrained project-bound credentials, an
  explicit target inventory/ownership boundary, budget and maximum duration.
  Never expose cloud secrets or resources to untrusted pull requests.
- Preauthorized cleanup within that target scope and an emergency-stop procedure
  and responsible operator. Authorization does not grant a broad account/project
  sweep or deletion of unrelated resources.
- Cleanup using normal reviewed lifecycle and state locks, followed by
  ownership-bound authoritative inventory reconciliation; successful destroy
  exit alone is insufficient. Verify applicable owned IP/NAT/LB/disks/DNS and
  other actual provider assets, not an invented universal resource list.
- A protected retained-resource allowlist for the state bucket/backend, shared
  jump/images and other intentionally retained resources. Validate requested
  residuals against that list and record them; unexpected owned leftovers fail.
  Failed cleanup blocks qualification and alerts the operator.

Security, state-identity, data-loss or destructive-boundary failures block
release qualification. Failed, blocked or skipped **required** tests produce
nonzero qualification and prohibit the corresponding support/release claim.
Known missing required evidence is not an optional skip. Optional experimental
tests may be explicitly skipped with reason/status and no claim of support.
Approval controls still apply to no-apply authenticated plans, resource
replacement and destructive actions per their own contracts.

## 4. Evidence and proposed developer interface

For each qualification record the exact tested source/build identifier, CLI
and spec revisions, tool/provider versions and locks, image identity/digest,
Kubernetes distribution/build, backend implementation/version, sanitized
configuration digest, case IDs, layer/cell, approval scope and results.
Use [dependency setup records](dependencies.md#baseline-selection-gate-and-version-fixtures)
for immutable artifact provenance. A digest does not authorize publishing secret
configuration. Protect raw state, credentials, plans and traces; publish only
allowlisted redacted evidence. Reports distinguish selected targets, executed
results and scope not exercised.

| Acceptance evidence scope | Current status | Evidence required to advance |
|---|---|---|
| Core feature contracts and 15 offline cells | specified, not executed | Static/unit/hermetic results for exact build and fixture revisions |
| Real OpenTofu/backends/SSH/Ansible | specified, not executed | Controlled integration records including each adapter and lock contention |
| Required providers/modes and representative roots | specified, not executed | Approved live results, coverage argument and post-destroy inventory |
| Profiles and ephemeral cleanup | specified, not executed; future preliminary scope | Detailed design, implementation and stage-specific tests |
| Optional Talos | specified, not executed; experimental/planned | Separate opt-in evidence; Azure remains unsupported |

Proposed recipes **to create in the new repository**, not assertions about
existing commands: `just build`, `just fmt`, `just lint`, `just test`,
`just test-rebuild-offline`, `just test-integration`, `just test-live`.
Static/unit/contract recipes must remain network-free. Integration/live recipes
are separate, approval-gated entry points invoking the real `mk` paths;
they never imply blanket permission for paid/destructive execution.
CI/developer workflows use these developer recipes once implemented.
Public deployment stays `mk`, never Just; no duplicate deployment wrapper.
