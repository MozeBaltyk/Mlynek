# Project-first layout — umbrella and migration gates

> Historical migration plan, not an active new-build prerequisite. Follow
> [phase 21](phase-21-greenfield-development.md) for standalone development.

## Goal and scope

Uniform provider inputs grouped by project, separated from credentials and
generated material. Exact paths live in the
[contract](../00-repo-contract.md#layout); rationale in
[ADR-03](../decisions/ADR-03-project-first-layout.md).
Approved target stacks are `azure/clusters`, `azure/bastion`, `libvirt/clusters`,
`ovh/clusters` and `ovh/bastion`. Existing state/workspace identities remain
unchanged. [Phase 20](phase-20-azure-jump-vm.md) separately tracks the new Azure
jump root and reviewed source-root split; deployment-specific identity mappings
still need approval. The original four-root layout work does not wait for
new infrastructure or backend parity.

## Status and ordered implementation

- [x] Approve target layout and record the decision.
- [x] Align contract, relevant specs, and architecture references; label
      unmigrated runtime examples rather than presenting new paths as usable.
- [x] Split layout execution into two separately indexed plans; the checklists live
      there rather than duplicating the runtime backlog here.
- [ ] Complete [phase 16 — live inputs](phase-16-live-inputs.md):
      settle project/stack/instance mappings, migrate input discovery and all
      input callers, and preserve legacy operational paths through an explicit
      bridge. This phase is independently runnable and does not depend on
      migrated credentials or artifacts.
- [ ] Complete [phase 17 — local operational data](phase-17-local-operational-data.md):
      consume the same context/map; migrate credentials, artifacts, backend
      material and plans behind approval/recovery gates.
- [ ] Complete [phase 18 — shared multi-backend](phase-18-multi-backend.md)
      after phases 16/17: all provider roots × `s3|gitlab|local`, with explicit
      selection and separate state-adoption approvals. Contract:
      [shared backend spec](../specs/backends.md).

The layout plans start with blocking operator decisions, define exact source files
and acceptance assertions, and distinguish existing recipes from proposed
test/migration interfaces. No implementation or tests are claimed complete.

## Gate

GitOps and runner transport are out of scope, not dependencies or gates.
Backend parity is a separate pending phase, not a result of moving files.

Documentation gate: target and current runtime are unambiguous, links resolve,
and the diff passes whitespace checks. No runtime, secret, or state changes
are part of this phase's completed documentation work.

Runtime gate (pending): all consumers use the same project/provider/stack/instance
identity, no secrets enter `live/`, existing keys are preserved, and reviewed
plans show no unintended cloud changes or fresh state. Phase 17 separately
gates local-file resource effects; a file copy does not make Terraform state
follow its new filename. Offline tests and authenticated adoption are separate
gates; no live cloud plan is required by ordinary offline tests.

Do not treat these plans as authorization for apply, destroy, paid actions,
backend migration or state surgery. Retain protected legacy files and a tested
rollback route until the applicable phase's adoption gate closes.
