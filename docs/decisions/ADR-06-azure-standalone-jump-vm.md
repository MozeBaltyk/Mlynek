# ADR-06 — Azure standalone SSH jump VM

## Status and decision

Approved target; not implemented. Azure Kubernetes controllers/workers must be
private-only. Their SSH/bootstrap access uses a self-managed SSH jump VM,
not managed Azure Bastion or an assumed existing VPN.

Split Azure into independent target roots `providers/azure/clusters/` and
`providers/azure/bastion/`, with corresponding project-first stack paths.
The current `providers/azure/` single root remains runtime until a reviewed
move; retain its resource addresses, state ownership and approved workspace
mapping. Creating the new bastion state is not migrating cluster resources.

The jump root owns its own network/VM and can serve multiple explicitly
connected cluster networks. The cluster root owns its cluster network and
cluster-to-jump connectivity; exchange non-secret values explicitly, never
credentials or circular remote-state reads. Details:
[Azure bastion contract](../specs/azure/bastion.md).

## Security and scope

Public SSH ingress to the jump host is source-restricted. Node SSH comes only
from the jump's private address through approved routes/firewalls.
[ADR-05](ADR-05-bastion-jump-host-only.md) applies: local client identities,
verified host keys, no agent forwarding, administrative credentials, runner
or whole-directory synchronization on the jump host.

The target backend matrix becomes **five roots × three backends**. Historical
adoption still starts with four existing roots; the new Azure jump root has
no legacy state to import. No infrastructure changes are authorized here.

The API decision is now to reproduce OVH's restricted public L4 endpoint using
an Azure-native Standard LB, not public node NICs or API transport through the
jump host. [Endpoint contract](../specs/azure/endpoints.md) defines probe/source
filtering differences, stable TLS identity and local kubeconfig access.
Node outbound is now approved as [cluster-owned managed NAT](../specs/azure/outbound.md)
with a separate public IP; the added cost is acknowledged but no cloud operation
is authorized. No sixth root or external egress prerequisite is introduced.
Workload destination/ingress policy stays separate. Do not copy OVH VLAN/IPAM/
NIC-attachment semantics or insecure caller discovery into Azure.

## Consequences and migration

This adds VM/network cost and an independently operated SSH service, but keeps
cluster client credentials local and allows controlled multi-cluster access.
Required image, size, address spaces and public authorization keys are explicit
inputs, not guessed operational defaults.

Before runtime changes: review source-root relocation, back up authoritative
state/keys, freeze conflicting writers, prove identity preservation and assess
private-network replacements/provisioner changes. Preserve working access until
the replacement is tested; no implicit public-node fallback or state surgery.
Rollback retains protected original inputs/state and approved connectivity,
never stale state or regenerated credentials.
