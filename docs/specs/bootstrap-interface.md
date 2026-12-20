# Shared cloud-init and post-bootstrap contract

Implement provider-neutral renderer/artifact modules in the new repository.
Provider adapters supply these interfaces; shared code never inspects raw
cloud resources. [Baseline](baseline.md), [credentials](credentials.md),
[recovery](local-recovery.md) and [B0](dependencies.md#selected-baseline-b0) apply.

## 1. Cloud-init renderer inputs

| Input | Type / omission |
|---|---|
| `cloud_init_selected`, `node_username`, `timezone`, `public_key` | Required nonempty validated strings |
| `cluster_token` | Required sensitive string for Kubernetes, null for default-only |
| `extra_packages` | list(string) `[]` |
| `package_upgrade_enabled` | bool false |
| `k3s`, `rke2` | Typed [common options](azure/inputs.md#6-kubernetes-options), token supplied separately |
| `ansible`, `ansible_pull_token` | Typed public pull block and nullable sensitive string |
| `nfs` | `{ client: { mounts: list(object) } }`, defaults empty mounts |
| `object_storage_credentials` | Sensitive list(object) `[]` |
| `vms` | Required map(object), node shape below |

NFS entries require `nodes: list(string)`, `server`, `export_path`,
`mount_path` strings; options defaults `"defaults,_netdev"`, read_only false.
Validate nonempty known targets, nonempty server/export, safe absolute non-root
mount paths, exact requested mount identity. Object-storage entries require
nodes:list(string) and name/bucket/region/endpoint/access_key_id/secret_access_key
strings; endpoint verified HTTPS, targets known, all credentials sensitive.
Never pass these credentials to jump renderers.

Each normalized `vms.<node-key>`:

| Field | Type / omission |
|---|---|
| `hostname`, `fqdn`, `domain`, `node_role` | Required strings; role master/worker/vm |
| `is_first_master`, `user_data_enabled` | Required booleans |
| `first_master_ip`, `current_private_ip`, `flannel_iface` | Nullable strings null |
| `extra_disks` | list of stable disk objects in §5, default `[]` |
| `k3s_tls_sans`, `rke2_tls_sans` | list(string) `[]` each |
| `cloud_init_selected` | Nullable string null; effective-mode rules below |

Validate hostnames/FQDN/address/interface/template-bound values, role ordering
and exactly one first master when masters exist. First master is canonical
master index0, not lexicographically smallest address.
OVH IPAM uses offset10/2 and reserved jump host; Azure uses resolved NIC private
addresses; libvirt uses explicit/resolved/verified DNS addresses.
Join uses first-controller **private** K3s6443/RKE29345, distinct from stable
workstation API host/SANs. No-controller default mode never indexes a controller.

`rendered` is map node-key → sensitive cloud-init text, or null when that node's
user-data is disabled. Never log/export rendered payload or render an unknown
template selector as a filesystem path.

## 2. Observable bootstrap and post-step behavior

Create local inventory/config, establish pinned-trust SSH, prove enabled
cloud-init/package completion and requested disks/NFS, then verify intended
Kubernetes unit/API/node health. Installer download and execution are separate
checked/bounded stages. K3s installer reference is the chosen release's
get.k3s.io-equivalent script; RKE2 likewise get.rke2.io-equivalent. Runtime uses
reviewed immutable artifacts, not floating website contents.
Set INSTALL_K3S_VERSION or INSTALL_RKE2_VERSION to the selected exact build.
Pass selected role/private join endpoint/token without public logging.

SAN reconciliation is a controlled lifecycle operation: one controller at a
time, reviewed restart/certificate impact and healthy API/node checks before
proceeding. It is never file recovery. Fetch from controller1 through local
verified SSH with authorized elevation, suppress content logs, validate and
atomically publish local kubeconfig0600 with the stable API endpoint.
No global kubeconfig mutation or API tunnel persisted as a server URL.
Default-only mode skips Kubernetes tasks; manual-userdata membership is not
silently treated as installed.

## 3. Artifact module, replacement and ownership

| Input | Type / omission |
|---|---|
| `env_path`, `cluster_id`, `username`, `cloud_init_selected` | Required strings; env_path is selected protected artifact directory, not an env/ tree |
| `kube_api_endpoint` | Nullable host string null, no scheme/port; full URL comes from recovery descriptor |
| `controller_ips`, `worker_ips`, `vm_ips` | Ordered list(string), required; absent roles empty |
| `ssh_connections` | Required per-alias map in §5 |
| `node_bootstrap` | Required map alias → `{ mode: string, role: string, user_data_enabled: bool }` |
| `node_generation` | Required complete map node-key → provider generation ID |
| `write_local_artifacts` | bool true; false suppresses files, never bypasses required health/security gates |

Canonical aliases/groups and descriptor shapes are in
[recovery §4](local-recovery.md#4-minimal-non-secret-connection-metadata-and-templates).
Every remote alias has exactly one bootstrap and SSH entry. Reject mismatched
roles/counts/addresses; determine membership from effective mode/role, not a
global proxy/flow boolean. No GitOps, raw command-fragment proxy or sensitive
root output channel.

Generation IDs, input/artifact paths, inventory/endpoint/trust metadata changes
invalidate applicable readiness/fetch triggers even if IPs remain unchanged.
Local artifact ownership/deletion is explicit: destroy only generated files
within that selected protected directory, never operator originals/backups or
another tuple. Recovery never replays deploy/SAN/formatting provisioners.

## 4. Self-contained fixtures

Use example-m01, FQDN example-m01.example.invalid, domain example.invalid,
role master, first-master true, user-data true, private/first-master10.201.0.10,
empty disk/SAN lists, null per-node override. Supply independent disposable
public identity, synthetic token and fake clock/clients only.

| ID | Case | Expected assertion |
|---|---|---|
| SB1 | Node plus worker .11, K3s/RKE2 | Private join6443/9345; stable API SAN, canonical ordering |
| SB2 | Unknown NFS/object target, bad mount or missing disk selector | Hard field/ownership validation failure |
| SB3 | Standalone default VM, no controllers | No cluster join/install/fetch or invalid controller lookup |
| SB4 | Cloud-init failure and unrelated active distribution separately | Nonzero; no permissive service fallback |
| SB5 | Generation changes, same IP; artifact path changes | Readiness/fetch invalidation; safe local-file ownership effects |
| SB6 | New blank disk, existing filesystem, absent/wrong/root device | Correct stable device, preserved data; absent/ambiguous/root fails, no blind formatting |
| SB7 | Private Kubernetes roles plus independently reachable VM | Per-host jump only where configured; local trust/identity on every route |
| SB8 | Public nested options + selected secret overlay; TF_VAR/public-field conflict separately | Exact option/token-byte preservation; reject conflicts; no secret diagnostics/live/jump transfer; state/plan may contain secrets |

SB9/SB10 and full mode/time/failure expectations are defined below. Fixtures
specify tests the new repository must implement; none are claimed executed.

## 5. Target adapters and data safety

### Effective mode and membership

For every provider, infra.vms is standalone nonmember. Null/empty/omitted
per-node mode resolves to default, not root K3s/RKE2; only explicit default is
supported on standalone nodes initially. Reject Kubernetes/Talos VM overrides.
Master/worker null/empty mode inherits root; nonempty override must equal root
for Kubernetes roles. Default root has no Kubernetes members.
Member means master/worker with effective K3s/RKE2, independent of user-data.
Disabled user-data emits no install/join payload; poststeps must prove an
already installed matching distribution/role or fail manual-bootstrap-required.
Only members enter K8S_CLUSTER/join/SAN/fetch/cluster-health; VMS remain separate.

### Bounded target bootstrap

Specification budgets, not live-certified timing: total monotonic deadline
3600 seconds from orchestrated node boot/readiness start through final health.
Stage ceilings: connection300, cloud-init/packages1200, disk300, private join600,
installer download/execution600, service/API600 seconds. Use lesser remaining/
stage budget; retries never extend total. No exposed timeout knobs initially.
Nested network connect timeout5/request30 seconds; up to five attempts with
10-second delay, all subprocesses/sleeps within parent deadline. Kill/reap
process groups on timeout; return nonzero sanitized stage status.
Download protected file, verify transport/integrity then execute boundedly;
never mask failed download with downstream shell success.

Default success: authenticated SSH, completed enabled cloud-init without
package/runcmd errors, requested disks/NFS verified. Kubernetes additionally
requires exact active unit: k3s/k3s-agent or rke2-server/rke2-agent by role,
TLS-authenticated API /readyz and expected Ready node/role/distribution/version.
Active unit alone is insufficient. Any package/cloud-init error fails even
with a responding API. Disabled user-data skips cloud-init wait only, never
SSH/mount/intended-installation/health proof. Standalone manual nodes need
SSH/mount proof, not fabricated cloud-init completion. No wrong-distro fallback.

SB9 per provider/root K3s and RKE2: master.10, worker.11, VM.12 (Azure /28-valid)
plus disabled-userdata worker. Assert standalone default/no membership or
Kubernetes poststeps, enabled/manual worker membership, override rejection.
SB10 fake clock/subprocess/cloud-init/systemd/API: positive default/K3s/RKE2/
manual cases, stalled connect/download/install/join/service/API, failed download
with shell exit0, failed packages/cloud-init plus unrelated active unit,
intended active unit but failing TLS/API/Ready. Assert deadlines/cancellation/
nonzero without real sleeps or fallback.

### Stable disk interface

Each disk requires mount_path/filesystem strings and exactly one nonempty
device_path or wwn string; label is optional/null. Legacy-style WWN is simply
a supported device selector resolving `/dev/disk/by-id/wwn-<wwn>`, not an
old-repository dependency. device_path must be a validated stable absolute path,
never guessed /dev/sdX order. Reject conflicts, duplicate devices/mounts,
root devices, unverified ownership and unsafe filesystem/label values.
libvirt supplies verified unique WWN mappings. Azure allocates/attaches real
managed disks at selected LUN; SCSI fixture path `/dev/disk/azure/scsi1/lun0`.
Unsupported image/NVMe adapters fail, not synthesize WWNs from LUNs.
OVH initial block extra disks are unsupported and reject nonempty requests.

Initialize only positively identified new blank volumes. Preserve/mount
matching existing filesystems; unknown signatures/ownership/filesystem
conflicts block pending explicit destructive approval. Missing state is not
proof a volume is blank. Wait at most300 seconds, fake-clock tested; missing
device is error, never successful skip/alternate disk. Verify persistent mount
and expected server/export/options after retries. No real formatting/mounting
is part of offline fixtures.
Explicit tokens use only [deployment secrets](credentials.md#4-deployment-secret-channel).
Generate default token once, retain bytes; recovery never rotates it.

### Per-host SSH and replacement interface

ssh_connections is map inventory alias →
`{ address: string, username: string, identity_file: string,
known_hosts_file: string, jump?: object = null }`.
Non-null jump requires host/username/identity_file/known_hosts_file strings and
integer port1–65535. Validated local paths/metadata only, not key bytes or shell
common-args. Address matches that alias's inventory address.
Render host-specific SSH config, strict known-hosts/IdentitiesOnly and no agent
forwarding on both hops. No global proxy captures standalone VM traffic.
Resolve inventory/identity paths from selected artifact directory; playbooks/
roles from repository-owned source, not a fixed count of ../ segments.
Local fetch never updates global kubeconfig. Complete generation maps drive
replacement invalidation, not silent credential regeneration.
