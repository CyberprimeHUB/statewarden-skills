---
name: statewarden-cli
description: Install, pair, diagnose, and administer the local StateWarden Agent CLI (sw) on Linux, Windows, Proxmox VE nodes, VMware vSphere gateways, and Linux guest VMs. Covers Linux and Windows zero-dependency installation, sw init pairing, device backup listing (sw list-backups), local Zero-Knowledge encryption key generation and rotation (sw key), application-consistent database profiles and Point-in-Time Recovery extraction (sw db), guest quiescing (sw guest-quiesce), pre-freeze hooks, and service log diagnostics. Use whenever operating directly on a server over SSH or PowerShell, writing Ansible/deployment scripts, or handling Zero-Knowledge tasks that never cross MCP.
license: Apache-2.0
compatibility: Targets Linux x86_64 (systemd, including Proxmox VE) and Windows Server 2016+ / Windows 10/11 x64 endpoints with root or Administrator privileges.
metadata:
  author: "Cyberprime Sp. z o.o."
  version: "1.0.0"
  product: "StateWarden"
---

# StateWarden Endpoint CLI (`sw`)

Operate the native, zero-dependency Rust StateWarden Agent (`sw` / `sw.exe` supervised by `sw-launcher`) directly on Linux, Windows, Proxmox VE, and VMware vSphere gateway hosts while preserving Zero-Knowledge secret isolation.

## 1. Local Zero-Knowledge & OpSec Rules

1. **Never Put Secrets in `argv` or Chat:** Never pass custom backup passphrases, Recovery Keys, or database passwords as command-line flags, and never echo or print secrets into terminal transcripts or AI context. Always use interactive prompts or pipe from a protected secret store into `--stdin` / `--stdin-key`.
2. **Privilege Requirement:** Local `sw` commands that read or update encrypted endpoint state (`sw init`, `sw list-backups`, `sw key`, `sw db`, `sw guest-quiesce --install-hooks`) require `root` (`sudo`) on Linux or an elevated `Administrator` PowerShell/CMD prompt on Windows (`"C:\Program Files\StateWarden\sw.exe"`, also added to system `PATH` by the MSI installer).
3. **Prefer `--json` for Automation:** `sw list-backups`, `sw key`, and `sw db` subcommands support `--json` for deterministic machine parsing; piped `--stdin` secrets are automatically omitted from JSON outputs.
4. **Outbound Network Requirement:** Endpoints require outbound HTTPS (`TCP 443`) only; zero inbound firewall ports are needed (except local LAN `TCP 3260` from an ESXi host to a local vSphere Gateway during VMware Instant Boot).

## 2. Command Routing Table

| Local Task on the Endpoint | Exact Command Family | Detailed Reference |
|---|---|---|
| Install agent on Linux/Proxmox or Windows | `curl -sSL https://get.statewarden.com \| sudo sh` or Windows `msiexec /i launcher.msi /qn` | [references/install-and-pairing.md](references/install-and-pairing.md) |
| Pair endpoint or Proxmox node with a Realm | `sudo sw init --code <8-CHAR-CODE>` | [references/install-and-pairing.md](references/install-and-pairing.md) |
| List backups available to this paired device | `sudo sw list-backups --json` | [references/install-and-pairing.md](references/install-and-pairing.md) |
| Check local encryption status & active Key Era | `sudo sw key status [--json]` | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Generate or rotate per-device Zero-Knowledge key locally | `sudo sw key generate` / `sudo sw key rotate` (`--save-to`, `--stdin`, `--yes`, `--json`) | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Auto-discover local databases & mountpoints | `sudo sw db discover [--json]` / `sudo sw db status [--json]` | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Configure local-only database auth or paths | `sudo sw db configure <postgres\|mysql\|mongodb\|sqlite\|oracle\|redis> ...` | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Install freeze/thaw hooks inside agentless Linux VMs | `sudo sw guest-quiesce --install-hooks` / `sudo sw guest-quiesce --status` | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Ship continuous encrypted PITR logs (`Public BETA`) | `sw db archive-wal` / `sudo sw db ship-binlogs` / `sw.exe db ship-mssql-logs` | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Granular PITR single-DB or single-table extraction | `sudo sw db extract --backup-id <UUID> --engine <postgres\|mysql\|sqlite> ...` | [references/keys-and-databases.md](references/keys-and-databases.md) |
| Inspect service health & daily rolling logs | `systemctl status statewarden` / `journalctl -u statewarden` / `Get-Service StateWarden` | [references/install-and-pairing.md](references/install-and-pairing.md) |

## 3. Quick Verification Workflow After Pairing or Troubleshooting

1. **Service health & daily rolling logs:**
   - Linux: `sudo systemctl status statewarden --no-pager` and `sudo journalctl -u statewarden -n 80 --no-pager` (daily rolling files in `/var/log/statewarden/`: `statewarden.log.YYYY-MM-DD` and `launcher.log.YYYY-MM-DD`, retained for 7 days).
   - Windows (elevated PowerShell): `Get-Service -Name StateWarden` and inspect the newest daily rolling log in `C:\ProgramData\StateWarden\logs\` (`statewarden.log.YYYY-MM-DD` and `launcher.log.YYYY-MM-DD`).
2. **Encryption readiness:**
   - Run `sudo sw key status --json` (Linux) or `& "C:\Program Files\StateWarden\sw.exe" key status --json` (Windows) and confirm `"paired": true` and `"encryption_configured": true`.
3. **Database readiness (on DB hosts):**
   - Run `sudo sw db discover --json` to verify every active database engine and confirm whether `DATA` and `WAL`/`.ldf`/redo logs sit on one volume or require an atomic multi-volume group (`volume_group`) in the backup policy.
4. **Device restore-point inventory:**
   - Run `sudo sw list-backups --json` to verify completed restore points and their numbered Key Era metadata directly from the endpoint.
