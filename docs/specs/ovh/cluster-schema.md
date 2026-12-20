# OVH cluster input/output contract

Normative types for new `providers/ovh/clusters/`.
[Provider](provider.md), [jump](bastion-split.md), [credentials](../credentials.md)
and [backends](../backends.md) complete the contract. Talos is planned/non-gating;
GitOps and old deployment adoption are excluded.

## 1. Root inputs and null behavior

Required roots/children reject null. Supplied root objects do not merge missing
required children from root defaults; optional non-null defaults apply to null/
omission. Reject unknown/duplicate fields before any invocation; warnings alone
are not enforcement. Authentication uses verified native OVH/OpenStack bindings,
not provider credential tfvars.

| Root input | Type / default |
|---|---|
| `infra_provider` | string `"ovh"`; fixed assertion |
| `project` | Required safe string matching selected tuple |
| `os_catalog` | Required reviewed map(object), §2 |
| `os` | `{ selected: string }`, default `{ selected = "ubuntu24" }` |
| `cluster` | Required object, §2 |
| `infra` | Object, defaults masters1/workers0/VMs0 |
| `storage` | Typed object, default empty NFS/Object-storage maps, §5 |
| `network` | Required object, §4 |
| `bastion` | Nullable `{ public_ip: string }`, null; required for Kubernetes, valid explicit IPv4 |
| `extra_packages` | list(string) `[]` |
| `k3s`, `rke2` | Objects `{}`, exact [common options](../azure/inputs.md#6-kubernetes-options) |
| `ansible` | Object `{}`, exact [pull schema](../azure/inputs.md#7-ansible-pull-and-secret-override) |
| `ansible_pull_token` | Nullable sensitive string null; protected runtime channel only |

project regex `^[A-Za-z0-9._-]+$`, excluding "."/"..".
Cloud service name and OpenStack project are independently verified through
identity.json, never inferred from project display-name equality.
All count/size/VLAN/port fields are integral; root objects cannot be arbitrary
untyped storage structures.

## 2. Image catalog and identity

Each `os_catalog.<key>` requires `os_name: string`,
`image: { search_patterns: list(string), id: string }`,
`default_instance_size: string`.
ubuntu24 uses Ubuntu 24.04 LTS amd64/B0, suggested b2-7; explicit role flavor
defaults below win. Exact regional image ID is mandatory for execution;
patterns are assertions/catalog filters, not mutable first-result selection.
Require active eligible image matching patterns, reject GPU/baremetal/unsupported
UEFI variants, missing/incompatible image/flavor or unknown selected key.

| cluster field | Type / supplied-object rule |
|---|---|
| `id`, `domain`, `timezone`, `region`, `username` | Required strings |
| `cloud_init_selected` | Required default/k3s/rke2 |
| `node_name_format` | string `"role"`; role/serial |
| `package_upgrade_enabled` | bool true |

ID alphanumeric-ended DNS label ≤55 characters; domain valid labels ≤63,
total ≤253; username `^[a-z_][a-z0-9_-]{0,31}$`.
Timezone syntax `^[A-Za-z0-9_+.-]+(?:/[A-Za-z0-9_+.-]+)?$` plus image existence.
Region must offer selected resources. Serial `<id>-node01` sequence shares
controllers/workers/VMs; role `<id>-m01`, `-w01`, `-v01` separates counts.
Plans must expose serial renaming risk; FQDN appends `<id>.<domain>`.

## 3. Compute and attachment inputs

Supplied infra requires masters/workers objects; vms optional count0.

| Role field | Type / default |
|---|---|
| `count` | Required number within supplied role, integer ≥0 |
| `instance_size` | string `"b2-7"` |
| `user_data_enabled` | bool true |
| `nfs`, `object_storage` | list(string) `[]`, attachment keys |
| `disk_size` | Masters/workers number40, only 40 supported |
| `extra_disks` | Masters/workers list `[]`, must be empty |

Declared extra-disk element shape is size_gb:number, mount_path/label:string,
filesystem:string default ext4, but nonempty requests fail: no initial OVH
block-attachment capability. Standalone root disk follows flavor/image and
has no disk override. Workers require masters. Every attachment key must exist;
duplicate keys fail. Effective membership/manual-userdata rules are shared
[SB9](../bootstrap-interface.md#effective-mode-and-membership).

## 4. Network and topology

| network field | Type / default |
|---|---|
| `private` | Required object with required `cidr: string`, optional integer `vlan_id = 0` |
| `kube_api` | object `{}` |
| `kube_api.endpoint` | string `"lb_ip"`; lb_ip/dns |
| `kube_api.ingress_cidrs` | list(string) `[]`, nonempty for Kubernetes |
| `kube_api.dns` | Nullable `{ name: string }`, null |
| `kube_api.load_balancer` | object `{}` |
| `load_balancer.enabled` | bool false; must true for Kubernetes |
| `load_balancer.flavor` | string `"small"`; small/medium/large/xl |
| `load_balancer.gateway_model` | string `"s"`; s/m/l/xl/2xl, uppercase for API |
| `load_balancer.ingress_http_port`, `ingress_https_port` | Integer 80/443, range 1–65535 |
| `load_balancer.ingress_cidrs` | Nullable list(string) null; defaults to explicit API CIDRs |

All load_balancer fields are inside kube_api. Private CIDR is IPv4/private,
prefix ≤30, VLAN integer 0–4000. Capacity must fit nodes/gateway/reserved jump:
[IPAM formula](bastion-schema.md#address-and-output-shapes).
All API/workload ingress CIDRs are valid explicit IPv4, no world-open admin
source or discovered caller addition. DNS endpoint requires valid nonempty
operator-managed DNS name and enabled LB. Kubernetes requires controllers,
explicit bastion, LB/gateway and valid audience before resource creation.
Private node ports cannot claim gateway/jump IP. Every public-attached
standalone VM must resolve a public IPv4; do not silently compact missing nodes
out of inventory. Per-host routing keeps standalone VMs off unrelated jump lists.
All conditions are hard validation/precondition gates, not warning-only checks.

## 5. Managed storage fields

`storage` is an object containing optional NFS and `"Object-storage"` maps,
each default `{}`. Unknown fields/types fail. Optional non-null defaults apply
to omission/null; explicitly nullable fields below default null.

| NFS entry field | Type / default |
|---|---|
| `name`, `size` | Required nonempty string, positive integer GB |
| `type` | string `"STANDARD_1AZ"`, only supported type |
| `description` | Nullable string null |
| `network_id`, `subnet_id` | Nullable strings null; selected cluster network/subnet |
| `mount_path` | string `"/mnt/<logical-key>"` |
| `options` | string `"defaults,_netdev"` |
| `read_only` | bool false |
| `allowed_cidr` | string, cluster private CIDR |

Validate explicit network/subnet parent/ownership/region and authorization,
safe absolute non-root mount path and allowed private CIDR.
Create NFS share-network/share/ACL per key; read_only maps to READ_ONLY or
READ_WRITE. Require a unique preferred usable export, otherwise one unambiguous
available export; split server/export, reject absent/invalid/ambiguous values,
never skip a requested attachment successfully.

| Bucket entry field | Type / default |
|---|---|
| `name`, `region` | Required nonempty strings |
| `versioning` | string `"disabled"`; enabled/disabled/suspended |
| `tags` | map(string) `{}` |
| `object_lock` | Nullable object null |
| `object_lock.status` | Required string `"enabled"` when object supplied |
| `object_lock.rule` | Nullable `{ mode: string, period: number }`, null |
| `encryption` | Nullable `{ sse_algorithm: string = "AES256" }`, null |

Bucket names unique and S3-valid; supported regional prefixes GRA/SBG/BHS.
Encryption selector only AES256. Lock rule mode GOVERNANCE/COMPLIANCE,
period positive integer retention days, encoded by provider adapter to its
required representation; object lock requires enabled versioning and verified
regional support. Reject unsupported API capability, never downgrade retention.
Create bucket-scoped credentials only for attached roles and inject only onto
selected nodes. State/user-data may contain secrets; local stores/readers stay
protected. Jump receives no storage credentials.

## 6. Root outputs

| Output | Shape / meaning |
|---|---|
| `first_master_name` | First controller name or empty string |
| `cluster_nodes` | Ordered string lists controller_ips/worker_ips/vm_ips; ssh_first_master strict local-config hint/null |
| `kube_api_load_balancer` | Null if disabled, else `{ floating_ip: string, flavor: string, pool_members: list(string) }`, members `"name (private-ip:6443)"` |
| `storage` | Non-secret NFS/bucket/user metadata below |
| `kubeconfig_command` | Local-use non-secret hint for intended K3s/RKE2 controller, otherwise empty |

Kubernetes controller/worker addresses are private; default-only role endpoints
and standalone public endpoints reflect their explicit protected transport.
Inventory uses the same endpoints as role outputs, never conflicting global
ProxyCommand routing. Disabled user-data retains intended membership/proof gates.
NFS metadata: id/name/resource_status/share_network_id/server/export_path/mount_path
strings (unresolved values may be unknown before provisioning).
Bucket metadata: name/region/virtual_host/versioning.
User metadata: username and bucket-key list only, no access/secret keys.
Never dump state or raw outputs for credential recovery.

## 7. Standalone safe fixtures

Supply project example-project, explicit synthetic ubuntu24 image catalog,
cluster `{ id = "example-cluster", domain = "example.invalid",
timezone = "Etc/UTC", region = "GRA9", username = "operator",
cloud_init_selected = "k3s", node_name_format = "role" }`;
infra masters/workers count1 each, bastion public_ip203.0.113.10,
network private CIDR10.0.30.0/24 VLAN30, API ingress198.51.100.0/24,
load_balancer.enabled=true. All cloud/auth results are fake.

| ID | Case | Assertion |
|---|---|---|
| OC1 | Above with eligible catalog/frontend | Private .10/.11, jump .254, canonical order, required gateway/API graph |
| OC2 | Unsupported mode/identity/count, workers without masters, extra disk/disk41 | Hard rejection |
| OC3 | Kubernetes missing bastion/LB or bad/empty audience | Hard rejection, no public-node fallback |
| OC4 | VLAN4001, missing DNS name | Hard rejection, not a warning |
| OC5 | NFS and bucket with role keys | Exact defaults/mount identity, no secrets on jump; malformed export/retention rejects |
| OC6 | Missing/ineligible image/flavor or unknown selected OS | Hard catalog rejection before allocation |
| OC7 | Reserved gateway/jump collision, standalone missing public endpoint, undefined storage key | Hard topology/attachment failure |
