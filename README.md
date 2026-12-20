# 🌀 Mlynek

Declarative infrastructure for reproducible VM and Kubernetes environments
across cloud and on-premises providers. 
 
Or

A unified CLI for declarative provisioning and lifecycle management of 
hybrid-cloud infrastructure.

## Overview

**Mlynek** is a modular, provider-agnostic infrastructure framework
for provisioning reproducible virtual machine environments and
Kubernetes clusters across cloud and on-premises infrastructure.

Built on OpenTofu, cloud-init, and Ansible, Mlynek provides a consistent
and declarative workflow for deploying, configuring, managing, and
destroying infrastructure across different providers and environments.

It supports standalone virtual machines, Kubernetes clusters with
configurable control plane and worker nodes, and mixed environments
combining Kubernetes nodes with standalone VMs.

> **Project status:** Mlynek is currently undergoing a greenfield
> implementation. The architecture, specifications, and active roadmap
> describe the target implementation. Unless explicitly stated otherwise,
> the capabilities and CLI examples below are planned, not yet operational.

## Project status

The [repository contract](docs/00-repo-contract.md), specifications and
architecture define a standalone new implementation. The
[phase 21 roadmap](docs/plan/phase-21-greenfield-development.md) is the sole
active development plan; the second docs-only review, implementation and
runtime qualification remain outstanding.

Overview and Key Features retain the project vision. For implementation
scope, the normative docs take precedence: `mk` is the planned operational
entry point, Just is developer-only, and reusable profiles and automated
ephemeral TTL cleanup are future milestones, not implemented capabilities.

## Key Features

- ☁️ **Multi-provider infrastructure**
  - Libvirt/KVM (local or remote)
  - Microsoft Azure
  - OVHcloud

- 🌍 **Multi-environment management**  
  Manage multiple independent environments from a single codebase
  using OpenTofu workspaces and environment-specific `tfvars` files.

- 🧩 **Modular infrastructure**  
  Define reusable infrastructure components with a consistent
  configuration interface across supported providers.

- 📋 **Declarative configuration**  
  Define your environment topology, node roles, compute resources,
  and bootstrap configuration through a single configuration file.

- 💾 **Flexible state management**  
  Support for multiple OpenTofu state backends:
  - Local filesystem
  - S3-compatible object storage
  - GitLab-managed OpenTofu/Terraform state

- ⚙️ **Automated bootstrapping**  
  Provision and initialize machines using cloud-init:
  - Standalone virtual machines
  - K3s Kubernetes clusters
  - RKE2 Kubernetes clusters

- 🚀 **Post-provisioning configuration**  
  Extend and customize nodes using optional `ansible-pull`
  for ongoing configuration management.

- 🛠️ **Day-2 operations**  
  Perform post-deployment maintenance tasks, including Kubernetes
  API server TLS certificate reconciliation.

- ⏳ **Ephemeral environments**  
  Define an `expires-at` timestamp to support TTL-based environment
  lifecycle management and automated cleanup.

- ⌨️ **Consistent command-line workflow**  
  Use `just` as a unified entry point for infrastructure validation,
  planning, provisioning, maintenance, and destruction.

## Architecture

```text
non-secret desired configuration
  -> mk: context, identity, backend safety and explicit lifecycle sequencing
  -> provider roots: cloud/hypervisor resources
  -> normalized nodes
  -> shared cloud-init, readiness and per-host SSH/Ansible
  -> protected workstation-local artifacts and validation
```

| Component | Responsibility |
|---|---|
| Go `mk` CLI | Validate selectors and identity, manage backend operations/locks, orchestrate reviewed lifecycle commands and local recovery |
| OpenTofu | Own resource graphs, plans and state within each independent root |
| Provider roots | Allocate infrastructure and supply typed node/bootstrap inputs |
| Shared modules and cloud-init | Provider-neutral keys, IPAM, bootstrap rendering and local Ansible artifacts |
| Ansible | Prove intended cluster readiness, reconcile API certificate SANs and fetch local kubeconfig |
| Just | Developer build, formatting, lint, unit and offline acceptance workflows |

`mk` invokes runtime tools directly, never Just. Shared modules consume normalized
nodes rather than raw provider resources; roots exchange explicit non-secret
handoffs, not credentials or remote-state dependencies.

Azure/OVH controllers and workers are private-only, reached through protected
SSH jumps. Jumps forward approved destinations only; provisioning, private
client keys, credentials, state, plans and kubeconfigs stay on the workstation.
libvirt permits protected direct SSH or an optional jump. Strict host
verification and local per-hop identities are mandatory; agent forwarding and
whole-directory synchronization are prohibited.

Node, bootstrap, management and Kubernetes API endpoints are distinct. Cloud
Kubernetes APIs use restricted public L4 endpoints, not public node IPs or SSH
tunnel URLs. Azure cluster roots own peering, API load balancing and managed
NAT; OVH uses its native gateway/floating-IP/load-balancer topology.

See the [general architecture](docs/architectures/00-general.md) and
[provider baseline](docs/specs/baseline.md) for ownership and constraints.

## Supported providers

The target implementation covers the following providers; support is not yet
runtime-qualified.

| Provider | Planned roots | Required modes | Talos |
|---|---|---|---|
| Azure | `providers/azure/clusters/`, `providers/azure/bastion/` | default, K3s, RKE2 | Unsupported |
| OVHcloud | `providers/ovh/clusters/`, `providers/ovh/bastion/` | default, K3s, RKE2 | Planned, non-gating |
| libvirt | `providers/libvirt/` (clusters) | default, K3s, RKE2 | Experimental opt-in, non-gating |

Each of the five roots must support all three backends: **15 backend cells**.
There is no separate NAT, GitOps or libvirt-bastion root. GitOps and
old-deployment/state adoption are outside the initial scope.

## Prerequisites

The following requirements describe the target implementation, not an
already available deployment toolchain. Exact test-target versions and setup
requirements live in the [dependency manifest](docs/specs/dependencies.md);
selected versions are not certified runtime compatibility.

| Tool | Purpose / requirement |
|---|---|
| `mk` | Planned public Go CLI; an approved compatible binary is required for operations |
| OpenTofu | `>= 1.10.0, < 2.0.0`; resource graphs, plans and state |
| OpenSSH client | Verified direct or jump-host SSH connections |
| Ansible and Python | Cluster post-provisioning and node configuration, as applicable |
| kubectl | Kubernetes observation with an explicitly selected local kubeconfig |
| Just | `>= 1.0.0`; developer workflows only |
| Go | Builder-only; proposed `>= 1.26, < 2`, with exact patch/checksum pending approved setup |

Operators using a distributed `mk` binary do not need Go or Just.
Tools and reviewed dependencies must be supplied separately; the CLI must not
install packages or change the host.

### Provider and backend access

- **libvirt/KVM:** authenticated local or remote libvirt access, a writable
  storage pool, usable network and reviewed guest image.
- **Azure:** a subscription, verified project-bound identity, resource/network
  quotas and permissions for the jump, API load balancer and managed NAT.
- **OVHcloud:** OVH and OpenStack API authentication bound to the same Public
  Cloud project, regional quotas and gateway/floating-IP/load-balancer access.
- **State:** an explicitly selected S3-compatible, GitLab HTTP or protected
  local backend. There is no automatic local-backend fallback.

## Configuration and layout

A deployment is selected by the case-sensitive tuple
`project/provider/stack/instance`, independent of native workspace or cloud
resource names. The target layout is:

```text
live/<project>/
  README.md
  identity.json
  <provider>/<stack>/<instance>/
    terraform.tfvars
    backend.json
.local/
  bin/mk
  credentials/projects/<project>/<provider>/
    execution.env
    observation.env
    deployments/<stack>/<instance>/secrets.json
  artifacts/projects/<project>/<provider>/<stack>/<instance>/
  backends/
  plans/
providers/
  azure/{clusters,bastion}/
  ovh/{clusters,bastion}/
  libvirt/
  shared/
    modules/
    cloud-init/
    ansible/
    inventory/hosts.tpl
cmd/mk/main.go
internal/
tests/rebuild/
justfile
```

`live/` is version-controlled, evolving **non-secret desired configuration**:
`identity.json` supplies expected authorities, tfvars describe infrastructure,
and `backend.json` describes the state destination. Secrets are separate.

`.local/` is ignored, protected, **persistent operational storage**, not a
disposable scratch directory. Credentials, keys and authoritative local state
need backups; only explicitly regenerable caches/configuration may be discarded.
See [credentials](docs/specs/credentials.md) and [backends](docs/specs/backends.md).

## Planned operator workflow

These are CLI contract examples, **not commands available in this checkout**.
After implementation and separately approved dependency setup, use an approved
`mk` binary in PATH:

```sh
# Offline discovery and context inspection; no credentials or network.
mk contexts --project example-project
mk --project example-project --provider libvirt --stack clusters --instance example-cluster context

# Explicit first backend initialization; no infrastructure creation.
mk --project example-project --provider libvirt --stack clusters --instance example-cluster backend-init create

# Validate and save a plan for review; neither applies infrastructure.
mk --project example-project --provider libvirt --stack clusters --instance example-cluster validate
mk --project example-project --provider libvirt --stack clusters --instance example-cluster plan
```

Deploy, foundation, convergence, replacement and destruction require matching
reviewed plans and explicit approval. Cloud stacks additionally require explicit
jump/foundation/convergence sequencing before node boot; cluster commands never
implicitly deploy or destroy a shared jump. Observation and recovery are separate
boundaries; recovery extracts existing material locally without applying,
rotating keys or recreating resources.

See the [CLI contract](docs/specs/cli.md) for signatures, approval semantics,
stack ordering and failure behavior.

## Development

The current `Containerfile`, `helm/`, `scripts/` and `justfile` are inherited
execution-environment scaffolding, not the implemented `mk` architecture.
Discover existing recipes with `just --list`; `just test` checks that
scaffolding only. Current `just build` builds the toolkit image, **not `mk`**,
and current deployment recipes manage the toolkit, not provider infrastructure.

The roadmap calls for developer `just build` (producing `.local/bin/mk`),
`just fmt`, `just lint`, `just test` and `just test-rebuild-offline`.
These target meanings/recipes must be implemented; they are not all available
today.

## Validation and testing

Acceptance covers all five roots and three backends, required cluster modes,
VM-only and mixed roles, security boundaries and failure cases. Unit/offline
fixtures do not prove live permissions, network isolation, HA or compatibility.
Real-tool integration and disposable live qualification require separate
evidence; paid/cloud/destructive operations require explicit authorization.

See [standalone acceptance](docs/specs/rebuild-acceptance.md) for pass/fail gates
and [features and testing](docs/specs/features-and-testing.md) for test layers
and release qualification.

## Roadmap

The [phase 21 roadmap](docs/plan/phase-21-greenfield-development.md) defines
the implementation order:

1. Complete the second docs-only review.
2. Build the Go CLI foundation, schemas, identity handling and backend safety.
3. Implement shared bootstrap modules, provider roots and network boundaries.
4. Complete lifecycle/recovery commands and offline acceptance.
5. Qualify real-tool integrations and separately approved live deployments.

Reusable profiles and ephemeral TTL cleanup follow as later milestones, not
initial acceptance requirements.

## Documentation

| Document | Purpose |
|---|---|
| [Repository contract](docs/00-repo-contract.md) | Entry point, authority, layout and contributor rules |
| [Baseline](docs/specs/baseline.md) | Required provider capabilities and initial scope |
| [Architecture](docs/architectures/00-general.md) | Component ownership and dependency flow |
| [Dependencies](docs/specs/dependencies.md) | Tool/provider constraints and selected test targets |
| [CLI](docs/specs/cli.md) | Public commands and lifecycle safety |
| [Bootstrap](docs/specs/bootstrap-interface.md) | Shared node, cloud-init and readiness contracts |
| [Local recovery](docs/specs/local-recovery.md) | Existing-artifact recovery and trust boundaries |
| [Acceptance](docs/specs/rebuild-acceptance.md) | Standalone fixtures and pass/fail gates |
| [Features and testing](docs/specs/features-and-testing.md) | Feature stages, test layers and release qualification |
| [Active roadmap](docs/plan/phase-21-greenfield-development.md) | Ordered implementation deliverables |

Earlier plans and decisions are historical context unless restated by a spec.
`docs/troubleshooting/` retains operational lessons; `docs/notes/` is user-owned
and non-normative.
