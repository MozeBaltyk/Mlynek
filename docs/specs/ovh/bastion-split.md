# OVH standalone jump architecture and lifecycle

Two independent roots exist from the first build: clusters and bastion.
This name describes ownership, **not an operation to split existing state**.
Exact fields/outputs: [jump schema](bastion-schema.md),
[cluster schema](cluster-schema.md). Layout: [contract](../../00-repo-contract.md#layout).

## 1. Goal

One region-scoped jump VM serves explicitly configured non-overlapping private
clusters. It authenticates SSH and forwards only approved node TCP/22
destinations. It never runs InfraFactory/OpenTofu or stores cluster client
private keys, tokens, kubeconfigs, provider/backend credentials, state or plans.

## 2. Ownership and attachment

Cluster owns private network/subnet, node ports, VMs, gateway/LB/FIP and storage.
Jump owns its public VM/endpoint and each attached per-cluster Neutron port.
Discover exactly one approved regional network/subnet using explicit VLAN/CIDR;
zero/ambiguous matches fail. No shared or circular remote-state reads.
Network exists before attachment; public authorization keys are local output
from key generation before node boot. Jump never needs a running cluster to
obtain public keys or exact deterministic destinations.

## 3. Address and key handoff

Cluster node IPAM and reserved jump address follow the
[schema formula](bastion-schema.md#address-and-output-shapes).
Served map keys are logical cluster instances, not workspace names.
Default public-key path is the selected cluster's protected local artifact
`.key.pub`; the workstation reads only public authorization content.
An explicit validated local public-key override is allowed; private keys never
cross. Reconcile addresses/keys without replacing the shared VM.

## 4. Network and trust

Jump TCP/22 source set is explicit nonempty authorized IPv4 CIDRs; no caller
discovery or world-open default. Node SSH source is only the reserved jump IP
in its connected private subnet. No LB SSH listener or public node NIC.
MAC matching binds sorted cluster aliases ens4, ens5, …; never assume hotplug
enumeration. Netplan/static route checks prevent asymmetric private default
routes from breaking the public SSH return path.

Disable password/root login, agent/X11/remote forwarding, tunnels and IP
routing/NAT. Local forwarding allows only exact approved `<node-ip>:22`.
Empty served map emits `PermitOpen none`, never unrestricted forwarding.
Independent pinned host keys/CA and preinstalled public authorization precede
probes; no circular retrieval through an unverified SSH session.

## 5. Local convergence

Converge only minimal non-secret public keys, netplan/NIC settings and
destination policy from the schema's `converge` object. Validate sshd/netplan,
apply changes only through an already authorized path, verify connectivity
before considering convergence successful. Keep a safe independent recovery
path when NIC/sshd changes may interrupt access.
Workstation SSH/Ansible uses local per-hop identities and strict known-hosts.
No inventory/config directory sync; standalone VM routing is per-host.

## 6. Lifecycle and ownership

1. Select/initialize each tuple/backend deliberately; create jump with admin
   public authorization, explicit ingress and empty served map.
2. Independently pin jump trust. Cluster foundation allocates local identities,
   private network/ports and stable destinations before nodes need readiness.
3. Explicitly attach cluster NIC, converge public keys/destinations and verify
   routes/NSG/sshd over the existing authorized operator path.
4. Complete gateway/DNS/outbound dependencies, boot/bootstrap nodes, pin their
   independently supplied host identities, then run bounded local poststeps.
5. Growth/removal reconciles only selected cluster attachments/authorization;
   never replace shared jump as an attachment side effect.
6. Detach all dependencies before destroying jump. Cluster teardown must
   coordinate release of jump-owned attachment ports before network deletion.
   Never let cluster-only status/plan silently mutate another root.

These are operations the new implementation must expose explicitly through
[CLI](../cli.md), not permission to run cloud commands while writing docs.
Acceptance B1–B7/N1–N3 includes deny-empty birth, exact attachment ownership,
missing/ambiguous network rejection, safe detachment and no secret transfers.
