# ADR-05 — Bastion is a jump host, not an administration workstation

## Status and context

Approved target; runtime remediation and acceptance remain pending.
Independent bastion/cluster states and the project-first/backend decisions
are unchanged. This decision supersedes any full-artifact bastion-sync target
or instruction to preserve that sensitive remote copy.

Current `scripts/sync-guests-info.sh` copies whole cluster artifact directories
to the bastion, including private keys, tokens and kubeconfigs when present.
Its SSH options disable host verification. This violates the approved boundary;
it is implementation debt, not a feature to reproduce.

## Decision

The bastion only authenticates SSH clients and forwards their connections.
InfraFactory, OpenTofu, provider/backend authentication, cluster administration
and artifact recovery execute on the authorized workstation, never the bastion.

Cluster private keys, kubeconfigs, talosconfigs, tokens, state, saved plans and
provider/backend credentials must not be copied to or used on the bastion.
Public SSH authorization keys and minimal non-secret jump configuration
(sshd policy, permitted destinations and NIC settings) are allowed through an
explicit field/file allowlist. No whole-directory artifact sync is allowed.
`hosts.ini` and `ansible.cfg` are workstation administration artifacts, not
bastion recovery backups.

The workstation retains the private identities for both SSH hops. Use local
ProxyJump configuration with explicit identity selection per host; do not
forward an SSH agent or disable host-key verification. The bastion's own SSH
server host key is intrinsic to SSH service, not a cluster administrative key.

Recover existing cluster access locally from protected backups or authorized
state access **only when the required key was actually stored**; otherwise
fail and request the missing backup. Regenerate inventory/config locally from
non-secret connection metadata. Fetch K3s/RKE2 kubeconfig over authenticated
SSH to the controller, through the jump host where necessary. Talos has a
separate authenticated API path, not SSH.

Exact boundaries, metadata, recovery gates and fixtures are in the
[local recovery contract](../specs/local-recovery.md).

## Consequences

Bastion compromise no longer grants a stored cluster administrator identity.
Administrators need independent backend/backup access, trusted host identities
and a workstation; the bastion cannot serve as the credential backup.
State-read access is highly privileged and must remain protected.

Removing existing remote sensitive copies needs an inventoried, explicitly
approved cleanup and incident assessment; this documentation does not delete
files, rotate credentials or authorize infrastructure changes.
