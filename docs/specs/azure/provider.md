# Azure provider contract

Implement `providers/azure/{clusters,bastion}/` as independent roots.
[Baseline](../baseline.md), [cluster inputs](inputs.md), [jump](bastion.md),
[API](endpoints.md), [outbound](outbound.md) and this output contract are
sufficient without any earlier source tree.

## 1. Credentials and region

Use verified project-bound Azure native authentication per
[credentials](../credentials.md). Provider IDs/secrets are not required tfvars.
Pin the verified subscription; never switch accounts implicitly. One explicit
region per deployment; catalog/quota/ownership checks fail before creation.

## 2. Network and addresses

Kubernetes nodes have private NICs only. Independent jump networking connects
through cluster-owned two-way peering and restrictive NSGs. No managed Azure
Bastion, public-node SSH, gateway-transit or jump-router fallback.
Cluster owns Private DNS zone/A records linked to its VNet from cluster.domain.
NIC addresses are Azure-allocated; no guest network config is rendered.
API uses a Standard public LB with restricted client CIDRs and distinct probe
rules. Cluster-owned managed NAT supplies node outbound before boot.
Standalone VM public endpoints, if explicitly configured by their protected
transport, are not Kubernetes-node endpoints or unrestricted ingress.

## 3. Nodes and images

Role-based names use selected catalog hostname prefix. Image version is explicit
and verified; missing/ineligible images/sizes/devices fail. Allocate/attach
requested managed data disks and resolve stable LUN device paths; never invent
a WWN. Private controller join ports and stable API SANs remain distinct.
Resolved addresses may be unknown during planning; dependencies enforce ordering.

## 4. Security

Node SSH source is only the selected jump private IP. Workstation client keys,
verified host identities, kubeconfig and provider/backend credentials stay local.
No caller-IP discovery, world-open admin rule or weakened host/TLS checking.
Extra NSG rules cannot bypass mandatory policy.

## 5. Ansible and artifacts

Use ordered private controller/worker addresses and explicit per-host transport;
standalone VMs do not inherit Kubernetes mode or an unrelated global proxy.
Write protected local inventory/config/identities/kubeconfig; missing readiness
proof is a bounded error. No artifact directory sync to jump.

## 6. Lifecycle

Default-only VM mode works with no controller; skip API/Kubernetes fetch safely.
`replace NAME` targets exactly `azurerm_linux_virtual_machine.vms[NAME]` after
approval/dependency guards; first Kubernetes controller blind replacement is
blocked pending supported backup/restore. Shared jump destruction checks all
served clusters. Lost local files use recovery, never VM recreation.

## 7. Acceptance

AZ-I1–AZ-I6, AZ-O1–AZ-O3, N1–N3/N5, AB1–AB7, AE1–AE6, AN1–AN6 and shared
SB/R/CL/C cases cover default/K3s/RKE2 single/HA/mixed/manual cases.
Talos is unsupported. Fixture expectations are requirements, not executed proof.

## 8. Backends

Each root supports explicit S3/GitLab/local per [backends](../backends.md).
NAT is in cluster state; five roots × three remains 15 cells.

## 9. Output schema reference

Root `cluster_nodes`:

| Field | Type / value |
|---|---|
| `controller_ips`, `worker_ips` | Ordered private IPv4 lists |
| `vm_ips` | Ordered selected operator-reachable standalone endpoint list |
| `controllers`, `workers` | Aliases of corresponding role lists |
| `public_ips` | Standalone public node IPs only; excludes jump/API/NAT service IPs |
| `private_ips.controllers`, `private_ips.workers`, `private_ips.vms` | Ordered private NIC lists |
| `private_ips.all` | Concatenation controllers/workers/VMs |
| `public_kube_api_endpoint` | Selected stable API host, no scheme/port; null without Kubernetes |
| `ssh_first_master` | Non-secret local SSH hint or null without controller; strict local SSH config, never executed by adapters |

`kubeconfig_command` is a non-secret local-use command hint using the selected
artifact directory and KUBECONFIG; empty without Kubernetes/controllers.
It neither fetches credentials nor modifies the user's global kubeconfig.
Manual installation must be proved before fetch; user-data false does not
silently disable intended cluster membership.
Additional root outputs `api_endpoint`, `kube_api_load_balancer`,
`jump_attachment` and NAT outputs have exact shapes in linked endpoint/jump/
outbound contracts; no private key/token/kubeconfig content is exported.
Absent role lists are `[]`, not null.

| ID | Mocked fixture | Required result |
|---|---|---|
| AZ-O1 | Private controller .10, worker .11, VM .12 in 10.201.0.0/28, standalone public 203.0.113.12, API 203.0.113.20 | Ordered private roles/aliases; public_ips only VM; stable API host is .20, never node address |
| AZ-O2 | Default-only VM with no controller/worker | Empty role lists, null API/first-master hint, empty kubeconfig command; no invalid controller indexing |
| AZ-O3 | K3s/RKE2 with enabled and manual-userdata variants | Same intended membership; local hint contains no secrets; manual fetch requires existing intended installation proof |
