# Project: Ansible config-as-code for my homelab media server

## Goal
Build an Ansible setup (running from THIS workstation, targeting a remote
Ubuntu server over SSH) that can reproduce my media server from bare Ubuntu
with a single `ansible-playbook site.yml`. The end-state test is: wipe the
server, run the playbook + restore data, and the whole stack comes back.

## What the server runs
- Ubuntu Server 26.04 LTS, hostname `homelab`, reachable at <FILL IN IP>
- An "ARR stack" (Sonarr/Radarr/etc.) + Jellyfin, plus Postgres and some
  web apps — everything in Docker / Docker Compose.
- Two SSDs: one for OS, one for data (media, configs, Postgres volumes).
  Run `lsblk` on the server and ask me to confirm the intended mount layout
  before writing the storage role — do NOT guess device names.

## Roles to build, in this order (each must be idempotent)
1. `base` — ansible user + SSH key, passwordless sudo, SSH hardening
   (no root login, no password auth), baseline packages, timezone
   Europe/Amsterdam, unattended-upgrades. (PARTIALLY WRITTEN — see below.)
2. `storage` — mount both SSDs via fstab by UUID (not device name).
3. `docker` — Docker CE + compose plugin from Docker's official apt repo.
4. `stack` — place compose files, `docker compose up -d`, plus a Postgres
   `pg_dump` backup on a systemd timer writing to the data SSD.

## Repo layout (already started)
ansible/ with ansible.cfg, inventory.ini, group_vars/all.yml, site.yml,
and roles/base/{tasks,handlers}/main.yml. Keep this structure. Use fully
qualified module names (ansible.builtin.*, community.general.*, ansible.posix.*).

## Current state / known issue
The `base` role tasks and handler are written. First dry-run hit a privilege-
escalation timeout because this server has a CUSTOM sudo prompt
(`[sudo: authenticate] Password:` instead of the Ubuntu default), which breaks
Ansible's prompt detection. Fix in progress: set `become_flags = -n` in
ansible.cfg under [privilege_escalation]. Verify this resolves it before moving on.

## Hard constraints — respect these
- Ansible installs on THIS workstation only; the server is reached over SSH.
  Never suggest installing Ansible on the server.
- ALWAYS run `ansible-playbook ... --check` (dry run) and show me the diff
  BEFORE any real apply. Wait for my go-ahead to drop --check.
- The server is LIVE and holds my media stack. Never run destructive commands
  (docker down, disk formatting, fstab changes) without explicit confirmation
  in that turn. Treat the storage role with special care — a bad fstab entry
  can make the server unbootable; discuss the entries with me first.
- First playbook run bootstraps the `ansible` user while connected as `rzaal`
  with `-u rzaal --ask-pass --ask-become-pass`. After that, runs are
  passwordless as the `ansible` user. Account for this bootstrap difference.
- Secrets (Postgres passwords, etc.) go in Ansible Vault, never plaintext in
  the repo. Set this up when we reach the stack role.
- Explain each role's tasks briefly as you go — I'm learning Ansible, not just
  collecting YAML. One role at a time; don't scaffold all four at once.

## Start by
Confirming the base role is complete and correct, applying the become_flags
fix, and getting a clean `--check` run against the server. Then pause for me
to confirm before we build the storage role.
