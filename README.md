<!-- SPDX-License-Identifier: LGPL-3.0-or-later -->
# corbet.cpmd - box basics for rented seedbox accounts

`corbet.cpmd` is an Ansible collection (namespace `corbet`, name `cpmd`, version `0.1.0`) for a rented seedbox
account: a shared Debian 12 (bookworm) virtual machine with no root and one unprivileged user. It provides an
inventory plugin built from sops-encrypted account files, a per-account fact sheet, removal of the provider image's
media stack and rootless Docker, account-level hardening, and a TLS leaf certificate signed by a CA you control.
No task uses `become`, and nothing is installed outside the account's home directory.

`galaxy.yml` declares no dependencies. The box-side helper and some markers keep the `crfs` name they first shipped
with (`~/cold/bin/crfs-agent`, the `crfs hardening` block marker, `CRFS_PORTS`, `CRFS_UNITS`). The
`tools/set-namespace` script rewrites the namespace of this collection and of the sibling collections `crfs` and
`cswd` in the tracked files. No repository that consumes this collection is named in this repository.

## Requirements

* Controller: `ansible-core >= 2.16` (`meta/runtime.yml`), plus `sops`, `age`, and the OpenSSH client tools
  (`ssh-keyscan`, `ssh-keygen`) and `shred`. `gitleaks` is optional and used by the leak scan when present.
* Target: Debian 12 (bookworm), an unprivileged SSH account, password login for the first bootstrap, `python3`,
  `openssl`, `ss`, `screen`, `systemctl --user`, and the cgroup v1 memory controller paths used by the roles.
* The collection is installed from its repository:

```sh
ansible-galaxy collection install git+https://git.corbet.ch/corbet-infra/cpmd.git
```

## Roles

| Role | What it does |
|---|---|
| `agent` | Creates the private `~/cold` tree and installs the stdlib-Python helper `~/cold/bin/crfs-agent` (facts, quota, a minimal SigV4 client) |
| `facts` | Uses the agent to build a JSON fact sheet per account and writes it on the controller |
| `debloat` | Stops the provider image's media stack, torrent clients, and rootless Docker; reports provider-owned restarters |
| `harden` | Sets account modes, writes one restricted `authorized_keys` line, sets `umask 077`, removes "other" bits from our trees, audits listeners, writes a security sheet |
| `tls` | Issues a leaf certificate per box from your CA; the key is generated on the box and the CA key is read from sops |

`agent` does not define variables. Its task file is `roles/agent/tasks/main.yml`; the `facts` role includes it with
`tasks_from: agent.yml` (see [Known issues](#known-issues)).

### `debloat` variables

| Variable | Default | Purpose |
|---|---|---|
| `debloat_stop_comm_regex` | `^(dockerd\|containerd\|containerd-shim.*\|rootlesskit\|slirp4netns\|deluged\|deluge-web\|qbittorrent-nox\|transmission-daemon\|rtorrent\|rtorrent main\|autobrr\|sonarr\|radarr\|prowlarr\|jellyfin\|sabnzbd)$` | Command names stopped by exact PID after the polite steps |
| `debloat_stop_args_regex` | `dockerd-rootless\|/run/user/[0-9]+/docker/containerd\|rootlesskit` | Command-line patterns matched in addition to the command names |
| `debloat_media_comm_regex` | `^(jellyfin\|sonarr\|radarr\|prowlarr\|sabnzbd\|qbittorrent-nox\|transmission-daemon\|autobrr\|Sonarr\|Radarr\|Prowlarr\|Jellyfin)$` | Media-stack apps whose presence triggers the uninstaller |
| `debloat_media_uninstall` | `true` | Run `~/install-media-stack.sh --uninstall` first when an app of the stack still runs |
| `debloat_sigkill` | `false` | Send SIGKILL to processes that ignore SIGTERM for 20 s; off means they are reported |
| `debloat_rtorrent_marker` | `.rtorrentDisable` | Marker file the provider's root cron honours |
| `debloat_report_dir` | `{{ facts_dir \| default((inventory_dir \| default(lookup('env', 'PWD'))) ~ '/../facts') }}/debloat` | Controller directory for the JSON report |

### `facts` variables

| Variable | Default | Purpose |
|---|---|---|
| `facts_dir` | `{{ cpmd_facts_dir \| default((inventory_dir \| default(lookup('env', 'PWD'))) ~ '/../facts') }}` | Controller directory for one JSON sheet per box |
| `facts_probe_ports` | `[9000]` | Ports whose bindability the sheet probes (passed as `CRFS_PORTS`) |

### `harden` variables

| Variable | Default | Purpose |
|---|---|---|
| `harden_home_mode` | `"0750"` | Mode of the account home |
| `harden_private_dirs` | `[.ssh, cold, .config/systemd]` | Directories kept at `0700` |
| `harden_admin_pubkey` | `""` | The one public key allowed to log in (one line); required |
| `harden_ssh_from` | `[]` | Source addresses/CIDRs for `from="..."`; empty means no restriction |
| `harden_authorized_options` | `no-agent-forwarding,no-X11-forwarding,no-port-forwarding` | Options written before the key |
| `harden_allowed_listener_comms` | `[lighttpd, rustfs, versitygw]` | Listener command names that are not a finding |
| `harden_fail_on_unexpected_listener` | `true` | Fail the run when an unexpected listener is found (not in check mode) |
| `harden_tighten_trees` | `[cold, .ssh, .config]` | Trees whose files lose their "other" permission bits |
| `harden_report_dir` | `{{ facts_dir \| default((inventory_dir \| default(lookup('env', 'PWD'))) ~ '/../facts') }}/security` | Controller directory for the security sheet |

### `tls` variables

| Variable | Default | Purpose |
|---|---|---|
| `tls_dir` | `{{ ansible_facts['user_dir'] }}/cold/tls` | Box directory holding `key.pem`, `cert.pem`, `ca.pem` |
| `tls_names` | `[]` | DNS names for the SAN; the first is the CN; required |
| `tls_ips` | `[]` | IP addresses for the SAN |
| `tls_ca_cert_file` | `""` | Path of the CA certificate on the controller; required |
| `tls_ca_key_sops_file` | `""` | sops file holding the CA key; required |
| `tls_ca_key_sops_key` | `ca_key` | Key path of the CA key inside that file |
| `tls_leaf_days` | `825` | Validity of the issued leaf in days |

The role sets the fact `tls_changed: true` when it wrote any certificate material. It declares the mode of `key.pem`
(`0600`) and does not manage the mode of `tls_dir`. It is meant to be called from other roles with `include_role`.

## Box agent

Installed by the `agent` role at `~/cold/bin/crfs-agent` (mode `0700`, Python 3 standard library only). The `~/cold`
tree contains `bin`, `etc`, `tls`, `data`, `status`, and `dl`.

| Command | Purpose |
|---|---|
| `crfs-agent facts <name>` | Print the fact sheet of the account as JSON |
| `crfs-agent quota [--push]` | Write `~/cold/status/quota.json`; `--push` also PUTs it to the account's S3 endpoint |
| `crfs-agent s3 <endpoint> <ca> <env-file> mb\|put\|get\|head\|rm\|ls <bucket> [key] [file]` | Minimal path-style SigV4 client for smoke tests |

| Environment variable | Default | Purpose |
|---|---|---|
| `CRFS_PORTS` | `9000` | Comma list of ports probed by `facts` |
| `CRFS_UNITS` | `rustfs.service` | Comma list of user units reported by `quota` |
| `BOX_NAME` | `~/cold/etc/box-name` or the host name | Name used in the quota document |
| `QUOTA_OUT` | `~/cold/status/quota.json` | Output path of `quota` |
| `S3_ENV_FILE` | `~/cold/etc/s3-ops.env` | Credentials file for `s3` and `quota --push` |

The credentials file holds `S3_ACCESS_KEY`, `S3_SECRET_KEY`, `S3_ENDPOINT`, and optionally `S3_OPS_BUCKET`
(default `crfs-ops`). Credentials are read from the file, never from arguments or output.

## Plugins

### Inventory plugin `corbet.cpmd.sops_accounts`

An inventory source file must end in `sops_accounts.yml` or `sops_accounts.yaml`.

| Option | Type / default | Purpose |
|---|---|---|
| `plugin` | required, `corbet.cpmd.sops_accounts` | Plugin name |
| `sources` | list of dicts, required | Account sources (see below) |
| `known_hosts` | required | Pinned host-key file; relative to the inventory file |
| `auth` | `password` or `key`, default `password`, env `CPMD_AUTH` | Password mode for bootstrap, key mode after the admin key is installed |
| `admin_key` | dict, default `{}` | `file` and `key` of the sops value holding the admin private key; needed for `auth: key` |

| `sources[]` key | Purpose |
|---|---|
| `file` | sops file, absolute or relative to the inventory file (required) |
| `group` | Inventory group (required) |
| `list_key` | Key holding a list of accounts; omit for a single-account file |
| `prefix` | Host names `prefix01`, `prefix02`, ... for a list source |
| `name_format` | Alternative host pattern, e.g. `box-{i}` |
| `index_start` | First index; default `1` with `prefix`, `0` with `name_format` |
| `names` | Explicit host names in sorted order, overriding the generated names |
| `host_groups` | Map of single host names to another group |
| `sort_by` | Entry field used to order and number accounts |
| `sort_regex` | Regex whose first group is extracted from `sort_by` (default `(.*)`) |
| `name` | Host name for a single-account source |
| `host_key` | Entry key holding the host; default `host` |
| `user_key` | Entry key holding the SSH user; default `ssh_user` |
| `password_key` | Entry key holding the SSH password; default `ssh_password` |

Host variables set by the plugin:

| Variable | Value |
|---|---|
| `ansible_host` | Resolved IPv4 address of the host |
| `ansible_user` | SSH user from the entry |
| `ansible_port` | `22` |
| `ansible_python_interpreter` | `/usr/bin/python3` |
| `ansible_ssh_common_args` | Strict host-key checking, ed25519 only, and auth-specific options |
| `cpmd_label` | The provider's host label from the entry |
| `cpmd_index` | Generated index of the account |
| `cpmd_attrs` | Other plain non-secret fields of the entry |
| `ansible_password` | In password mode: a lookup template, never the password itself |
| `ansible_ssh_private_key_file` | In key mode: the temporary key file |
| `cpmd_admin_key_file` | In key mode: the same `0600` file under `/dev/shm`, shredded at exit |

### Lookup plugin `corbet.cpmd.sops`

Returns one value from a sops file; the rest of the file is not decrypted into the process.

| Option | Type / default | Purpose |
|---|---|---|
| `_terms` | required, two terms | sops file and key path |
| `secrets_dir` | string, default `''`, env `CPMD_SECRETS_DIR` | Directory for relative file names; a relative name without it is an error |
| `multiline` | bool, default `false` | Allow a multi-line value such as a PEM |

The key path is a plain key (`ssh_password`) or a dotted path with list indexes (`boxes.3.ssh_password`). Use
`no_log: true` on tasks that handle the result.

## Playbooks

All three take the target group or host through `-e target=...` (`target` is mandatory) and disable fact gathering.

| Playbook | Serial | What it runs |
|---|---|---|
| `corbet.cpmd.facts` | default | The `facts` role |
| `corbet.cpmd.bootstrap` | `1` | `facts`, then `debloat`, then `harden` |
| `corbet.cpmd.sshkey` | `1` | Only `harden`'s `authkey.yml`, then reconnects and pings with the key |

## Usage

1. Create the sops-encrypted account files; see `examples/accounts.sample.yml` for the list layout
   (`host`, `ssh_user`, `ssh_password`, plus any other plain fields).
2. Copy `examples/` next to your playbooks and adjust the paths. The example files use the documentation address
   ranges and placeholders.
3. Pin the host keys with `tools/scan-hostkeys known_hosts` from the directory holding `ansible.cfg`. First contact
   is trust-on-first-use, so compare it from a second vantage point.
4. Run against one account first, then the rest:

```sh
ansible-playbook corbet.cpmd.facts     -e target=host-a
ansible-playbook corbet.cpmd.bootstrap -e target=host-a --check --diff
ansible-playbook corbet.cpmd.bootstrap -e target=host-a
CPMD_AUTH=key ansible -m ping host-a          # after harden installed the admin key
```

An inventory source looks like this (`examples/inventory/accounts.sops_accounts.yml`):

```yaml
plugin: corbet.cpmd.sops_accounts
known_hosts: ../known_hosts
auth: password
sources:
  - file: /path/to/accounts.sops.yml
    list_key: accounts
    prefix: node
    group: cluster
  - file: /path/to/single.sops.yml
    name: host-a
    group: testbox
admin_key:
  file: /path/to/admin-key.sops.yml
  key: admin_ssh_key
```

## Tools

| Tool | Usage | Purpose |
|---|---|---|
| `tools/scan-hostkeys` | `tools/scan-hostkeys <known_hosts file>` | Pin the ed25519 host keys of the inventory hosts; existing entries are never replaced |
| `tools/set-namespace` | `tools/set-namespace <new namespace>` | Rewrite the namespace of `cpmd`, `crfs`, and `cswd` in tracked files and in `galaxy.yml` |
| `tools/leak-scan.sh` | `tools/leak-scan.sh [PATTERNS_FILE]` | Fail on private-key/sops material, identifiers from the patterns file, and `gitleaks` findings |

## Tests and checks

There is no build step; the collection is consumed from its source tree or installed with `ansible-galaxy`.
The tests are shell scripts and are run directly:

```sh
tests/fixture/test-own-procs.sh      # needs python3 and a sleep binary
tests/fixture/test-inventory.sh      # needs ansible, sops, and age on PATH
```

* `tests/fixture/test-own-procs.sh` exercises `roles/debloat/files/own-procs.py` with a renamed `sleep` process.
* `tests/fixture/test-inventory.sh` runs the sops lookup and the inventory plugin end to end with a throw-away age
  key and fake localhost accounts, including key mode and sort ordering.
* `tools/leak-scan.sh` is meant to be run before every push of this public repository.

## Known issues

* `harden_ssh_from` is optional: an empty list means no `from=` restriction. A `from=` list that does not contain the
  controller's address locks the key out; the provider's password login remains the way back in.
* `debloat` cannot stop what the provider restarts as root. A root cron restarts rootless Docker every 5 minutes
  while `dockerEnabled` is true for the account; the role stops the processes and reports this.
* Box-side names keep the `crfs` prefix (`~/cold/bin/crfs-agent`, the `crfs hardening` marker, `CRFS_PORTS`,
  `CRFS_UNITS`) so that accounts already set up are not changed twice.
* The `facts` role includes `corbet.cpmd.agent` with `tasks_from: agent.yml`, while the role ships
  `roles/agent/tasks/main.yml`.

## License

LGPL-3.0-or-later (`LICENSE`, plus the GPL-3.0 it refers to in `COPYING`).
