# StateWarden Official Agent Skills

Official, zero-dependency [Agent Skills](https://agentskills.io) and native AI agent manifests for **[StateWarden®](https://www.statewarden.com)** post-quantum Business Continuity & Disaster Recovery (BCDR), stateless Air-Gapped MCP co-administration, Zero-Knowledge endpoint CLI workflows, Vigil CVE/KEV triage, and European regulatory readiness (`EU NIS2`, `PL KSC`, `DE BSIG`, `FR ANSSI ReCyF`).

### Supported AI Agents (75+ Open Standard Clients)

Built on the open `SKILL.md` specification (`~/.agents/skills/`), these skills work out of the box across:

- **Kimi Code CLI** (`~/.agents/skills/`, `~/.kimi-code/skills/`, and native `kimi.plugin.json` via `/plugins install`)
- **Claude Code** (`~/.claude/skills/` and native `.claude-plugin/` via `/plugin marketplace add`)
- **OpenAI Codex CLI, IDE & ChatGPT Desktop** (`~/.agents/skills/` and native `agents/openai.yaml` metadata)
- **Cursor** (`~/.agents/skills/` and `~/.cursor/skills/`)
- **Google Gemini CLI** (`~/.agents/skills/`, `~/.gemini/skills/`, and native `gemini skills install`)
- **Visual Studio Code / GitHub Copilot**, **Windsurf**, **OpenCode**, **Cline**, **Roo Code**, **Amp**, **Goose**, **Zed**, and 60+ other [Agent Skills](https://agentskills.io) clients.

**Zero Runtime Dependencies:** This repository consists purely of declarative Markdown instructions (`SKILL.md` and `references/*.md`) and static JSON/YAML manifests. It contains zero executable scripts, zero `package.json` or `node_modules` dependencies, zero Python runtimes, and zero external tracking beacons.

---

## 1. Quick Installation

### Option A: Universal Zero-Dependency Install (`curl` / PowerShell - Recommended for All Agents)

No Node.js, `npm`, Python, or third-party package managers required. Installs directly into `~/.agents/skills/` (automatically discovered by **Kimi Code CLI, OpenAI Codex, Cursor, Gemini CLI, VS Code Copilot, Windsurf, OpenCode, Cline, Roo Code**, and 65+ other agents) and links `~/.claude/skills/` (discovered by **Claude Code**).

**Linux / macOS (Workstation - Both Skills for All Agents):**
```bash
mkdir -p ~/.agents/skills ~/.claude/skills
curl -fsSL https://github.com/CyberprimeHUB/statewarden-skills/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=2 -C ~/.agents/skills statewarden-skills-main/skills
ln -sfn ~/.agents/skills/statewarden-mcp ~/.claude/skills/statewarden-mcp
ln -sfn ~/.agents/skills/statewarden-cli ~/.claude/skills/statewarden-cli
```

**Protected Linux Server (Local `statewarden-cli` Skill Only - Zero MCP Token on Host):**
```bash
mkdir -p ~/.agents/skills ~/.claude/skills
curl -fsSL https://github.com/CyberprimeHUB/statewarden-skills/archive/refs/heads/main.tar.gz \
  | tar -xz --strip-components=2 -C ~/.agents/skills statewarden-skills-main/skills/statewarden-cli
ln -sfn ~/.agents/skills/statewarden-cli ~/.claude/skills/statewarden-cli
```

**Windows PowerShell (Workstation - Both Skills for All Agents, Zero Dependencies):**
```powershell
$Zip = Join-Path $env:TEMP "statewarden-skills.zip"
$Tmp = Join-Path $env:TEMP "statewarden-skills-extract"
Invoke-WebRequest -Uri "https://github.com/CyberprimeHUB/statewarden-skills/archive/refs/heads/main.zip" -OutFile $Zip
Remove-Item $Tmp -Recurse -Force -ErrorAction SilentlyContinue
Expand-Archive -Path $Zip -DestinationPath $Tmp -Force
foreach ($Dest in @("$HOME\.agents\skills", "$HOME\.claude\skills")) {
    New-Item -ItemType Directory -Force -Path $Dest | Out-Null
    Copy-Item -Path "$Tmp\statewarden-skills-main\skills\*" -Destination $Dest -Recurse -Force
}
Remove-Item $Zip, $Tmp -Recurse -Force -ErrorAction SilentlyContinue
```

### Option B: Built-In Native Agent Plugin & Skill Managers (Zero Node.js / Zero `npx`)

If you use an agent with a built-in Git plugin/skill installer, you can install directly inside that agent without external tools:

- **Kimi Code CLI** (bundles both skills + preconfigures `https://api.statewarden.com/api/mcp` via `kimi.plugin.json`):
  ```text
  /plugins install https://github.com/CyberprimeHUB/statewarden-skills
  /reload
  ```
- **Claude Code** (bundles both skills + preconfigures `https://api.statewarden.com/api/mcp` via `.claude-plugin/` and `.mcp.json`):
  ```text
  /plugin marketplace add CyberprimeHUB/statewarden-skills
  /plugin install statewarden
  ```
- **Google Gemini CLI:**
  ```bash
  gemini skills install https://github.com/CyberprimeHUB/statewarden-skills.git --path skills/statewarden-mcp
  gemini skills install https://github.com/CyberprimeHUB/statewarden-skills.git --path skills/statewarden-cli
  ```

### Option C: Optional `skills.sh` Ecosystem CLI (Node.js `>= 22.20`)

If your workstation already uses the [`skills`](https://skills.sh) CLI across multiple coding agents, install with telemetry disabled (`DISABLE_TELEMETRY=1`):

```bash
# Install both skills globally across detected agents
DISABLE_TELEMETRY=1 npx skills add CyberprimeHUB/statewarden-skills -g

# Protected server: install only the local CLI skill
DISABLE_TELEMETRY=1 npx skills add CyberprimeHUB/statewarden-skills --skill statewarden-cli -g
```

---

## 2. Included Skills

| Skill | Scope | What It Teaches Your AI Agent |
| :--- | :--- | :--- |
| **[`statewarden-mcp`](skills/statewarden-mcp/SKILL.md)** | Administrator / MSP Workstation | Bootstraps `STATEWARDEN_MCP_TOKEN` across Claude Code, Kimi Code CLI, Cursor, Windsurf, VS Code Copilot, and Codex CLI; enforces exact `recommended_backup_sources` topology discovery; arms Smart CBT; authors single-volume and multi-volume (`volume_group`) `strict_app` database schedules; runs Proxmox VE and VMware vSphere VM backups; executes package-first Vigil CVE & CISA KEV triage; evaluates `EU_NIS2`, `PL_KSC`, `DE_BSIG`, and `FR_RECYF` posture; and routes Air-Gapped actions to exact Dashboard URLs. |
| **[`statewarden-cli`](skills/statewarden-cli/SKILL.md)** | Protected Linux / Windows / Proxmox Hosts | Guides local `root` / `Administrator` workflows over SSH or PowerShell without exposing secrets in `argv` or chat: Linux `get.statewarden.com` and Windows silent `msiexec` installation, `sw init --code` pairing, `sw list-backups --json` verification, local Zero-Knowledge encryption key custody (`sw key status \| generate \| rotate`), native 7-engine database discovery and local loopback profiles (`sw db discover \| configure --stdin`), Linux VM guest freeze hooks (`sw guest-quiesce`), continuous encrypted PITR log shipping & granular single-table extraction (`sw db archive-wal \| ship-binlogs \| ship-mssql-logs \| restore-mssql-logs \| extract`), and daily rolling service log diagnostics. |

---

## 3. Connecting the Stateless StateWarden MCP Server

StateWarden hosts a built-in stateless **MCP Streamable HTTP** server (`2025-03-26` and `2025-06-18`) at `POST https://api.statewarden.com/api/mcp`. No local Node.js, Python, or Docker proxy processes are required on your workstation.

1. Sign in to `https://dash.statewarden.com/settings?tab=mcp` (**User Settings** -> **AI & MCP Access**).
2. Choose **Auditor** (9 read-only discovery, log, CVE, and compliance tools) or **Configurator** (15 safe co-admin tools + 1 opt-in non-destructive local-keyring Instant Mount tool), select up to 50 scoped Realms and an expiration window (`7`, `30`, `90`, or `180` days), and confirm with 30-second **Step-Up 2FA**.
3. Export your token in your user environment:
   ```bash
   export STATEWARDEN_MCP_TOKEN="sw_mcp_<your_48_hex_token>"
   ```
4. Connect your MCP client (if not already connected via Kimi `/plugins install` or Claude `/plugin install`; see [`skills/statewarden-mcp/references/client-setup.md`](skills/statewarden-mcp/references/client-setup.md) for all 6 client configurations):
   - **Kimi Code CLI (`~/.kimi-code/mcp.json`):** `{"mcpServers":{"statewarden":{"url":"https://api.statewarden.com/api/mcp","bearerTokenEnvVar":"STATEWARDEN_MCP_TOKEN"}}}`
   - **Claude Code CLI:** `claude mcp add --scope user --transport http statewarden https://api.statewarden.com/api/mcp --header "Authorization: Bearer ${STATEWARDEN_MCP_TOKEN}"`
   - **Cursor / Windsurf (`mcp.json`):** `{"mcpServers":{"statewarden":{"url":"https://api.statewarden.com/api/mcp","headers":{"Authorization":"Bearer ${env:STATEWARDEN_MCP_TOKEN}"}}}}`
   - **OpenAI Codex CLI (`~/.codex/config.toml`):** `[mcp_servers.statewarden]` with `url = "https://api.statewarden.com/api/mcp"` and `bearer_token_env_var = "STATEWARDEN_MCP_TOKEN"`

---

## 4. Security Architecture: Destructive & Zero-Knowledge Air-Gap

BCDR infrastructure is the final line of defense against ransomware. Both the StateWarden MCP server and these Agent Skills enforce a strict compile-time boundary separating daily co-administration from destructive or cryptographic authority:

| Boundary Tier | Permitted Operations | Enforcement |
| :--- | :--- | :--- |
| **`Auditor` Preset (Read-Only)** | Realm KPIs, deduplication metrics, host/VM disk topology, backup history, device/Realm logs, package-grouped Vigil CVE/KEV findings, and `EU_NIS2` / `PL_KSC` / `DE_BSIG` / `FR_RECYF` technical posture. | Live intersection: `user_rbac ∩ token_realms ∩ auditor` (`60` reads/min). |
| **`Configurator` Preset (Safe Co-Admin)** | All `Auditor` tools + 24h pairing code & installer generation, backup & database-consistency schedule authoring, Smart CBT arming, device renaming, manual backup/scan dispatch, audited CVE triage, and optional opt-in local-keyring Instant Mount (`key_available_locally: true`). | Live intersection: `user_rbac ∩ token_realms ∩ configurator` (`15` mutations/min, dual `MCP: <Token>` audit attribution). |
| **Hard-Blocked Air-Gap (Human Only)** | Deleting backups or schedules, removing devices/hypervisors/Realms, live disk or VM overwrite restores, minting Smart BMR tokens, generating/rotating/revoking Zero-Knowledge encryption keys, changing MFA or `FIPS MODE`, lifting Active Defense network lockdown, and billing/IAM mutations. | Structurally excluded from MCP. Agents never handle encryption keys or DB passwords and provide direct Dashboard deep-links or local `--stdin` CLI commands for human execution. |

---

## 5. Official Documentation & Engineering References

- **Platform Overview:** [StateWarden® Digital Resilience & Post-Quantum BCDR Platform](https://www.statewarden.com/)
- **Post-Quantum Cryptography Specification:** [Post-Quantum Backup (PQC), PrimeKEM v2 (X25519 + FrodoKEM-976-SHAKE) & FIPS 203 Mode](https://www.statewarden.com/pqc-backup/)
- **Regulatory Compliance Mapping:** [NIS2, DORA, KSC, BSIG & GDPR Cryptographic Compliance](https://www.statewarden.com/compliance/)
- **MCP Architecture Announcement:** [Safe AI Co-Administration with a Built-In Air-Gapped MCP Server](https://www.statewarden.com/blog/ai-coadministration-airgapped-mcp-server/)
- **Full Operational Tutorial:** [AI Agents and Model Context Protocol (MCP) Integration (Help Center)](https://help.statewarden.com/article/ai-agents-and-mcp-server-integration/)
- **Machine-Readable Discovery Indexes:** [`https://help.statewarden.com/mcp.txt`](https://help.statewarden.com/mcp.txt) · [`https://help.statewarden.com/llms.txt`](https://help.statewarden.com/llms.txt) · [`https://www.statewarden.com/llms.txt`](https://www.statewarden.com/llms.txt)
- **Manufacturer:** [Cyberprime Sp. z o.o. (Sovereign European Systems Engineering)](https://www.cyberprime.tech/)

---

## 6. Repository Layout

```text
statewarden-skills/
├── skills/
│   ├── statewarden-mcp/
│   │   ├── SKILL.md                   # Universal remote MCP co-administration skill
│   │   ├── agents/openai.yaml         # OpenAI Codex & ChatGPT UI + MCP metadata
│   │   └── references/
│   │       ├── client-setup.md        # Token setup & 6-client configuration snippets
│   │       └── co-admin-playbooks.md  # Onboarding, DB volume_group, Vigil CVE, Audit Pack
│   └── statewarden-cli/
│       ├── SKILL.md                   # Universal local Linux/Windows/Proxmox sw CLI skill
│       ├── agents/openai.yaml         # OpenAI Codex & ChatGPT UI metadata
│       └── references/
│           ├── install-and-pairing.md # Installers, pairing, BMR ISO, hooks, daily rolling logs
│           └── keys-and-databases.md  # Zero-Knowledge sw key, 7-engine sw db, PITR extract
├── kimi.plugin.json                   # Native Kimi Code CLI plugin manifest (skills + MCP)
├── .claude-plugin/                    # Native Claude Code plugin & marketplace manifests
│   ├── marketplace.json
│   └── plugin.json
├── .mcp.json                          # Stateless Streamable HTTP MCP server definition
├── LICENSE                            # Apache License 2.0
├── NOTICE                             # Copyright & EUIPO EUTM No. 019299100 trademark notice
└── README.md
```

---

## 7. License & Trademark

Licensed under the [Apache License, Version 2.0](LICENSE).

`StateWarden®` (`statewarden.com`) is a registered European Union word trademark (`EUIPO EUTM No. 019299100`), operated under exclusive authorization by **Cyberprime Sp. z o.o.** (`KRS: 0001223916`, `EU VAT: PL6751825046`). See [`NOTICE`](NOTICE) and Section 6 of the Apache License 2.0 regarding trademark usage.
