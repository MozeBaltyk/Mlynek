# Standalone new-development acceptance

This contract describes what a new implementation must demonstrate using only
generic `docs/`. It does not depend on old tests/templates, personal notes,
actual state, credentials or cloud access. All source/test/template paths are
deliverables to create, never files the reviewer must recover.

**Evidence boundary:** fixture contents/gates are specified, not passed tests.
The new implementation must supply the recipes below. Requested second docs-only
review remains pending, separately from future implementation/live acceptance.
The [greenfield roadmap](../plan/phase-21-greenfield-development.md) is the
sole active plan; earlier phase files/old source are not required reading.
The [shared strategy](features-and-testing.md) owns feature stages, test layers,
maturity/evidence semantics and approved-release qualification. This document
owns fixture contents and IDs; offline assertions are not live-provider proof.

## 1. Implement in dependency order

1. Copy generic documentation, excluding `docs/notes/` as normative material.
   Preserve approved mode/root/security scope from [baseline](baseline.md).
   Create the five target roots, not an extra NAT/GitOps root.
2. Implement Go `cmd/mk/main.go` and small `internal/` responsibilities for
   typed command/input/backend/identity parsing and tuple-to-root resolution.
   Supply developer `just build`, `just fmt`, `just lint`, `just test` and a
   first vertical `just test-rebuild-offline` fixture. Build output goes to
   ignored `.local/bin/mk`, never a source directory. Implement provider adapters
   against documented field/output/default/failure shapes without legacy maps.
3. Implement local artifacts/renderer/node interfaces, secure recovery and
   identity verification using mock transport/catalog/state readers.
4. Implement backend identity/serialization/locking contracts against fake
   endpoints/filesystems. Add provider infrastructure and bootstrap orchestration
   after interfaces can be exercised without credentials.
5. Expand `mk` and `just test-rebuild-offline` across the matrix. Implement
   exactly the [CLI](cli.md), including deliberate initialization, explicit stack
   ordering and local-only recovery. Just runs developer checks, never user
   deployment wrappers; `mk` invokes runtime tools directly, never Just.
6. Supply tool/provider dependencies from a reviewed setup step. Offline tests
   must refuse missing tools/plugins with a clear blocked status, never install,
   download, contact a cloud or quietly skip a required capability.

Paid deployment, destroy, state migration, import, lock removal and resource
replacement require separate explicit approval; none is acceptance setup.

## 2. Minimal fixture bundle

The runner constructs an isolated repository sandbox, with all files below
synthetic. It must not read the operator's actual live inputs, credentials,
native caches, SSH agent, known-hosts, state or external hypervisor socket.
Use fake clients/profiles with deliberately supplied identities; no native
process/network fallback if a mock is missing.

```text
tests/rebuild/
  fixtures/
    identities.json
    catalog.json
    node-generation.json
    connections.json
    state-reader.json
    cases.json
    cli-cases.json
.local/test-runs/rebuild/<run-id>/
  live/example-project/...
  .local/credentials/...          # only synthetic role-env cases
  .local/artifacts/...            # disposable keys/configs, not output logs
  .local/backends/...
  trace-private.jsonl             # protected only; publish redacted assertions
```

Fixture directories are 0700, private keys/state/config/trace files 0600;
public keys 0644 inside protected directories. Generate disposable test keys
using an established available implementation; never embed an operator key.
Supply fake kubeconfig credentials/secret sentinels in test memory or protected
files and independently pinned fixture public identities. Synthetic TLS/SSH
success results do not prove real handshake interoperability.

### Go CLI and subprocess fixtures

`cli-cases.json` lists command/operand/flag inputs and expected selected tuple,
operation, sanitized status/exit and exact fake-tool argument arrays. Include
help/version without context, every public command, unknown/duplicate flags,
invalid booleans, unsafe names/paths/symlinks, unsupported schema versions,
wrong stack/root and missing mandatory selectors. No parsing failure may
invoke auth, create directories or call a runtime tool.

Use tiny fake executables/clients instead of shell-evaluated command strings.
Assert command-specific environment allowlists and protected secret channels,
redaction of synthetic secret canaries in child stdout/stderr and failures,
child exit propagation, cancellation of the process tree, wait/lock release
and no forced native unlock. Run portable argument/path/cancellation unit
fixtures on each proposed supported platform; Linux amd64 is the initial
target, other platforms remain unsupported until exercised. Do not equate
cross-compiling with runtime cancellation/locking proof.

Assert operation-lock contention across whole preflight/poststep paths separately
from native state locking; no implicit init or local-backend fallback.
Interactive approval must identify tuple/operation/impact. Noninteractive
mutations fail without matching explicit approval and review fingerprint;
alter plan bytes, inputs, target/stale mode, backend or state identity to prove
review binding. Missing tools must never trigger installation or a real-client
fallback. A distribution fixture lacks Go/Just and still calls the fake runtime
tools; developer tests verify the build output path separately.
Cover CL1–CL4 against the [CLI](cli.md#4-failure-and-security-semantics).

### Identity and connection contents

`identities.json` contains fake adapter results corresponding to
[credential fixture C1](credentials.md#3-safe-manifest-fragment-and-fixtures):
Azure tenant/subscription ending `0001`/`0002`, distinct fixture execution/
observation subjects; OVH fixture account/service and separately scoped
OpenStack project; libvirt local URI and a mock socket target. Backend subjects
are separate: fixture S3 credential identifier, GitLab subject/token identifier,
and protected local-state paths. Include mismatch, expired-session, unsupported
introspection and wrong-URI variants. They are data, not real native logins.

`connections.json`:

* OVH/libvirt cluster private prefix `10.201.0.0/24`, controllers `.10` and `.11`,
  worker `.20`, optional standalone VM `.30`, usernames `operator`.
  The required HA variant adds controller `.12`; two-controller reference
  cases test ordering/pool shape, not quorum availability.
  Azure reference /28 fixtures instead use controllers `.10`, `.11`, `.12`,
  worker `.13` and standalone `.14`; all are inside `10.201.0.0/28` and avoid
  Azure-reserved `.0`–`.3`/`.15`. Single-controller mixed cases may use
  master `.10`, worker `.11`, VM `.12`. Never reuse `.20`/`.30` in that subnet.
* Jump private IP `10.200.0.4` and public SSH `203.0.113.10:22`;
  independent pinned jump and node host identities.
* API frontend `203.0.113.20:6443`, operator audience `198.51.100.0/24`,
  optional `api.example.invalid` with corresponding serving SAN.
* NAT outbound IP `203.0.113.30`, owned node-subnet ID; unrelated/jump subnet IDs
  are different. No controller/worker public NIC association.
* Mode cases `default`, `k3s`, `rke2`; experimental libvirt Talos cases are
  separately labeled and do not gate the initial rebuild.
  Core B0 bootstrap cases explicitly disable ingress/ServiceLB using documented
  toggles; optional ingress cases select/pin the reviewed Traefik artifacts.

`node-generation.json` maps canonical names to opaque fixture provider IDs,
then changes one ID for replacement tests without changing IPs. The shared
artifact trigger must detect that change where the target requires replay.

`catalog.json` contains one eligible image/flavor per valid case and explicit
missing/ineligible variants. OVH patterns/defaults and Azure/libvirt image
shapes come from their schema tables. Include mocked installer/version
responses, not live `"latest"` resolution. Do not assert upstream checksums/
supported versions that have not actually been selected and reviewed.

Concrete public catalog fragment (all IDs/digests are **synthetic mock values**,
never image authenticity evidence):

```json
{
  "azure": {
    "os_catalog": {
      "ubuntu24": {
        "os_name": "ubuntu",
        "hostname_prefix": "example",
        "default_instance_size": "Standard_D2s_v5",
        "image": {
          "publisher": "Canonical",
          "offer": "ubuntu-24_04-lts",
          "sku": "server",
          "version": "fixture-image-version"
        }
      }
    }
  },
  "ovh": {
    "os_catalog": {
      "ubuntu24": {
        "os_name": "ubuntu",
        "default_instance_size": "b2-7",
        "image": { "search_patterns": ["ubuntu", "24.04"], "id": "fixture-image-ovh" }
      }
    }
  },
  "libvirt": {
    "os_catalog": {
      "ubuntu24": {
        "os_name": "ubuntu",
        "os_version_short": 24,
        "os_version_long": "24.04",
        "os_URL": "https://images.example.invalid/ubuntu24-amd64.img",
        "sha256": "0000000000000000000000000000000000000000000000000000000000000000"
      }
    }
  }
}
```

For each provider mock an active/available Linux amd64 image matching that
entry, requested region and B0 device assumptions; flavor available=true,
quota sufficient, 2vCPU/4GiB minimum, disk40GB except libvirt role disk10GB.
Image minimum disk must fit the supplied role. Azure VM-size image/device
compatibility is true only in the positive variant; OVH image ID uniquely
matches its patterns; libvirt reader supplies the synthetic digest comparison.
Negative variants independently remove image/flavor/ownership, mismatch
architecture/device/digest, or return duplicates. DV1 supplies exact B0 fake
version responses; no missing stub may invoke a real downloader/client.

### Minimal state-reader contents

`state-reader.json` models an OpenTofu state-reader boundary, **not an
importable authoritative production state**. It has `version: 4`, fixture
lineage and serial, named root outputs, and one managed resource record:

```json
{
  "version": 4,
  "serial": 1,
  "lineage": "00000000-0000-0000-0000-000000000003",
  "outputs": {},
  "resources": [
    {
      "module": "module.ssh_keys",
      "mode": "managed",
      "type": "tls_private_key",
      "name": "global_key",
      "instances": [
        {
          "attributes": {
            "private_key_pem": "<disposable-test-key-bytes>",
            "public_key_openssh": "<matching-test-public-key>"
          }
        }
      ]
    }
  ]
}
```

Replace placeholders privately during fixture construction; raw state/key
contents must not appear in reports. Test protected byte-identical extraction,
public identity match, missing/duplicate resources, externally provided key
not in state, and mismatched lineage/expected backend authority.
No `apply`, import, state update or key generation may repair a missing
recovery key; only initial disposable fixture setup generates material.

## 3. Complete backend grid

Iterate these tuples, each with its own deployment/backend fingerprint:
`azure/clusters/example-cluster`, `azure/bastion/example-jump`,
`libvirt/clusters/example-cluster`, `ovh/clusters/example-cluster`,
`ovh/bastion/example-jump`, all under project `example-project`.
Cross each tuple with `s3`, `gitlab`, `local`: **15 cases**, not 12.

Generate version-1 backend definitions from [backend schema](backends.md):

* S3: bucket `example-state`, region `fixture-region`, endpoint
  `https://s3.example.invalid`, tuple-specific key, explicit prefix, encrypt
  and native lockfile true. Fake credentials and lock responses only.
* GitLab: base `https://gitlab.example.invalid`, project ID 123, unique logical
  state name per tuple, native workspace default. Test state names `a/b` and
  literal `a%2Fb` produce different once-encoded path segments; named workspace
  fails before init. No real token or HTTP request.
* Local: scope `projects/example-project/<provider>/<stack>/<instance>`;
  paths `.local/backends/<scope>/state/default.tfstate` and
  `.local/backends/<scope>/state/workspaces`.

Include two projects with identical instance labels and a foreign/occupied
destination. Mock concurrent writers/lock contention, interrupted migration,
stale fingerprints and missing native workspace. All five roots start fresh;
there is no old-state adoption grid. NAT stays inside cluster state.
Run [BI1–BI5](backends.md#explicit-initialization) in addition:
new versus existing is deliberate invocation, not inferred from missing state.

## 4. Capability → fixture → acceptance

Expected assertions live in the linked tables, not old test paths.

| Required capability | Cases | New-runner pass/fail gate |
|---|---|---|
| Provider input/output contracts | [B1–B7](ovh/bastion-schema.md#safe-fixtures-and-expected-results), [AZ-I1–I6](azure/inputs.md#8-safe-schema-fixture-and-rejection-expectations), [AZ-O1–O3](azure/provider.md#9-output-schema-reference), [LV1–LV6](libvirt/schema.md#6-safe-fixture-and-expected-failures), [OC1–OC7](ovh/cluster-schema.md#7-standalone-safe-fixtures) | Exact types/defaults/null/output shapes and hard rejection boundaries; warnings or accidental evaluation errors do not satisfy fail-closed requirements |
| Required baseline modes | VM-only default, K3s/RKE2 single-controller+worker and HA three-controller+worker fixtures per provider; same documented role inputs/catalog mocks | Correct count/order/names, controller1, join/artifacts and modeled quorum-safe backend removal; no unsupported Talos/GitOps requirement or claim mocks prove real HA |
| Shared render/artifacts/replacement | [SB1–SB8](bootstrap-interface.md#4-self-contained-fixtures), [SB9–SB10](bootstrap-interface.md#effective-mode-and-membership) | Exact membership/manual-bootstrap gates, bounded target readiness, safe disks/mixed transports/secret channel, retries/replacement; wrong-distribution fallback forbidden |
| Native identity and backend authority | [C1–C6](credentials.md#3-safe-manifest-fragment-and-fixtures) and all 15 backend cases | Matching native identity works without env files; mismatch/missing identity/foreign destination stops; observation never substitutes execution |
| Local recovery/no jump secrets | [R1–R7](local-recovery.md#6-offline-acceptance-fixtures) | Exact recovered key bytes, trusted identity, local 0600 kubeconfig, no lifecycle replay or secret public diagnostics/remote artifacts |
| Private/jump/API/managed outbound | [N1–N5](baseline.md#network-security-scope-and-acceptance), [AB1–AB6](azure/bastion.md#6-offline-fixtures-and-endpoint-integration), [AB7](azure/bastion.md#7-complete-target-handoff-fixture), [AE1–AE6](azure/endpoints.md#5-standalone-offline-fixtures), [AN1–AN6](azure/outbound.md#5-standalone-fixtures) | Private node NICs, explicit jump schema/handoff, approved SSH/API audiences, distinct probes/SNAT, owned subnet/boot order; no extra root/public-node fallback |
| Go CLI context/order/failure | [CL1–CL4](cli.md#4-failure-and-security-semantics) | Typed parser/context/schema/help, exact subprocess argv/environment, approval/locks/cancellation/exit/redaction and selected tuple/target/order; no account switch/full-directory sync/implicit init/backend fallback |

Use three-controller variants where a live/distribution HA proof actually
requires an odd quorum; two-controller mock topology is not such proof.
Exercise each invalid case independently so an unrelated failure cannot satisfy
the desired assertion. An expected warning test is not a passing hard-rejection
test. Reproducing insecure behavior never passes a normative target capability.

## 5. Evidence and limits

`just test-rebuild-offline` returns nonzero for required failed/blocked cases,
missing tools/contracts or unintended network/real credential access.
Publish only allowlisted case ID, assertion name, status and sanitized counts;
retain sensitive private trace only inside the protected sandbox.
Do not print raw argv/env/state/kubeconfig on assertion failure.

Record maturity separately from each layer/cell result per the
[evidence model](features-and-testing.md#feature-register-and-maturity), with
exact tool/provider/source/fixture versions. Ordinary offline
acceptance must not query cloud identities, open real backend locks, SSH to
real nodes or inspect the host's actual `.local/` material.

After independent docs-only review, separately approve provider initialization/
downloads, authenticated no-apply plans, then controlled real-tool integration
and disposable paid tests/teardown under the
[release qualification policy](features-and-testing.md#3-coverage-and-release-qualification).
The [live layer](features-and-testing.md#live-provider-end-to-end) specifies
required actual network, readiness, lifecycle and recovery observations.
Offline success does not prove upstream version compatibility, permission scope,
real packet filtering, API health, cloud migration safety or existing ownership.
No stage may silently treat missing evidence as complete rebuild readiness.

Second docs-only review remains required; development scope/progress is in the
[greenfield roadmap](../plan/phase-21-greenfield-development.md).
Dependency DV1–DV3 are specified in the
[baseline selection gate](dependencies.md#baseline-selection-gate-and-version-fixtures);
DV1 uses selected B0 expectations, not old source comments. Actual immutable
setup artifacts and runtime compatibility evidence remain separate blocked
gates; no modeled version string satisfies them.
