---
name: statewarden-mcp
description: Configure and operate StateWarden post-quantum BCDR, Air-Gapped MCP co-administration, backup policies, Smart CBT, Proxmox VE and VMware vSphere VM protection, Vigil CVE/KEV triage, and EU NIS2, PL KSC, DE BSIG, or FR ANSSI ReCyF compliance checks via https://api.statewarden.com/api/mcp. Use whenever the user mentions StateWarden, STATEWARDEN_MCP_TOKEN, Realm backups, Vigil vulnerabilities, Audit Pack readiness, or connecting an AI agent to StateWarden.
license: Apache-2.0
compatibility: Requires outbound HTTPS (TCP 443) to https://api.statewarden.com/api/mcp and a scoped STATEWARDEN_MCP_TOKEN issued in the StateWarden Dashboard.
metadata:
  author: "Cyberprime Sp. z o.o."
  version: "1.0.0"
  product: "StateWarden"
---

# StateWarden MCP Co-Administration

Operate StateWarden Realms safely through the built-in stateless Model Context Protocol (MCP) Streamable HTTP server (`POST https://api.statewarden.com/api/mcp`) while respecting StateWarden's Zero-Knowledge encryption boundary and destructive-action Air-Gap.

## 1. Connection & Bootstrap Check

Before planning or executing fleet operations, check whether StateWarden MCP tools (such as `list_accessible_realms`, `mcp__statewarden__list_accessible_realms`, or `mcp__plugin_statewarden_statewarden__list_accessible_realms`) are available in the current session.

- **If MCP tools are NOT loaded:** Read [references/client-setup.md](references/client-setup.md) and walk the user through issuing a scoped token at `https://dash.statewarden.com/settings?tab=mcp`, storing it in the user-level `STATEWARDEN_MCP_TOKEN` environment variable (or IDE OS keychain), and registering the Streamable HTTP endpoint for their specific AI client.
- **If MCP tools ARE loaded:** Start discovery with `list_accessible_realms` unless the target `realm_id` and active permissions are already known in context.
- **If the user is working directly inside an SSH/terminal session on a protected Linux or Windows host without MCP:** Switch to the companion `statewarden-cli` skill for local `sw` commands (`sw init`, `sw key`, `sw db`, `sw guest-quiesce`, `sw list-backups`).

## 2. Non-Negotiable Safety & Zero-Knowledge Rules

1. **Zero Secret Transit:** Never ask the user to paste a Zero-Knowledge Master Key, Device Recovery Key, custom backup passphrase, TOTP code, database password, or raw `sw_mcp_*` bearer token into the conversation. MCP tools never accept decryption keys.
2. **Never Guess `source_path`:** Always call `get_device_details` for the target host or VM first and copy `source_path` verbatim from `recommended_backup_sources`. Never target raw Linux `lvm_member`, `raid_member`, or `swap` partitions, and never include internal `sw-cbt-` device-mapper prefixes.
3. **Verify `encryption_ready` Before Backups:** Check `encryption_ready` in `list_devices` or `get_device_details`. If `false`, instruct the operator to initialize Zero-Knowledge encryption locally (`sudo sw key generate` when Agent CLI Key Rotation is enabled in Per-Device mode) or via `https://dash.statewarden.com/devices` (`Sync Master Key` in Global mode, or `Key Required` in Per-Device mode).
4. **Arm Smart CBT Before Scheduling:** When `get_device_details` shows `cbt_possible: true` and `cbt_armed: false` on a standard host block volume, call `configure_device` (`cbt_action: "arm"`, `cbt_device_path: "<source_path>"`) before creating a recurring schedule.
5. **Respect Token Presets & Rate Limits:**
   - `auditor` tokens expose **9 read-only tools** (`60` read calls/min).
   - `configurator` tokens expose **15 tools** (9 read + 6 safe co-admin mutations, `15` mutating calls/min), plus a **16th opt-in tool** (`mount_backup_non_destructive`) only when enabled at token creation.
   - Prefer `group_by: "package"` on `list_vulnerability_findings` and filtered queries over unbounded pagination loops.

## 3. Core Tool Routing Matrix

| Operational Goal | Primary MCP Tool Sequence | Reference Playbook |
|---|---|---|
| Morning health check & attention items | `list_accessible_realms` -> `get_realm_overview` -> `get_device_and_realm_logs` (`severity: "ERROR"`) | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |
| Onboard Linux, Windows, or Proxmox host | `list_accessible_realms` (check device quota) -> `generate_pairing_onboarding` (`platform`, `rmm`, `patching`) | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |
| Author backup or DB-consistent schedule | `get_device_details` (`recommended_backup_sources`, agent version `1.9.5+`) -> `configure_device` (arm CBT) -> `create_or_update_backup_policy` | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |
| Run on-demand backup (host or VM) | `get_device_details` -> `trigger_manual_backup` (`source_path`, optional `force_full`, `volume_group`, `consistency_mode`) | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |
| Triage Vigil CVEs & CISA KEVs | `list_vulnerability_findings` (`group_by: "package"`, `only_kev` / `severity`) -> confirm with user -> `triage_vulnerability_findings` | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |
| NIS2 / KSC / BSIG / ReCyF audit review | `get_compliance_posture` (`profile`: `EU_NIS2` \| `PL_KSC` \| `DE_BSIG` \| `FR_RECYF`) + `get_realm_overview` | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |
| Non-destructive backup verification | `list_backups` (confirm `status: "completed"` and `key_available_locally: true`) -> `mount_backup_non_destructive` | [references/co-admin-playbooks.md](references/co-admin-playbooks.md) |

If your MCP client supports protocol Resources (`resources/read`) or Prompts (`prompts/get`), the server also serves zero-latency embedded guides (`statewarden://guides/onboarding-and-pairing`, `statewarden://guides/backup-policies-and-databases`, `statewarden://guides/security-airgap-and-handoff`) and workflow prompts (`onboard_server`, `audit_realm_posture`, `triage_vulnerabilities`, `configure_database_protection`).

## 4. Hard-Blocked Operations & Human Handoff Matrix

The following high-impact operations are **structurally absent** from the StateWarden MCP server to prevent ransomware, prompt injection, or accidental data destruction. Whenever the user requests one of them, state clearly that it is protected by StateWarden's human Air-Gap and provide the exact handoff action below:

| Restricted Action | Safe Alternative / Exact Human Handoff |
|---|---|
| Delete backups or delete backup schedules | Open `https://dash.statewarden.com/restore` or `https://dash.statewarden.com/policies` (Step-Up 2FA required) |
| Overwrite live disk or overwrite live VM restore | Offer `mount_backup_non_destructive` first if opted in and `key_available_locally: true`; for live overwrite open `https://dash.statewarden.com/restore` |
| Mint Bare-Metal Recovery (Smart BMR) token | Open `https://dash.statewarden.com/devices` -> select host -> **BMR Restoration** (boot ISO: `https://www.statewarden.com/get/iso/statewarden-recovery.iso`) |
| Initialize, rotate, or revoke Zero-Knowledge keys | Run `sudo sw key generate` / `sudo sw key rotate` locally on the host (if Agent CLI Key Rotation is enabled), or open `https://dash.statewarden.com/security` |
| Register VMware vCenter / ESXi (`Verify & Trust`) | Pair a Linux/Windows LAN gateway first, then complete SHA-256 TLS pinning and PrimeKEM credential delivery in `https://dash.statewarden.com/hypervisors` |
| Remove a paired device, hypervisor, or Realm | Open `https://dash.statewarden.com/devices`, `https://dash.statewarden.com/hypervisors`, or `https://dash.statewarden.com/` |
| Change MFA policy, toggle `FIPS MODE`, or lift Active Defense Network Lockdown | Open `https://dash.statewarden.com/security` or `https://dash.statewarden.com/devices` (**Restore Network**) |
| Modify billing plan, add-ons, or Realm / Partner IAM | Open `https://dash.statewarden.com/billing` or `https://dash.statewarden.com/members` |
