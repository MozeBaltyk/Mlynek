# Azure cluster input contract

Normative types/defaults/validation for `providers/azure/clusters/`.
[Provider outputs](provider.md#9-output-schema-reference),
[jump](bastion.md), [API](endpoints.md) and [outbound](outbound.md) complete
the contract. No source file or old deployment is needed.

## 1. Type, default and null rules

Reject unknown/duplicate fields before execution. Required roots/children
reject null. Supplied objects do not inherit required children from root-object
defaults; nested `optional(T, default)` applies that default for omitted/null
values. Explicitly nullable fields are identified below.
All numeric counts/sizes/ports/indices require integers in their stated ranges.
Authenticate natively through [credentials](../credentials.md); Azure client
secrets/IDs are not infrastructure variables or committed tfvars.

| Root input | Type | Default / omission |
|---|---|---|
| `infra_provider` | string | `"azure"`; fixed assertion, reject any other value |
| `os_catalog` | map(object), §2 | Required reviewed catalog |
| `os` | `{ selected: string }` | `{ selected = "ubuntu24" }` |
| `cluster` | object, §3 | Required |
| `infra` | object, §4 | Masters count 1, workers 0, VMs 0, with role defaults |
| `network` | object, §5 | Required |
| `jump` | nullable object, §9 | null; required with Kubernetes roles |
| `nsg_rules` | map(object), §5 | `{}`; cannot override mandatory admin/API policy |
| `extra_packages` | list(string) | `[]`; nonempty safe package names |
| `k3s` | object, §6 | `{}` with nested defaults |
| `rke2` | object, §6 | `{}` with nested defaults |
| `ansible` | object, §7 | `{}`; pull null |
| `ansible_pull_token` | nullable sensitive string | null; runtime secret channel only |

`k3s.token`/`rke2.token` are sensitive runtime fields, not committed desired
values. State/plans/user-data can contain their bytes and need protection.

## 2. OS catalog

Each entry requires `os_name: string`, `hostname_prefix: string`,
`default_instance_size: string`,
`image: { publisher: string, offer: string, sku: string, version: string }`.
All strings are nonempty; hostname prefix is a valid lower-case DNS label.
`os.selected` must exist; selected image must be active/eligible for region,
size and [B0](../dependencies.md#selected-baseline-b0) device adapter.
Require explicit reviewed image version, never `"latest"`.
For B0, `ubuntu24` describes Canonical Ubuntu 24.04 LTS amd64; exact image
version/resource identity comes from verified setup, not an invented version.
Role instance_size defaults below win over catalog suggestions.

## 3. Cluster identity and bootstrap mode

| Field | Type | Supplied-object rule |
|---|---|---|
| `id`, `domain`, `timezone`, `region`, `username` | string each | Required |
| `cloud_init_selected` | string | Required; default/k3s/rke2 only |
| `package_upgrade_enabled` | bool | Optional true |

ID is a lower-case alphanumeric-ended DNS label ≤55 characters, with internal
hyphens. Domain is valid dot-separated DNS labels, total ≤253 characters.
Username matches `^[a-z_][a-z0-9_-]{0,31}$`; timezone must exist in the chosen
image; region must offer the requested resources. Reject control characters
and executable fragments in all template-bound fields.
Names are `<hostname_prefix>-m01`, `-m02`, …, `-w01`, …, `-v01`, ….
First controller is master index 0; FQDN appends `<cluster.id>.<cluster.domain>`.

## 4. Per-role compute, disks and NFS

Supplying infra requires `masters` and `workers` objects; `vms` is optional,
default count 0. Every supplied role requires `count: number`.

| Optional role field | Type / default |
|---|---|
| `instance_size` | string `"Standard_D2s_v5"` |
| `disk_size` | number 40 GB |
| `user_data_enabled` | bool true |
| `extra_disks` | list(object) `[]` |
| `nfs_mounts` | list(object) `[]` |

Counts are ≥0; workers require masters; root/default mode has no Kubernetes
membership. [Effective-mode rules](../bootstrap-interface.md#effective-mode-and-membership)
govern every role, especially standalone VMs and disabled user-data.
Sizes are positive and image/VM compatible. Allocate requested extra disks and
attach at zero-based list-index LUNs; mere LUN metadata is not an attachment.
Each extra disk requires `size_gb: number`, `mount_path: string`, `label: string`,
optional `filesystem: string = "ext4"`; ext4/xfs supported subject to image tools.
Stable device paths and preservation follow the
[disk contract](../bootstrap-interface.md#stable-disk-interface).
Reject duplicate mount/device/label identities, root devices and unsafe labels.

Each NFS mount requires `server`, `export_path`, `mount_path` strings;
`options: string = "defaults,_netdev"`, `read_only: bool = false`.
Apply to each node in that role. Validate mounts even on zero-count roles:
nonempty server/export, absolute mount path matching
`^/[A-Za-z0-9._/-]*[A-Za-z0-9._-]$`, no `..` path segment or root `/`.
Expansion contains only known node names; mount success requires exact
server/export/options, not a successful final retry sleep.

## 5. Network and NSG

| network field | Type / default |
|---|---|
| `cidr` | Required private IPv4 CIDR |
| `subnet_index` | number 0; integer 0–15 |
| `ip_type` | Required string, exactly `"dhcp"` |
| `kube_api` | API object per [endpoints](endpoints.md#3-exact-target-endpoint-inputs-and-outputs) |

Derive subnet `cidrsubnet(cidr,4,subnet_index)`; reject invalid arithmetic and
insufficient Azure-usable address capacity before resource creation. NIC private
addresses are Azure-allocated, resolved before dependent handoffs/boot.
First four and last subnet addresses are reserved. No static-NIC mode inferred
from ip_type. No controller/worker public NIC association.
Cluster owns node network, NSGs, API LB, managed NAT and jump peerings.

Each optional `nsg_rules.<key>` requires integer `port` 1–65535 and strings
`name`, `description`, `source_address` (explicit IPv4 CIDR).
Reject empty/world-open administrative sources, duplicates, reserved mandatory
rule names and rules bypassing node SSH/API restrictions. Sorted keys give
priorities 100+index within Azure bounds, excluding mandatory rule priorities.
No caller-IP discovery. Mandatory node SSH permits only jump private IP;
API clients/probes use their distinct source rules. NSG defaults must not
bypass those restrictions. Standalone VM SSH requires its own explicit
protected source rule/transport; no global public administration default.

## 6. Kubernetes options

This is the shared option contract for Azure, OVH and libvirt cluster roots.
Root blocks default `{}`; attributes optional unless stated. Nonselected mode
blocks may be omitted and do not install another distribution.

| k3s field | Type / default |
|---|---|
| `version` | string `"v1.37.4+k3s1"` (B0) |
| `data_dir`, `token` | nullable strings null |
| `tls_sans` | list(string) `[]` |
| `etcd_enabled`, `traefik_enabled`, `servicelb_enabled` | bool true each |
| `local_storage_enabled`, `metrics_server_enabled`, `flannel_enabled` | bool true each |

| rke2 field | Type / default |
|---|---|
| `version` | string `"v1.37.4+rke2r1"` (B0) |
| `data_dir`, `token`, `cni`, `ingress_type` | nullable strings null |
| `tls_sans` | list(string) `[]` |
| `etcd_enabled`, `traefik_enabled`, `metrics_server_enabled`, `kube_proxy_enabled` | bool true each |
| `ingress_nginx_enabled` | bool false |
| `cilium` | object `{}` with defaults below |

`rke2.cilium`: `hubble_enabled: bool = false`, integer
`operator_replicas: number = 1`, `l2announcements = { enabled: bool = false,
lb_pool_start: nullable string = null, lb_pool_end: nullable string = null,
network_interface: nullable string = null }`.
Validate CNI calico/canal/cilium/none; ingress ingress-nginx/traefik/cilium/none;
cilium ingress requires cilium CNI; replicas ≥1.
Enabled L2 announcements require cilium, kube-proxy disabled, valid ordered
IPv4 pool endpoints and explicit verified interface. Null CNI/ingress resolves
to the pinned distribution default, not a different release.
No obsolete/unmaintained ingress is certified by accepting its selector:
release-specific support/artifact gates apply.
Validate absolute non-root data_dir, SAN host/IP syntax and exact version.
Absent token generates one 32-character retained secret (`-_` permitted);
explicit bytes come only from the [secret channel](../credentials.md#4-deployment-secret-channel).
HA needs embedded-etcd-compatible settings; reject an HA topology that disables
its required datastore without a supported alternative.

## 7. Ansible pull and secret override

`ansible.pull` is optional/null. When present it requires `repo`, `branch`,
`playbook` strings; `timer` is optional/null. Repository must be HTTPS or an
approved verified SSH origin, contain no credentials; branch is pinned to a
reviewed immutable revision, playbook is a safe repository-relative path.
Validate timer syntax for the selected image. No nested pull-token input:
root `ansible_pull_token` is supplied only by the protected secret channel.
Use pinned B0 interpreter/dependency environment; never execute unverified
floating installers. Pull is not permitted on forwarding-only bastions.

## 8. Safe schema fixture and rejection expectations

AZ-I1 supplies the cluster fields below, required reviewed mock ubuntu24 catalog,
AB7 jump binding and network/roles. Test data uses no real auth or cloud:

```hcl
cluster = {
  id = "example-cluster"
  domain = "example.invalid"
  timezone = "Etc/UTC"
  region = "westeurope"
  username = "operator"
  cloud_init_selected = "k3s"
}
infra = { masters = { count = 1 }, workers = { count = 1 } }
network = {
  cidr = "10.201.0.0/24"
  ip_type = "dhcp"
  kube_api = { endpoint = "lb_ip", ingress_cidrs = ["198.51.100.0/24"] }
}
```

| ID | Case | Assertion |
|---|---|---|
| AZ-I1 | Above + AB7/catalog | D2s_v5/40GB/user-data true defaults; VMs 0; subnet /28, private nodes, required jump/API/NAT graph |
| AZ-I2 | Workers without master; negative/fractional count separately | Hard validation failure |
| AZ-I3 | Missing required region/disk label/ip_type; explicit root null | Hard field/type failure |
| AZ-I4 | Invalid CNI/ingress/replicas/L2 pool combinations | Hard common-option failure |
| AZ-I5 | Relative NFS mount/blank export, even role count 0 | Hard validation failure |
| AZ-I6 | Unknown catalog key, bad subnet arithmetic, missing jump or unsafe rule | Hard boundary failure, never deferred arbitrary evaluation/silent fallback |

VM-only evaluates successfully without any controller lookup/API LB or NAT
assumption; standalone routing remains explicitly protected.

## 9. Network and output integration

### Cluster-side jump input

`jump` defaults null; it is required whenever Kubernetes master/worker roles
are requested, including disabled user-data. Supplied fields reject null/empty.

| Field | Exact type / constraint |
|---|---|
| `ref` | `{ project: string, provider: string, stack: string, instance: string }`; same selected project, azure/bastion, explicit path-safe instance |
| `ssh_endpoint` | `{ host: string, port: number, username: string }`; reviewed public IPv4, port 22, explicit valid login |
| `private_ip` | string; usable static IPv4 inside jump subnet |
| `network` | `{ vnet_id: string, vnet_name: string, resource_group_name: string, address_space: list(string), subnet_id: string }`; nonempty |

Validate ARM subscription against verified identity, VNet/subnet parent/name/
resource-group consistency, subnet containment, supported region and no
overlap. Authenticated read-only metadata proves references/ownership before
connectivity creation; missing proof blocks. Cluster owns both peering
directions with unique cluster-scoped names; foreign peerings block, never
import/overwrite. No gateway transit, remote gateways or transitive fallback.
No backend credential/state handoff; client identity/trust paths are local
[recovery metadata](../local-recovery.md). AB7 defines complete two-root input/
output/order fixtures. Null jump is permitted for independently reachable
default-only deployments; it never creates an unprotected SSH exception.

Managed outbound is derived for owned Kubernetes node subnets; no external
gateway/NAT-mode input or extra root. Output role lists are private endpoints,
with separately scoped standalone/public-service detail per provider schema.
