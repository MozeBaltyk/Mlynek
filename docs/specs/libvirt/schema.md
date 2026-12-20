# libvirt cluster input/output contract

Implement these types and validation in the new libvirt root.
[Provider](provider.md), [common Kubernetes/pull options](../azure/inputs.md#6-kubernetes-options),
[credentials](../credentials.md) and [bootstrap](../bootstrap-interface.md) apply.
No GitOps fields or old source files are required.

## 1. Inputs and null/default rules

Required objects/fields reject null; supplied roots do not merge missing
required children from root defaults. Nested optional non-null defaults apply
to omission/null; explicitly nullable fields below default null.
Reject unknown/duplicate fields. Validate counts/sizes/ports as integers.

| Root input | Type / omission |
|---|---|
| `os_catalog` | Required map(object), below |
| `os` | `{ selected: string }`, default `{ selected = "ubuntu24" }` |
| `infra_provider` | string `"libvirt"`; fixed assertion |
| `cluster` | Required object, §2 |
| `infra` | Object, defaults masters1/workers0/VMs0; CPU2/disk10GB/RAM4GB |
| `network` | Required object, §3 |
| `libvirt` | Object, default `{ remote = false, user = "root", host = "localhost" }` |
| `extra_packages` | list(string) `[]` |
| `k3s`, `rke2` | Objects `{}`, exact common options/defaults/validation |
| `talos` | Object `{}`, optional experiment only |
| `ansible` | Object `{}`, [pull schema](../azure/inputs.md#7-ansible-pull-and-secret-override) |
| `ansible_pull_token` | Nullable sensitive string null; protected runtime channel only |

Each catalog entry requires `os_name: string`, `os_version_short: number`,
`os_version_long: string`, `os_URL: string` and `sha256: string`.
Use an immutable reviewed image URL/path and publisher-verified digest in setup,
not a mutable release alias. `ubuntu24` selects B0 Ubuntu 24.04 LTS amd64;
unknown selected key/image/device compatibility fails before allocation.
Talos image/versions are optional separately verified experimental inputs.

## 2. Cluster, compute and storage

| cluster field | Type / supplied-object rule |
|---|---|
| `id`, `domain`, `timezone`, `username` | Required strings |
| `cloud_init_selected` | Required string default/k3s/rke2; talos only in explicit experiment |
| `factory_root_path` | Required absolute host storage path, not shell code |
| `node_name_format` | string `"role"`; role/serial |
| `package_upgrade_enabled` | bool true |

Validate ID/domain/login/timezone as [Azure identity syntax](../azure/inputs.md#3-cluster-identity-and-bootstrap-mode).
Pool path `<factory_root_path>/<cluster.id>/pool` must lie in approved writable
host storage. Serial names `<id>-node01` sequence controllers/workers/VMs;
role names `<id>-m01`, `-w01`, `-v01` use per-role numbering.
Serial successor names can change with preceding-role counts: plans must show
that replacement risk. FQDN appends `<id>.<domain>`.

Supplying infra requires masters/workers objects; vms optional count0.
Each supplied role requires numeric `count`, `cpu`, `disk_size`, `memory_gb`;
CPU/RAM/disk positive, count ≥0, all integral. Workers require masters.
RAM converts to MB with ×1024.

| Optional role field | Type / default |
|---|---|
| `user_data_enabled` | bool true |
| `mac_addresses`, `ip_addresses` | list(string) `[]`, role index mapping |
| `extra_disks` | list(object) `[]`, every role including vms |
| `nfs_mounts` | list(object) `[]`, every role |

Disk and NFS element types/validators match
[Azure §4](../azure/inputs.md#4-per-role-compute-disks-and-nfs).
Create/attach every requested disk; use a unique stable WWN per node/disk,
persisted with the allocation. A permissible deterministic formula is
`format("0x5%015x", numeric_node_suffix * 100 + zero_based_disk_index)`,
only if collision/range checks pass across **all** role names; never silently
reuse a generated identity. Device mapping must match guest by-id identity.
Preserve reused data per shared disk contract.
MAC regex `^([0-9A-Fa-f]{2}:){5}[0-9A-Fa-f]{2}$`; no duplicate MAC/IP across
roles. Static addresses require full role-list coverage, valid usable subnet
membership and no gateway collision. DHCP permits absent lists; supplied
addresses still validate. Standalone/default membership and manual user-data
follow SB9, not root-mode inheritance.

## 3. Network and hypervisor

| network field | Type / default |
|---|---|
| `cidr`, `bridge_name`, `gateway` | Nullable strings null |
| `ip_type` | Required dhcp/static |
| `mode` | Required nat/route/bridge |
| `extra_dns` | list(string), default `["8.8.8.8", "8.8.4.4"]` |

nat/route require valid private IPv4 CIDR; bridge requires an approved existing
host bridge. Static always requires CIDR; bridge+static requires usable
in-subnet gateway. Validate DNS IPv4/IPv6 addresses, not shell fragments.
nat/route gateway is cidrhost(cidr,1), prepended to extra DNS; bridge uses
configured gateway/DNS. Managed network ownership differs from supplied bridge;
never destroy the external bridge. Routes/firewalls protect administrative access.

`libvirt` supplied object requires `remote: bool`, `user: string`,
`host: string`; integer `port: number = 22`, nullable `keyfile: string = null`.
URI is local `qemu:///system` or remote
`qemu+ssh://<user>@<host>:<port>/system` with selected validated local keyfile.
Require strict remote host trust, expected URI/socket, no no_verify flag.
No credentials embedded in URI, ambient remote-to-local or privileged fallback.

## 4. Experimental Talos inputs

Optional `talos` fields: `version: string`, `kubernetes_version: nullable string`,
`cni: nullable string` (flannel/none), `schematic_id: string`,
`allow_scheduling_on_control_planes: nullable bool`,
`config_patches`, `controlplane_config_patches`, `worker_config_patches` each
list(string) `[]`. version/schematic require explicit reviewed values if used;
no unsupported automatic defaults. Install disk `/dev/vda` is permitted only
when verified for that image/device. API credentials/config stay local.
No SSH/token generation or baseline gate is introduced by this experiment.

## 5. Root outputs

| Output | Shape / meaning |
|---|---|
| `cluster_nodes` | Object below |
| `kubeconfig_command` | Non-secret local-use hint for intended K3s/RKE2 controller, otherwise empty string |

`cluster_nodes` has ordered lists controller_ips/worker_ips/vm_ips, aliases
masters/workers, and private_ips `{ controllers, workers, vms, all }`.
All lists retain role/index order; all concatenates controllers/workers/VMs.
`public_ips` is an alias of selected reachable endpoints, not Internet exposure.
Preferred endpoint is explicit IP, else verified runtime guest IP, else verified
FQDN. Reject ambiguous/unreachable/wrong-network fallback values.
`ssh_first_master` is null without a controller/Talos, otherwise a strict
local-config SSH hint. No GitOps/secret outputs. Kubeconfig is fetched locally
after intended-installation proof, including manual-userdata cases.

## 6. Safe fixture and expected failures

```hcl
cluster = {
  id = "example-cluster"
  domain = "example.invalid"
  timezone = "Etc/UTC"
  username = "operator"
  factory_root_path = "/srv"
  cloud_init_selected = "k3s"
  node_name_format = "role"
}
infra = {
  masters = { count = 1, cpu = 2, disk_size = 10, memory_gb = 4 }
  workers = { count = 1, cpu = 2, disk_size = 10, memory_gb = 4 }
}
network = { cidr = "10.10.0.0/24", ip_type = "dhcp", mode = "nat" }
```

Supply synthetic immutable ubuntu24 catalog and independently pinned fixture
host identities; no external socket/image access.

| ID | Fixture / mock | Assertion |
|---|---|---|
| LV1 | Above; runtime .10/.11 in 10.10.0.0/24 | Defaults, gateway .1, role names, ordered output endpoints; no inferred Internet exposure |
| LV2 | Invalid mode/MAC, duplicate/static out-of-subnet IP, bad counts, workers without masters | Hard validation failure |
| LV3 | bridge+static missing gateway/CIDR; short static lists | Hard field/topology failure |
| LV4 | Missing role CPU/RAM, unsafe NFS/disk, invalid common option | Hard validation failure; standalone extra disk supported |
| LV5 | Static .20 differs from runtime address; absent earlier endpoint variants | Explicit wins, then verified runtime/DNS; ambiguity fails |
| LV6 | Optional Talos plus excluded GitOps selectors | Talos isolated/non-gating; GitOps input/output rejected |
