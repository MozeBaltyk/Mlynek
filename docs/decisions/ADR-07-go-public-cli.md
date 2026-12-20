# ADR-07 — thin Go public CLI, Just developer workflows

## Status and scope

Accepted target for standalone new development, not an implemented binary or
an old-repository migration. Normative behavior:
[CLI](../specs/cli.md); ownership/layout:
[architecture](../architectures/00-general.md).

## Decision

Use a thin Go `mk` executable as the public interface. It owns context/schema
validation, project-bound auth/backend adapters, operation locks, explicit
cross-stack sequencing, lifecycle approvals, status, recovery and readable UX.
Invoke OpenTofu/SSH/Ansible directly using argument arrays and protected
environment/files. OpenTofu retains resource graphs, plans, native state and
locking; infrastructure logic stays in provider/shared modules and playbooks.
No custom dependency engine, planning DSL or generic plugin system.

Keep `cmd/mk/main.go` small and use responsibility-based `internal/` packages.
Prefer the standard library, including parsing/testing/process control; a
third-party command parser is not an initial requirement. Build to ignored
`.local/bin/mk`. Just exposes build/fmt/lint/unit/offline acceptance only;
`mk` never calls Just and deployment recipes do not duplicate the CLI.
Go is a builder dependency, not an operator runtime for distributed binaries.
Existing non-source runtime tools remain explicit dependencies.

## Alternatives and tradeoffs

* **Just + scripts as public CLI:** smaller initial bootstrap, but structured
  parsing, consistent context, locking, cancellation and safe error handling
  spread across shell entry points. Retain Just's developer convenience without
  a parallel shell lifecycle implementation.
* **Thin Go CLI:** one typed/testable boundary and distributable binary, at the
  cost of a build/release process and explicit platform subprocess/lock tests.
  It does not remove OpenTofu, SSH or Ansible or replace their semantics.
* **Terragrunt:** useful when independently composed stacks need broader
  dependency orchestration, but not an initial dependency for five known roots
  with explicit handoffs. Reconsider only for demonstrated composition needs,
  not by creating an equivalent framework inside Go.

## Compatibility, validation and recovery

Use simple supported-schema checks and build version reporting; no speculative
upgrade framework. Preserve the five-root × three-backend matrix and all
identity/trust/no-implicit-init boundaries. Fixtures exercise parsing, safe
subprocesses, cancellation, plan approval, redaction and exact sequencing.
This docs decision makes no state/resource changes. Before implementation,
revising it requires aligned CLI/architecture/roadmap docs; after deployments
exist, never roll back a binary across unsupported schemas or change state
authority as a fallback.
