# IBM Maximo MCP for AI — Multi-IDE Connector & Tools

[![Version](https://img.shields.io/visual-studio-marketplace/v/markusvankempen.maximo-mcp?style=flat-square&color=0f62fe&label=VS%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=markusvankempen.maximo-mcp)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/markusvankempen.maximo-mcp?style=flat-square&color=42be65)](https://marketplace.visualstudio.com/items?itemName=markusvankempen.maximo-mcp)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square)](https://github.com/markusvankempen/maximo-mcp-server/blob/main/LICENSE)
[![Node](https://img.shields.io/badge/requires-Node.js%2022%2B-brightgreen?style=flat-square&logo=node.js)](https://nodejs.org)
[![IBM Maximo](https://img.shields.io/badge/IBM%20Maximo-7.6.1%2B%20%7C%20MAS-0f62fe?style=flat-square)](https://www.ibm.com/products/maximo)
[![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-MCP-purple?style=flat-square)](https://modelcontextprotocol.io)

Connect **IBM Maximo Application Suite** or **Maximo 7.6.x** to any AI assistant in seconds. This extension provides a universal bridge between your Maximo environment and the leading AI-powered IDEs using the **Model Context Protocol (MCP)**.

> **Works with:** GitHub Copilot · Cursor AI · IBM Bob IDE · Windsurf · Google Antigravity · Claude Desktop · Continue · Any MCP-compatible client

---

## 🌟 What This Extension Does

| Capability | Detail |
| :--- | :--- |
| **MCP Server Auto-Registration** | One command detects your IDE and writes the correct config file automatically |
| **38 MCP Tools (15 default)** | 6 read + 4 lookup/count helpers + 3 write + 3 discovery (`describe_server`, `search_tools`, `get_schema`) + 22 admin tools |
| **stdio & Streamable HTTP + Web Desk** | Switch between `stdio` and `http`, launch/stop a local Streamable HTTP server, and open `/desk` directly from VS Code |
| **Carbon Design App Generator** | Seed live Maximo data into a self-contained HTML dashboard — no build step |
| **CRUD Operations Panel** | Visual panel for POST / PATCH / action calls against any Object Structure |
| **Full Diagnostics** | Health check for credentials, Node.js/npx, MCP config file, and all API endpoints |
| **AI Prompt Library** | 10 ready-to-paste prompts covering queries, CRUD, Carbon UI generation, and refinement |

---

## 🚀 Quick Start (All IDEs)

1. **Install** the extension from the VS Code Marketplace
2. **Choose your MCP Server mode** in the **IBM Maximo MCP** sidebar → **Setup** tab:
   - **Local (`stdio` or local `http`):** enter your Maximo REST API URL (`https://your-host/maximo/api`) and Maximo API Key under **Direct Maximo Connection**
   - **Hosted / Remote MCP Server (`http`):** select **`http`**, enter your **Hosted / Remote MCP Server URL** (e.g. `https://your-hosted-mcp.example.com/mcp`), and optionally your **MCP API Key (`mcpk_…`)** under *Admin & Auth Credentials*
3. **Install MCP Server**: click **☁️ Install MCP Server** (or Command Palette → `Maximo: Install & Register MCP Server with IDE`)
4. **Reload** the window when prompted
5. **Open your AI chat** and start asking questions about your Maximo data

---

## 🔑 When `Maximo URL` & `API Key` Are Used vs. Not Used

The **Direct Maximo Connection** settings (`maximoMcp.url` and `maximoMcp.apiKey`) are **only needed** when your machine talks directly to Maximo:

| Mode / Feature | Uses `Maximo URL` + `API Key`? | Uses `Hosted / Remote MCP URL` + `MCP API Key`? |
| :--- | :---: | :---: |
| **Local `stdio` MCP server** (default) | **Yes** — passed as `MAXIMO_URL` / `MAXIMO_API_KEY` to the local MCP process | No |
| **Local HTTP MCP server** (`http`, Remote URL blank, started via *Start / Stop Local HTTP Server*) | **Yes** — passed to the local HTTP server on `127.0.0.1:<port>` | Optional `MCP API Key` (`mcpk_…`) if `authMode` is `write`/`all` |
| **Hosted / Remote MCP server** (`http` + Remote URL set, e.g. `https://…/mcp`) | **No for AI chat / MCP tools** — the hosted server uses its own server-side Maximo credentials | **Yes** — IDE connects to the Remote URL (with optional `MCP API Key` Bearer token) |
| **Built-in direct UI tools** (*CRUD Panel, API Endpoint Tester, Live Seed & Scaffold, CORS Dev Proxy, direct Maximo diagnostics*) | **Yes** — these panels call Maximo's REST API directly, outside MCP | No |

> **Tip:** If you are connecting only to a hosted Maximo MCP server for AI chat, you can leave **Maximo URL** and **API Key** blank. Fill them in only if you also want to use the extension's direct Maximo panels (CRUD Panel, Endpoint Tester, Live Seed & Scaffold, or CORS Proxy).

---

## 🔧 IDE-Specific Setup Guides

### 💻 VS Code & GitHub Copilot

**Config file written:** `.vscode/mcp.json` (workspace) + `~/.vscode/mcp.json` (global fallback)

#### Setup steps

1. Set credentials → **`Maximo: Configure Connection Credentials`**
2. Run → **`Maximo: Install & Register MCP Server with IDE`**
3. Reload the window
4. Open Copilot Chat (`Cmd+Alt+I` / `Ctrl+Alt+I`) → switch to **Agent** mode → type `@mcp`

#### Config file format

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server@latest"],
      "env": {
        "MAXIMO_URL": "https://your-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Manual setup

```bash
mkdir -p .vscode
# Paste the JSON above into .vscode/mcp.json
```

#### Requirements

- VS Code **1.101.0+** (MCP provider API added in this release)
- Node.js 22+ and `npx` in system PATH
- A **workspace folder must be open** (File → Open Folder)
- GitHub Copilot Chat in **Agent** mode

#### Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `@mcp` not visible | Agent Mode not enabled | Switch chat mode to **Agent** |
| `maximo-mcp-server` missing | `.vscode/mcp.json` not written | Re-run **Install & Register MCP Server** |
| Tools return errors | Wrong credentials | Re-run **Configure Connection Credentials** |
| `npx: command not found` | Node.js not in VS Code PATH | Install Node.js 22+ or launch VS Code from terminal (`code .`) |
| Config written but no tools | Window not reloaded | Click **Reload Window** in the success toast |

---

### 🤖 IBM Bob IDE

**Config files written:** `~/.bob/settings/mcp.json` (global) + `.bob/mcp.json` (workspace)

> ⚠️ Bob reads from `~/.bob/settings/mcp.json` — **not** `~/.bob/mcp.json`. The extension writes both.

#### Setup steps

1. Set credentials → **`Maximo: Configure Connection Credentials`**
2. Run → **`Maximo: Configure MCP for IBM Bob IDE`**
3. Bob hot-reloads the config automatically — no restart needed

#### Config file format

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server@latest"],
      "env": {
        "MAXIMO_URL": "https://your-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Manual setup

```bash
mkdir -p ~/.bob/settings
# Paste the JSON above into ~/.bob/settings/mcp.json
```

#### Requirements

- Node.js 22+ and `npx` in system PATH — run `node --version` to verify
- A workspace folder must be open in Bob
- `MAXIMO_URL` must end with `/maximo/api` — no trailing slash

#### Verifying in Bob

Open the **MCP panel** in the sidebar. `maximo-mcp-server` should show a green connected indicator. If red, check Node.js is installed and credentials are correct.

---

### ⚡ Cursor AI

**Config file written:** `~/.cursor/mcp.json`

#### Setup steps

1. Set credentials → **`Maximo: Configure Connection Credentials`**
2. Run → **`Maximo: Configure MCP for Cursor AI`**
3. Restart Cursor (Cursor reads `mcp.json` at startup)
4. Open Cursor Chat → switch to **Agent** mode → tools appear automatically

#### Config file format

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server@latest"],
      "env": {
        "MAXIMO_URL": "https://your-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Manual setup

```bash
mkdir -p ~/.cursor
# Paste the JSON above into ~/.cursor/mcp.json
```

#### Requirements

- Node.js 22+ and `npx` in PATH
- Cursor must be **restarted** after writing `~/.cursor/mcp.json`
- Use **Agent** mode in Cursor Chat for MCP tools to be accessible

#### Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Tools not appearing | Cursor not restarted | Fully quit and reopen Cursor |
| `maximo-mcp-server` missing | Wrong config path | Confirm `~/.cursor/mcp.json` exists and contains the entry |
| `npx` error in Cursor | Node.js not in PATH | Install Node.js 22+ globally |

---

### 🌊 Windsurf

**Config file written:** `~/.codeium/windsurf/mcp_config.json`

#### Setup steps

1. Set credentials → **`Maximo: Configure Connection Credentials`**
2. Run → **`Maximo: Configure MCP for Windsurf`**
3. Reload Windsurf window (**Cmd+Shift+P** → `Reload Window`)
4. Open Windsurf Chat → MCP tools are available in **Flow** mode

#### Config file format

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server@latest"],
      "env": {
        "MAXIMO_URL": "https://your-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Manual setup

```bash
mkdir -p ~/.codeium/windsurf
# Paste the JSON above into ~/.codeium/windsurf/mcp_config.json
```

#### Requirements

- Node.js 22+ and `npx` in PATH
- Windsurf window reload required after config change
- MCP tools are available in Windsurf **Flow** (agentic) mode

---

### 🪐 Google Antigravity IDE

**Config file written:** `~/.gemini/antigravity/mcp_config.json`

> ℹ️ Antigravity uses a **single** `mcp_config.json` file at the path above — not per-server subfolders. The extension writes the `mcpServers` object format that Antigravity requires.

#### Setup steps

1. Set credentials → **`Maximo: Configure Connection Credentials`**
2. Run → **`Maximo: Configure MCP for Antigravity`**
3. Antigravity picks up the new config automatically — no restart required
4. Open Antigravity Chat → MCP tools appear in the tool selector

#### Config file format

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server@latest"],
      "env": {
        "MAXIMO_URL": "https://your-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Manual setup

```bash
mkdir -p ~/.gemini/antigravity
# Paste the JSON above into ~/.gemini/antigravity/mcp_config.json
```

#### Requirements

- Node.js 22+ and `npx` in PATH
- The config file must use the `mcpServers` shape shown above
- Do **not** use the old per-server folder format (`mcp/maximo-mcp/mcp.json`) — Antigravity does not read from that location

#### Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Tools not appearing | Wrong config file written | Confirm `~/.gemini/antigravity/mcp_config.json` contains the entry |
| Server fails to start | Node.js not found | Run `npx --version` in terminal to verify |
| Old install not working | Extension wrote to wrong path (pre-v0.18) | Re-run **Configure MCP for Antigravity** — v0.18+ writes the correct path |

---

### 🤖 Claude Desktop

**Config file written:**
- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux:** `~/.config/Claude/claude_desktop_config.json`

> ⚠️ Claude Desktop must be **fully quit and restarted** after writing the config — it does not hot-reload.

#### Setup steps

1. Set credentials → **`Maximo: Configure Connection Credentials`**
2. Run → **`Maximo: Configure MCP for Claude Desktop`**
3. Fully quit Claude Desktop (`Cmd+Q` / `Alt+F4`) and relaunch
4. In a new chat, click the **hammer icon** (🔨) — Maximo tools should appear

#### Config file format

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server@latest"],
      "env": {
        "MAXIMO_URL": "https://your-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key"
      }
    }
  }
}
```

#### Manual setup (macOS)

```bash
mkdir -p ~/Library/Application\ Support/Claude
# Paste the JSON above into claude_desktop_config.json in that folder
```

#### Requirements

- Node.js 22+ and `npx` in system PATH
- Claude Desktop app (not claude.ai browser)
- A **full application restart** is required after every config change

#### Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| No hammer icon | No MCP servers configured | Check config file was written correctly |
| Tools listed but fail | Wrong credentials | Update `MAXIMO_URL` and `MAXIMO_API_KEY` in config file |
| `spawn npx ENOENT` | Node.js not found | Install Node.js 22+ — Claude Desktop needs it in the system PATH |
| Old config overwritten | Merged incorrectly | The extension **merges** — it never overwrites other servers |

---

## 🛠 MCP Tools Reference

Once configured with `maximo-mcp-server@latest`, the server provides **38 tools across 9 groups**. In the default `developer` profile, **15 tools** are advertised to keep context small (`get_schema` and the 22 admin tools stay callable and can be listed via `maximoMcp.toolProfile: "all"` or `search_tools`):

### Read & Discovery Tools (6)

| Tool | Type | Description |
| :--- | :---: | :--- |
| `list_object_structures` | 📖 Read | List all available Maximo APIs — MXWO, MXASSET, MXSR, etc. |
| `get_schema_details` | 📖 Read | Inspect fields, types, and descriptions for any Object Structure |
| `query_maximo` | 📖 Read | Query records via OSLC with `where`, `select`, `orderBy`, and `pageSize` |
| `render_carbon_table` | 📖 Read | Generate a Carbon Design System HTML table from query results |
| `render_carbon_details` | 📖 Read | Generate a Carbon detail card for a single record |
| `get_instance_details` | 📖 Read | Fetch Maximo server version and instance context |

### Lookup & Analytics Helpers (4)

| Tool | Type | Description |
| :--- | :---: | :--- |
| `get_domain_values` | 📖 Read | List valid values of a Maximo domain (`WOSTATUS`, `SRSTATUS`, `WORKTYPE`, …) |
| `get_current_user` | 📖 Read | Show the Maximo user, default organization/site, and Default Insert Site |
| `count_records` | 📖 Read | Count records matching an OSLC `where` clause without fetching rows |
| `count_by_field` | 📖 Read | Count records per value of a field (e.g., work orders per status) |

### Write Tools (3)

| Tool | Type | Description |
| :--- | :---: | :--- |
| `create_record` | ✏️ Write | POST a new record to any Object Structure (supports `idempotency_key`) |
| `update_record` | ✏️ Write | PATCH-update specific fields on an existing record |
| `run_action` | ✏️ Write | Trigger workflow actions (e.g. `changeStatus` → `APPR`) |

### Server Info & Discovery Tools (3 open — always available)

Open to every caller without credentials and never gateable or lockable. `describe_server` and `search_tools` are always advertised across every `toolProfile` and `enabledGroups` filter.

| Tool | Type | Description |
| :--- | :---: | :--- |
| `describe_server` | 🔍 Open | Server version, active `toolProfile`, `authMode`, tool counts & Maximo connectivity (always advertised) |
| `search_tools` | 🔍 Open | Find tools by topic or exact name and load schemas on demand (BM25F / safe regex, always advertised) |
| `get_schema` | 🔍 Open | Return the schema of any tool (always callable; listed in `all` profile or `server` group) |

### Admin Tools (22 admin-credential tools)

Hidden from `tools/list` by default until `toolProfile` is set to `all` (or `admin-settings` / `admin-security` are enabled). Every admin tool always requires an admin credential, even when `authMode` is `off`.

| Group | Tools |
| :--- | :--- |
| `admin-settings` (10) | `get_settings`, `update_settings`, `set_tool_profile`, `set_rate_limit`, `set_audit_mode`, `set_log_level`, `get_logs`, `get_events`, `export_settings`, `import_settings` |
| `admin-security` (12) | `list_users`, `create_user`, `update_user`, `delete_user`, `list_api_keys`, `issue_api_key`, `revoke_api_key`, `set_auth_mode`, `get_tool_controls`, `set_tool_gate`, `set_tool_lock`, `set_tool_scope` |

### Extension Settings

| Setting | Default | Env Var |
| :--- | :--- | :--- |
| `maximoMcp.url` | `""` | `MAXIMO_URL` |
| `maximoMcp.apiKey` | `""` | `MAXIMO_API_KEY` |
| `maximoMcp.openApiPath` | `""` | `MAXIMO_OPENAPI_PATH` |
| `maximoMcp.sslVerify` | `true` | — (used by extension & local CORS proxy) |
| `maximoMcp.toolProfile` | `"developer"` | `MCP_TOOL_PROFILE` (`core`, `developer`, `all`) |
| `maximoMcp.authMode` | `"off"` | `MCP_AUTH_MODE` (`off`, `write`, `all`) |
| `maximoMcp.timeoutMs` | `30000` | `MAXIMO_TIMEOUT_MS` |
| `maximoMcp.mcpApiKey` | `""` | `MCP_API_KEY` (optional caller key for `write`/`all` auth mode) |
| `maximoMcp.transport` | `"stdio"` | `MCP_TRANSPORT` (`stdio` or `http` Streamable HTTP) |
| `maximoMcp.httpPort` | `8080` | `PORT` for the managed local Streamable HTTP server & Web Desk (`127.0.0.1`) |
| `maximoMcp.httpUrl` | `""` | Optional remote Streamable HTTP MCP endpoint URL |
| `maximoMcp.serverPath` | `""` | Optional local `maximo-mcp-server.js` path (runs with `node` instead of `npx`) |
| `maximoMcp.adminUsername` | `""` | `ADMIN_USERNAME` (built-in admin username) |
| `maximoMcp.adminPassword` | `""` | `ADMIN_PASSWORD` (enables the 22 admin tools & Web Desk sign-in) |
| `maximoMcp.mcpUsername` | `""` | `MCP_USERNAME` (optional stdio caller username) |
| `maximoMcp.mcpPassword` | `""` | `MCP_PASSWORD` (optional stdio caller password) |
| `maximoMcp.stateFile` | `""` | `MCP_STATE_FILE` (persists admin state & hashes, mode `0600`) |
| `maximoMcp.enabledGroups` | `""` | `MCP_ENABLED_GROUPS` (comma-separated tool groups; `describe_server` and `search_tools` stay always advertised; empty = all groups the profile allows) |
| `maximoMcp.logLevel` | `"warn"` | `MCP_LOG_LEVEL` (`debug`, `info`, `warn`, `error`) |
| `maximoMcp.uiAuth` | `false` | `MCP_UI_AUTH=1` (every Web Desk page needs the admin sign-in) |
| `maximoMcp.sessionIdleMs` | `1800000` | `MCP_SESSION_IDLE_MS` (idle HTTP sessions are closed after this many ms) |

A value equal to the server default is not written to the generated config, so the JSON stays short. The same mapping builds the stdio config, the IDE config files and the managed HTTP server.

---

## 💬 AI Prompt Examples

Copy any prompt and paste into your AI assistant chat. The AI will automatically call the appropriate Maximo MCP tools.

### Data Queries

```
Show me the 10 most recent open work orders for the BEDFORD site, 
sorted by report date. Include WO number, description, status, priority 
and asset number.
```

```
What fields are available on the MXASSET object structure? 
Look specifically for fields related to location, site, and status.
```

```
List all Maximo Object Structures that contain the word "PERSON" or "LABOR".
```

### CRUD Operations

```
Create a new corrective maintenance work order in site BEDFORD with 
description "Emergency pump inspection at Station 4", work type CM, 
priority 1, and status WAPPR.
```

```
Update work order 1025: set priority to 1 and assign lead to MJONES.
```

```
Approve work order 1025 using the changeStatus action with 
status APPR and memo "Approved via AI assistant".
```

### Carbon Design App Generation

```
Using the Maximo MCP tools:
1. Call get_schema_details for MXWO (focus on wonum, description, status, 
   siteid, wopriority, reportdate, assetnum, location, worktype)
2. Query the 20 most recent priority-1 work orders
3. Generate a self-contained Carbon Design System HTML dashboard with:
   - IBM-blue header bar and "Work Order Dashboard" title
   - Status filter pills (WAPPR, APPR, INPRG, WMATL, COMP)
   - Sortable data table with colour-coded status pills
   - Row click to expand full record detail
4. Save as workorders-dashboard.html in the workspace
```

```
Query the last 15 Service Requests from MXSR. Build a Carbon HTML page 
with status filter pills, a search bar, and a card grid where each card 
shows the SR number, description, status pill, reported-by, and date. 
Clicking a card opens a slide-out detail panel. Save as sr-tracker.html.
```

```
Get 25 active assets from MXASSET (status=OPERATING). Build a Carbon 
tile grid with site filter dropdown, text search, and a modal that shows 
the full asset record on tile click. Include a CSV export button. 
Save as asset-explorer.html.
```

### Iterative Refinement

```
Step 1: "Get me work orders for BEDFORD site."
Step 2: "Sort by newest first and show only WAPPR and APPR."
Step 3: "Add the assigned-to field and a priority column."
Step 4: "Render this as a Carbon table with colour-coded status pills 
         and save as wo-report.html."
```

---

## ⚡ Live Seed & Scaffold App Generator

The **Seed & Scaffold** panel generates a complete Carbon Design HTML application seeded with live data from your Maximo instance.

**Open it:** Command Palette → `Maximo: Open Live Seed & Scaffold UI Panel`

### How it works

| Step | What you do | What happens |
| :--- | :--- | :--- |
| **1** | Choose an Object Structure | MXWO, MXASSET, MXSR, MXLABOR, MXINVENTORY, MXLOCATION, MXITEM, MXPO |
| **2** | Set an OSLC filter *(optional)* | e.g. `status="WAPPR" and siteid="BEDFORD"` |
| **3** | Select fields *(optional)* | e.g. `wonum,description,status,siteid,wopriority` |
| **4** | Choose record count and theme | 5–50 records · Carbon Dark / Light / IBM Blue |
| **5** | Click Generate | A `maximo-<os>-scaffold/index.html` is created in your workspace |

### Field preset quick-picks

| Object Structure | Suggested fields |
| :--- | :--- |
| MXWO | `wonum,description,status,siteid,wopriority,reportdate,assetnum,worktype` |
| MXASSET | `assetnum,description,siteid,location,status,installdate` |
| MXSR | `ticketid,description,status,reportedby,reportdate,siteid` |

### Where Clause examples

```
status="WAPPR"
status="APPR" and siteid="BEDFORD"
wopriority=1
status="INPRG" and siteid="DETROIT"
```

The generated app opens directly in any browser — no server, no build step. It includes:
- Carbon Design System data table with search, status filtering, and sortable columns
- Responsive layout with IBM Dark or Light theme
- All seeded data embedded as JSON in the HTML file

---

## 🔬 Diagnostics & Health Check

**Open it:** Command Palette → `Maximo: Open Diagnostics Dashboard Panel`

The diagnostics panel runs **8 checks** and shows the full result of each:

| Check | What it tests |
| :--- | :--- |
| Configuration: URL | Maximo URL is set and starts with `https://` |
| Configuration: API Key | API Key is configured (shows length + last 4 chars) |
| Configuration: SSL | SSL verification mode |
| **Node.js / npx** | `npx --version` — confirms MCP server can actually be spawned |
| **MCP Config File** | The correct IDE config file exists and contains `maximo-mcp-server` |
| API Endpoint `/whoami` | Live HTTP call with latency measurement |
| Object Structures `/os` | Live HTTP call with latency measurement |
| Domain Metadata `/os/mxdomain` | Live HTTP call with latency measurement |

The sidebar **Setup** tab also shows a compact version of all checks after you click **▶ Run Diagnostics**.

---

## 📋 All Commands

| Command | Description |
| :--- | :--- |
| `Maximo: Configure Connection Credentials` | Set Maximo URL and API Key |
| `Maximo: Test API Connection` | Quick ping of the Maximo REST API |
| `Maximo: Install & Register MCP Server with IDE` | Auto-detect IDE and write the correct config file |
| `Maximo: Start / Stop Streamable HTTP MCP Server & Web Desk` | Launch or stop the local HTTP MCP server on `127.0.0.1` |
| `Maximo: Open MCP Web Desk` | Open `/desk` (health, tools, logs & admin console) in your browser |
| `Maximo: Open Interactive Browser Client (tools, streaming, subscriptions)` | Open `/clients/browser`: call any tool from a form (with dry run), event stream, resource subscriptions, event polling and a 13-step read-only self-test |
| `Maximo: Open Live Dashboard (health, tools, records)` | Open `/clients/dashboard`: server version, uptime, Maximo connection, sessions, work orders by status and a live event feed |
| `Maximo: Run System Diagnostics & Health Check` | Run all 8 diagnostic checks |
| `Maximo: Open Diagnostics Dashboard Panel` | Full diagnostics webview with latency table |
| `Maximo: Configure MCP for VS Code / Copilot` | Write `.vscode/mcp.json` |
| `Maximo: Configure MCP for IBM Bob IDE` | Write `~/.bob/settings/mcp.json` |
| `Maximo: Configure MCP for Cursor AI` | Write `~/.cursor/mcp.json` |
| `Maximo: Configure MCP for Windsurf` | Write `~/.codeium/windsurf/mcp_config.json` |
| `Maximo: Configure MCP for Antigravity` | Write `~/.gemini/antigravity/mcp_config.json` |
| `Maximo: Configure MCP for Claude Desktop` | Write `claude_desktop_config.json` |
| `Maximo: Copy MCP Configuration JSON to Clipboard` | Raw `mcpServers` JSON block for any other tool |
| `Maximo: Open CRUD / Write Operations Panel` | Visual panel for create / update / actions |
| `Maximo: Open Live Seed & Scaffold UI Panel` | Carbon app generator from live data |
| `Maximo: Open AI Chat Prompt Examples Guide` | 10 ready-to-use AI prompts |
| `Maximo: Open Architecture (Entity Roles & Mappings)` | Maximo data model reference |
| `Maximo: Open GitHub Repository` | Source code and issue tracker |
| `Maximo: Open Official IBM REST / OSLC API Specs` | IBM documentation |

---

## 📦 Requirements

| Requirement | Detail |
| :--- | :--- |
| **VS Code** | 1.101.0+ (or compatible fork: Cursor, IBM Bob, Windsurf, Antigravity) |
| **IBM Maximo** | 7.6.1+ or Maximo Application Suite (MAS) 8.x / 9.x |
| **Maximo API Key** | Obtain from your Maximo user profile settings |
| **Node.js** | 22.0.0+ — required to spawn the MCP server via `npx` |
| **npx** | Bundled with Node.js — run `npx --version` to verify |

### Verifying Node.js

```bash
node --version   # must be v22.0.0 or higher
npx --version    # must print a version number
```

If `npx` is not found when VS Code / your IDE launches the MCP server, open your IDE **from a terminal** (`code .` / `cursor .`) so it inherits the shell PATH.

---

## 🔄 Changelog

### v1.4.0 — 2026-12-30
- Added **Open Interactive Browser Client** and **Open Live Dashboard** commands (sidebar *Quick Actions* and the Setup panel) for the new `/clients/browser` and `/clients/dashboard` pages of the server
- Added `enabledGroups`, `logLevel`, `uiAuth` and `sessionIdleMs` settings; one shared environment mapping (`src/serverEnv.ts`) now builds the stdio config, the IDE config files and the managed HTTP server
- Added real tests (`npm test`) and fixed the `test` script, which pointed to a file that did not exist; Node.js requirement is now 22+ (18 and 20 are end of life)
- Aligned with `maximo-mcp-server@1.4.0` (38 tools across 9 groups: 4 lookup/count helpers, `describe_server`, `search_tools`, `get_schema`, and 22 admin tools)
- Added Streamable HTTP transport & Web Desk manager (`maximoMcp.toggleHttpServer`, `maximoMcp.openWebDesk`) with status bar indicator and Output channel logs
- Added `transport`, `httpPort`, `httpUrl`, `serverPath` (local node override), `toolProfile`, `authMode`, `timeoutMs`, `mcpApiKey`, `adminUsername`, `adminPassword`, `mcpUsername`, `mcpPassword`, and `stateFile` settings
- Updated `EndpointPanel` (**Count Only**, **Lookup Domain**) and `CrudPanel` (**Check User / Insert Site**) with v1.4.0 helper actions
- Fixed `createRecord` removing `'x-method-override': 'BULK'` on single-record POST and added configurable `AbortSignal.timeout`
- Added Windsurf config detection, VS Code `"servers"` key support, and Windsurf button in Setup panel
- Hardened local CORS proxy (`127.0.0.1` loopback bind + `sslVerify`), added HTML escaping in `SetupPanel`, fixed ESLint v8 invocation, and cleaned up `.vscodeignore`

### v1.2.1 — 2026-09-16
- Version realigned with `maximo-mcp-server` and `maximo-api-explorer`

### v0.19.0 — 2025
- Version bump packaging all fixes from v0.14–v0.18

### v0.18.0
- **Fix (Antigravity):** `Install & Register MCP Server` and `Configure MCP for Antigravity` now both write to `~/.gemini/antigravity-ide/mcp_config.json` — the file Antigravity actually reads. Previous versions wrote to a per-server subfolder that Antigravity ignores.
- **Fix (Antigravity):** Sidebar MCP status dot now correctly detects the `maximo-mcp-server` entry in `mcp_config.json` — previously always showed "Not registered" in Antigravity.

### v0.17.0
- **Improved:** Seed & Scaffold panel — added "How it works" step cards, field preset pills, extra OS tiles (MXITEM, MXPO), output info box, and GitHub docs link
- **Removed:** "Send to Chat" button from the Examples panel — unreliable in Bob IDE; replaced with single "Copy Prompt" action

### v0.16.0
- **New:** Windsurf support — writes `~/.codeium/windsurf/mcp_config.json`
- **Fix (Antigravity):** Config generator now uses correct `mcp_config.json` path and `mcpServers` format
- **Improved:** Side panel tree — replaced empty "Discovered MCP Tools" with static 9-tool list, added Quick Actions section with CRUD panel and diagnostics links, added AI Prompt Examples as clickable tree items

### v0.15.0
- **Fix:** MCP status dot in sidebar now reads the correct IDE config file on load — shows "Registered ✔" immediately if already installed
- **Improved:** Diagnostics sidebar — all checks now render dynamically with full message text and latency badges
- **New diagnostic checks:** Node.js/npx availability and MCP config file presence

### v0.14.0
- **Fix:** `Install & Register MCP Server` now correctly writes `.vscode/mcp.json` for VS Code/Copilot (previously routed to Antigravity path)
- **Fix:** npx availability check now throws a clear error instead of silently continuing

### v0.13.0 and earlier
- Initial release with multi-IDE MCP provider, CRUD panel, Live Seed & Scaffold, and AI prompt examples

---

## 🧪 Development & Tests

```bash
cd vscode-extension
npm install
npm run compile   # tsc -> out/
npm run lint
npm test           # compile + lint, then node --test test/*.test.js
```

The tests need no VS Code. They check the settings-to-environment mapping, that `package.json` and the source agree (every command registered and contributed, every setting mapped, version equal to the server's), tool discovery against the server in this repository (15 tools by default, 38 with `toolProfile: "all"`), and the managed HTTP server including `/clients/browser` and `/clients/dashboard`. They use a throwaway port and a dummy Maximo URL, so they never reach a real instance.

---

## 📄 License

Licensed under the **[Apache License 2.0](https://github.com/markusvankempen/maximo-mcp-server/blob/main/LICENSE)**.

Created by [Markus van Kempen](https://github.com/markusvankempen) · [GitHub Repository](https://github.com/markusvankempen/maximo-mcp-server) · [Report an Issue](https://github.com/markusvankempen/maximo-mcp-server/issues)
