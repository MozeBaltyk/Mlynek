# ADR-04 — Provider-independent state backend selection

**Status:** Approved target; implementation and adoption pending.

## Context

Only OVH currently selects S3/local explicitly; Azure/libvirt implicitly use
local state. A project-first path alone cannot provide backend parity, and a
logical instance cannot always be represented by a native workspace: HTTP
at the minimum OpenTofu version is default-workspace only.

## Options

1. Keep provider-specific backend policies: leaves inconsistent state security
   and no uniform GitLab option.
2. Select the backend independently per deployment, with explicit addresses
   and one shared lifecycle contract: selected.

## Decision

Adopt [the shared backend spec](../specs/backends.md): all provider roots offer
S3, GitLab-managed HTTP and local state. Non-secret `backend.json` in `live/`
defines selection; generated initialization data, state and plans stay in
ignored `.local/`. Native workspace identity is separate from the logical
tuple. Serialize shared-root operations as well as respecting state locks.
GitOps is outside the active architecture and implementation gates.

## Consequences

This extends ADR-03 without authorizing a backend switch during layout
migration. Existing defaults and exact state addresses remain until separately
approved adoption. Credentials remain provider/backend-native and role-scoped.
No new dependency, provider upgrade or distributed scheduler is needed.

[Phase 18](../plan/phase-18-multi-backend.md) depends on phases 16 and 17.
Expected resource impact is none; backend/state migration, destination auth,
identity maps and remote test permissions remain operator gates. Recovery
must preserve the latest authoritative state, never merely revert paths to
an older copy.
