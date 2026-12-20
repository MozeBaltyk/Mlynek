# OVH jump input/output contract

Normative types for new `providers/ovh/bastion/`, complemented by
[lifecycle](bastion-split.md) and [credentials](../credentials.md).
No earlier module or test is needed. Required values reject null, unknown/
duplicate fields fail, nested optional non-null defaults apply to omission/null.

## Inputs

| Root input | Type / default |
|---|---|
| `infra_provider` | string `"ovh"`; fixed assertion |
| `project` | Required path-safe string, equal selected project tuple |
| `bastion` | Required object below |
| `admin_public_keys` | list(string) `[]`; empty selects workstation-generated client keypair |
| `probe_ssh_private_key_path` | Nullable string null; local existing key path for explicit-public-key mode |
| `ingress_cidrs` | Required nonempty list(string), explicit IPv4, reject 0.0.0.0/0 |
| `clusters` | map(object) `{}`, served entries below |
| `image_id` | Required exact eligible regional image string from reviewed setup |

OVH/OpenStack authentication is native/project-bound, never root credential
variables. No ansible-pull or deployment token is accepted on a jump host.

### bastion

| Field | Type / default |
|---|---|
| `id` | Required string, alphanumeric-ended DNS label ≤55 characters |
| `domain` | string `"local"`, valid DNS suffix |
| `timezone` | string `"Etc/UTC"`, valid installed timezone |
| `region`, `username` | Required strings; username `^[a-z_][a-z0-9_-]{0,31}$` |
| `flavor_name` | Nullable string null; exact available flavor if supplied |
| `package_upgrade_enabled` | bool true |

Require active Ubuntu B0 image with explicit regional ID; verify eligibility,
architecture, minimum RAM/disk, no unsupported GPU/baremetal/UEFI variant.
If flavor_name omitted, rank eligible available Linux hourly flavors with quota
and sufficient image RAM/disk by ascending vCPU, RAM, disk, name, ID.
No match is a hard precondition failure, never an arbitrary first API result.

### clusters.instance

Keys are logical served cluster instance IDs, not workspace names.

| Field | Type / default |
|---|---|
| `cidr` | Required private IPv4 CIDR, prefix ≤30 |
| `vlan_id` | integer 0, range 0–4000 |
| `nodes` | integer 1, ≥0; exactly served controllers+workers |
| `public_key_file` | Nullable string null; default selected cluster local artifact `.key.pub` |

Default public-key path:
`.local/artifacts/projects/<project>/ovh/clusters/<instance>/.key.pub`.
Validate safe path/public content, no private material. Network lookup requires
exactly one matching approved regional VLAN and one matching subnet CIDR.
Jump does not create/own cluster networks. CIDRs cannot overlap; all allocations
must fit below reserved jump address and exclude gateway. Integer/capacity/
ingress restrictions are hard validation/precondition failures, not warnings.

## Checks and failure distinctions

Explicit admin public keys require non-null local probe identity with matching
public identity; generated mode requires both empty keys and null path.
Private client key remains workstation-local in both modes. Initial public
authorization and independent pinned jump host trust precede SSH probes.
Shared bounded readiness/failure semantics apply to the jump's default mode;
cloud-init/package failure cannot pass because SSH happens to respond.

## Address and output shapes

For prefix p, H=2^(32-p); node base=10 for p≤28, otherwise 2.
Reserved jump host is offset H−2; nodes occupy [base,base+nodes), with maximum
strictly below H−2. Reserve gateway and reject collisions/capacity errors.
Sorted served-instance aliases ens4, ens5, … bind by managed Neutron MAC.

| Output | Shape |
|---|---|
| `name` | Bastion identity string |
| `public_ip` | Selected public IPv4, must resolve |
| `private_ips` | Map instance → reserved jump IPv4 |
| `cluster_node_ips` | Map instance → ordered private node IPv4 list |
| `converge` | Object below, non-secret public/NIC/policy metadata only |
| `ssh_command` | Non-secret strict local-config SSH hint, never a renderer input to execute |

converge: strings username/host (host is bastion ID), nics map instance →
`{ iface: string, address: string, prefix: string, mac: string }`,
permit_open string (sorted `<node-ip>:22` entries or literal `"none"`),
test_addresses list of authorized ingress network addresses, admin_keys
effective public keys and cluster_keys trimmed public keys in instance order.
Empty served map gives empty NIC/private/node maps and cluster_keys;
`permit_open = "none"` denies forwarding.
Generate local [bastion] inventory/SSH config selecting the actual local
identity in either key mode; generated mode writes protected key files locally.
No kubeconfig/token/client private-key output or remote artifact directory.

## Safe fixtures and expected results

Supply project example-project, bastion
`{ id = "example-jump", region = "GRA11", username = "operator" }`,
ingress `["198.51.100.0/24"]`, explicit synthetic image_id and mocked
eligible catalog. Use disposable keys and independent fixture host trust.

| ID | Case | Assertion |
|---|---|---|
| B1 | Empty clusters, generated key mode, mock public 203.0.113.10 | Local generated client key, empty maps, PermitOpen none; no cluster dependency |
| B2 | example-cluster CIDR 10.0.30.0/24 VLAN30 nodes2 with disposable public-key file, one matching network/subnet/MAC | Jump .254, nodes .10/.11, ens4/prefix24, exact destination port22 allowlist |
| B3 | Wrong provider/project, invalid username, IPv6/world-open ingress | Hard validation failure |
| B4 | Explicit keys missing/mismatched private probe identity; generated mode with stray path | Fail before SSH; no generation to repair existing-key mismatch |
| B5 | Zero/duplicate regional networks or subnets | Hard ownership/lookup failure |
| B6 | CIDR /31 | Hard IPAM validation failure |
| B7 | Empty ingress, VLAN4001, /29 nodes5, empty served list | First three reject; empty served list safely denies destinations |

Fixtures define expected behavior, not executed cloud/compatibility evidence.
