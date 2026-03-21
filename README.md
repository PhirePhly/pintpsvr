# pintpsvr — Public NTP server on Raspberry Pi 4 (Ansible)

This repository contains an [Ansible](https://docs.ansible.com/) playbook used to configure a **Raspberry Pi 4** running **Raspberry Pi OS** as a **public Network Time Protocol (NTP) server**. The playbook is meant to be run **on the Pi itself**, targeting `localhost`, so you can deploy by SSHing in (or at the console), cloning the repo, and running Ansible locally.

Right now the playbook only performs **initial housekeeping**: refreshing the APT package index and upgrading installed packages. Additional NTP-specific configuration will be added in later commits; see [Planned playbook work](#planned-playbook-work) for a review list.

## Prerequisites on Raspberry Pi OS

Install Ansible and SSH support for running playbooks against `localhost`:

```bash
sudo apt update
sudo apt install -y ansible sshpass openssh-client
```

`sshpass` is optional but useful if you later use password-based SSH from Ansible; for local `connection=local` runs it is not required.

If you prefer an isolated Python environment instead of the distro package:

```bash
sudo apt update
sudo apt install -y python3-pip python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install ansible
```

## How to run this playbook

From the directory that contains `playbook.yml` (after cloning this repository on the Pi):

```bash
cd /path/to/pintpsvr
ansible-playbook playbook.yml
```

If your user account prompts for a `sudo` password, use:

```bash
ansible-playbook playbook.yml --ask-become-pass
```

Ansible will use `ansible.cfg` and `inventory/hosts.ini`, escalate privileges with `sudo` where needed, and apply the tasks in `playbook.yml`.

## Planned playbook work (review before implementation)

Use this as a checklist for the rest of the public NTP server setup—not all items may apply to your network or policy.

1. **Time sync daemon** — Choose and install **Chrony** or **systemd-timesyncd**/classic **ntp**; ensure only one client/server stack owns port 123 and system clock discipline.
2. **NTP server role** — Configure the daemon to **serve time** to clients (not only sync upstream), including **listen addresses** and **allowed client networks** or public service policy.
3. **Upstream sources** — Configure **pool servers** or **your ISP/stratum-1** sources; document **NTP Pool Project** participation if you join the pool.
4. **Leap seconds / orphan mode** — Decide handling for **offline** or **upstream loss** scenarios (e.g. orphan stratum) if you care about long autonomous operation.
5. **Firewall** — **nftables** or **ufw**: allow **UDP 123** (and **TCP 123** if you use NTS later); restrict **SSH**; default-deny where appropriate.
6. **SSH hardening** — Key-only auth, disable root password login, optional **fail2ban** (if in scope).
7. **Kernel / hardware time** — **PPS** or **GPS HAT** (optional): GPIO, kernel PPS, Chrony `refclock` if you add a stratum-1 reference later.
8. **Timezone** — Set **TZ** / `timedatectl` for consistent logs (often **UTC** for servers).
9. **Logging and metrics** — Chrony/journald log retention; optional **Prometheus node_exporter** or simple **monitoring** of offset and reachability.
10. **Abuse and rate limits** — **Rate limiting** or **kod**-style limits in the NTP daemon config to reduce amplification/reflection abuse exposure.
11. **DNS and reverse DNS** — **A/AAAA** for the server hostname; **PTR** alignment if you publish a pool name or hostname for clients.
12. **IPv6** — Explicit **AAAA** and firewall rules if you offer **dual-stack** NTP.
13. **Disabling conflicting services** — Stop **systemd-timesyncd** if Chrony is the sole time keeper (or the inverse, depending on design).
14. **Reboot / sanity checks** — Post-deploy **chronyc**/`ntpq` checks, **offset**, **stratum**, and **reach** verification from an external client.

Adjust this list to match whether the Pi is **barely public** (home lab) or **production pool** node.

## License

Add a license file if you plan to distribute this playbook.
