# ADR-03 — Uniform project-first inputs and local operational data

**Status:** Approved target; documentation complete, runtime migration pending.

## Context

Inputs and generated files currently share `env/`; only OVH has an explicit
project namespace, and runtime aliases (`OVH`, `AZ`, `KVM`) differ from provider
directory names. This makes the same logical deployment harder to locate and
mixes declarative inputs with sensitive operational material.

## Options

1. Keep provider-first paths and OVH exceptions: minimal churn, inconsistent
   project boundaries and mixed data lifecycles.
2. Use one project-first layout with separate inputs, credentials, artifacts,
   backend material, and plans: selected.

## Decision

Adopt the [repository layout contract](../00-repo-contract.md#layout) for every
provider. It defines project paths, lower-case provider IDs, artifact filenames
and execution/observation roles; backend-specific paths are delegated to the
[shared backend spec](../specs/backends.md). Project documentation and
declarative inputs live in `live/`;
credentials and generated material live in ignored `.local/`.

This supersedes path conventions in ADR-01, not its independent-stack,
per-cluster-key, or bastion ownership decisions. The new public-key lookup
must preserve cluster-before-bastion key generation and explicit overrides.
No new credential variable schema or read-only IAM guarantee is implied.
Azure and libvirt use `clusters` for their existing roots; OVH retains
`clusters`/`bastion`. [ADR-06](ADR-06-azure-standalone-jump-vm.md) additionally
approves a new Azure `bastion` root and target `providers/azure/clusters/`
source move. Preserve existing resource/state/workspace identity through
approved mapping. Exact paths/root mappings live in the contract; no source
move or new infrastructure is implemented by this documentation.
[ADR-04](ADR-04-shared-backend-selection.md) separately defines backend
selection policy; layout adoption does not activate that policy.

## Consequences and migration boundary

This decision does **not** make new paths executable. Legacy CLI aliases,
`env/` inputs/artifacts, credential loaders and backend/plan locations remain
operational until their applicable migration gates close. Existing
safe templates remain in place; schema changes still update them.

Before runtime changes, settle project assignment
for legacy deployments and instance/workspace mapping, then implement the
approved [identity/credential contract](../specs/credentials.md).
Expected identities live in non-secret `live/<project>/identity.json`;
matching native auth needs no password/env file. GitOps scaffolding/Secrets remain legacy context outside the active
architecture and migration gates; runner transport is not required.
Update all in-scope path producers,
consumers, templates, ignore rules, and tests coherently; track work in the
[migration checklist](../plan/phase-15-project-first-layout.md).

Expected infrastructure impact is no resource or state-address change. Prove
that with reviewed no-op plans before adoption; file relocation must not
silently select a fresh workspace or backend. Any state/backend migration
requires separate approval, backup, and recovery verification.

Rollback of a future runtime migration must retain the old inputs, backend
identity, and protected operational files until parity is proven. Reverting
path consumers must not regenerate keys or overwrite newer state. This
documentation-only change moves no files or state and needs no infrastructure
rollback.
