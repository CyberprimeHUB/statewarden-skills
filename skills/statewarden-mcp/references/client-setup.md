# StateWarden MCP Client Setup & Troubleshooting

## 1. Issuing a Scoped MCP Token

1. Sign in to `https://dash.statewarden.com` with an active account that has TOTP Two-Factor Authentication enabled.
2. Open **User Settings** -> **AI & MCP Access** (`https://dash.statewarden.com/settings?tab=mcp`).
3. Enter a descriptive **Token Name** (for example `Claude Code Workstation` or `MSP NOC Triage`). Mutating actions performed with this token appear in **Events & Logs** and **Audit Pack** compliance reports with a purple `MCP: <Token Name>` badge alongside the human owner's email.
4. Select an expiration window (`7`, `30`, `90`, or `180` days; up to `25` active tokens per user).
5. Select a permission preset:
   - **Auditor (Read-Only):** `9` discovery, diagnostics, log, Vigil CVE, and compliance posture tools.
   - **Configurator (Safe Co-Admin):** All `9` Auditor tools plus `6` safe configuration tools (`generate_pairing_onboarding`, `create_or_update_backup_policy`, `configure_device`, `trigger_manual_backup`, `trigger_vulnerability_scan`, `triage_vulnerability_findings`), plus optional opt-in **Allow non-destructive Instant Mount (local-keyring only)** (`mount_backup_non_destructive`).
6. Select up to `50` **Scoped Realms** and confirm the 30-second **Step-Up 2FA** prompt.
7. Export the one-time `sw_mcp_<48-hex>` secret into your user environment as `STATEWARDEN_MCP_TOKEN` (or enter it into VS Code's OS keychain prompt). Never commit raw tokens into Git repositories.

### Exporting `STATEWARDEN_MCP_TOKEN`

**Linux / macOS (`~/.zshrc` or `~/.bashrc`):**
```bash
export STATEWARDEN_MCP_TOKEN="sw_mcp_<your_48_hex_token>"
```

**Windows PowerShell (User environment variable):**
```powershell
[Environment]::SetEnvironmentVariable("STATEWARDEN_MCP_TOKEN", "sw_mcp_<your_48_hex_token>", "User")
$env:STATEWARDEN_MCP_TOKEN = [Environment]::GetEnvironmentVariable("STATEWARDEN_MCP_TOKEN", "User")
```

---

## 2. Client Configuration Snippets

StateWarden implements stateless **MCP Streamable HTTP** (`2025-03-26` and `2025-06-18`) at `POST https://api.statewarden.com/api/mcp`. No local Node.js, Python, or Docker proxy processes are required.

### Claude Code CLI (User Scope or Native Plugin)

If installed via the StateWarden Claude Code plugin (`/plugin marketplace add CyberprimeHUB/statewarden-skills` -> `/plugin install statewarden`), `.mcp.json` is already bundled and reads `${STATEWARDEN_MCP_TOKEN}` automatically.

To register the MCP server standalone in user scope without the plugin:
```bash
claude mcp add --scope user --transport http statewarden https://api.statewarden.com/api/mcp \
  --header "Authorization: Bearer ${STATEWARDEN_MCP_TOKEN}"
```
Verify inside Claude Code with `/mcp`.

### Kimi Code CLI (Native Plugin or `~/.kimi-code/mcp.json`)

If installed via the native Kimi Code plugin (`/plugins install https://github.com/CyberprimeHUB/statewarden-skills` -> `/reload`), `kimi.plugin.json` registers the MCP server automatically using `STATEWARDEN_MCP_TOKEN`.

To configure `~/.kimi-code/mcp.json` standalone without the plugin:
```json
{
  "mcpServers": {
    "statewarden": {
      "url": "https://api.statewarden.com/api/mcp",
      "bearerTokenEnvVar": "STATEWARDEN_MCP_TOKEN"
    }
  }
}
```
Verify inside Kimi Code TUI with `/mcp`.

### Cursor (`~/.cursor/mcp.json`) and Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "statewarden": {
      "url": "https://api.statewarden.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:STATEWARDEN_MCP_TOKEN}"
      }
    }
  }
}
```

### Visual Studio Code / GitHub Copilot (User `mcp.json` or `.vscode/mcp.json`)

VS Code prompts once and stores the token in the operating system keychain:
```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "statewarden-mcp-token",
      "description": "StateWarden MCP Bearer Token",
      "password": true
    }
  ],
  "servers": {
    "statewarden": {
      "type": "http",
      "url": "https://api.statewarden.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:statewarden-mcp-token}"
      }
    }
  }
}
```

### OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.statewarden]
url = "https://api.statewarden.com/api/mcp"
bearer_token_env_var = "STATEWARDEN_MCP_TOKEN"
```

---

## 3. Troubleshooting Connection & Tool Visibility

- **`401 Unauthorized`:** Check that `STATEWARDEN_MCP_TOKEN` starts with `sw_mcp_` followed by 48 lowercase hex characters with no extra quotes or trailing newline, and confirm in `https://dash.statewarden.com/settings?tab=mcp` that the token is **ACTIVE** (neither **EXPIRED** nor **REVOKED**). Remember to restart your terminal or IDE after setting a new OS user environment variable.
- **`405 Method Not Allowed`:** `https://api.statewarden.com/api/mcp` uses stateless **Streamable HTTP** (`POST`), not legacy `GET` SSE streams. Ensure `"type": "http"` (VS Code / Claude `.mcp.json`) or `--transport http` (Claude CLI) is set, and omit `"transport": "sse"`.
- **Missing mutating tools in `tools/list`:** `tools/list` filters tools dynamically to match the token preset. `Auditor` tokens only advertise the 9 read-only tools; `mount_backup_non_destructive` appears only on `Configurator` tokens minted with the Instant Mount toggle enabled.
- **Missing Realm in `list_accessible_realms`:** Effective access is computed live on every request as `live_user_rbac ∩ token_scoped_realms ∩ token_preset`. If a Realm was created after the token was issued, mint a new token including that Realm and revoke the old token.
- **Further documentation:** `https://help.statewarden.com/article/ai-agents-and-mcp-server-integration/` and `https://help.statewarden.com/mcp.txt`.
