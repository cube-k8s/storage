# CLAUDE.md

Guidance for Claude Code when working in this repository. This file replaces the Kiro spec in
`.kiro/specs/file-server-ansible/` (requirements, design, tasks), merged with the actual state of the code.

## Project

Ansible project that deploys a **home lab file server** on Debian: **SMB (Samba)** and **NFSv4** shares, both
secured with **MIT Kerberos**. It also includes an optional KDC role, NFS client setup for Kubernetes worker nodes,
**UniFi OS Server**, and management of the VM itself on its KVM hypervisor.

- Realm `CUBE.K8S`, domain `cube.k8s`. The KDC, file server and UniFi OS Server run on the **same VM**
  (`fileserver01` → `file-server.cube.k8s` = `10.10.10.110`, Debian 13, root SSH).
- That VM is the libvirt domain **`file-sever`** (sic) on the hypervisor **`cube`** (`cube.host` = `192.168.1.216`,
  Arch Linux, SSH as `gustavo` + passwordless sudo; root SSH is refused). The VM sits on the internal bridge
  `virtbr1` (10.10.10.0/24) behind the `firewall` VM; the LAN is 192.168.1.0/24.
- VM disks are LVM volumes on the hypervisor: root `cube/file-sever`, `/home` `cube/file-sever-home` (serial
  `uos-home`), data `storage/{socialpro,photos-vol,photos-lib}`, `cube/{postgres-data,gitlab-data}`,
  all mounted under `/srv/shares/` by UUID.
- Clients are `k8s-worker-01..03` (VMs, usually shut off).
- Controller: Ansible from Homebrew (ansible-core 2.22) on macOS.

## Commands

```bash
# Full deployment (KDC + file server on one host)
./scripts/deploy-all-in-one.sh                      # wraps playbooks/all-in-one.yml
ansible-playbook playbooks/all-in-one.yml --ask-vault-pass

# Step by step
ansible-playbook playbooks/kdc.yml --ask-vault-pass        # KDC only (hosts: kdc)
ansible-playbook playbooks/site.yml --ask-vault-pass       # file server (hosts: fileservers)
ansible-playbook playbooks/nfs-client.yml [--limit k8s-worker-01]   # NFS clients (hosts: nfs_clients)
ansible-playbook playbooks/deploy-nfs-client-keytabs.yml   # fetch keytabs from KDC, merge into clients' /etc/krb5.keytab

# Local machine as an NFS client
ansible-playbook -i inventory/localhost.yml playbooks/nfs-client.yml

# Validation
ansible-playbook playbooks/site.yml --syntax-check
ansible-playbook playbooks/site.yml --check --diff   # dry run
ansible-lint                                         # if installed
python3 tests/test_checkpoint5_config.py             # static config checks (run from repo root, needs PyYAML)
python3 tests/test_config_validation.py              # checks that roles contain the expected assert tasks
./scripts/validate-checkpoint-5.sh                   # base infra (Kerberos client, share dirs) on target
./scripts/validate-checkpoint-8.sh                   # file services (ports 445/2049, services enabled)
./scripts/test-kdc-connectivity.sh | ./scripts/test-nfs-mount.sh | ./scripts/verify-users.sh
```

```bash
# Hypervisor / VM definition (memory, vCPUs, extra disks) — shuts the VM down only if memory/vCPUs change
ansible-playbook playbooks/hypervisor.yml [--check]
ansible-playbook playbooks/hypervisor.yml -e libvirt_snapshot_suffix=pre-trixie                          # + root-disk LVM snapshot
ansible-playbook playbooks/hypervisor.yml -e libvirt_snapshot_suffix=pre-trixie -e libvirt_snapshot_state=absent  # drop it

ansible-playbook playbooks/upgrade-debian.yml      # one-release Debian upgrade (12→13), keeps existing configs
ansible-playbook playbooks/unifi-os-server.yml     # UniFi OS Server (podman, /home disk, swap, installer)
```

Use role tags to run part of a play (`--tags samba`, `--tags nfs`, `--tags kdc`, `--tags keytabs`, `--tags verify`).

## Layout

```
ansible.cfg            inventory=inventory/hosts.yml, roles_path=roles, become=True, yaml callback,
                       fact cache in /tmp/ansible_facts, log to ./ansible.log (large, gitignored)
inventory/hosts.yml    groups: kdc, fileservers, unifi_os_servers (all = fileserver01), hypervisors (cube),
                       nfs_clients (k8s workers)
inventory/localhost.yml local NFS-client inventory
group_vars/            fileservers.yml, kdc.yml   → REAL CONFIG + SECRETS, gitignored (vault them)
                       *_example.yml              → committed templates of the above
                       nfs_clients.yml, unifi_os_servers.yml → committed
host_vars/fileserver01.yml
host_vars/cube.yml     libvirt_domains: VM memory/vCPUs/extra disks for the hypervisor
playbooks/             site.yml, all-in-one.yml, kdc.yml, nfs-client.yml, deploy-nfs-client-keytabs.yml,
                       hypervisor.yml, upgrade-debian.yml, unifi-os-server.yml
roles/                 common, kerberos-client, kerberos-kdc, shares, samba, nfs-server, nfs-client,
                       libvirt-domain, debian-release-upgrade, unifi-os-server
scripts/               deploy/validate/test/client-setup helper shell scripts
tests/                 plain-Python static checks (not pytest/Molecule yet)
docs/                  architecture, kdc-setup, client-setup, kubernetes-nfs, permissions, troubleshooting
examples/kubernetes/   NFS PV/PVC, pod, deployment, statefulset manifests
```

File server role order (`site.yml`, `all-in-one.yml`): `common → kerberos-client → shares → samba → nfs-server`.
`all-in-one.yml` first runs `kerberos-kdc` on `kdc`, then waits for port 88 before configuring the file server.

## Architecture

```
Ansible controller ──SSH──▶ file-server.cube.k8s (Debian)
                              ├─ Kerberos KDC (88, 464, 749)   krb5-kdc, krb5-admin-server
                              ├─ krb5 client: /etc/krb5.conf, /etc/krb5.keytab (0600 root)
                              ├─ Samba smbd (445)   security=user, kerberos method="secrets and keytab"
                              ├─ NFSv4 (2049)       sec=krb5:krb5i:krb5p, rpc-gssd/svcgssd, idmapd
                              └─ /srv/shares/*
Clients (Linux/macOS/k8s workers) ─ kinit against KDC ─▶ mount via SMB (sec=krb5) or NFS (sec=krb5*)
```

Service principals: `nfs/<fqdn>@REALM`, `cifs/<fqdn>@REALM`; clients need `host/` + `nfs/` principals merged
into `/etc/krb5.keytab`. Keytabs exported by the KDC go to `kdc_keytab_export_dir` (`/var/lib/krb5kdc/keytabs`).

Kerberos options the design supports (we use #3, KDC deployed by Ansible):
1. Existing KDC with kadmin access: `kerberos-client` creates principals and exports keytabs
   (`krb5_kadmin_principal` / `krb5_kadmin_password`).
2. Existing KDC without kadmin: copy a pre-built keytab (`krb5_keytab_source`).
3. No KDC: deploy one with `kerberos-kdc`.

Active Directory (`samba_security: ads`) is allowed by validation but has not been tested.

### Roles and key variables

| Role | Does | Key variables (see `roles/*/defaults/main.yml`) |
|---|---|---|
| common | apt cache, base packages | `base_packages` |
| kerberos-client | validate config, install krb5-user, template krb5.conf, create/copy keytab, kinit/klist checks | `krb5_realm`, `krb5_kdc`, `krb5_admin_server`, `krb5_keytab_path`, `krb5_service_principals`, `krb5_kadmin_*`, `krb5_keytab_source`, `krb5_test_*` |
| kerberos-kdc | install KDC, kdc.conf/kadm5.acl, create DB, admin/service/user principals, OS users, smbpasswd | `kdc_realm`, `kdc_domain`, `kdc_master_password`, `kdc_admin_*`, `kdc_service_principals`, `kdc_user_principals`, `kdc_create_os_users`, `kdc_create_samba_passwords` |
| shares | validate and create share directories with owner/group/mode | `shares: [{path, owner, group, mode, description}]` |
| samba | validate, install, template smb.conf, systemd override, enable smbd/nmbd/winbind, keytab checks | `samba_workgroup`, `samba_realm`, `samba_security`, `samba_kerberos_method`, `samba_shares`, `samba_log_*`, `samba_local_kdc` |
| nfs-server | validate exports (must use `sec=krb5*`), template /etc/exports, NEED_GSSD/SVCGSSD, nfs.conf (v4 on, v2 off), idmapd domain, systemd override | `nfs_exports: [{path, clients: [{host, options}]}]` |
| nfs-client | install nfs-common etc., idmapd domain, gssd, NFS versions | `nfs_domain`, `nfs_enable_kerberos`, `nfs_enable_v2/3/4` |
| libvirt-domain | (hypervisor) memory/vCPUs via `virsh --config` with graceful shutdown/start, LV-backed extra disks, autostart, optional root-LV snapshot | `libvirt_domains`, `libvirt_snapshot_suffix/state/size` |
| debian-release-upgrade | back up /etc + KDC dump to `/var/backups/pre-<release>`, sources → next release, two-phase upgrade with `--force-confold`, reboot, verify services | `debian_upgrade_from/to/to_major`, `debian_upgrade_verify_services` |
| unifi-os-server | dedicated /home disk, swap file, podman/uidmap/slirp4netns/passt, pinned + checksummed installer (runs once), services, waits for :11443 | `uos_server_version/installer_url/installer_sha256`, `uos_server_home_device`, `uos_server_swapfile_size_mb` |

Share data models:

```yaml
shares:       [{path: /srv/shares/x, owner: root, group: users, mode: "0775"}]
samba_shares: [{name, path, comment, read_only, browseable, valid_users, valid_groups,
                create_mask, directory_mask, force_user, force_group}]
nfs_exports:  [{path, clients: [{host: "*.cube.k8s", options: "rw,sync,sec=krb5:krb5i:krb5p,no_subtree_check,fsid=1"}]}]
```

Each share path must appear consistently in `shares`, `samba_shares`, and `nfs_exports`. Each export needs a unique `fsid`.

## Conventions

- Use fully qualified module names (`ansible.builtin.*`), `state: present` (not `latest`), and give every task a `name`.
  Tag tasks by role and area (`samba`, `nfs`, `services`, `systemd`, `verify`).
- **Validate first**: each role begins with `ansible.builtin.assert` tasks (realm and KDC non-empty, absolute paths,
  required share fields, krb5 security on exports, valid `samba_security`). Keep the existing task names:
  `tests/test_config_validation.py` matches them as strings, for example `Validate krb5_realm is defined and non-empty`.
- Config files come from Jinja2 templates in `roles/<role>/templates/` with a "Managed by Ansible" header.
  Validate syntax before applying where possible (`testparm`, `exportfs`).
- Changes notify handlers by `listen` name: `restart smbd`, `reload smbd`, `reload nfs exports` (`exportfs -ra`),
  `restart nfs server`, `restart rpc-gssd`, `reload systemd`.
- Service ordering uses systemd drop-ins in `/etc/systemd/system/<svc>.service.d/override.conf`
  (`After=network.target`, `After=krb5-kdc.service` when `samba_local_kdc`, `After=rpc-gssd.service` for NFS).
- Playbooks must be idempotent: a second run should report zero changes. Use `changed_when` and `creates`
  on `command`/`shell` tasks.
- **Secrets**: `group_vars/fileservers.yml`, `group_vars/kdc.yml`, `*.vault`, `secrets.yml`, `vault.yml` are
  gitignored. Never commit real passwords. Encrypt them with `ansible-vault` and update the `*_example.yml` files when the
  variable shape changes. Avoid printing secrets in debug tasks. Mark kadmin and password tasks `no_log: true`.
- Keytabs: mode `0600`, owner root.

## Requirements (condensed from Kiro spec; IDs referenced by tasks)

1. **SMB**: Samba with Kerberos auth, SMB2+ (`server min protocol = SMB2`), permission-based access,
   listings return only shares the user can access.
2. **NFS**: NFSv4+, `sec=krb5`, with `krb5i` and `krb5p` supported, access according to export permissions.
3. **Kerberos**: integrate with KDC, Samba uses its keytab, NFS loads keys from keytab, maintain `nfs/` and `cifs/`
   principals. If the keytab is invalid, log an error and **never allow unauthenticated access**.
4. **Ansible**: deploy everything to Debian with apt, configure Samba/NFS/krb5 client, idempotent,
   apply only necessary changes, manage services with systemd.
5. **Storage**: configurable paths, directories created with set ownership and permissions, multiple independent
   shares, **preserve existing data when reconfiguring**.
6. **Access control**: based on principal identity, read-only or read-write per share, user and group level, log denials
   with principal and share.
7. **Services**: Samba and NFS start on boot, restart on failure, Kerberos available before file services start,
   reload or restart on config change.
8. **Config as code**: all parameters in variable files, templated configs, validate before applying, halt on invalid config.
9. **Logging**: log auth attempts and share access with timestamp and principal, Samba logs per client
   (`/var/log/samba/log.%m`), NFS logs to the journal, log the reason for auth failures.
10. **Kerberos integration**: correct realm and KDC addresses, create or update service principals, generate and
    install keytabs, validate Kerberos config at startup.

### Correctness properties (target for future tests)

P1 Kerberos is required for every SMB and NFS connection · P2 access is granted only if the principal matches the share's ACL ·
P3 SMB share listing shows exactly the permitted shares · P4 second playbook run reports zero changes ·
P5 all listed packages are installed · P6 changed variables show up in rendered configs · P7 share dirs have exact owner, group and mode ·
P8 any valid absolute path works as a share · P9 config change restarts or reloads the affected service ·
P10 every auth attempt is logged with principal and result · P11 every access is logged with principal and share ·
P12 every denial is logged with its reason · P13 invalid config halts the playbook before changes.

Planned test stack (none of it built yet): ansible-lint, **Molecule** per role, **pytest + Testinfra** on hosts,
**Hypothesis** for the property tests (≥100 iterations, tagged `# Feature: file-server-ansible, Property N: ...`),
and full integration on a fresh Debian VM with a real KDC.

## Status (verified against the code, Dec 2026)

2026-12-12: VM `file-sever` raised to 4 GB RAM and 2 vCPUs (autostart on), given a 32 GB `/home` disk, upgraded Debian 12 → 13
(kernel 6.12), and UniFi OS Server 6.0.24 installed. Rollback LVM snapshot `cube/file-sever-pre-trixie` (15 GB)
still exists on the hypervisor; it slows writes and becomes invalid if it fills, so drop it once things are confirmed
(see Commands). Pre-upgrade backups (/etc, KDC dump, dpkg selections) are in `/var/backups/pre-trixie` on the VM.
The site.yml roles have **not** been re-run on Debian 13 yet (check `rpc-svcgssd`/`NEED_SVCGSSD` handling first).

Done: project structure, all 7 roles, the KDC and all-in-one playbooks, config validation asserts (task 9),
Samba logging and access controls (valid_users/valid_groups/read_only/masks/browseable/force_*), NFS per-client
options with krb5 enforcement, handlers, systemd ordering drop-ins, example vars, docs, K8s examples,
NFS client and keytab distribution. Checkpoints 5 and 8 passed.

Open gaps:
- **No automated tests** beyond the two static Python scripts. The unit, property and integration tests (tasks marked `*`
  in the old spec) are missing.
- **Req 7.3**: the systemd overrides set only `After=`. They don't set `Restart=on-failure` or restart limits.
- **Req 9.4 / task 10.2**: NFS logging (rpc.gssd/svcgssd verbosity, journal) is not configured.
- **Task 12.2 / 13**: confirm that keytab changes notify the Samba and NFS handlers. Run a full idempotency audit
  (second run = 0 changed).
- `common` does not set timezone, locale or hostname, although the design lists them.
- **Task 15**: an end-to-end test on a fresh Debian VM (SMB and NFS krb5 mounts, access denial) has not been documented.

## UniFi OS Server

- Installed by `roles/unifi-os-server` (6.0.24 pinned; later updates via the web UI, so the role never re-runs the
  installer once `/usr/local/bin/uosserver` exists). Rootless podman as user `uosserver`; data in `/home/uosserver`
  on the dedicated `/home` disk. Units: `uosserver`, `uosserver-updater`. CLI: `uosserver status|version|shell`;
  uninstall: `uosserver-purge` (destructive). Container shell: `su -s /bin/bash uosserver -c 'podman ps'`.
- Ports: UI 11443/tcp; devices need 8080/tcp (inform) and 3478/udp (STUN); 10001/udp discovery is broadcast-only
  and does not cross into 10.10.10.0/24, so LAN devices must be adopted L3-style:
  `set-inform http://10.10.10.110:8080/inform` (or DHCP option 43 / DNS) and the `firewall` VM must allow
  LAN → 10.10.10.110:8080/tcp, 3478/udp.
- Installer requirements: Debian 13+/Ubuntu 24.04+, podman ≥ 4.9.3 at `/usr/bin/podman`, 15 GB free under `/home`,
  2 GB in `/tmp` and `/var/tmp`. Ubiquiti suggests 2 cores / 2 GB RAM for ≤25 devices; the VM has 2 vCPUs / 4 GB.
- To bump the pinned installer: query
  `https://fw-update.ubnt.com/api/firmware-latest?filter=eq~~product~~unifi-os-server&filter=eq~~platform~~linux-x64`
  for `_links.data.href` and `sha256_checksum`.

## Gotchas

- `ansible.cfg` sets `remote_user = ansible`, but the inventory overrides it (`root` on the VM, `gustavo` on `cube`).
- **Config drift (Dec 2026):** the live `/etc/samba/smb.conf` is Debian's stock sample, so the SMB shares in
  `group_vars/fileservers.yml` are *not* active. Running `site.yml` would template it (adding shares) and restart smbd,
  and would also change keytab permissions and `/srv/shares/gitlab-data` ownership. Dry-run with `--check --diff` first.
- `smb.conf.j2` embeds `ansible_date_time`, so the samba template task always reports "changed".
- `ansible.cfg` uses `stdout_callback = default` + `callback_result_format = yaml` (the old `yaml` callback was removed).
- `site.yml` loads `../group_vars/fileservers.yml` explicitly through `vars_files`. That file is gitignored, so a fresh
  clone must create it from `fileservers_example.yml` first.
- `deploy-nfs-client-keytabs.yml` hard-codes the worker hostnames and `CUBE.K8S` in the keytab filenames, and stages
  keytabs in `/tmp` on the controller.
- `kerberos-kdc` defaults use `EXAMPLE.COM` with placeholder passwords. Real values must come from the vaulted
  `group_vars/kdc.yml`.
- The root `README.md` links to docs that the reorganization removed (`docs/all-in-one-setup.md`,
  `kdc-quick-start.md`, `kdc-setup-guide.md`, `user-management-and-mounting.md`, `architecture-diagram.md`) and still
  marks nfs-server as in progress. `docs/README.md` is the current index. Playbook debug messages
  cite the old doc names too.
- `ansible.log` in the repo root grows large and is gitignored, so don't read it whole.
- NFSv4 idmapping needs the same `nfs_domain` (`cube.k8s`) on server and clients, or files show as `nobody`.
