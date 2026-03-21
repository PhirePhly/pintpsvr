# pintpsvr — Public NTP server on Raspberry Pi 4 (Ansible)

This repository contains an [Ansible](https://docs.ansible.com/) playbook that configures a **Raspberry Pi 4** running **Raspberry Pi OS** as a **public Network Time Protocol (NTP) server**. Run the playbook **on the Pi** (targeting `localhost`): clone the repo, install Ansible, and run `ansible-playbook`.

## What this playbook does

- **Housekeeping**: `apt` update / full upgrade (`dist`), autoremove, autoclean.
- **systemd-timesyncd**: stopped, disabled, and masked (conflicts with **ntpsec**).
- **ntpsec**: upstream **pool.ntp.org** pools, optional **GPS/PPS** via **gpsd** (`refclock shm`), public **restrict** lines with **limited** / **kod**, and **discard** limits for overload mitigation.
- **gpsd**: configured from variables (default serial device); started when enabled.
- **Firewall**: **nftables** replaces ad hoc rules. **UDP/123** is marked **`notrack`** in the **raw** prerouting hook so high client churn does not fill conntrack. **IPv4 and IPv6** rules allow SSH (**TCP/22**), NTP (**UDP/123**), basic ICMP/ICMPv6 (including neighbor discovery), and limited echo-request.
- **SSH**: drop-in under `/etc/ssh/sshd_config.d/` — no root login, pubkey auth; optional password auth off (default).
- **fail2ban**: **sshd** jail with **nftables** ban actions.
- **Sanity**: asserts **ntpsec** is active and prints **`ntpq -pn`** for offset / reach / stratum (sync may take minutes after first boot).

**ufw** is disabled if present; it is not removed unless you set `ufw_remove: true` in inventory (see `group_vars/all.yml`).

## Prerequisites on Raspberry Pi OS

Install Ansible (and optional helpers):

```bash
sudo apt update
sudo apt install -y ansible sshpass openssh-client
```

`sshpass` is only needed for password-based remote Ansible; it is not required for `connection=local` on the Pi.

Optional venv install:

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install ansible
```

## How to run this playbook

From the repository directory on the Pi:

```bash
cd /path/to/pintpsvr
ansible-playbook playbook.yml
```

If `sudo` prompts for a password:

```bash
ansible-playbook playbook.yml --ask-become-pass
```

Configuration is read from `ansible.cfg`, `inventory/hosts.ini`, and `group_vars/all.yml`.

## Variables (`group_vars/all.yml`)

| Variable | Purpose |
|----------|---------|
| `ntp_pools` | List of pool hostnames for `pool` directives |
| `ntpsec_enable_gpsd` | When `true`, configure gpsd, PPS refclock, and ordering after gpsd |
| `gpsd_devices` | Device passed to `GPSD_DEVICES` (e.g. `/dev/ttyAMA0`, `/dev/ttyUSB0`) |
| `gpsd_options` | Extra gpsd flags (default `-n`) |
| `ntp_listen_interfaces` | Empty = listen on all interfaces; otherwise `interface ignore wildcard` + per-address `interface listen` |
| `ssh_disable_password_auth` | When `true`, password and keyboard-interactive SSH login are disabled — **ensure your SSH public key works first** |
| `ufw_remove` | When `true`, purge the `ufw` package after disabling it |

## Warnings

- **SSH**: With `ssh_disable_password_auth: true`, you **must** log in with an SSH key before relying on remote access. For an initial setup you can set `ssh_disable_password_auth: false` in `group_vars/all.yml`, deploy keys, then flip it back and re-run.
- **GPS**: Set `gpsd_devices` to your actual receiver. Without a device, gpsd may fail; you can set `ntpsec_enable_gpsd: false` to use only pool upstreams.
- **nftables / fail2ban**: Do not use `nft flush ruleset` outside this playbook; it would remove fail2ban’s `f2b-table`. This playbook only removes/recreates its own `pintpsvr_*` tables.
- **NTP Pool**: Joining [the NTP Pool](https://www.pool.ntp.org/) and meeting their requirements is a separate manual step.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
