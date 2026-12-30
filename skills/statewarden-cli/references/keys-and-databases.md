# Zero-Knowledge Edge Key Management (`sw key`) & Database / PITR CLI (`sw db`)

## 1. Direct Edge Encryption Key Custody (`sw key`)

In **Device Key Mode** (`per_device`), administrators can generate and rotate a host's encryption key directly on the endpoint so the raw key never transits StateWarden servers.

### Prerequisite
In `https://dash.statewarden.com/devices`, open the target host -> **System** tab, and enable **Allow Agent CLI Key Rotation (Zero-Knowledge)** (Step-Up 2FA required).

### Commands (`root` on Linux / elevated `Administrator` on Windows)

1. **Inspect current local key & Key Era status (safe, never reveals secret material):**
   ```bash
   sudo sw key status --json
   ```
2. **Generate initial per-device Recovery Key locally (CSPRNG Base32, saved to a restricted `0600` file):**
   ```bash
   sudo sw key generate --save-to /root/statewarden-recovery-key.txt
   ```
   Move the key card file immediately into an offline enterprise password vault and shred/remove the local plaintext file once backed up safely.
3. **Generate initial key from a custom passphrase (`>= 12` characters) via `stdin` (never `argv`):**
   ```bash
   sudo sw key generate --stdin
   ```
4. **Rotate to a new numbered Key Era locally (non-destructive; historical backups remain restorable via the local Multi-Era Keyring):**
   ```bash
   sudo sw key rotate --save-to /root/statewarden-era-next.txt --yes
   ```

---

## 2. Native Database Discovery & Local Profiles (`sw db`, Agent 1.9.6+ / 1.9.7+, `Public BETA`)

StateWarden coordinates script-free application-consistent snapshots across 7 database families with zero cloud-stored database credentials:
- **Zero-config OS authentication (no `sw db configure` needed):**
  - Windows **Microsoft SQL Server** & **Windows Oracle** (via `NT AUTHORITY\SYSTEM` and native VSS writers).
  - Linux **PostgreSQL 12-19** (via local Unix socket `peer` auth as cluster owner `postgres`).
  - Linux **MySQL 8.0+ / MariaDB 10.5+** when local `root` uses `unix_socket` / `auth_socket`.
  - Linux **Oracle 19c / 23ai** (`ARCHIVELOG` mode via local OS Bequeath IPC `SYSBACKUP`).
  - Linux open **SQLite WAL** files on snapshotted volumes, and unauthenticated local **MongoDB 5.0-8.0** / **Redis** / **Valkey** sockets.

### Auto-Discovery & Profile Inspection
```bash
# Discover running local database instances and their data/WAL mountpoints
sudo sw db discover --json

# List configured local fallback profiles (passwords are never printed)
sudo sw db status --json
```

### Configuring Authenticated Loopback or Explicit Path Profiles
Only loopback addresses (`127.0.0.1`, `::1`, `localhost`) or local Unix socket paths are accepted. Always pass passwords via `--stdin`:

```bash
# PostgreSQL (SCRAM-SHA-256 / md5 over loopback or custom socket)
sudo sw db configure postgres --host 127.0.0.1 --port 5432 --user sw_backup --stdin

# MySQL 8.0+ / MariaDB 10.5+
sudo sw db configure mysql --host 127.0.0.1 --port 3306 --user sw_backup --stdin

# MongoDB 5.0-8.0 WiredTiger
sudo sw db configure mongodb --host 127.0.0.1 --port 27017 --user backupAdmin --database admin --stdin

# Redis / Valkey (classic AUTH or Redis 6+ ACL user)
sudo sw db configure redis --host 127.0.0.1 --port 6379 --user sw_backup --stdin

# Passwordless explicit SQLite file/directory or Linux Oracle HOME/SID
sudo sw db configure sqlite --id sqlite-vault --datadir /var/lib/vaultwarden/db.sqlite3 --no-password
sudo sw db configure oracle --id oracle-prod --datadir /u01/app/oracle/product/19.3.0/dbhome_1 --database ORCLCDB --no-password

# Remove a profile
sudo sw db remove <profile-id>
```

---

## 3. Agentless Linux Virtual Machine Quiescing (`sw guest-quiesce`)

For Linux database VMs backed up agentlessly at the Proxmox VE or VMware vSphere hypervisor layer (where QEMU Guest Agent or VMware Tools is installed inside the guest, without pairing a full in-guest backup agent):

```bash
# Install root-owned 0700 freeze/thaw hooks inside the Linux guest VM
sudo sw guest-quiesce --install-hooks

# Check discovered in-guest databases and hook status
sudo sw guest-quiesce --status
```

---

## 4. Continuous Point-in-Time Recovery (PITR) & Granular Extraction (`Agent 1.9.9+`, `Public BETA`)

Shipped logs are compressed, randomly salted, encrypted under your active Zero-Knowledge Key Era locally on the host, and anchored as an immutable append-only chain to the latest completed base backup in Driad. After any Key Era rotation, run a fresh base backup to start a new PITR chain.

### Continuous Encrypted Log Shipping

- **PostgreSQL 12-19 (`postgresql.conf` `archive_command`, `archive_mode = on`, `archive_timeout = 300s`):**
  Safe to invoke directly as the unprivileged `postgres` OS user while the `statewarden` service is running:
  ```bash
  sw db archive-wal --instance postgres-5432 --source %p --name %f
  ```
- **MySQL 8.0+ / MariaDB 10.5+ (run every 5 minutes via `systemd` timer, `cron`, or Task Scheduler):**
  ```bash
  sudo sw db ship-binlogs
  ```
- **Microsoft SQL Server on Windows (`FULL` or `BULK_LOGGED` recovery model, zero-staging COM VDI stream):**
  ```powershell
  & "C:\Program Files\StateWarden\sw.exe" db ship-mssql-logs
  & "C:\Program Files\StateWarden\sw.exe" db ship-mssql-logs --instance SQLEXPRESS --database ERP
  ```

### Granular Single-Database / Single-Table Extraction & PITR Replay

Note: For `sw db extract`, the `--output` destination file **must not already exist** (the CLI creates it atomically with restricted permissions and refuses pre-existing files or symlinks). On multi-volume backups, pass `--stream <volume>` (for example `--stream /dev/vg0/pgdata` or `--stream D:`) if needed, and `--datadir-rel <relative-path>` for non-standard data subdirectories.

- **PostgreSQL, MySQL/MariaDB, and SQLite (`sw db extract` over read-only Instant Mount + local Copy-on-Write scratch):**
  ```bash
  # Replay PostgreSQL base backup + WAL chain to an exact RFC 3339 UTC second and dump one table
  sudo sw db extract \
    --backup-id <BACKUP_UUID> \
    --engine postgres \
    --instance postgres-5432 \
    --target-time 2026-12-30T01:45:00Z \
    --database erp_prod \
    --table public.invoices \
    --output /root/recovery/invoices.sql

  # Replay MySQL/MariaDB binary logs to a target timestamp (reading a historical Recovery Key via --stdin-key)
  sudo sw db extract \
    --backup-id <BACKUP_UUID> \
    --engine mysql \
    --target-time 2026-12-30T01:45:00Z \
    --database shop_prod \
    --output /root/recovery/shop_prod.sql \
    --stdin-key

  # Extract one table (or omit --table for a full standalone SQLite database file)
  sudo sw db extract \
    --backup-id <BACKUP_UUID> \
    --engine sqlite \
    --table users \
    --output /root/recovery/users.sql
  ```

- **Microsoft SQL Server VDI Log Chain Export & Automated `STOPAT` Replay (Windows):**
  ```powershell
  & "C:\Program Files\StateWarden\sw.exe" db restore-mssql-logs `
    --backup-id <BACKUP_UUID> `
    --database ERP `
    --output-dir "C:\Recovery\ERP_Logs" `
    --apply `
    --stop-at 2026-12-30T01:45:00Z
  ```
