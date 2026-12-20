# Local access recovery and bastion boundary

Normative new-development recovery contract. Implement it as the separate
local `mk recover KIND` workflow; no existing source/provisioner is needed.
Paths follow the [repository contract](../00-repo-contract.md#layout);
backend identity/auth/recovery follow the [backend spec](backends.md).

## 1. Trust and destination boundary

All InfraFactory/OpenTofu execution, backend access, inventory generation and
cluster administration run on the authorized workstation. The bastion only
accepts authenticated SSH and forwards allowed connections.

Never transfer cluster private keys, tokens, kubeconfigs/talosconfigs,
provider/backend credentials, state, saved plans or full artifact directories
to the bastion. Only public SSH authorization keys and explicitly allowlisted
non-secret jump configuration may be installed there: authorized-key entries,
sshd forwarding/PermitOpen policy and required NIC configuration. Unknown
files/fields are denied; no recursive sync or filename-only assumption that
arbitrary content is non-secret. Workstation `hosts.ini`/`ansible.cfg` remain local.

Private client keys for both hops stay local. Host verification is mandatory
for the bastion **and** destination node, using independently trusted host
keys/certificates. An unauthenticated `ssh-keyscan` result is not proof of
identity. No `StrictHostKeyChecking=no`, `/dev/null` known-hosts store, or agent
forwarding. A host mismatch blocks recovery; it does not trigger automatic
replacement, authorization changes or key rotation.

The bastion's own SSH server host key is permitted for its SSH service; this
exception does not permit client identities for authenticating to clusters.

## 2. Recoverable state material

The new shared ssh-keys module declares RSA4096 `tls_private_key.global_key`,
writing private_key_pem verbatim to local `.key.private` and
public_key_openssh to `.key.pub`. Cluster roots call it `module.ssh_keys`.
OVH generated-jump mode calls `module.ssh_keys[0]`; explicit-public-key mode
does not store the private counterpart in its state. Azure jump accepts public
keys only and cannot recover their private counterparts from its state.
Preserve external identities and independent host trust in operator backups.

The protected state-reader verifies actual resource presence, module instance,
state version and expected lineage, then extracts only the existing attributes.
Never infer resource existence from this contract or manufacture missing bytes.
Child sensitive outputs do not become root key-export interfaces. No cluster/
jump root exports private keys, tokens or kubeconfig content.
Optional Talos recovery requires its own existing trusted API credentials;
an SSH key or missing client file does not authorize re-bootstrap.

`tofu output` reads **root-exported values from the selected state**. It is
not a regeneration operation or an arbitrary-resource key export. Do not add
sensitive root outputs just to simplify recovery, and do not dump all outputs.
`sensitive` hides normal display; it does not encrypt state or prevent explicit
JSON/raw output from disclosing values.

State read/backup permission is effectively permission to read all secrets
stored in that state, not just public connection metadata. State is not a
backup of every generated file, external private key, provider API credential,
SSH host trust record or working desired-input configuration.

## 3. Local recovery requirements

1. Select the exact deployment tuple and independently verify backend address,
   native workspace, lineage and expected resource identities. Obtain
   authorized backend/backup access directly from the workstation. Missing
   credentials must not lead to a different backend, empty state or implicit init.
2. Use a protected local recovery directory (0700), restrictive umask and
   encrypted/access-controlled storage/backups. Read state into a protected
   process or 0600 staging file, never terminal output, logs, command arguments,
   shell tracing, CI artifacts or a bastion staging directory.
3. Extract only the existing private/public key attributes from the verified
   resource. Preserve the private-key bytes, including serialization, rather
   than re-encoding or generating another key. Compare the derived public
   identity locally with the recorded public key and a trusted expected
   authorization identity; report only pass/fail, not key bytes or state dumps.
   Missing/ambiguous resource, mismatched key or missing trust record blocks
   recovery. Request backup/operator input; never generate a replacement.
4. Publish `.key.private` atomically at 0600 and `.key.pub` at 0644 in the
   selected local artifact directory, without overwriting conflicting material.
   Regenerate only non-secret inventory/config from the metadata below and
   canonical templates. No plan, apply, import, state edit, provider refresh,
   resource recreation, key authorization change or token rotation is required
   or authorized by recovery.
5. Before connecting, verify the workstation already has a usable bastion
   authorization path and trusted identities for both hops. Restoring a key
   does not authorize it on a bastion. A lost bastion admin key/authorization
   cannot be repaired by relying on access available only through that same
   bastion: use an independent protected backup/operator recovery path.

Host trust cannot bootstrap itself: install public authorization keys before
requiring that access, and pin jump/node public host keys or certificate CA
through independently authenticated provisioning records/operator channels.
Fetching a host key through the same as-yet-unverified SSH connection (including
blind ssh-keyscan acceptance) is not verification. R4 includes this circular
trust failure; recovery stops without changing authorization or trust policy.

Expose this as a distinct protected local workflow, not replayed deployment
provisioners. [Project-bound authentication](credentials.md) defines
native/role-env identity selection; it does not make state reads harmless or
guarantee every key/provider credential is stored in state.

## 4. Minimal non-secret connection metadata and templates

The local recovery renderer consumes this descriptor, assembled from narrowly
selected **non-secret outputs plus approved desired inputs**. It need not be
a new root output. Adapters must reject missing metadata rather than parse
and execute printed `ssh_command` or `kubeconfig_command` strings.

| Field | Type / meaning |
|---|---|
| `controller_ips`, `worker_ips`, `vm_ips` | Ordered lists of SSH addresses for each role; stable producer order, never re-sort by address; first controller is list index 0 |
| `username` | Validated SSH login from deployment inputs; no password |
| `mode` | Deployment bootstrap mode; only `k3s` / `rke2` enable SSH kubeconfig retrieval |
| `kubernetes_endpoint` | Stable workstation-reachable HTTPS API URL including port, or null when no Kubernetes API |
| `jump` | Null for direct access, otherwise `{host: string, port: number, username: string}`; OVH port22/login equals cluster login; Azure login independent |
| `local_identity_file`, `local_jump_identity_file`, `local_known_hosts_file` | Validated paths to workstation files, not their contents; jump identity may be the same cluster key when already authorized |

Reject control characters/newlines and unsafe template interpolation in
addresses, users and paths. Node addresses must fit the documented transport;
do not infer reachability from the term “public”.
cluster_nodes outputs and inventory use the same selected role endpoints.
Provider outputs supply API/LB details; inputs supply login/mode/DNS/jump.
Missing metadata fails, never silently renders different connectivity.
Honor DNS/LB configuration rather than substituting a floating IP for the
configured TLS identity.

Canonical local inventory contract to implement:

* `[all]` includes `localhost ansible_connection=local`.
* `[CONTROLLERS]`: `controller1`, `controller2`, … with `ansible_host` from
  `controller_ips` in order. Likewise `[WORKERS]`: `worker1`, …;
  `[VMS]`: `vm1`, …. Empty roles retain their group.
* For effective K3s/RKE2 mode, `[K8S_CLUSTER:children]` contains `CONTROLLERS`
  then `WORKERS`; in default-only mode K8S_CLUSTER is empty even if role-named
  VMs exist. Standalone VMS never join it. `controller1` is the fetch controller
  only when it is an intended Kubernetes member.
* Local `ansible.cfg` selects `remote_user`, `./hosts.ini`, the local private
  key path and `host_key_checking = true`. Local SSH configuration supplies
  explicit identity and known-hosts settings for both hosts and ProxyJump.
  Jump identity options must be configured on the jump host entry, not assumed
  to inherit destination `-i` flags. Both entries require
  `IdentitiesOnly yes`, `StrictHostKeyChecking yes`, an explicit protected
  `UserKnownHostsFile` and `ForwardAgent no`. The renderer supplies the same
  local SSH config to direct SSH and Ansible; it must not rely on ambient
  per-user SSH defaults to enforce these settings.

Mixed-transport callers use the target
[per-host SSH connection map](bootstrap-interface.md#5-target-adapters-and-data-safety).
Do not route separately reachable standalone VMs through a controller/worker
jump allowlist merely because a cluster has a bastion.

## 5. Kubeconfig is fetched locally, not backed up on the bastion

For SSH-managed K3s/RKE2 with a controller, known login and existing authorized
elevation, retrieve the controller file via SSH/Ansible from the workstation:

| Mode | Controller path | Required access |
|---|---|---|
| `k3s` | `/etc/rancher/k3s/k3s.yaml` | Authenticated node SSH and authorized `become: true` to read root-owned content |
| `rke2` | `/etc/rancher/rke2/rke2.yaml` | Same |
| `default` / no controller | None | Skip fetch, do not manufacture a kubeconfig |
| Talos | No SSH filesystem contract | Existing valid Talos API client credentials and reachable trusted management endpoint; support scope and recovery adapter remain separately gated |

Implement the local fetch playbook with CONTROLLERS[0]/controller1, authorized
become and protected content handling.
Disabled/manual bootstrap is not proof the file exists: require an explicitly
verified existing installation and access; no installer/bootstrap replay.

Fetch must suppress sensitive task/debug/diff output (no_log on content-bearing
tasks), validate kubeconfig and publish locally0600.

Rewrite only the intended Kubernetes server entry to the approved stable URL,
preserving certificates, keys and contexts; verify its TLS identity and
workstation reachability. Parse kubeconfig structurally; unexpected/multiple
server identities require explicit handling, not a blind global regex rewrite
or silent successful fetch.
For OVH/Azure jump-only Kubernetes, use the configured LB/DNS API endpoint;
Azure's [endpoint contract](azure/endpoints.md) uses direct workstation access
to the source-restricted public LB, not an API tunnel on the jump host.
Recovery fetches the existing kubeconfig without running TLS reconciliation
or restarting controllers; a missing serving SAN is a deployment defect to
review separately, not permission to disable TLS checking.
An SSH hop that reaches a node does not make its private API address reachable
from the workstation. Temporary tunnels are transport sessions, never persisted
user-facing endpoints or a way to bypass TLS checks.
Talos client credentials and `talosconfig` also stay local; do not assume an SSH
key can recover Talos access or re-bootstrap it to retrieve credentials.

## 6. Offline acceptance fixtures

Use synthetic state and disposable keys only, no real backend/state/SSH/cloud.
Implement these inside the new offline acceptance recipe.

| ID | Fixture | Required pass/fail result |
|---|---|---|
| R1 | Disposable generated key resource + matching trusted public identity; role lists of 2 controllers, 1 worker, 1 VM | Local private-key bytes match exactly; modes 0700/0600; aliases controller1/controller2/worker1/vm1 and groups as above; no key rotation or lifecycle command |
| R2 | Missing key resource; external bastion admin key path only; mismatched public identity; wrong backend identity (separate cases) | Fail closed before publication/SSH; no generation, init, refresh, apply or overwrite |
| R3 | Synthetic state and cluster directory contain unique secret sentinels in private key/token/kubeconfig, credentials and unknown files | Operator-visible stdout/stderr, arguments and logs contain no sentinel; simulated bastion filesystem contains no sentinel, state or administration files; only explicitly permitted public keys/jump fields cross |
| R4 | Configured two-hop SSH with local identities and trusted host keys; wrong/missing host trust separately | Successful trace uses local keys for both hops, strict verification and no agent forwarding; mismatch/missing trust fails, never disables checks |
| R5 | Mock K3s/RKE2 controller file and authorized elevation | Fetch targets controller1 and correct mode path; credentials preserved, intended server URL stable/reachable, local kubeconfig 0600; payload never logged or staged on bastion |
| R6 | VM-only, missing controller/file/elevation, Talos mode, unexpected endpoint (separate cases) | VM-only skips; missing prerequisites fail clearly; Talos never attempts SSH fetch; unexpected endpoint cannot produce falsely usable kubeconfig |
| R7 | Backend reachable but no independently usable bastion authorization | Stop and request independent recovery material; do not alter authorized keys or execute lifecycle operations |

These are documented assertions, not passed tests. Any later cleanup of
misplaced sensitive copies requires separately approved inventory/exposure
assessment; never erase the only surviving key/backup automatically.
