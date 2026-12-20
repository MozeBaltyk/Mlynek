# OVH provider contract

Implement independent `providers/ovh/{clusters,bastion}/` roots.
[Cluster schema](cluster-schema.md), [jump schema](bastion-schema.md),
[jump lifecycle](bastion-split.md) and [baseline](../baseline.md) are normative.
No old deployed split/migration or old code is a development prerequisite.

## 1. Credentials and region

Verify OVH account/service and independently scoped OpenStack token project
through [credentials](../credentials.md). Matching native env/profile auth is
allowed without mandatory env/password files; no fallback/account switching.
One explicit region per cluster/jump; shared jump serves only that region.
No credentials or native auth override variables in committed tfvars.

## 2. Private network and addresses

Cluster owns its OVH private network/subnet from private CIDR/VLAN.
IPAM assigns masters, workers then standalone VMs from offset 10 for prefix
≤28, otherwise 2; reserve last usable host for jump and exclude gateway.
Capacity checks fail before any resource creation.
Reserve Kubernetes node addresses through managed Neutron ports before gateway
creation, then attach those exact ports to Nova VMs. Static netplan/config-drive
uses DHCP-disabled subnets; node boot waits for usable DNS/outbound.
No reserved gateway/SNAT port may claim a node address.

## 3. Node topology

Kubernetes masters/workers are private-only, SSH through the selected jump.
Standalone VMs have private/public endpoints with explicit restrictive
administrative sources and their own default nonmember bootstrap.
Eligible active Ubuntu image and exact requested flavor are verified in-region,
not chosen by arbitrary API order. Exact regional image ID/digest is supplied
through reviewed setup/catalog. Role/serial naming and disk limitations are
specified in schema; initial block extra-disk attachment is unsupported.

## 4. Kubernetes API load balancer

Native Octavia TCP/6443 passthrough uses every private controller backend,
round-robin pool, TCP monitor delay 5, timeout 3, max_retries 3.
Node ports precede native gateway/FIP creation; teardown reverses dependencies.
Kubernetes requires enabled LB, explicit nonempty operator ingress CIDRs and
configured jump. Endpoint is LB FIP or explicit operator-managed DNS.
No automatic caller-IP addition, world-open default or node public-IP fallback.
TLS terminates at the Kubernetes API, with stable endpoint SANs.

Workload TCP/80 and /443 passthrough listeners use explicit backend ports and
separately restricted CIDRs (defaulting to explicit API CIDRs when omitted).
Only configure workload listeners when ingress is enabled; never guess RKE2
NodePorts from K3s defaults. Application TLS terminates at ingress, not LB.
Verify both allowed/denied client paths and probe/backend health independently.

## 5. Jump boundary

Kubernetes requires explicit bastion endpoint; no topology toggle/public-node
fallback. Jump is forwarding-only, with workstation-local client identities,
strict trust on both hops, no agent forwarding and no directory sync.
Empty destination allowlist denies forwarding. Converge public keys, NIC/
netplan and PermitOpen without replacing the shared VM.

## 6. Storage attachments

Typed `storage.NFS`/`storage.Object-storage` maps attach by role logical keys.
Reject undefined keys, unusable exports/retention/size/region combinations
before execution. Create scoped storage credentials only for selected nodes;
never output or transfer their secrets to jump. Mounted identity, not merely
installer exit status, proves usable storage.

## 7. Outputs

Cluster returns first_master_name, cluster_nodes, kube_api_load_balancer,
non-secret storage metadata and kubeconfig_command. Jump returns name,
public_ip, private_ips, cluster_node_ips, ssh_command and converge.
Exact shapes/nulls are in schemas. Hints are not commands to execute blindly;
no private-key/token outputs or raw state/output dumps.

## 8. Replacement and recovery

Replacement targets `openstack_compute_instance_v2.vms[NAME]` after approval.
Blind first-controller replacement is refused; require verified datastore
snapshot/distribution restore. Use console/rescue for independently authorized
SSH repair, never public node NIC/LB SSH/password fallback.
Local recovery preserves existing bytes and never applies/rotates/recreates.
Shared jump teardown requires all served dependencies detached.

## 9. Acceptance

OC1–OC7, B1–B7, N1–N3 and shared SB/R/CL/C cases cover single/HA/mixed/manual
and default-only deployment plus all three backends. Talos is planned/non-gating.
Use [standalone acceptance](../rebuild-acceptance.md), not old test paths.

## 10. Backends

Both roots implement [S3/GitLab/local](../backends.md) with independent state
and explicit initialization. GitLab has one endpoint per tuple/default native
workspace. No implicit local default or remote outage fallback.
