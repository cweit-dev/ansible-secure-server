# ansible-secure-server

A single Ansible playbook that applies a minimal secure baseline to Ubuntu 24.04 servers.

## Applied changes
- Administrative user with key-only authentication
- SSH password authentication and root login disabled, via a validated drop-in (`/etc/ssh/sshd_config.d/00-hardening.conf`) so cloud-init's own drop-in can't override it
- fail2ban installed
- UFW: deny incoming by default, allow SSH only from a defined management subnet
- Unattended security updates enabled
- Timezone set to UTC

## ⚠️ Read before running: lockout risk
This playbook enables a firewall that **only allows SSH from `management_subnet`** and **disables password login**.
- Set `management_subnet` to the network you connect from, and make sure `admin_pubkey` is a key you actually hold. The playbook refuses to run with the placeholder subnet.
- `inventory.ini` targets **localhost** by default, which hardens the machine you run it on. To target a remote server, replace it with that host.
- Test on a VM snapshot first, and keep a console session (cloud provider console, hypervisor) open in case you lose SSH.

## Requirements
- Ansible ≥ 2.14 (`pip install ansible-core` or `apt install ansible`)
- Collections: `ansible-galaxy collection install -r requirements.yml`
- Target host reachable via SSH as a user with passwordless sudo (default cloud images)
- Host key checking stays **on**. Add new hosts to `known_hosts` first (`ssh-keyscan <host> >> ~/.ssh/known_hosts` after verifying the fingerprint).

## Usage
1. Edit `vars/main.yml` with your username, public key and management subnet
2. `ansible-galaxy collection install -r requirements.yml`
3. Dry run: `ansible-playbook secure-server.yml --check --diff`
4. Apply: `ansible-playbook secure-server.yml`

The playbook is intentionally small and readable. Additional hardening belongs in separate roles.

`screenshots/` shows a run of an earlier version of this playbook.

---
Carl Weitzel · IT Support Engineer | Identity & Access • Networking • Security · [weitdev.com](https://weitdev.com)
