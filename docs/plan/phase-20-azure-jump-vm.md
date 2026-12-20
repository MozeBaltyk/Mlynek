# Phase 20 — Azure standalone jump VM and private nodes

> Historical old-tree integration plan. Approved Azure jump/API/NAT designs
> are normative in the specs; new development follows
> [phase 21](phase-21-greenfield-development.md), not source relocation/adoption.

## Goal and status

Approved target, runtime pending. Implement
[ADR-06](../decisions/ADR-06-azure-standalone-jump-vm.md) and the
[Azure bastion spec](../specs/azure/bastion.md): separate jump state and private
controllers/workers, no administrative credentials/runner on the jump host.
This plan does not authorize source moves, state changes or paid operations.
API exposure is resolved: reproduce OVH's restricted public L4 endpoint using
the [Azure endpoint contract](../specs/azure/endpoints.md), without public node
NICs or API transport through the jump host. The approved
[project-bound native identity contract](../specs/credentials.md) permits existing
Azure login only for the selected tenant/subscription/role; phase 17 implements
its adapters. No mandatory password/env file or account-switch fallback.
Managed [NAT Gateway outbound](../specs/azure/outbound.md) is also approved:
cluster-owned subnet associations and separate public IP before node boot,
with added costs acknowledged but no permission to provision.

## Dependencies and boundaries

Reuse phases 16/17's tuple/mapping/protected local data interfaces and phase
18's backend contract. Do not make their original four-root layout migration
wait for this new infrastructure or backend parity. Test the future fifth
tuple synthetically; phase 18's completed target is five roots × three backends.
Before real provisioning, the selected backend must be explicitly supported
and initialized with separate new-root ownership.

## Work and gates

- [ ] Implement AB1–AB6, AE1–AE6, AN1–AN6 plus network N1–N5 using synthetic state/catalog/network
  fixtures; assert no admin secrets/whole-directory sync, strict host verification,
  no agent forwarding and no public node addresses.
- [ ] Review the existing Azure source-root move to `providers/azure/clusters/`.
  Inventory relative module/template/script paths, provider lock/config and
  saved-plan assumptions; preserve existing resource addresses and authoritative
  state/workspace mapping. Do not mix the move with state/backend migration or
  private-node replacements. Require protected backups and separately reviewed
  no-apply identity evidence before runtime adoption.
- [ ] Add `providers/azure/bastion/` with explicit required image/size/network/
  source/public-key inputs, independent resource group/network and outputs
  from the spec. No invented operational defaults or managed-Bastion assumptions.
- [ ] Implement cluster-owned peerings and explicit non-secret handoffs.
  Supply a foundation stage that resolves private node NICs and public
  authorization keys without starting SSH-dependent post-steps. Birth the jump
  without cluster dependencies, then converge reviewed keys/destinations locally.
- [x] Record self-contained managed NAT/owned-subnet/public-IP contract and
  AN1–AN6, without an external egress prerequisite or extra root.
- [ ] Add cluster NAT/IP/public-IP/subnet associations and bind VM creation to
  completed egress dependencies, not only Ansible readiness. Verify all intended
  node subnets and no foreign/jump subnet are associated; report subnet-wide
  mixed-VM outbound source changes. Reject forced external-route overrides.
- [ ] Replace node public-IP/readiness/inventory assumptions with private
  addresses and workstation-local ProxyJump. Reuse shared inventory/recovery
  contracts, not OVH VLAN/IPAM/NIC-attach logic.
- [x] Record OVH-equivalent Azure API exposure and provider-specific
  NSG/client/probe/TLS semantics in the endpoint spec; no runtime evidence.
- [ ] Implement Standard LB/static frontend/private backend associations,
  provider-valid probe and separate client-source/probe permissions. Include
  the stable API SAN initially and adapt local kubeconfig/output callers.
  Keep outbound/workload policies separate; no first-node-public-IP fallback.
  Disable LB automatic outbound SNAT; NAT does not replace probe/client
  source rules. Add actual requested data-disk attachment/device-path adapters
  and per-host SSH routing for mixed standalone-VM transports; source metadata
  acceptance alone is not a functional disk or secure transport proof.
- [ ] Add thin project-native Just routing and new-root validation/backend
  fixture coverage; document exact implemented commands only after they exist.
  Stub complete foundation → jump convergence → private-node post-step order.
  Existing root `PROVIDER=AZ just check` must remain a workstation-local
  kubeconfig API observation, now through the stable restricted public LB.
  `ping`/`play` use workstation-local private-node SSH through the jump host.
  Neither context/status nor recovery may invoke deployment/SAN-restart steps
  or upload administrative artifacts to the jump host. Target routing is not
  claimed implemented by existing recipes.
- [ ] Separately request reviewed plan/live approval for new-root cost,
  private-node NIC/NSG replacements, operator access, outage/recovery and cleanup.
  Validate allowed/denied network paths from independent vantage points, second
  cluster attachment and detach without jump replacement. Retain sanitized
  evidence; no live pass is implied by mocks.

## Recovery

Source-only rollback restores verified paths/config, not stale state or
regenerated keys. Network adoption needs its own protected backup and approved
connectivity rollback; never reopen per-node public SSH automatically.
Keep old working access until the replacement path is verified, and block
destruction of shared jump/network resources while dependents remain.
