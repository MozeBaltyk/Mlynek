# Azure architecture

Create independent `providers/azure/clusters/` and
`providers/azure/bastion/` roots. Each uses the
[standard layout](../../00-repo-contract.md#layout) and its own backend/state.
The Go `mk` CLI performs explicit workstation sequencing and invokes runtime
tools directly; Just is developer-only. Azure resource graphs remain OpenTofu
responsibility, not a separate CLI dependency engine.

```text
workstation -- source-restricted, verified SSH --> jump VM
       local client identity -- approved peering --> private nodes
workstation -- source-restricted HTTPS/TLS --> public Standard API LB
private nodes -- cluster-owned NAT Gateway --> package/image services
```

The jump root owns an independent resource group, network/subnet, static public
IP, stable private NIC address, NSG and VM. The cluster owns its VNet/subnet,
private node NICs, managed data disks/VMs, both peering directions and node NSGs.
Handoff is explicit non-secret input/output data, never circular remote-state
reads or cross-stack credentials. Networks must not overlap.
[Jump schema/lifecycle](../../specs/azure/bastion.md) and
[cluster jump input](../../specs/azure/inputs.md#cluster-side-jump-input) fix
exact fields and foundation/convergence ordering.

Nodes have no public NIC association. The jump only forwards explicitly
allowlisted node SSH; empty destinations deny. Local client keys, kubeconfigs
and credentials never leave the workstation. Independent trust/public
authorization must exist before dependent SSH readiness.

Cluster-owned Standard API LB uses private controller backends, explicit
operator CIDRs and distinct platform health-probe rules. Client data retains
its original source; TCP probe success is not Kubernetes readiness.
Stable LB-IP/DNS identity supplies TLS SANs and the local kubeconfig endpoint.
[Endpoint contract](../../specs/azure/endpoints.md) defines fields and fixtures.

Cluster-owned Standard NAT Gateway, distinct static outbound public IP and
exact owned-node-subnet associations complete **before VM boot/cloud-init**.
No external egress appliance, jump routing or additional root is required.
API rules disable automatic outbound SNAT. NAT is not an inbound administration
path or destination firewall; association affects every VM sharing a subnet
and carries additional cost. [Outbound contract](../../specs/azure/outbound.md)
defines ordering, outputs and AN1–AN6.

Mixed standalone VMs use their separately selected protected transport and
default nonmember bootstrap; no global proxy routes them through an unrelated
allowlist. Data disks need real allocation/attachment and stable image/device
paths, never a fictional WWN derived from LUN.

All implementation/fixtures are new deliverables under the
[greenfield roadmap](../../plan/phase-21-greenfield-development.md).
This architecture is not a record of deployed validation or upgrade approval.
