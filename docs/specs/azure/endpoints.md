# Azure endpoints — OVH-equivalent access using Azure-native networking

Normative new-development contract. The API exposure design reproduces
the [OVH endpoint architecture](../ovh/provider.md#4-kubernetes-api-load-balancer):
private controllers/workers, a source-restricted public L4 API endpoint and
SSH only through the standalone jump VM. Azure resource types and packet/
probe behavior remain Azure-specific. [Azure bastion](bastion.md) owns the
jump/root/peering contract; [local recovery](../local-recovery.md) owns secrets.

## 1. Evidence and equivalence boundary

OVH's specification requires a TCP/6443 LB, all controller private addresses
as members, a health monitor, explicit operator CIDRs, and either the LB public
address or operator-managed DNS as the final kubeconfig endpoint.
Use first-controller private IP for bootstrap, K3s join on 6443,
RKE2 join on 9345, and later reconciles the final API SAN.

Do not copy OVH floating-IP/gateway objects, VLAN/IPAM rules, round-robin
algorithm or source-prefix assumptions into Azure.
Both provider contracts use reviewed explicit CIDRs, not unauthenticated
caller discovery, wildcard administrative sources or implicit widening.

Azure platform references:
[Load Balancer overview](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview),
[health probes](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-custom-probe-overview),
[LB FAQ](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-faqs),
[effective NSG processing](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-group-how-it-works).
The pinned [AzureRM 4.40.0 probe schema](https://raw.githubusercontent.com/hashicorp/terraform-provider-azurerm/v4.40.0/website/docs/r/lb_probe.html.markdown)
defines the probe fields used below.
These support provider-specific acceptance, not evidence of an actual deployment.

## 2. Azure topology, filtering and probes

The **cluster root** owns a regional Standard public Azure Load Balancer,
Standard static frontend public IPv4, controller NIC backend pool associations,
TCP/6443 → controller-private-IP:6443 rule and TCP/6443 health probe.
No controller/worker NIC receives a public-IP association. The jump's public
SSH IP and the API frontend IP have different purposes and lifecycles.
Single-controller clusters use the same one-member pool model as HA.

The LB is L4 passthrough: Kubernetes terminates API TLS, not the LB/jump host.
Use Azure's native flow distribution; do not assert OVH round-robin behavior.
No inbound NAT/SSH listener, floating-IP-enabled backend behavior, TLS
termination proxy, or public node-IP fallback is part of this design.

NSG and guest firewall acceptance must distinguish **client data** from
**platform health probes**:

* Client TCP/6443 reaches backend private addresses with the originating
  client's source address. Permit the explicitly authorized operator CIDRs;
  do not allow only the frontend IP or `AzureLoadBalancer` tag as though all
  client data originates there.
* Probe TCP/6443 must be permitted from the `AzureLoadBalancer` service tag
  and, in guest firewall policy, the documented platform IPv4 probe source
  `168.63.129.16`. The probe is not an authenticated user and this exception
  must not expose arbitrary guest ports or SSH.
* Preserve explicitly required cluster-internal control-plane/join traffic.
  At both subnet and NIC NSG layers, if both exist, data/probe permissions
  must agree; broad built-in VNet allow rules must not bypass intended SSH/
  external API audience restrictions.
* A denied external source must not reach the API even if probes succeed.
  A successful probe is TCP reachability only, not Kubernetes readiness,
  client authorization or valid TLS identity.

For AzureRM 4.40.0, use `protocol = "Tcp"`, `port = 6443`,
`interval_in_seconds = 5`, `number_of_probes = 3` and `probe_threshold = 3`
(the provider requires interval × count ≥ 10 and threshold between 1 and 100).
These express the 5-second/consecutive-probe intent. Do not copy OVH's separate
3-second timeout into an unsupported Azure field or claim an exact failover
wall-clock SLA. Rendered fields and actual platform failure/recovery behavior
need separate acceptance.
Outbound connectivity is supplied by the approved cluster-owned
[NAT Gateway](outbound.md), not inferred from this inbound LB, a jump router or
public node NIC. The API rule disables its automatic outbound SNAT; NAT never
replaces client-source/probe filtering.

OVH also has source-controlled 80/443 passthrough listeners for workloads.
This API decision does not silently enable or publicly open them on Azure.
When workload ingress is configured, keep its audience/backend-port selection
explicit, with no public-open default; application TLS terminates at the
ingress controller. RKE2 NodePort mappings must not be guessed from K3s defaults.

## 3. Exact target endpoint inputs and outputs

Required Azure endpoint input/output contract:

| Input under `network.kube_api` | Type / default | Rule |
|---|---|---|
| `endpoint` | `string`, default `"lb_ip"` | Exactly `lb_ip` or `dns`; Kubernetes requires the dedicated API LB in either case |
| `ingress_cidrs` | Required `list(string)` for Kubernetes | Nonempty valid explicit IPv4 CIDRs; reject `0.0.0.0/0`; no caller discovery or widening fallback |
| `dns.name` | Optional `string`, default null | Required nonempty DNS hostname for `endpoint = "dns"`; record must point to the API frontend; no embedded scheme/port/path |

DNS is operator-managed, as in OVH; no DNS credential or public zone ownership
is invented. The cluster creates no API LB for VM-only `default` deployment.

| Target cluster output | Shape and semantics |
|---|---|
| `api_endpoint` | Null without Kubernetes, otherwise `{ host: string, port: number, url: string, frontend_ip: string }`; host is selected LB IP or DNS, port 6443, URL `https://<host>:6443` |
| `kube_api_load_balancer` | Null without Kubernetes, otherwise `{ id: string, frontend_ip: string, controller_ips: list(string) }`, only private controller members |
| `public_kube_api_endpoint` compatibility detail | Selected API host only, **not** first controller public IP; any retained nested output uses this meaning in target adapters |

Do not print kubeconfig bytes in an endpoint output or add sensitive root
outputs. Local recovery's `kubernetes_endpoint` consumes `api_endpoint.url`;
its ordered node SSH lists contain private endpoints reached via ProxyJump.
These outputs and [provider outputs](provider.md#9-output-schema-reference)
form one new-build interface; no old output adapter/migration is required.

## 4. Bootstrap, management, TLS and kubeconfig

| Purpose | Endpoint / transport |
|---|---|
| Node identity | Node private address; not the API frontend |
| K3s join/bootstrap | First controller private address on 6443 over cluster-private network |
| RKE2 join/bootstrap | First controller private address on 9345; not the public API LB |
| Node day-2 SSH/readiness/Ansible | Workstation-local ProxyJump via jump endpoint to each private node on 22; local identities, verified SSH host keys, no agent forwarding |
| User/day-2 Kubernetes API | Stable selected API host on 6443, directly reachable from authorized workstation CIDRs through the API LB |

Controller ordering is the canonical ordered inventory list: index 0 is
`controller1`, never selected by sorting IPs or by whichever backend is healthy.
Bootstrap/join must not depend on the public LB becoming healthy first.
No public 9345 listener is implied.

API serving certificates on all controllers must include the final API host,
the required private bootstrap identity/first-controller FQDN and explicit
user-supplied SANs, deduplicated and without empty entries. Azure can allocate
the static frontend before node cloud-init; include the final SAN initially
rather than treating a recovery operation as permission to restart services.
If deployment reconciliation is needed, preserve the shared rolling/quorum
constraints and require explicit deployment execution, not recovery replay.

Fetch K3s/RKE2 kubeconfig from `controller1` using authenticated/elevated SSH
through the jump path; write locally at 0600 without secret task/log output.
Only rewrite the intended API server to `api_endpoint.url`, retaining CA/client
credentials and contexts. Validate certificate identity and reachability from
the authorized workstation, with no `insecure-skip-tls-verify`, localhost/
temporary tunnel endpoint, jump address or private-node address in final config.
Do not store kubeconfig or private identities on the jump host.
Talos is not an Azure supported mode; this does not add a TCP/50000 listener.

## 5. Standalone offline fixtures

Use mock public frontend `203.0.113.20`, operator CIDR `198.51.100.0/24`,
private controllers `10.201.0.10` and `10.201.0.11`, and optional API DNS
`api.example.invalid`; no credentials/cloud/network.

| ID | Case | Expected assertion |
|---|---|---|
| AE1 | `endpoint = "lb_ip"`, explicit operator CIDR, two controllers | Standard/static dedicated frontend; API URL `https://203.0.113.20:6443`; private members only, TCP passthrough/probe; no public node association or SSH/9345/50000 rule |
| AE2 | DNS variant; single controller separately | URL `https://api.example.invalid:6443`, correct SAN and one-member backend works under same model; managed public DNS resource not invented |
| AE3 | Empty/wildcard audience, DNS without name, first-node-public-IP output or bootstrap/join pointed at public LB (separate cases) | Fail relevant schema/topology/endpoint assertions, no access-widening fallback |
| AE4 | Allowed/denied client source and platform probe modeled separately | Client rules match original client CIDRs at backend; probe exception limited to platform source/6443; missing probe permission fails; successful probe never authorizes denied client |
| AE5 | Mock K3s/RKE2 private SSH fetch and certificate SANs | Correct join port and controller1; local kubeconfig uses stable API URL, credentials preserved/no stdout secrets; no TLS bypass, jump storage or service restart during recovery |
| AE6 | VM-only `default` | API outputs null, no cluster API LB or fetch; baseline VM functionality remains separately tested |

These are specified, not executed tests. Live approval must separately verify
real client-source/probe behavior, effective NSGs and guest firewalls, valid TLS,
allowed and denied workstation connectivity, and HA backend removal.
