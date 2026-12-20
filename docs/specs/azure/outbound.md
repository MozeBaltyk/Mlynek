# Azure managed node outbound connectivity

Normative new-development contract, **not approval for paid operations**.
Azure Kubernetes controllers/workers remain private. The cluster provisions its
own managed NAT Gateway and outbound public IP, analogous in purpose to OVH
gateway SNAT, using Azure-native resources.
There is no operator-provided outbound-infrastructure prerequisite for the
standard target, no standalone NAT root, and no air-gapped-support promise.

## 1. Ownership and resource interface

`providers/azure/clusters/` owns these resources in its cluster
resource group/region/state:

| Resource | Required target configuration / reference |
|---|---|
| `azurerm_nat_gateway` | Standard SKU, name `<cluster.id>-egress`, cluster location; retain provider default idle timeout 4 minutes |
| `azurerm_public_ip` | Separate outbound IPv4, Standard/static, name `<cluster.id>-egress-ip` |
| `azurerm_nat_gateway_public_ip_association` | References that NAT gateway and outbound IP directly |
| `azurerm_subnet_nat_gateway_association` | One association per cluster-owned private controller/worker subnet, referencing its actual subnet ID and the same gateway |

AzureRM 4.40.0 supports this SKU/default:
[pinned NAT resource reference](https://raw.githubusercontent.com/hashicorp/terraform-provider-azurerm/v4.40.0/website/docs/r/nat_gateway.html.markdown).
Platform [NAT overview](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview)
defines subnet-wide SNAT, precedence and forced-route behavior.
No zone/HA guarantee, extra public-IP prefix, forced route or unvalidated timeout
override is invented. Region/quotas must support the resources.

Subnet selection comes from the cluster root's own node-subnet resources,
not discovery by name, all subnets in a subscription, user-supplied foreign
subnet IDs or peering reachability. Current Azure uses one internal node subnet;
the target associates that exact owned subnet, and only explicit owned node
subnets if the implementation later splits roles. Do not associate the jump
root's administrative subnet or another cluster's network.
Association is subnet-wide, not per role/NIC. An auxiliary VM sharing that
owned node subnet also uses its NAT for new outbound flows; mixed-deployment
plans must report that source-IP change, not promise unchanged VM egress.

The NAT public IP is distinct from the jump SSH public IP and
[API LB frontend](endpoints.md). It is not a node NIC address, API endpoint,
DNS/SAN identity or SSH destination.
All controller/worker NICs stay private with no per-node public-IP association.

## 2. Target input delta and output

No separate user-selected NAT mode, external gateway ID, secret input or sixth
backend tuple is needed. The chosen default is derived for Kubernetes modes
`k3s|rke2` with controllers: create managed NAT for their private node subnets.
`cluster.region`, resource-group identity and owned subnet references
supply placement. VM-only `default` deployment remains separately specified;
this decision does not change standalone VM exposure or require its API/NAT.

The cluster exposes non-secret `outbound`:
null outside this Kubernetes path, otherwise
`{ nat_gateway_id: string, public_ip: string, subnet_ids: list(string) }`.
Sort/deduplicate subnet IDs for deterministic metadata. Output is observation,
not proof that an upstream service is reachable or permission to expose state.

Create these resources with private node networking from the first deployment.
No prior public-node implementation, source move or state migration is required.

## 3. Routing, filtering and bootstrap semantics

NAT provides outbound SNAT and return traffic for established flows, **not a
destination firewall, inbound port-forwarding service or SSH administrative
path**. API ingress remains the restricted public Standard LB; node SSH remains
the jump-only path. Do not widen either audience because an outbound IP exists.
Keep API client-source and `AzureLoadBalancer` probe exceptions from the endpoint
contract; neither should be replaced by an allow rule for the NAT public IP.
Set the API LB rule's `disable_outbound_snat = true` and create no competing
node LB-outbound rule. The
[pinned LB-rule reference](https://raw.githubusercontent.com/hashicorp/terraform-provider-azurerm/v4.40.0/website/docs/r/lb_rule.html.markdown)
supports that field. Inbound LB responses/probes retain their own semantics;
the NAT IP is for newly originated node outbound flows.

The standard target uses Azure's supported Internet-bound subnet NAT behavior,
not a UDR pointing at the NAT resource as a fictitious next hop. A conflicting
forced-tunnel/firewall/VPN default route or foreign subnet association must
block standard-target acceptance rather than silently bypassing managed NAT.
Existing external egress appliances/route overrides require a separately
approved extension; they are not an automatic fallback.

Bootstrap must have working DNS, time and the HTTP/HTTPS package/installer/
image-registry paths in [dependencies](../dependencies.md). NAT does not enforce
those URL audiences or verify downloaded content. Any configured NSG/guest
outbound restrictions must permit the documented bootstrap paths and intended
cluster-internal traffic; NAT does not excuse a blocked resolver or missing
package mirror. Do not claim a domain allowlist, unrestricted workload egress,
offline installation or arbitrary custom repository compatibility from this
network primitive alone. Workload destination policy remains a separate concern.

The jump root's administration VM retains its own public-IP/network egress
requirements for minimum OS maintenance; no cluster NAT is attached across
peering and the jump does not route/SNAT node traffic.

## 4. Ordering, failure and teardown

1. Establish verified cluster context and create the owned VNet/node subnet(s).
2. Create NAT and its separate outbound IP, complete public-IP association,
   then all intended subnet associations.
3. Gate **VM boot/cloud-init**, not just later Ansible, on completed NAT/subnet
   associations and required NSG/routes. The foundation stage can prepare
   private NICs, keys, API frontend and peering before node boot.
4. Bootstrap nodes; post-check outbound reachability and intended service/
   API health. NAT creation alone is not a successful cloud-init result.

Failures stop the workflow; do not restore node public IPs, route through the
jump host, switch backend or assume implicit Azure outbound access.
Teardown retains networking until dependent node/post-step cleanup finishes,
then removes owned subnet/public-IP associations before deleting NAT/IP.
Do not delete shared jump resources or detach unrelated networks. Reviewed
rollback must preserve usable authorized connectivity and latest state;
this specification authorizes no apply/destroy/state operation.

## 5. Standalone fixtures

Use synthetic cluster ID `example-cluster`, one owned node-subnet ARM ID,
private nodes `10.201.0.10/.11`, outbound IP `203.0.113.30`, API frontend
`203.0.113.20` and jump endpoint `203.0.113.10`. All service responses and
traffic probes are mocks, not real network calls.

| ID | Case | Expected assertion |
|---|---|---|
| AN1 | Kubernetes cluster with owned node subnet | Standard NAT + distinct Standard/static outbound IP; only correct subnet associated; private node NICs and five-root/backend scope unchanged |
| AN2 | Two node subnets plus unrelated/jump subnet IDs | Exactly the two owned node-subnet associations; unknown/foreign subnet fails, jump/other cluster not attached |
| AN3 | Creation trace; incomplete IP/subnet association separately | VM boot occurs only after both associations; failure blocks boot/post-steps, no public node fallback |
| AN4 | Mock package/DNS/time/image traffic and forbidden public inbound SSH/API source | Outbound/return traffic works under configured policy; NAT introduces no inbound listener/admin authorization; separate API probe/source filters remain intact |
| AN5 | Forced external default route, missing egress or failed bootstrap | Standard target fails clearly; no external-appliance/implicit-public-IP workaround |
| AN6 | Teardown trace and VM-only mode | Nodes/dependents precede owned NAT associations/IP teardown; no unrelated/shared deletion; VM-only behavior not silently expanded |

Fixtures are specified, not executed. Separate approved live evidence must
verify observed outbound source, package/bootstrap success, denied inbound
paths and effective routes/NSGs. Additional Azure NAT/IP charges are acknowledged
design costs, not permission to provision or bill a deployment.
