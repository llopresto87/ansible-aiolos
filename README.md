# Aiolos

**Ansible for a Proxmox VE homelab, driven by YAML contracts.** You describe each
hypervisor, container, VM and application once in a `group_vars` file. One control
node then baselines the Proxmox hosts, creates LXC containers and KVM VMs through
the Proxmox API, deploys Docker Compose apps behind an nginx proxy with local TLS
and Pi-hole DNS, and manages an OpenWrt router.

> [!NOTE]
> Every contract and inventory in this repository is an example. Hostnames use
> `example.lan`, addresses come from the `192.0.2.0/24` documentation range, and
> vaulted values are placeholders. Copy an example, rename it and fill in your own
> values before you point a playbook at real hardware. There is no Galaxy release:
> clone the repository and adapt it.

[Quick start](#quick-start) · [Stage by stage](#build-your-lab-stage-by-stage) ·
[Contracts](#contracts) · [Secrets and generated files](#secrets-and-generated-files) ·
[Validation](#validation)

## How the pieces fit

```mermaid
flowchart TB
    ctl["Control node<br/>contracts · vault · local CA"]

    subgraph pve["Proxmox VE node"]
        host["01 · host baseline"]
        guest["02 · LXC containers and VMs"]
    end

    app["03 · app guest<br/>Docker Compose"]
    proxy["nginx_proxy guest<br/>TLS routes"]
    dns["Pi-hole guest<br/>DNS records"]
    wrt["04 · OpenWrt router"]

    ctl -- SSH --> host
    ctl -- Proxmox API --> guest
    guest --> app
    ctl -- SSH --> app
    app -. proxy_publish .-> proxy
    app -. proxy_publish .-> dns
    ctl -- SSH --> wrt
```

The work happens in four stages. Each stage directory holds its own inventory and
`group_vars/` contracts; the playbooks live under `playbooks/`.

| Stage | Playbook | What it does |
|---|---|---|
| 1 · Proxmox hosts<br>`01_proxmox/` | `proxmox/initial_config.yaml` | APT repositories, base packages, local CA trust, i915 power, VFIO, network bridges, CPU governor |
| 2 · Guests<br>`02_lxc/`, `02_vm/` | `proxmox/create_lxc.yaml`<br>`proxmox/create_vm.yaml` | Creates or updates LXC containers and cloud-init VMs through the Proxmox API |
| 3 · Applications<br>`03_applications/` | `lxc/onboard_app.yaml` | Packages, Docker, app user, Compose projects, TLS certificate, nginx routes, Pi-hole records |
| 4 · Router<br>`04_openwrt/` | `openwrt/bootstrap.yaml` | First setup from the factory IP, then packages, raw UCI config, services, backups and sysupgrade |

## Quick start

This path sets up a control node and checks the example contracts. It does not
connect to any machine.

You need a Unix-like control node with Python, `ansible-core`, `git`, `openssl`,
`ssh-keygen` and access to Ansible Galaxy.

```bash
git clone https://github.com/llopresto87/ansible-aiolos.git
cd ansible-aiolos
ansible-galaxy collection install -r collections/requirements.yml
./first_run.sh
source ./ansible_initialize.sh
ansible-playbook -i 02_lxc/inventory.yaml playbooks/common_manual/validate_contracts.yaml
```

The last command ends with a recap like this:

```text
PLAY RECAP *********************************************************************
pve0                       : ok=8    changed=0    unreachable=0    failed=0    skipped=9    rescued=0    ignored=0
```

`failed=0` means the contracts the inventory selects passed every check:
required fields are present, VMIDs and IP addresses are unique, Compose secrets
can be resolved, and proxy routes are complete. The play runs assertions on the
control node only (`gather_facts: false`), which is why the placeholder hosts do
not need to exist.

What the setup steps leave behind:

- `first_run.sh` writes a random 32-character vault password to `ansible_password`,
  creates ed25519 key pairs named `cluster`, `infrastructure`, `standard` and `test`
  in `files/ssh_keys/`, and vault-encrypts the private keys. Use
  `./first_run.sh --names lab,backup` for other names. Existing files are skipped,
  never overwritten.
- `ansible_initialize.sh` exports `ANSIBLE_VAULT_PASSWORD_FILE` for the current
  shell. Source it again in every new shell; it warns if `ansible_password` is missing.

If `files/ssh_keys/` is empty after `first_run.sh`, `ssh-keygen` was not found.
The script still prints "SSH key pair generated", so check the directory, install
the OpenSSH client and run it again.

## Build your lab, stage by stage

Before you run anything against real machines:

- **Replace the examples.** An inventory group name matches its contract file:
  `[pve0_example_lan]` in `01_proxmox/inventory.ini` reads
  `01_proxmox/group_vars/pve0_example_lan.yaml`. Encrypt every secret:

  ```bash
  ansible-vault encrypt_string 'the-secret' --name 'proxmox_api_password'
  ```

- **Decrypt the SSH key a run needs.** `first_run.sh` leaves private keys
  vault-encrypted, and SSH cannot read them in that form. Decrypt before a run:

  ```bash
  ansible-vault decrypt files/ssh_keys/cluster
  ```

  `files/ssh_keys/` is not gitignored, so encrypt again before you commit:

  ```bash
  ansible-vault encrypt files/ssh_keys/cluster
  ```

  `./vault_keys.sh -d` and `./vault_keys.sh -e` do the same for every file in that
  directory, public keys included.
- **Know the SSH trust setting.** `ansible.cfg` turns off host key checking and
  discards known hosts. That suits guests that are rebuilt often, but a first
  connection is not protected against interception. Turn it back on for networks
  you do not trust.

### 1. Proxmox hosts

```bash
ansible-playbook -i 01_proxmox/inventory.ini playbooks/ssh_key_handling/initialize_ssh.yaml \
  -e ssh_bootstrap_key_dir="$PWD/files/ssh_keys"
```

```bash
ansible-playbook -i 01_proxmox/inventory.ini playbooks/proxmox/initial_config.yaml
```

`initialize_ssh.yaml` tries key login first. If that fails and the contract sets
`ansible_password` or `bootstrap_password`, it pushes the public key with `sshpass`,
then installs the authorized key and hardens `sshd`.
`ssh_hardening_disable_ssh_password: true` turns password login off. Pass
`ssh_bootstrap_key_dir` as shown: the role's default resolves to
`playbooks/files/ssh_keys`, which does not exist.

`initial_config.yaml` applies the roles listed in the stage table. Hardware-specific
roles follow flags in the host contract, such as `proxmox_vfio_enabled`,
`proxmox_i915_power_enabled` and `bridge_settings`.

### 2. Containers and virtual machines

```bash
ansible-playbook -i 02_lxc/inventory.yaml playbooks/proxmox/create_lxc.yaml --limit wordpress
```

For LXC, the inventory host is the Proxmox node: its name is used as both the
node and the API host. Ansible merges `group_vars` per host, so if one node sits in
several groups, only one `proxmox_container` survives, from the group that sorts
last. The example inventory has `pve0` in both `example` and `wordpress`, so both
limits create the WordPress container (VMID 212). Keep one contract group per node
in the inventory, and confirm what a run will create before you start it:

```bash
ansible-inventory -i 02_lxc/inventory.yaml --host pve0
```

For VMs, copy `02_vm/group_vars/app_vm.example.yaml` to `app_vm.yaml` to match the
`app_vm` group, then run:

```bash
ansible-playbook -i 02_vm/inventory.yaml playbooks/proxmox/create_vm.yaml --limit app_vm
```

`destroy_and_create_vm.yaml` rebuilds a VM from the same contract.
`create_vm_from_groupvars.yaml` reads a different shape, a `proxmox_vms` list.

### 3. Applications

```bash
ansible-playbook -i 03_applications/inventory.ini playbooks/lxc/onboard_app.yaml --limit wordpress
```

`onboard_app.yaml` runs three plays:

1. On the app host: validate the contract, install packages and Docker, create
   `main_user`, deploy and start the Compose projects, and issue
   one TLS certificate from the local CA that covers its `proxy_publish` domains.
   The CA is created on the control node the first time it is needed.
2. On every host in the `nginx_proxy` group: collect `proxy_publish` entries from
   the whole inventory and render the nginx routes. This needs
   `nginx_proxy_configure_manage_routes: true` and `main_user` in that host's contract.
3. On every host in the `pihole` group: write `/etc/pihole/custom.list` from the
   contract's `servers` list, every inventory host that has an `ansible_host`, and
   each published domain pointing at the proxy's IP.

The example inventory has a `pihole` group but no `nginx_proxy` group. Without one,
the second play is skipped and Pi-hole gets no proxy records. The Compose library in
`roles/compose_library/files/` includes an `nginx_proxy.yaml` to build it from.

`playbooks/lxc/initialize.yaml` sets up a guest without the certificate and DNS
plays. `playbooks/pihole/update_dns.yaml` refreshes Pi-hole records on its own.

### 4. OpenWrt

```bash
ansible-playbook -i 04_openwrt/inventory.ini playbooks/openwrt/bootstrap.yaml --limit main_router
```

`bootstrap.yaml` connects with the root password to `openwrt_device.factory_ip`,
installs `python3`, sets the network, deploys an SSH key, reboots, and installs the
local CA once the router answers on `openwrt_device.ip_address`. After that:

| Playbook | Use it to |
|---|---|
| `retrieve_config.yaml` | Back up configs, package lists and a UCI dump to `roles/openwrt_raw_config/backups/<host>/` |
| `update_config.yaml` | Push the raw UCI files from `roles/openwrt_raw_config/files/<host>/` and restart services |
| `reprovision.yaml` | Reinstall keys, packages, CA, configs and services on a router that already has `python3` |
| `sysupgrade.yaml` | Snapshot, pause while you flash, then restore packages and config and take a new snapshot |

## Contracts

A contract is the `group_vars` file for one host or application. The
`contract_validation` role checks it at the start of `initialize.yaml`,
`onboard_app.yaml` and `create_vm_from_groupvars.yaml`. `create_lxc.yaml` and
`create_vm.yaml` skip it, so run `validate_contracts.yaml` before them.

An LXC container (`02_lxc/group_vars/example.yaml`, shortened):

```yaml
proxmox_container:
  vmid: 207
  container_name: example-lxc
  template_name: ubuntu-24.04-standard_24.04-2_amd64.tar.zst
  network_bridge: vmbr0
  storage_pool: local-btrfs
  memory: 4096
  cores: 4
  disk: 128
  swap: 512
  ssh_public_key_path: files/ssh_keys/cluster.pub
  ip_address: 192.0.2.23/24
  gateway: 192.0.2.1
  dns: 192.0.2.10
  password: !vault |
    $ANSIBLE_VAULT;1.1;AES256
    ...
  autostart_lxc: true
```

An application (`03_applications/group_vars/wordpress.yaml`, shortened):

```yaml
install_docker: true
main_user: wordpress
use_compose: true

compose_projects:
  - compose_directory: wordpress
    compose_source: template      # template | library | file

compose_secret_vars:
  - WORDPRESS_DB_ROOT_PASSWORD
  - WORDPRESS_DB_PASSWORD

composer:                         # the Compose file, rendered for compose_source: template
  services:
    db:
      image: mariadb:10.6
    wordpress:
      image: wordpress:6.4-apache
      ports:
        - "8080:80"

proxy_publish:
  - domain: wordpress.example.lan
    upstream_host: 192.0.2.126
    upstream_port: 8080
    upstream_scheme: http
```

- `compose_source: library` copies `compose_file` from `roles/compose_library/files/`,
  which has files for WordPress, Immich, Ollama, Open WebUI, CoreDNS, Nginx Proxy
  Manager and a plain nginx proxy. `template` renders the `composer` mapping instead.
- Each name in `compose_secret_vars` must resolve before the play starts, either
  from an environment variable of that name or from a vaulted Ansible variable in
  lower case, such as `wordpress_db_password`. The shipped WordPress example sets
  neither, so validation stops with
  `Missing compose secret 'WORDPRESS_DB_ROOT_PASSWORD'` until you add them.
  `compose_secret_generate` can write random values to `tmp/<host>/`, but it runs
  after validation, so it never gets the chance to fill a missing name.
- A single `proxy_publish` entry produces the app's TLS certificate, the nginx route
  and the Pi-hole record. `domain`, `upstream_host` and `upstream_port` are required.

The field reference for LXC, VM and application contracts is in
[`.claude/skills/ansible-infra/SKILL.md`](.claude/skills/ansible-infra/SKILL.md).
Where it disagrees with a role, the role is right.

## Secrets and generated files

| What | Where | In Git |
|---|---|---|
| Vault password | `ansible_password` | Ignored |
| SSH key pairs | `files/ssh_keys/` | Not ignored; private keys are vault-encrypted by `first_run.sh` |
| Local CA and leaf certificates | `generated/pki/` beside the playbook that ran, such as `playbooks/lxc/generated/pki/` | Ignored |
| Rendered Pi-hole lists | `generated/<host>/custom.list` beside the playbook that ran | Not ignored |

Because the CA directory follows the playbook's location, playbooks in different
directories create separate CAs. A CA is created only when both `local-ca.key` and
`local-ca.crt` are missing, so copy one pair to the other `generated/pki/`
directories if you want a single root everywhere.

## Validation

```bash
./scripts/validate_repo.sh
```

The script runs `yamllint` on changed YAML files, reports `group_vars` files that
match no inventory group, syntax-checks 30 playbook and inventory pairs,
and runs `ansible-lint` on `playbooks/` and `roles/`. A missing tool stops the run;
`STRICT_VALIDATION=0 ./scripts/validate_repo.sh` reports it as a warning instead.

## Repository map

| Path | Contents |
|---|---|
| `01_proxmox/` … `04_openwrt/` | Example inventories and contracts, one directory per stage |
| `playbooks/` | Entry points: `proxmox/`, `lxc/`, `openwrt/`, `pihole/`, `pki/`, `ssh_key_handling/`, `common_manual/` |
| `roles/` | The 41 roles the playbooks call |
| `scripts/` | Validation, `group_vars` generation from a live host probe, branch comparison |
| `AGENTS.md`, `.claude/skills/ansible-infra/` | Guidance for AI coding agents working in the repository |

The name comes from Aiolos, the Greek keeper of the winds, who released them on
command.

## License

MIT. See [LICENSE](LICENSE).
