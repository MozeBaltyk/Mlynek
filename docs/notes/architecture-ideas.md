# Architecture ideas

Exploratory notes, not an implemented layout or an approved feature backlog.

## Layout

The [repository contract](../00-repo-contract.md#layout) now defines the
approved target below; runtime migration remains pending.

Legacy `env/` inputs move to `live/` only through the migration gates:
```text
live/
  <project>/
    README.md
    <provider>/
      <stack>/
        <instance>/terraform.tfvars
```

```text
.local/
├── credentials/projects/<project>/<provider>/
│   ├── execution.env
│   └── observation.env
├── artifacts/projects/<project>/<provider>/<stack>/<instance>/
│   ├── .key.private
│   ├── .key.pub
│   ├── hosts.ini
│   ├── ansible.cfg
│   └── kubeconfig
├── backends/
└── plans/
```

## Backend

Open question: which backends should each provider support? Current OVH S3
and explicit local-state behavior is documented in
[backend guidance](../procedures/ovh-backend.md); no GitLab backend support is
claimed here.


## new ideas

- a `mk` golang command as user interface instead of the justfile, then the justfile become the dev receipes to build, compile, tests unit, etc

```text
./local 
./mk                # Golang command to use this repo
./providers
│   ├── azure       # azure tf code 
│   └── libvirt     # libvirt tf code
│   ├── ovh         # ovh tf code
│   └── shared
│       └── cloud-init              # template render by the providers
│       └── ansible                 # playbooks and roles 
│       └── inventory/hosts.tpl     # inventory generated as tf output
│       └── modules                 # tf modules shared by all providers
./live
justfile            # dev commands to build, compile, run test
```


Based on this article: https://medium.com/@jf.marie/i-built-kubernetes-dev-clusters-that-destroy-themselves-after-6-hours-4c8ff75abd5f

```text
modules/
  talos-image/     one-time import of the Talos image
  talos-cluster/   instances, IPs, data volume, Talos bootstrap, kubeconfig
  platform-apps/   Cilium + Gateway API, ArgoCD, Harbor, GitLab, cert-manager
  ttl-reaper/      the scheduled destroyer
live/
  root.hcl         remote state, provider, common tags
  dev-ephemeral/   one Terragrunt unit per module, explicit dependencies
```

2 ideas here: 
- ttl-reaper, make the cluster auto-destroy by default after 6h. Ephemeral cluster that would be a good features to add.  
- terragrunt usage in the live directory, but I have doubt about the real values that it could bring. Currently I manage with tofu workspace and dependencies between resources... 

## My recommendation for Mlynek
Keep Just + OpenTofu + workspaces for now.

I would prioritize:
1. Standardizing provider module inputs and outputs.
2. Introducing reusable cluster profiles.
3. Adding Talos support.
4. Implementing ephemeral environments with TTL.
5. Separating shared infrastructure from disposable infrastructure when necessary.
Reconsider Terragrunt when your justfile starts becoming a custom orchestration engine for multiple independent OpenTofu configurations.

Terragrunt solves infrastructure composition at scale. It doesn't necessarily solve a problem that InfraFactory has today.