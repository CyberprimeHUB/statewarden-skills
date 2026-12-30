# StateWarden MCP Co-Administration Playbooks

## 1. End-to-End Server & Hypervisor Onboarding

1. **Check Realm Quota & Encryption Strategy:**
   Call `list_accessible_realms` to confirm the target `realm_id`, remaining `standard` device capacity, and `encryption_mode` (`per_device` vs `global`).
2. **Confirm Local Endpoint Consent Before Minting Pairing Code:**
   Ask or confirm the operator's local endpoint consent preferences (defaults are strict `Core-only`):
   - `rmm`: `"none"` (default Core-only), `"attended"` (session only with local user presence), or `"always"` (unattended remote access).
   - `patching`: `"no"` (default Core-only) or `"yes"` (allow remote software/package deployment).
3. **Mint Pairing Code & Installer Commands:**
   Call `generate_pairing_onboarding` with:
   - `realm_id`: `<uuid>`
   - `platform`: `"linux"`, `"proxmox"`, `"windows"`, or `"both"`
   - `rmm`: `"none"` | `"attended"` | `"always"`
   - `patching`: `"no"` | `"yes"`
4. **Guide Local Execution & Zero-Knowledge Key Initialization:**
   - **Standard Linux / Windows:** Operator runs the returned `install.sh` or elevated PowerShell `msiexec` command, pairs via `sw init --code <CODE>`, and initializes Zero-Knowledge encryption:
     - *Per-Device mode:* Initialize on `https://dash.statewarden.com/devices` (**Key Required**) or enable **Allow Agent CLI Key Rotation (Zero-Knowledge)** in Device -> **System** tab and run `sudo sw key generate` locally on the endpoint.
     - *Global Master Key mode:* Open `https://dash.statewarden.com/devices` and click **Sync Master Key** (PrimeKEM v2 post-quantum end-to-end key delivery).
   - **Proxmox VE Agentless VMs:** Install and pair the Linux agent directly on the Proxmox VE hypervisor node (`platform: "proxmox"`). Discovered QEMU/KVM guests automatically appear in `list_devices` (`hypervisor_type: "proxmox"`). For Linux database VMs without an in-guest paired agent, recommend running `sudo sw guest-quiesce --install-hooks` inside the guest VM.
   - **VMware vSphere / ESXi Agentless VMs:** Pair at least one Linux or Windows host on the management LAN as the vSphere Gateway, then direct the operator to `https://dash.statewarden.com/hypervisors` to complete **Verify & Trust** (SHA-256 certificate pin + PrimeKEM credential delivery with zero server password retention).

---

## 2. Authoring Backup & Application-Consistent Database Policies

1. **Inspect Topology First (Mandatory):**
   Call `get_device_details` (`realm_id`, `device_id`). Review:
   - `encryption_ready`: must be `true` before backups can run.
   - `recommended_backup_sources`: canonical `source_path` candidates:
     - *Linux:* `/dev/sda`, `/dev/nvme0n1p2`, `/dev/mapper/vg0-pgdata`, `/dev/md0`
     - *Windows:* `C:`, `D:`, `E:` (scheduling `C:` automatically promotes to Smart BMR partition-table + EFI System Partition protection)
     - *Proxmox VE VM:* `proxmox:<vmid>:FULL_VM` (recommended) or `proxmox:<vmid>:<controller>` (e.g. `proxmox:104:scsi0`)
     - *VMware vSphere VM:* `vmware:uuid:<instanceUuid>:FULL_VM` or `vmware:uuid:<instanceUuid>:disk-<key>`
   - Agent version: verify Agent `1.9.5+` (`1.9.6+` / `1.9.7+` for built-in Linux/cross-platform database connectors) before enabling strict database consistency modes.
2. **Arm Smart CBT on Physical/Logical Host Volumes:**
   For every target host volume where `cbt_possible: true` and `cbt_armed: false`, call `configure_device`:
   ```json
   {
     "realm_id": "<realm_uuid>",
     "device_id": "<device_uuid>",
     "cbt_action": "arm",
     "cbt_device_path": "/dev/mapper/vg0-pgdata"
   }
   ```
   *(Proxmox VE and VMware vSphere VMs manage hypervisor CBT automatically.)*
3. **Configure Database Consistency & Atomic Multi-Volume Groups (`Public BETA`):**
   - Ask whether transactional databases (MS SQL Server, PostgreSQL 12-19, MySQL 8.0+ / MariaDB 10.5+, MongoDB 5.0-8.0, SQLite WAL, Oracle 19c/23ai, Redis/Valkey) run on the machine and whether `DATA` and `WAL`/`.ldf`/redo logs span multiple volumes.
   - **Single-volume database host:** set `source_path` to the data volume and `consistency_mode: "strict_app"`.
   - **Split-volume database host (e.g. `D:` data + `E:` logs, or `/dev/mapper/vg0-pgdata` + `/dev/mapper/vg0-pgwal`):** set `source_path` to the primary data volume, pass companion volumes in `volume_group: ["E:"]` (or `["/dev/mapper/vg0-pgwal"]`), and set `consistency_mode: "strict_app"` so all volumes freeze in one atomic snapshot set.
   - **Virtual machines (`proxmox:*` or `vmware:uuid:*`):** keep `consistency_mode: "best_effort"` (hypervisor snapshots automatically invoke QEMU Guest Agent / VMware Tools quiescing).
   - **Windows `vss_truncate_logs`:** keep `false` (default non-disruptive `VSS_BT_COPY`) if local DBA log backups run alongside StateWarden; set `true` (`VSS_BT_FULL`) only when StateWarden is the sole log-truncating backup mechanism.
   - If a database requires local SQL credentials instead of passwordless `peer` / `unix_socket` / Windows VSS auth, instruct the operator to run `sudo sw db discover` and `sudo sw db configure <engine> --stdin` locally on the host (use the `statewarden-cli` skill).
4. **Create or Update the Policy:**
   Call `create_or_update_backup_policy`:
   - `schedule_cron` accepts standard **5-field POSIX cron** (e.g. `"30 2 * * *"` for 02:30 daily, `"0 3 * * 1-5"` for weekdays at 03:00, `"0 1 * * 0"` for Sundays at 01:00) or **7-field cron** (`"0 30 2 * * * *"`, where numeric weekdays use `1=SUN..7=SAT` or unambiguous names `SUN..SAT`). Prefer standard 5-field cron or named weekdays (`MON-FRI`, `SUN`).
   - Check the Realm plan's daily backup limit (`list_accessible_realms` / `get_realm_overview`) so schedule frequency does not exceed Fair-Use daily quotas (e.g. Free Plan allows 1 backup/day).
   - Provide `policy_id` when updating an existing schedule returned by `list_backup_policies`; omit `policy_id` when creating a new schedule.

---

## 3. Package-First Vigil CVE & CISA KEV Triage

1. **Fetch Grouped Findings:**
   Call `list_vulnerability_findings` with `realm_id`, `group_by: "package"` (default), and optional `device_id`, `only_kev: true`, `only_fixable: true`, or `severity: "CRITICAL"`.
2. **Prioritize Remediation:**
   Rank package upgrades in this order:
   1. Active **CISA Known Exploited Vulnerabilities (`only_kev: true`)**.
   2. Fixable `CRITICAL` and `HIGH` packages (`fixed_in` populated) that close multiple CVEs in a single upgrade.
   3. Unfixed upstream tracker advisories requiring compensating controls (such as Active Defense or firewall restriction).
3. **Apply Audited Triage Decisions:**
   After explicit user confirmation on specific findings, call `triage_vulnerability_findings`:
   - `realm_id`: `<uuid>`
   - `finding_ids`: array of finding UUIDs from `list_vulnerability_findings`
   - `status`: `"CONFIRMED"` | `"FALSE_POSITIVE"` | `"ACCEPTED_RISK"` | `"SNOOZED"`
   - `note`: clear technical justification (recorded permanently in Realm audit logs and Audit Pack reports)
   - `snooze_until`: required future RFC 3339 timestamp (e.g. `"2027-01-31T23:59:59Z"`) whenever `status` is `"SNOOZED"`
4. **Verify Post-Patch Remediation:**
   Once the operator updates packages on the host, call `trigger_vulnerability_scan` (`realm_id`, `device_id`) to refresh Vigil inventory immediately.

---

## 4. Multi-Jurisdiction Regulatory Readiness (`Audit Pack`)

1. Call `get_compliance_posture` with `realm_id` and `profile`:
   - `"EU_NIS2"` (Directive (EU) 2022/2555 Art. 21 technical controls)
   - `"PL_KSC"` (Polish National Cybersecurity System Act / KSC)
   - `"DE_BSIG"` (German BSI-Gesetz / NIS2UmsuCG)
   - `"FR_RECYF"` (French ANSSI ReCyF / NIS2 framework)
2. Cross-reference with `get_realm_overview`, `list_devices`, `list_backup_policies`, and `list_backups` (`possibly_infected: true`, `has_unreadable_sectors: true`, `status: "failed"`).
3. Separate gaps into:
   - **Fixable immediately via MCP (`Configurator`):** missing backup schedules, disarmed Smart CBT, stale vulnerability scans, untriaged false-positive CVEs.
   - **Human Dashboard actions:** enabling strict MFA policies or `FIPS MODE` (`https://dash.statewarden.com/security`), initializing missing Zero-Knowledge keys (`https://dash.statewarden.com/devices`), completing organizational attestations, and exporting the signed PDF dossier at `https://dash.statewarden.com/audit-pack`.

---

## 5. Non-Destructive Instant Mount Verification

When an operator wants to inspect files from a backup or verify recoverability without overwriting production disks:
1. Call `list_backups` (`realm_id`, optional `device_id`, `status: "completed"`).
2. Check `key_available_locally` on the target backup:
   - If `key_available_locally: true` AND the token was minted with `Allow non-destructive Instant Mount`, call `mount_backup_non_destructive` (`realm_id`, `backup_id`). The backup mounts read-only / Copy-on-Write locally on the owning host (or Proxmox node / vSphere gateway) with zero encryption key transit.
   - If `key_available_locally: false` (for example a Cross-UUID mount onto another host, or a purged historical Key Era) or the token lacks `restore.instant_mount`, hand off to `https://dash.statewarden.com/restore` where the operator provides the Recovery Key with Step-Up 2FA.
