# Azure standalone SSH jump VM

Normative new-development contract. Extends [Azure provider](provider.md), [baseline](../baseline.md)
and [local recovery](../local-recovery.md). The selected
[API endpoint contract](endpoints.md) separately reproduces OVH's restricted
public API LB; [managed node outbound](outbound.md) is cluster-owned.
Workload ingress remains separately configured.

## 1. Roots, ownership and paths

| Target root | Owns | Target deployment inputs |
|---|---|---|
| `providers/azure/bastion/` | Independent jump resource group, VNet/subnet, public IP, NIC/NSG, VM and its SSH policy | `live/<project>/azure/bastion/<instance>/terraform.tfvars` |
| `providers/azure/clusters/` | Cluster resource group, VNet/subnets, private node NICs/VMs, node NSGs, API LB, managed node NAT and explicit cluster-to-jump peering resources | `live/<project>/azure/clusters/<instance>/terraform.tfvars` |

Each has its own `backend.json`, state and applicable local artifacts under the
standard tuple paths; both support target `s3|gitlab|local`.
Create both source roots directly. No existing root, source move, deployed
resource mapping, import or state adoption is a build prerequisite.

The jump VNet exists independently of any cluster. Each cluster owns both
directions of its explicitly approved peering to that VNet (including the
peering resource on the jump VNet), uniquely named per cluster identity.
The jump root does not also own those peering resources. All ARM references,
subscriptions, non-overlapping address spaces and route/NSG permissions must
be validated. No automatic discovery, peering to every VNet, tenant-wide
permissions or transitive reachability assumption.
Do not delete a shared jump host/network while served clusters still depend
on it; removing one cluster only removes its own connectivity/authorization.

## 2. Bastion input schema

All fields below are required unless a default is shown.
Required objects/fields reject null; unknown values defer checks but cannot
permit an unvalidated connection. No private client key, password, cluster
token or provider/backend credential input is accepted in committed tfvars.
Provider-native authentication stays workstation-local; its precedence remains
a separate contract.

| Input | Type | Constraints / default |
|---|---|---|
| `bastion.id` | `string` | Lower-case DNS label, 1–55 characters: `^[a-z0-9](?:[a-z0-9-]{0,53}[a-z0-9])?$` |
| `bastion.region` | `string` | Explicit Azure location; subscription must offer selected VM/image there |
| `bastion.username` | `string` | Explicit Linux login, valid for Azure admin SSH; no password login |
| `bastion.instance_size` | `string` | Explicit available VM size; no invented smallest-size selection |
| `bastion.os_disk_size_gb` | `number` | Positive integer, compatible with chosen image/VM |
| `image.publisher`, `image.offer`, `image.sku`, `image.version` | `string` each | Explicit Linux image reference supporting the documented SSH/network policy; reviewed immutable version, not `"latest"` for reproducible acceptance |
| `network.cidr` | `string` | Explicit private IPv4 jump-VNet address space |
| `network.subnet_cidr` | `string` | IPv4 prefix ≤ 29 contained in `network.cidr`; no overlap with served cluster networks |
| `network.private_ip` | `string` | Explicit static IPv4 in jump subnet; usable host offset from 4 through `2^(32-prefix)-2` (Azure reserves first four and last); stable node-NSG source |
| `ingress_cidrs` | `list(string)` | Nonempty explicit authorized source IPv4 CIDRs; reject invalid CIDRs and `0.0.0.0/0`; no caller-IP discovery or widening fallback |
| `admin_public_keys` | `list(string)` | Nonempty valid OpenSSH public authorization keys; no private key material; private counterparts are retained/backed up locally |
| `served_clusters` | `map(object)` | Default `{}`; entries specified below |

`served_clusters.<instance>` contains required `vnet_id: string`,
`network_cidr: string`, `node_addresses: list(string)` and
`public_keys: list(string)`. The network fields identify the explicitly approved
connected cluster VNet/prefix, not a discovery query.
Addresses are the approved private controller/
worker SSH destinations reachable through that cluster's explicit connection;
keys authorize its local operators to use the jump host. Nonempty entries
require valid nonempty destination/key lists. Reject public node addresses,
duplicates/ambiguous ownership and destinations outside approved connected
cluster prefixes. No port other than node SSH 22 is implied; API transport uses
the dedicated restricted public LB, not an added jump forwarding destination.

The jump public IP uses static allocation and Standard SKU.
SSH port is 22; client identities and SSH
server host keys are distinct. Image/size/login/key defaults are deliberately
not inferred from a region's smallest-size suggestion. Use B0's maintained OS/
SSH assumptions and an explicitly verified regional image version/VM size.
Resource names derive from `bastion.id`: resource group `<id>-jump`, VNet
`<id>-network`, subnet `<id>-subnet`, public IP `<id>-ip`, NIC `<id>-nic`,
NSG `<id>-sg` and VM `<id>`. Region/API-specific eligibility still requires
provider validation.

## 3. Shared jump semantics and Azure enforcement

Reuse the provider-neutral local jump descriptor and inventory conventions in
[local recovery §4](../local-recovery.md#4-minimal-non-secret-connection-metadata-and-templates).
Client keys for each SSH hop remain on the workstation; explicitly configure
local ProxyJump identities, `IdentitiesOnly yes`, `StrictHostKeyChecking yes`,
protected known-hosts and `ForwardAgent no`.

The jump VM has one NIC in its own subnet with its restricted public-IP
association and a private address stable for that VM's lifetime. Node NICs have
no public-IP association. Azure NSGs/routes must enforce:

* Jump TCP/22 only from the explicit authorized public source set; no
  world-open SSH or inherited broad allow rule that bypasses it.
* Node TCP/22 only from the jump private address over the approved private
  connection; no direct public DNAT, LB SSH listener or source-widening fallback.
* No client administrative secrets, InfraFactory/OpenTofu, cluster installation
  or general administration tasks on the jump host. Its own server host key
  and minimum OS/service maintenance are not cluster client credentials.
* SSH password/root login, agent/X11 forwarding, tunnels/remote forwarding and
  IP routing/NAT disabled; local forwarding permits only served node port 22.
  Empty `served_clusters` emits `PermitOpen none`: no forwarding destinations,
  **not unrestricted forwarding**. The same deny-empty rule applies on OVH.

Azure VNet peering supplies network reachability, not authorization or generic
transitive routing. No OVH VLAN lookup, reserved-last-host IPAM, hot-attached
per-cluster NIC, same-username requirement or `ens4` naming is imported.
Node and jump usernames are independent explicit metadata.
Node bootstrap outbound connectivity uses the cluster's managed NAT contract,
completed before boot and tested separately. The public jump IP is not a
node NAT router; its administrative subnet is not associated with cluster NAT.

## 4. Non-secret handoff/output schema

No `terraform_remote_state`, backend credentials or state sharing between roots.
The workstation reads specifically selected public connection outputs and
passes reviewed values as explicit inputs to the other root/convergence step.
Do not execute output command strings or automatically write generated dumps
into `live/`. Same-project tuple mapping and resource-ID validation are required.

Jump root outputs:

| Output | Shape |
|---|---|
| `name` | Bastion resource identity string |
| `ssh_endpoint` | `{ host: string, port: number, username: string }`, public IPv4, port 22, configured login |
| `private_ip` | Jump NIC's stable private IPv4 string, used as node NSG source |
| `network` | `{ vnet_id: string, vnet_name: string, resource_group_name: string, address_space: list(string), subnet_id: string }` for explicit cluster-owned peering |
| `served_destinations` | Map cluster instance → sorted private node-address list; forwarding port 22 only |

Cluster root's target `jump_attachment` output contains
`{ cluster_instance: string, vnet_id: string, network_cidr: string, node_addresses: list(string),
public_keys: list(string) }`, where addresses are private controller/worker
endpoints in canonical inventory order and keys are authorization **public**
keys only. No sensitive output or state-sharing adapter is required.

The cluster consumes the jump endpoint, private IP and network reference
explicitly; its public API endpoint must not be derived from a public node IP.
The jump consumes only reviewed cluster private destinations and public keys,
never cluster private identities, tokens, kubeconfig or backend details.

SSH host trust is an independent local prerequisite: obtain public host keys
or host-certificate trust through an authenticated operator-approved channel
and pin the expected jump/node identity before connecting.
The outputs above deliberately do not invent a trustworthy `ssh-keyscan`
result or promise Azure/OpenTofu exports guest SSH host keys.
Missing/mismatching trust blocks probes/convergence; never disable verification.

## 5. Lifecycle without a circular dependency

1. Select image, size, address spaces, authorized operator public keys and
   explicit ingress sources; create the standalone jump root with empty served
   map. Its birth needs no cluster state/output; local forwarding stays denied.
2. Verify/pin its SSH server identity independently. Prepare cluster foundation:
   local SSH key/public identity, private VNet/subnet/NIC addresses and the
   cluster-owned peering. This stage must not start SSH-dependent post-steps.
   Export only the non-secret `jump_attachment` after addresses resolve.
3. Use the existing authorized operator path from the workstation to configure
   public authorization keys and exact node-forward destinations on the jump
   host. Validate effective sshd/NSG/route policy before readiness/post-steps.
4. Boot/bootstrap private nodes with explicit outbound prerequisites, pin node
   host identities and run readiness/Ansible/local kubeconfig fetch via local
   ProxyJump. No full-directory sync; the jump stores no workstation inventory.
5. Growth/removal reconciles explicit destinations, keys and peerings. Preserve
   shared-host identity; attaching a cluster must not replace the jump VM.
   Detach dependent clusters before jump destruction; assess node/disk recovery
   separately, never auto-recreate to repair missing local credentials.

The implementation must supply the [CLI](../cli.md)'s explicit
foundation/convergence flow rather
than hiding partial applies, provider refreshes or cross-root effects in status.
Later image/VM replacement requires reviewed plans, backup/downtime assessment
and explicit execution approval; no deployed migration is part of the build.

## 6. Offline fixtures and endpoint integration

Use synthetic ARM IDs, private prefixes, documentation public IPs, disposable
public keys and mocked provider responses; no actual credentials or cloud.
Set the jump endpoint to `203.0.113.10:22`, jump private IP `10.200.0.4`,
jump VNet `10.200.0.0/24`, subnet `10.200.0.0/27`, and cluster network
`10.201.0.0/24` with nodes `10.201.0.10` and `10.201.0.11`.
AB2 adds `10.202.0.0/24` with node `10.202.0.10` and a distinct synthetic VNet ID.
Image version/availability and VM size are explicit mocked catalog inputs.

| ID | Case | Expected assertion |
|---|---|---|
| AB1 | Empty served map, explicit ingress/public keys and mock image/size | Standalone birth independent of clusters; structured endpoint/network outputs; forwarding denied; SSH ingress limited to supplied sources |
| AB2 | Two connected clusters with different authorized keys/destinations | Exact per-cluster forwarding and NSG/peering ownership; independent states; attach/detach has no jump VM/public-IP replacement |
| AB3 | Missing image/size/key/source, world-open ingress, public node destination, overlapping network, unauthorized/missing peering (separate cases) | Fail field/policy or connectivity gates, not broaden access or restore node public IPs |
| AB4 | Missing/mismatching host trust, agent-forwarding flag, secret canaries in input artifact directory | No successful probe using weakened verification, no forwarded agent or administrative secret on jump; unknown files never synchronized |
| AB5 | Fresh cluster/jump source roots in an empty synthetic repository | Paths/modules/templates resolve from contract; no old directory, state map or import required |
| AB6 | Azure bastion selected under S3/GitLab/local | Three independent backend cases pass identity/locking/credential rules and deliberate init |

Fixtures are specified, not implemented/executed. The selected endpoint contract
adds AE1–AE6 for the restricted Azure-native API LB, stable SAN/kubeconfig and
direct workstation API access. Workload ingress is independent.

## 7. Complete target handoff fixture

AB7 starts with project `example-project`, jump instance `example-jump`,
subscription `00000000-0000-0000-0000-000000000002`, and protected disposable
operator/node keys. Mock catalog selects Linux image
`Canonical:ubuntu-24_04-lts:server:<fixture-image-version>`
(a synthetic exact catalog version, not a live baseline), size `Standard_B2s`.
Jump inputs: `bastion = { id = "example-jump", region = "westeurope",
username = "jumpoperator", instance_size = "Standard_B2s",
os_disk_size_gb = 40 }`, the four image fields above,
`network = { cidr = "10.200.0.0/24", subnet_cidr = "10.200.0.0/27",
private_ip = "10.200.0.4" }`, `ingress_cidrs = ["198.51.100.0/24"]`,
`admin_public_keys = [<disposable-operator-public-key>]`, `served_clusters = {}`.
Pin its independently supplied fixture host identity before any SSH.

The fixture ARM base `J` is
`/subscriptions/00000000-0000-0000-0000-000000000002/resourceGroups/example-jump-jump/providers/Microsoft.Network/virtualNetworks/example-jump-network`.
Expand `J` into strings, never evaluate it as shell code.
Cluster inputs use AZ-I1 cluster/role/catalog fields with
`infra.masters.count = 1`, `infra.workers.count = 1`, no standalone VMs,
`network.cidr = "10.201.0.0/24"`, `network.ip_type = "dhcp"`,
and `network.kube_api = { endpoint = "lb_ip",
ingress_cidrs = ["198.51.100.0/24"] }` (not AZ-I1's public SSH rule).
Override its selected cluster image catalog version with the same exact
synthetic mocked image version above. All other public cluster options retain
AZ-I1's documented defaults; no explicit tokens or credential tfvars are used.
Its derived node subnet is `10.201.0.0/28`; mocked NICs are `.10` and `.11`.
Add this exact `jump` value:

```json
{
  "ref": { "project": "example-project", "provider": "azure", "stack": "bastion", "instance": "example-jump" },
  "ssh_endpoint": { "host": "203.0.113.10", "port": 22, "username": "jumpoperator" },
  "private_ip": "10.200.0.4",
  "network": {
    "vnet_id": "/subscriptions/00000000-0000-0000-0000-000000000002/resourceGroups/example-jump-jump/providers/Microsoft.Network/virtualNetworks/example-jump-network",
    "vnet_name": "example-jump-network",
    "resource_group_name": "example-jump-jump",
    "address_space": ["10.200.0.0/24"],
    "subnet_id": "/subscriptions/00000000-0000-0000-0000-000000000002/resourceGroups/example-jump-jump/providers/Microsoft.Network/virtualNetworks/example-jump-network/subnets/example-jump-subnet"
  }
}
```

Foundation mock creates only cluster-owned networking/NICs/peerings/NAT, then
returns `jump_attachment` with cluster instance `example-cluster`, synthetic
cluster VNet ID, `network_cidr = "10.201.0.0/24"`,
`node_addresses = ["10.201.0.10", "10.201.0.11"]` and node public key.
Explicit convergence supplies those fields to
`served_clusters.example-cluster`; authorized operator access already exists.
Only after exact destination policy and NAT are ready do nodes boot; independently
pin node host identities before post-steps. Assert neither root reads the other's
state, boot is not required to obtain NIC addresses/public authorization keys,
and no credential/resource cycle exists. Negative AB7 cases independently
omit jump, mismatch ref/ARM parent, overlap CIDRs, or preoccupy a peering:
each blocks without discovery, import or widened SSH.
