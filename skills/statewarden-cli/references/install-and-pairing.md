# StateWarden Agent Installation, Pairing, Hooks & Diagnostics

## 1. Linux & Proxmox VE Installation (`x86_64` / `amd64`)

The StateWarden Agent is a standalone, zero-dependency Rust binary (`sw` supervised by `sw-launcher` under `systemd` unit `statewarden`). Supported `x86_64` distributions include Debian, Ubuntu, Proxmox VE (install directly on the hypervisor node for agentless QEMU/KVM VM protection), RHEL, Rocky Linux, AlmaLinux, Fedora, and SUSE.

### Option A: Automated Universal Installer Script
```bash
curl -sSL https://get.statewarden.com | sudo sh
```
*(When onboarding via the `generate_pairing_onboarding` MCP tool, execute the exact command returned by that tool.)*

### Option B: Direct `.deb` / `.rpm` Package Installation
```bash
# Debian / Ubuntu / Proxmox VE
curl -fSLo /tmp/statewarden.deb https://www.statewarden.com/get/linux/statewarden.deb
sudo apt-get install -y /tmp/statewarden.deb && rm -f /tmp/statewarden.deb

# RHEL / Rocky / AlmaLinux / Fedora
curl -fSLo /tmp/statewarden.rpm https://www.statewarden.com/get/linux/statewarden.rpm
sudo dnf install -y /tmp/statewarden.rpm && rm -f /tmp/statewarden.rpm
```

### Pairing & Verifying on Linux / Proxmox VE
Obtain an 8-character pairing code from `https://dash.statewarden.com/devices` (**Pair Device**) or via `generate_pairing_onboarding`, then run:
```bash
sudo sw init --code <PAIRING_CODE>
sudo sw key status --json
```

---

## 2. Windows Server & Workstation Installation (`x64`)

Supported on Windows Server 2016 / 2019 / 2022 / 2025 and Windows 10 / 11 (`x64`). The MSI registers the `StateWarden` Windows Service (`LocalSystem`) and adds `C:\Program Files\StateWarden` to the system `PATH`. Run all commands in an elevated **Administrator** PowerShell prompt.

### Silent MSI Installation
```powershell
Invoke-WebRequest -Uri "https://www.statewarden.com/get/windows/launcher.msi" -OutFile "$env:TEMP\statewarden-launcher.msi"
Start-Process msiexec.exe -Wait -ArgumentList '/i', "$env:TEMP\statewarden-launcher.msi", '/qn'
Remove-Item "$env:TEMP\statewarden-launcher.msi" -ErrorAction SilentlyContinue
```

### Pairing & Verifying on Windows
```powershell
& "C:\Program Files\StateWarden\sw.exe" init --code <PAIRING_CODE>
& "C:\Program Files\StateWarden\sw.exe" key status --json
```

---

## 3. Bare-Metal Recovery (Smart BMR) Bootable ISO

For full bare-metal restoration onto blank or replacement hardware without installing an intermediate OS:
- **ISO Download:** `https://www.statewarden.com/get/iso/statewarden-recovery.iso`
- **Workflow:**
  1. Generate a one-time BMR recovery token in `https://dash.statewarden.com/devices` (**BMR Restoration**, Step-Up 2FA required).
  2. Boot the target physical server or VM from `statewarden-recovery.iso` (boots directly into the Recovery TUI).
  3. Enter the BMR recovery token, select the desired restore point (noting its numbered **Key Era** badge), and supply that Key Era's Zero-Knowledge Recovery Key in the TUI.
  4. When restoring onto **new hardware with a different machine UUID** while the original host remains online, run `sw init --code <NEW_CODE>` inside the booted OS after recovery to register the restored clone cleanly as its own device record.

---

## 4. Custom Local Pre-Freeze & Post-Thaw Hook Directories

For bespoke local application quiescing around atomic block snapshots:
- **Linux (`0700`, owned by `root:root`, zero group/world write permissions, symlinks rejected):**
  - `/etc/statewarden/hooks/pre-freeze.d/`
  - `/etc/statewarden/hooks/post-thaw.d/`
  - `/etc/statewarden/hooks/post-backup.d/`
- **Windows (owned by `SYSTEM` / `Administrators`):**
  - `%ProgramData%\StateWarden\hooks\pre-freeze.d\`
  - `%ProgramData%\StateWarden\hooks\post-thaw.d\`
  - `%ProgramData%\StateWarden\hooks\post-backup.d\`

Executables run in lexical order (`10-app.sh`, `20-cache.sh`) without shell interpolation. `post-thaw.d` runs immediately after the sub-second snapshot completes (within 1-2 seconds, before chunk encryption and upload) and executes unconditionally even if `pre-freeze.d` or snapshot creation fails.

---

## 5. Service Supervision, Daily Rolling Logs & Backup Listing

Both `sw-launcher` (supervisor and SHA-256-verified OTA updater) and `sw` (worker engine) write daily rolling logs (`launcher.log.YYYY-MM-DD` and `statewarden.log.YYYY-MM-DD`, automatically cleaned up after 7 days) and never log encryption keys or database passwords.

- **Linux systemd, logs & device backup list:**
  ```bash
  sudo systemctl status statewarden --no-pager
  sudo journalctl -u statewarden -n 100 --no-pager
  ls -la /var/log/statewarden/
  sudo tail -n 100 /var/log/statewarden/launcher.log.* /var/log/statewarden/statewarden.log.*
  sudo sw list-backups --json
  ```
- **Windows service (`StateWarden`), logs & device backup list:**
  ```powershell
  Get-Service -Name StateWarden
  Get-ChildItem "C:\ProgramData\StateWarden\logs" | Sort-Object LastWriteTime -Descending
  $LatestLog = Get-ChildItem "C:\ProgramData\StateWarden\logs\statewarden.log.*" | Sort-Object LastWriteTime -Descending | Select-Object -First 1
  if ($LatestLog) { Get-Content $LatestLog.FullName -Tail 100 }
  & "C:\Program Files\StateWarden\sw.exe" list-backups --json
  ```
- **Support Escalation:** Open a ticket at `https://dash.statewarden.com/support` attaching the relevant timestamped lines from `statewarden.log.YYYY-MM-DD` / `launcher.log.YYYY-MM-DD` (and `Events & Logs` context from the Dashboard).
