# New-development dependency manifest

Required constraints and specification-selected B0 targets for the new build.
[Baseline](baseline.md) fixes scope; the
[greenfield roadmap](../plan/phase-21-greenfield-development.md) orders work.
Create reviewed locks/checksums within these constraints; do not copy old lock
files or infer runtime compatibility from a version selection.
Provider downloads are separately approved setup, not offline tests.
The [shared test strategy](features-and-testing.md#2-test-layers) distinguishes
network-free validation with provisioned plugins from real-tool integration
and separately approved live qualification; version selection is not evidence.

## Tools and providers

OpenTofu: `>= 1.10.0, < 2.0.0`. Just: `>= 1.0.0` per the repository contract.
Do not silently substitute Terraform for OpenTofu backend/locking acceptance.
The public runtime interface is the Go `mk` binary; Just is developer-only.
There is no initial Terragrunt dependency.

### CLI build and distribution

Proposed builder floor: Go `>=1.26,<2`, with the exact maintained patch and
toolchain checksum frozen during approved setup. This is a new build target,
not an existing repository constraint, installed inventory or certified range.
Verify maintenance status when setup occurs rather than freezing an unsupported
patch indefinitely. Prefer standard-library command parsing, JSON, process
control and tests; no command-parser dependency is selected initially.
Any later Go module dependency requires review and committed go.mod/go.sum.

Source entry point is `cmd/mk/main.go`, shared orchestration is in small
`internal/` packages, and proposed `just build` writes `.local/bin/mk`.
The development recipe uses Go build tooling; no source file is the binary.
Operator examples assume an approved compatible binary in PATH (or an
operator-selected PATH containing `.local/bin`), not a preinstalled command.
Distribution needs supported target platform/architecture, version/schema
reporting and reviewed artifact verification. It does not need a Go runtime
or Just. Initial operator platform target is Linux amd64; other platforms need
subprocess/lock/path acceptance before support is claimed.

| Scope | Provider source | Declared constraint |
|---|---|---|
| Azure cluster + bastion | `hashicorp/azurerm` | `4.40.0` |
| libvirt root | `dmacvicar/libvirt` | `~> 0.8.0` |
| Optional libvirt Talos experiment | `siderolabs/talos` | `~> 0.11.0` |
| OVH cluster + bastion | `ovh/ovh` | `~> 2.18.0` |
| OVH cluster + bastion | `terraform-provider-openstack/openstack` | `~> 3.4.0` |
| OVH cluster | `hashicorp/time` | `~> 0.14.0` |
| OVH cluster + bastion | `hashicorp/http` | `~> 3.6.0` |
| Roots consuming token/key module | `hashicorp/random` | `~> 3.5` |
| Shared SSH keys; OVH cluster | `hashicorp/tls` | `~> 4.3.0` |
| Shared SSH keys + Ansible artifacts; OVH cluster | `hashicorp/local` | `~> 2.9.0` |
| Shared SSH keys + Ansible artifacts; OVH cluster | `hashicorp/null` | `~> 3.3.0` |
| Shared Talos module | `hashicorp/local` | `~> 2.0` (intersects other constraints in the consuming root) |

Child-module dependencies participate in root resolution even if absent from
the root's explicit list. `~> 3.5` admits later 3.x releases; `~> 2.18.0`
admits later 2.18.x releases, not 2.19.
Talos provider is needed only if implementing that optional experiment;
it never gates the initial [mode baseline](baseline.md#initial-rebuild-capability-boundary).
Declare dependencies actually used by each new root/shared module explicitly.
Do not install random/client-key generation tooling on the forwarding-only jump.
Caller-IP discovery/its HTTP data source is not part of this design.

## Operator prerequisites

| Area | Required capability / service | Version boundary |
|---|---|---|
| Local orchestration | Compatible `mk` binary, writable protected deployment storage, OpenTofu and OpenSSH client | B0 selections/bounds below; binary/schema compatibility and package revisions verified during setup |
| Source development only | Go builder, Just and developer recipe shell/utilities | Proposed Go floor above; developer utility bounds below; no host installation by the CLI |
| Cluster post-provisioning | Ansible / ansible-playbook; Python on operator and SSH-managed guests | Selected test targets below; compatibility not certified |
| OVH day-2 convergence | Go typed output parsing within `mk` | No runtime jq/shell pipeline dependency; jq remains optional developer/legacy tooling |
| Kubernetes observation | kubectl and explicitly selected kubeconfig | B0 kubectl same minor as API; respect version skew policy |
| OVH infrastructure | OVH Public Cloud API and OpenStack API auth for the same project; regional quota, eligible images/flavors, `Ext-Net`; cluster network exists before bastion attachment | OVH cluster gateway/FIP/LB rights needed in addition to compute/network |
| Azure infrastructure | Azure subscription, verified project-bound native identity, resource/network quota | Provider version above; identity policy approved, adapters/evidence pending |
| Azure target private-node outbound | Cluster-owned Standard NAT Gateway/static outbound public IP and owned-subnet associations; quota/permissions and added costs | AzureRM 4.40.0 supports required resources; complete before boot. No external gateway/air-gap prerequisite or sixth root |
| libvirt infrastructure | Reachable authenticated libvirt URI/socket/SSH, writable configured storage pool and usable network/image | Selected libvirt 12.10.0 / QEMU 11.1.4 test target, not a certified range |
| State backend | Explicit S3-compatible service, GitLab managed state HTTP endpoint, or protected local filesystem | Per-backend locking/auth/recovery/local limits follow [backend spec](backends.md) |

Required tools must be supplied by the operator;
documentation work does not install or change the host.

## Guest bootstrap and upstream availability

Shared cloud-init requires guest package repositories, DNS,
time and outbound connectivity before bootstrap can finish. Default/K3s/RKE2
templates use `curl`; Kubernetes installers fetch upstream scripts/artifacts.
K3s uses `https://get.k3s.io`, RKE2 `https://get.rke2.io`.
[Bootstrap](bootstrap-interface.md) fixes bounded stages/total deadlines and
intended health/failure proof. Use immutable reviewed installer artifacts, never
floating curl-to-shell. Optional ansible-pull uses the pinned B0 interpreter/
dependency environment and reviewed repository/revision/playbook; no embedded
URL credentials or unverified installer is allowed.
The [managed Azure outbound contract](azure/outbound.md) supplies the standard
network path; package/registry availability, trust and content pins remain
separate prerequisites, not capabilities conferred by NAT.

The [blank-root acceptance plan](rebuild-acceptance.md) separates dependency
setup from its new network-free recipe. Missing operator tools/plugins must
block with a clear message, not install packages or silently skip tests.

Complete verified transitive download artifacts, OS package revisions, image
checksums and optional Talos image-factory manifests remain unfilled. B0 below
selects required Kubernetes test-target releases, not compatibility evidence. Floating values
such as `"latest"` do not define reproducible fixture versions. Offline fixtures
must substitute local catalog/download responses; live downloads require a
separate reviewed setup step.

## Baseline selection gate and version fixtures

Maintained baseline selection is approved, including tool/guest/Kubernetes minor
changes while retaining the provider constraints above. B0 is a **specification
test target**, not live compatibility/security certification or permission to
upgrade an environment. Exact setup artifacts/digests still require verification.

Authoritative selection inputs:

* [Ansible maintenance/Python matrix](https://docs.ansible.com/ansible-core/devel/reference_appendices/release_and_maintenance.html):
  select maintained core/community releases with their supported controller
   and guest Python versions.
* [Kubernetes skew policy](https://kubernetes.io/releases/version-skew-policy/):
  kubectl within one minor of every API server; use the same minor initially.
  Upstream supported branches alone do not prove a K3s/RKE2 distribution build.
* [RKE2 requirements](https://docs.rke2.io/install/requirements): selected guest
  must support systemd, required kernel/network functions and release-specific
  CNI; current upstream guidance changes default ingress for newer versions.
  Therefore an accepted option selector is not version compatibility certification.

### Selected baseline B0

These are **specification-selected test targets**, pending second docs-only
review and later implementation/compatibility evidence. They are not minimum
secure versions forever, an installed inventory or a deployed-upgrade request.
All three cluster providers must exercise default, K3s and RKE2 on this set;
both jump providers exercise default/SSH only. Talos remains non-gating.

| Component | Selected B0 test target |
|---|---|
| OpenTofu / Just | 1.13.12 / 1.60.0 |
| Go builder only | Proposed floor 1.26; maintained exact patch/checksum pending approved setup, not runtime-certified |
| Automation | Ansible 15.1.0, ansible-core 2.22.1 |
| Python | Controller 3.13.18; SSH-managed guest 3.12.16; optional guest ansible-pull requires its own Python 3.13.18 environment |
| jq / OpenSSH client and jump server | 1.8.2 / 10.6p2 |
| libvirt host / QEMU | 12.10.0 / 11.1.4, Linux amd64 with KVM |
| Guest OS / cloud-init | Ubuntu 24.04 LTS amd64, security-maintained image, cloud-init 26.2.1; record exact image/kernel/package revisions in the setup manifest |
| K3s / Kubernetes / kubectl | v1.37.4+k3s1 / v1.37.4 / v1.37.4 |
| RKE2 / Kubernetes / kubectl | v1.37.4+rke2r1 / v1.37.4 / v1.37.4 |
| Shared packaged runtime | containerd v2.3.8-k3s1, runc v1.6.0, etcd v3.7.4-k3s1, as bundled by the chosen distribution |
| Baseline CNI / ingress | K3s Flannel v0.28.11; RKE2 Canal (Flannel v0.28.11, Calico v3.33.1); explicitly disabled ingress in core bootstrap fixture, optional Traefik v3.8.1 fixture |

B0 provider selections within the unchanged constraints:
`hashicorp/azurerm = 4.40.0`, `dmacvicar/libvirt = 0.8.3`,
`ovh/ovh = 2.18.0`, `terraform-provider-openstack/openstack = 3.4.0`,
`hashicorp/time = 0.14.2`, `hashicorp/http = 3.6.3`,
`hashicorp/random = 3.9.1`, `hashicorp/tls = 4.3.0`,
`hashicorp/local = 2.9.1`, `hashicorp/null = 3.3.2`.
Optional libvirt Talos provider selects
`siderolabs/talos = 0.11.0`, without adding a deployment gate.
Selections were checked against public
[OpenTofu registry metadata](https://registry.opentofu.org/), not downloaded
or executed. Security/advisory review and actual lock checksums remain required;
retaining a constraint is not proof that every selected provider is safe.
Azure explicitly constrains HTTP if genuinely used; no implicit floating provider.

Developer recipe shell utilities: Bash `>=5.2,<6`, GNU coreutils `>=9.4,<10` including
timeout, plus util-linux flock `>=2.39,<3`; exact vendor security-patched package
revisions must be frozen during setup. These bounds specify needed tooling,
not universal compatibility/security guarantees for every admitted build.
These are not mandatory `mk` runtime dependencies: Go owns process cancellation,
operation locks and typed parsing rather than shell timeout/flock/jq pipelines.
Ansible's selected core supports controller Python 3.13 and guest Python 3.12.
Do not install Ansible 15 into the guest's Python 3.12; the optional pull adapter
must use its separately pinned interpreter/environment and dependency lock.

Selection evidence (release metadata/docs only, not binary execution):
[OpenTofu](https://github.com/opentofu/opentofu/releases/tag/v1.13.12),
[Just](https://github.com/casey/just/releases/tag/1.60.0),
[Ansible](https://pypi.org/project/ansible/15.1.0/),
[core](https://pypi.org/project/ansible-core/2.22.1/),
[controller Python](https://github.com/python/cpython/releases/tag/v3.13.18),
[guest Python](https://github.com/python/cpython/releases/tag/v3.12.16),
[jq](https://github.com/jqlang/jq/releases/tag/jq-1.8.2),
[OpenSSH](https://www.openssh.com/releasenotes.html),
[libvirt](https://libvirt.org/news.html), [QEMU](https://www.qemu.org/download/),
[cloud-init](https://github.com/canonical/cloud-init/releases/tag/26.2.1),
[K3s packaged components](https://github.com/k3s-io/k3s/releases/tag/v1.37.4%2Bk3s1),
[RKE2 packaged components](https://github.com/rancher/rke2/releases/tag/v1.37.4%2Brke2r1).
Release tags are references to verify, not substitutes for trusted immutable
digests. Future security advisories require a reviewed B0 revision, not floating
latest resolution. An upstream release's existence does not certify our adapters.

Use the selected Linux amd64/systemd/cloud-init guest family across
the required default/K3s/RKE2 cases; require Python and SSH available for
post-steps, 2 vCPU/4 GiB minimum for RKE2 and SSD-backed controller storage.
Azure SCSI fixtures require the documented stable LUN path; reject NVMe or
unsupported image/device combinations until their adapter is specified.
libvirt fixtures require KVM-capable host, explicit libvirt/QEMU and guest image
versions, virtio NIC/disk and tested stable WWN identity. OVH requires an exact
eligible regional image ID and flavor, not only an Ubuntu name pattern.
These are B0 image/device assumptions. A marketplace image may not contain
these exact package/interpreter versions: setup must supply a reviewed image
or explicit bounded preparation, never pretend a raw Ubuntu label proves it.
Resolve Azure's exact publisher/offer/SKU/version plus image resource identity,
OVH regional image UUID, and libvirt immutable qcow2 image reference/digest in
the setup manifest. These deployment-specific IDs cannot be fabricated from
generic docs. Missing image/digest evidence blocks live use, not offline mocks.

DV1's fake version adapter returns an object with `tools` (mk build/schema
versions, OpenTofu, OpenSSH, Ansible/core, controller Python, guest Python),
`builder` (Go selected supported version; Just/Bash/developer utilities),
`hypervisor` (libvirt, QEMU), `providers` (exact versions from locked source
constraints), `guest` (architecture, OS version, image ID, kernel, cloud-init,
device_adapter) and `modes` (default, exact K3s build, exact RKE2 build,
kubectl, CNI/ingress/container-image versions). Freeze B0 in catalog.json;
fake CLI strings must match it exactly. Concrete fake output fragments are
`OpenTofu v1.13.12`, `just 1.60.0`, `ansible [core 2.22.1]`,
`Python 3.13.18` (controller), `Python 3.12.16` (guest),
`virsh 12.10.0`, `QEMU emulator version 11.1.4`,
`k3s version v1.37.4+k3s1`, `rke2 version v1.37.4+rke2r1`.
These modeled outputs test parsing, not real installed tool output.
The Go builder fixture uses a synthetic supported version at the proposed floor;
missing/older builders block build tests only. A binary-distribution fixture
has no Go/Just/Bash/jq available and must still reach stubbed runtime tools.
Missing OpenTofu/SSH/Ansible for a command that needs them blocks clearly;
`mk context`, help and version must not demand unrelated tools.
Provider fixtures use the exact B0 selections satisfying the unchanged constraint
table and child-module intersection, freeze mock lock records and reject an
absent/incompatible lock; actual provider binaries/checksums require setup
verification. No synthetic string is evidence a release exists.
DV2 substitutes unsupported Python/skew/image/device or missing versions:
reject before bootstrap, no latest/distro fallback.
DV3 models a missing or mismatching artifact digest: block before execution.
Installer scripts, binaries, OCI images and guest images require immutable
source references plus publisher-verified digest/signature recorded during
separately approved setup; never invent checksums here. Offline synthetic
digest labels test equality/rejection only, not publisher authenticity.
DV1's offline version expectations are now selected, but no fixture was run.
The full-runtime baseline stays **blocked** until the immutable setup manifest
and compatibility evidence exist; neither missing evidence nor second review
may be skipped.

The new runner's setup manifest is separate from credentials/backend.json:
for each artifact record require `kind`, `source`, `version`, `architecture`,
`sha256` (or OCI digest), `publisher_proof` and `local_path`, plus cloud
`image_id`/region where applicable. Record tool/package dependency locks and
kernel/package revisions alongside image records. Required artifacts include
the chosen guest image, provider plugins, automation wheel/collection locks,
tag-specific installer script and distribution binary/runtime/image bundles:
K3s `k3s`, `k3s-airgap-images-amd64.tar.zst`, `k3s-images.txt`;
RKE2 `rke2.linux-amd64.tar.gz`, core/Canal image bundles and their image lists
from the selected release. Optional ingress adds its own image/chart records.
Use release-specific published checksums/signatures and verify the actual
files in approved setup; a URL/version or metadata-reported digest alone is
not proof that downloaded bytes were verified. Fake fixture digests/paths are
explicitly synthetic and never approved for live execution.
