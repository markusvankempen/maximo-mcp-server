<div align="center">

# 🏭 Maximo MCP Server

### AI-Powered Development for IBM Maximo

[![Node.js](https://img.shields.io/badge/Node.js-22+-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![MCP](https://img.shields.io/badge/MCP-Protocol-5A29E4?style=for-the-badge)](https://modelcontextprotocol.io/)
[![Maximo](https://img.shields.io/badge/IBM-Maximo-052FAD?style=for-the-badge&logo=ibm&logoColor=white)](https://www.ibm.com/products/maximo)
[![License](https://img.shields.io/badge/License-Apache%202.0-green?style=for-the-badge)](LICENSE)
[![Version](https://img.shields.io/badge/Version-v1.4.0-blue?style=for-the-badge)](https://www.npmjs.com/package/maximo-mcp-server)

*Transform your Maximo development workflow with AI-driven schema discovery, live data querying, intelligent code generation, and full write-back capabilities.*

**Author:** Markus van Kempen  
**Email:** mvankempen@ca.ibm.com | markus.van.kempen@gmail.com  
**Date:** 16 September 2026

[Getting Started](#-quick-start) • [Documentation](#-documentation) • [Live Demo](#-live-demo) • [Use Cases](#-use-cases)

</div>

> **📚 Official Documentation & Issue Tracker:** This public repository hosts the documentation, setup guides, configuration templates, changelogs, and issue tracker for **IBM Maximo MCP Server** (`npx maximo-mcp-server` on [npm](https://www.npmjs.com/package/maximo-mcp-server)) and its **VS Code Extensions** ([IBM Maximo MCP for AI](extensions/maximo-mcp/README.md) · [Maximo API Explorer](extensions/maximo-api-explorer/README.md)).

---

## 🎯 What is This?

The **Maximo MCP Server** is a [Model Context Protocol](https://modelcontextprotocol.io/) server that connects AI assistants (like Antigravity, Cursor, or VS Code Copilot) directly to your IBM Maximo environment. Instead of manually copying API documentation, the AI can:

| Capability | Description |
|------------|-------------|
| 🔍 **Discover APIs** | Find available Object Structures (MXWO, MXASSET, etc.) |
| 📋 **Inspect Schemas** | Get exact field names, types, and descriptions |
| 📊 **Query Live Data** | Execute OSLC REST queries and see real results |
| 🎨 **Generate UI** | Create Carbon Design System tables and dashboards |
| ✅ **Validate Instantly** | Test queries before generating final code |
| ✏️ **Create Records** | Create Work Orders, Assets, Service Requests via AI |
| 🔄 **Update Records** | Partially update any Maximo record by ID |
| ⚡ **Run Actions** | Trigger Maximo business workflows (status changes, approvals) |

---

## 📚 Documentation

### Core Guides

| Document | Description |
|----------|-------------|
| 📖 [**Maximo MCP Server Guide**](docs/Maximo_MCP_Server_Guide.md) | Complete setup, configuration, and tool reference |
| 🔌 [**Maximo API Interaction Guide**](docs/Maximo_API_Interaction_Guide.md) | OSLC query syntax, code generation patterns, troubleshooting |
| 🎬 [**Asset Manager Case Study**](docs/Asset_Manager_App_Case_Study.md) | Step-by-step walkthrough of building a complete app |
| 🧩 [**Maximo API Explorer Guide**](docs/Maximo_API_Explorer_Guide.md) | VS Code extension: install, connect, explore, generate apps |

### French Translations

| Document | Description |
|----------|-------------|
| 📖 [Guide du Serveur MCP Maximo](docs/Maximo_MCP_Server_Guide_FR.md) | Version française du guide complet |
| 🔌 [Guide d'Interaction API Maximo](docs/Maximo_API_Interaction_Guide_FR.md) | Version française du guide API |

### Word Documents

All guides are also available in `.docx` format in the `docs/` folder for offline reading and sharing.

---

## ⚡ Quick Start

### Prerequisites

- **Node.js** v22 or higher (Node 18 and 20 are end of life)
- **Maximo API Key** with read access
- AI IDE with MCP support (Antigravity, Cursor, VS Code + Continue)

### Installation

**Method 1: Run directly with npx (Recommended)**

```bash
npx maximo-mcp-server
```

**Method 2: Clone from Source**

```bash
# Clone the repository
git clone https://github.com/markusvankempen/maximo-mcp-server.git
cd maximo-mcp-server

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your Maximo credentials
```

### Environment Configuration

Edit the `.env` file with your Maximo credentials:

```bash
# .env (never commit this file!)
MAXIMO_URL=https://your-maximo-host.com/maximo/api
MAXIMO_HOST=https://your-maximo-host.com
MAXIMO_API_KEY=your-api-key-here
MAXIMO_OPENAPI_PATH=./maximo_openapi.json
PORT=3002
```

### Download the OpenAPI Schema (Recommended)

The OpenAPI schema file enables offline schema lookups for faster AI responses:

```bash
# Download from your Maximo instance
curl -X GET "https://your-maximo-host.com/maximo/oslc/oas/api" \
     -H "apikey:your-api-key-here" \
     -o maximo_openapi.json
```

Alternatively, download via Swagger UI at: `https://your-host/maximo/oslc/oas/api.html` (Click "Explore" or "Download")

**Method 3: Direct Browser Download (Manual)**

If `curl` fails (e.g., due to SSL/network errors), you can manually download the file:

1. Open this URL in your browser:
   `https://[YOUR_MAXIMO_HOST]/maximo/oslc/oas/api`
   *(Replace `[YOUR_MAXIMO_HOST]` with your actual server address)*

2. You may be prompted to log in to Maximo.

3. Once the JSON loads, right-click the page and select **"Save Page As..."**.

4. Save the file as `maximo_openapi.json` in your project root folder.

> **Note**: This file is ~12MB and contains all Object Structure definitions for your Maximo instance.

### IDE Configuration

#### VS Code with GitHub Copilot (Recommended)

**Option 1: Install from the MCP Server Gallery**

1. Enable `chat.mcp.gallery.enabled` in VS Code settings
2. Open the Extensions view (`⇧⌘X`)
3. Type `@mcp maximo` in the search field
4. Click **Install** to add the Maximo MCP server

**Option 2: Add manually via `mcp.json`**

1. Open the Command Palette (`⇧⌘P`) → **MCP: Open Workspace Folder Configuration**
2. Add the following configuration:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "maximo-url",
      "description": "Maximo REST API Base URL (e.g., https://your-host/maximo/api)"
    },
    {
      "type": "promptString",
      "id": "maximo-api-key",
      "description": "Maximo API Key",
      "password": true
    },
    {
      "type": "promptString",
      "id": "maximo-host",
      "description": "Maximo Host URL (e.g., https://your-host)"
    }
  ],
  "servers": {
    "maximo-mcp-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "maximo-mcp-server"],
      "env": {
        "MAXIMO_URL": "${input:maximo-url}",
        "MAXIMO_API_KEY": "${input:maximo-api-key}",
        "MAXIMO_HOST": "${input:maximo-host}"
      }
    }
  }
}
```

3. VS Code will prompt you for your Maximo credentials when the server starts.

> 💡 **Tip:** This project includes a `.vscode/mcp.json` file. If you clone the repo, VS Code will auto-detect the MCP server configuration.

#### Google Antigravity (Manual Setup Required)

> ⚠️ **Note:** The Antigravity MCP Store is curated and does not auto-discover servers from the registry. You must add this server manually.

1. Open Antigravity
2. Click "**...**" dropdown at the top of the Agent panel
3. Select "**MCP Servers**" → "**Manage MCP Servers**" → "**View raw config**"
4. Add to your `mcp_config.json`:

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server"],
      "env": {
        "MAXIMO_URL": "https://your-maximo-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key-here",
        "MAXIMO_HOST": "https://your-maximo-host"
      }
    }
  }
}
```

5. Save and click **Refresh**

#### Cursor / Claude Desktop

```bash
# Copy the template
cp config/mcp_config.json.example ~/.cursor/mcp.json
# Or for Claude Desktop:
cp config/mcp_config.json.example ~/Library/Application\ Support/Claude/claude_desktop_config.json
```

Edit with your Maximo credentials:

```json
{
  "mcpServers": {
    "maximo-mcp-server": {
      "command": "npx",
      "args": ["-y", "maximo-mcp-server"],
      "env": {
        "MAXIMO_URL": "https://your-maximo-host/maximo/api",
        "MAXIMO_API_KEY": "your-api-key-here"
      }
    }
  }
}
```

### Verify Connection

In your AI IDE, ask:
> "Is the Maximo MCP server connected?"

The AI will call `get_instance_details` and confirm connectivity.

---

## 🎬 Live Demo

### Asset Manager Application

We built a complete **Maximo Asset Manager** web application using only natural language prompts and the MCP server.

<div align="center">

![Asset Manager Dashboard](images/assets_loaded.png)

*50 assets loaded with real-time filtering and search*

</div>

#### Demo Features

| Feature | Screenshot |
|---------|------------|
| **Full Dashboard** | 50 assets, 4 stat cards, 3 sites |
| **Search Filter** | ![Pump Search](images/pump_search_results.png) |
| **Site Filter** | ![LAREDO Filter](images/laredo_filtered.png) |

#### 🎥 Screen Recording

A complete video demonstration is available: [`assets_demo_recording.webp`](images/assets_demo_recording.webp)

#### Try It Yourself

```bash
# Start the local proxy server
node server.js

# Open in browser
open http://localhost:3002/demos/assets.html
```

---

## 🛠 Available MCP Tools

The server has **38 tools**: the original **9 Maximo tools** (6 read, 3 write/CRUD), **4 read-only helper tools** (`get_domain_values`, `get_current_user`, `count_records`, `count_by_field`), **3 open discovery tools** (`describe_server`, `search_tools`, `get_schema`) and **22 admin tools**. By default (`developer` profile) the AI sees the 9 Maximo tools, the 4 helpers, `describe_server` and `search_tools` (15 tools). `get_schema` stays callable but is not listed (use the `all` profile, `groups/get` or the `schema://tools` resource to see it), to keep the first turn small. Every tool has a `title` and all four annotation hints; `update_record`, `run_action` and `import_settings` are marked destructive so hosts ask for confirmation. Admin tools are hidden until an admin switches to the `all` profile, but they are always protected by an admin credential (see [Admin Tools](#-admin-tools)).

![MCP Tools UI](images/mcp_tools_ui.png)

### Read Tools

| Tool Name | Description |
| :--- | :--- |
| `list_object_structures` | List available Maximo Object Structures (APIs) |
| `get_schema_details` | Get field definitions for an Object Structure. `includeChildren: true` also lists child collections such as `worklog`, `wostatus`, `doclinks` (Maximo 9.2+) |
| `query_maximo` | Execute OSLC REST queries. Returns JSON by default; `pageNumber`, `savedQuery` and `searchTerms` page, reuse saved queries and search full text. Every record carries a `resourceId` |
| `render_carbon_table` | Generate Carbon Design HTML tables (an interactive view in hosts that support MCP Apps) |
| `render_carbon_details` | Generate detail view for a record (same) |
| `get_instance_details` | Check server connectivity |

### Helper Tools (read-only)

| Tool Name | Description |
| :--- | :--- |
| `get_domain_values` | Valid values of a Maximo domain (`WOSTATUS`, `SRSTATUS`, `WORKTYPE`, …); synonym domains include the internal `maxvalue` |
| `get_current_user` | Who the API key acts as, with default organization, default site and insert site |
| `count_records` | Number of records matching a where clause, without fetching them (`collectioncount`) |
| `count_by_field` | One count per value of a field, for example work orders per status (at most 25 values, 5 requests at a time; a `where` with `or` is refused because Maximo OSLC has no parentheses) |

They live in the `lookup` and `analytics` groups, need only the `read` scope and can be locked or gated like the other Maximo tools. Code in `lib/maximo-lookup.js`.

### Write Tools (CRUD)

> ⚠️ **Write tools modify live data.** Use a read-only API key for exploration; only enable write access for known workflows.

| Tool Name | Description |
| :--- | :--- |
| `create_record` | Create a new record in any Maximo Object Structure |
| `update_record` | Partially update fields on an existing record by its `resourceId` |
| `run_action` | Execute Maximo business actions (status changes, approvals) |

`create_record` also accepts an optional `idempotency_key` (8–128 characters). Repeating a call with the same key and arguments returns the first result instead of creating a duplicate (valid 24 hours).

**Record IDs.** Maximo's `/os/{name}/{id}` endpoints expect the OSLC resource ID from the record's `href` (for example `_QkVERk9SRC8xMDAx`), not the work order or asset number. `query_maximo` returns it as `resourceId` on every record; pass it as `recordId` to `update_record` and `run_action`. The full `href` is accepted too.

**Optimistic locking.** `update_record` and `run_action` take an optional `rowstamp` (select it in `query_maximo`). It is sent as `If-Match`, so Maximo refuses the change if the record was modified since it was read.

**Dry run.** `create_record`, `update_record` and `run_action` accept `dryRun: true`. Nothing is sent to Maximo: the result shows the method, endpoint, headers (never the API key) and payload, plus warnings from the validator (missing `siteid`, unknown field names). A dry run publishes no events and does not use the idempotency key.

### Results and errors

Every tool result keeps its original text and now also carries `structuredContent` with a `next` hint. Failures set `isError`, a `failure_code` (`auth_required`, `permission_denied`, `policy_blocked`, `resource_not_found`, `conflict`, `invalid_input`, `dependency_missing`, `retryable_transient_error`) and `_meta["io.modelcontextprotocol/toolFailure"]`. Invalid arguments are rejected before any request reaches Maximo, with example arguments and a did-you-mean hint.

### Server Info & Tool Discovery (Always Available)

These three read-only tools live in the `server` group, are **open to every caller without credentials** (even when `MCP_AUTH_MODE=all`), and **cannot be disabled, locked, or re-scoped**. `describe_server` and `search_tools` are always advertised in `tools/list` across every profile (`core`, `developer`, `all`), `MCP_ENABLED_GROUPS` filter, and `io.modelcontextprotocol/groups` session.

| Tool | Description |
| :--- | :--- |
| `describe_server` | Version, active profile, auth mode, tool counts, and Maximo connection status (always advertised) |
| `search_tools` | Find tools by topic or exact name and load schemas on demand; discovery only (always advertised — see below) |
| `get_schema` | Full definition of any tool, including hidden ones; without arguments lists tools by group (always callable; listed in `all` profile or when `server` group is enabled) |

### Tool search (`search_tools`)

`search_tools` lets a client find tools on demand instead of loading every schema up front. It is **discovery only**: it never runs a tool, so the client still calls what it finds with a normal `tools/call` and the host keeps its per-tool schemas, annotations and approvals. It is open to every caller and cannot be disabled. Discovery is not access control: each result reports `group`, `required_scope` and `available` (false when an admin disabled the tool), and authorization is enforced when the tool runs.

| Argument | Description |
| :--- | :--- |
| `query` | Required, 1–500 characters: keywords (`list open work orders`, `server settings`), an exact tool name, or a regex when `mode` is `regex` |
| `mode` | `bm25` (default, keyword ranking) or `regex` (case-insensitive) |
| `limit` | 1–100, default 10: tools in the shortlist |
| `schema_limit` | 0–20, default 3: only the top N results carry `description`, `inputSchema` and `annotations`; the rest return `name`, `score`, `group`, `purpose`, `not_for`, `required_scope`, `available`. An exact tool name always loads its full schema |

Ranking is BM25F over six fields (name, purpose, server-side keywords, group, argument names and descriptions, description) with per-field length normalisation, light stemming (`tickets`/`ticket`, `closing`/`close`), an exact-name boost and a name-token boost. The server-side keywords (for example "WO", "equipment", "approve") are searched but never returned. Regex mode rejects patterns over 200 characters, lookarounds, back-references and quantified groups, and stops after 250 ms. A query that matches nothing, `*`, or one made only of stop words returns `tools: []` plus a `groups` overview. Every call is logged server-side (info level) with the query, the returned tools and the top 10 scores. No dependencies; the code is in `lib/search-engine.js`, `lib/search-tools.js` and `lib/search-meta.js`.

---

## 🛡 Admin Tools

Everything an administrator can change is also an MCP tool (**22 tools** across `admin-settings` and `admin-security`), so an AI can operate the server without a UI. Every admin tool requires an **admin credential**, even when `MCP_AUTH_MODE=off`, and is hidden from `tools/list` until an admin switches to the `all` profile or enables the admin groups.

| Tool | Description |
| :--- | :--- |
| `get_settings` / `update_settings` | Read, or change several settings at once (all validated before any is applied) |
| `list_users` / `create_user` / `update_user` / `delete_user` | Manage users (scrypt password hashes, minimum 8 characters) |
| `list_api_keys` / `issue_api_key` / `revoke_api_key` | Manage API keys (`mcpk_…`; secret shown once, only the sha256 hash is stored, default expiry 90 days) |
| `set_auth_mode` | `off`, `write` (write tools need credentials) or `all` |
| `get_tool_controls` / `set_tool_gate` / `set_tool_lock` / `set_tool_scope` | Disable a tool (Maximo or admin), make a Maximo tool admin-only, or change the scope it requires. `describe_server`, `search_tools`, `get_schema` and `set_tool_gate` are always on, and the desk ignores gates, so an admin can never be locked out |
| `set_tool_profile` | `core`, `developer` (default) or `all`; the client is told the tool list changed |
| `set_rate_limit` / `set_audit_mode` / `set_log_level` | Rate limit per caller, audit recording, stderr log level |
| `get_logs` | `audit`, `trace`, `errors` or `counters` (secrets masked before storage) |
| `get_events` | Event history with a cursor: `record.created/updated/action` and admin events (`settings.*`, `user.*`, `key.*`) |
| `export_settings` / `import_settings` | Back up and restore settings as JSON (never users, keys or passwords; an import is validated completely before it is applied) |

**Scopes:** `read`, `write`, `pii`, `admin`. `admin` implies everything, `write` implies `read`.

**The `pii` scope** is not applied to any tool by default, and the server does not mask fields. It is a scope an administrator assigns to a tool that can return personal data, for example `set_tool_scope` with `tool: "query_maximo"` and `scope: "pii"`. From then on, with auth mode `write` or `all`, only credentials that have `pii` (or `admin`) can call that tool; `read` and `write` keys get `permission_denied`. With auth mode `off` no scope is checked. For finer control use read-only Maximo API keys or Maximo's own security groups.

**Who is calling?** stdio has no per-request headers, so the caller is identified by the MCP client environment: `MCP_API_KEY`, or `MCP_USERNAME` + `MCP_PASSWORD`. The built-in admin comes from `ADMIN_USERNAME` (default `admin`) and `ADMIN_PASSWORD`. **There is no default password**: without `ADMIN_PASSWORD` nobody can use the admin tools.

```json
{
  "env": {
    "MAXIMO_URL": "https://your-host/maximo/api",
    "MAXIMO_API_KEY": "${env:MAXIMO_API_KEY}",
    "ADMIN_PASSWORD": "${env:MCP_ADMIN_PASSWORD}",
    "MCP_USERNAME": "admin",
    "MCP_PASSWORD": "${env:MCP_ADMIN_PASSWORD}",
    "MCP_STATE_FILE": "/home/you/.maximo-mcp/state.json"
  }
}
```

**Backward compatible:** the default auth mode is `off`, so existing setups behave as before. To protect write tools, set `MCP_AUTH_MODE=write` or call `set_auth_mode`, then give each client its own API key.

**Persistence:** settings, users and keys live in memory. Set `MCP_STATE_FILE` to keep them across restarts. The file is written with mode `0600` and contains only hashes. Logs and counters are always in memory.

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `MCP_AUTH_MODE` | `off` | `off`, `write` or `all` |
| `MCP_TOOL_PROFILE` | `developer` | `core`, `developer` or `all` |
| `MCP_ENABLED_GROUPS` | — | Comma list (`discovery,query,ui,lookup,analytics,write,server,admin-settings,admin-security`) that overrides the profile (`describe_server` and `search_tools` remain always advertised) |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | `admin` / unset | Built-in admin |
| `MCP_API_KEY` / `MCP_USERNAME` / `MCP_PASSWORD` | unset | Identity of the calling MCP client |
| `MCP_STATE_FILE` | unset | Persist admin state (hashes only) |
| `MCP_LOG_LEVEL` | `warn` | `debug`, `info`, `warn`, `error` |
| `MCP_TRANSPORT` | `stdio` | `stdio` or `http` |
| `MCP_UI_AUTH` | unset | `1` locks every desk page behind the admin sign-in |
| `HOST` / `PORT` | `127.0.0.1` / `8080` | HTTP bind address and port |
| `MAXIMO_TIMEOUT_MS` | `30000` | Timeout for each request to Maximo (minimum 1000) |
| `MCP_TRUST_PROXY` | unset | `1` trusts `X-Forwarded-Proto` from any proxy; otherwise it is trusted only from loopback |
| `MCP_SESSION_IDLE_MS` | `1800000` | HTTP sessions with no request and no open stream for this long are closed (minimum 1000) |
| `MCP_ALLOWED_HOSTS` | — | Extra `Host` header values accepted over HTTP, for example `mcp.example.com` |

### Resources, prompts, completions

Besides tools, the server offers:

| Kind | Items |
| :--- | :--- |
| Resources | `maximo://objectstructures`, `maximo://runtime`, `schema://tools`, skills `skill://maximo-query/SKILL.md`, `skill://maximo-write-safely/SKILL.md`, `skill://maximo-admin/SKILL.md` |
| Resource templates | `maximo://objectstructures/{name}`, `maximo://records/{os}`, `skill://{name}/SKILL.md` |
| Prompts | `query_work_orders`, `create_work_order`, `diagnose_asset` (arguments are checked against an allowlist) |
| Completions | prompt `status`, Object Structure names, skill names |
| Subscriptions | `resources/subscribe` on `maximo://records/{os}`; a successful `create_record`, `update_record` or `run_action` sends `notifications/resources/updated` |
| Events | after `logging/setLevel`, record events arrive as `notifications/message` (logger `maximo-events`). They carry identifiers only, never record data. Admin events are never pushed |

Resource reads go through the same call path as tools, so the auth mode applies to them too.

### MCP extensions (groups, skills, tasks, events)

Declared under `capabilities.extensions` and served over stdio and Streamable HTTP. They add methods on top of the standard ones; nothing replaces an existing tool.

| Extension | Methods | Notes |
| --- | --- | --- |
| `io.modelcontextprotocol/groups` | `groups/list`, `groups/get` | Nine groups (discovery, query, ui, lookup, analytics, write, server, admin-settings, admin-security). `groups/get` returns the group's instructions and full tool definitions, including tools hidden by the profile. A client that declares the extension (at initialize, or in `params._meta["io.modelcontextprotocol/clientCapabilities"]`) gets only `describe_server` and `search_tools` from `tools/list` and expands the rest on demand. Unknown group: `-32002`. |
| `io.modelcontextprotocol/skills` | `skills/list`, `skills/get` | The same skills as `skill://{name}/SKILL.md`. `skills/get` follows the auth mode. |
| `io.modelcontextprotocol/tasks` | `tasks/list`, `tasks/get`, `tasks/cancel`, `tasks/result`, `tasks/stream` | `tools/call` with `params.task` returns a task (read the outcome with `tasks/result`); with the extension declared it returns the normal result plus `task`. `tasks/stream` follows SEP-2694: the status events arrive as `notifications/tasks/event` (seq from 0, type `io.github.markusvankempen.maximo.task.status`) and the request then returns; resume with `after`; the result also repeats the events. Tasks belong to the credential that started them and live in memory only. Tool calls here finish within the request, so a task is already `completed` or `failed` when you get it. |
| `io.modelcontextprotocol/events` | `events/list`, `events/poll`, `events/stream`, `events/subscribe`, `events/unsubscribe` | Types `record.created`, `record.updated`, `record.action` (identifiers only, never record data) and the admin types `settings.changed`, `user.*`, `key.*`, `settings.imported` (admin credential, never pushed). Poll with `cursor: null` to start at "now", then pass back the returned cursor. |

**Webhooks** (`events/subscribe`, admin credential): `https` only (plain `http` only to `localhost`), no credentials in the URL, redirects are not followed, 5 s timeout, at most 5 subscriptions, and a hook that fails 5 times in a row is removed. The host is resolved and refused when it points at a private, link-local or metadata address, at subscribe time and again before every delivery. Payloads carry `eventId`, `name`, `timestamp` and identifiers only. Subscriptions are in memory and are lost on restart.

### Streamable HTTP transport

```bash
MCP_TRANSPORT=http PORT=8080 node maximo-mcp-server.js   # http://127.0.0.1:8080/mcp
```

| Rule | Behaviour |
| :--- | :--- |
| Binding | `127.0.0.1` by default. `HOST=0.0.0.0` or `::` is refused and replaced by loopback |
| DNS rebinding | `Host` must be on the allowlist (`MCP_ALLOWED_HOSTS` adds more); `Origin` must equal `Host` |
| Limits | 1 MB body, 200 sessions (idle ones are closed after `MCP_SESSION_IDLE_MS`, 30 minutes by default), generic error bodies |
| Identity | Per request: `Authorization: Bearer mcpk_…` or `X-API-Key`. `Basic` only over HTTPS (`X-Forwarded-Proto`) or direct loopback. The server's own `MCP_API_KEY` is **not** used as a caller identity over HTTP |
| Open routes | `/health`, `/icon.svg`, `/.well-known/mcp/server-card.json`, `/mcp/server-card`. The card lists schema, repository, icon, remote with supported protocol versions and the optional `Authorization` header, tool profile and desk links, but never tool names |
| Admin routes (JSON) | `/tools` (all tool definitions) and `/log?kind=audit\|trace\|errors\|counters` need an admin credential when called without a browser `Accept` header |

For anything beyond localhost put a TLS-terminating reverse proxy in front.

#### When `MAXIMO_URL` & `MAXIMO_API_KEY` are used (Local vs. Hosted)

| Mode / Feature | Needs `MAXIMO_URL` + `MAXIMO_API_KEY`? | Client uses instead |
| :--- | :---: | :--- |
| **Local `stdio` MCP server** | **Yes** (in client `env` or `.env`) | Optional `MCP_API_KEY` if `authMode` is `write`/`all` |
| **Local HTTP MCP server** (`127.0.0.1`) | **Yes** (on the server process) | `http://127.0.0.1:<port>/mcp` + optional `Authorization: Bearer mcpk_…` |
| **Hosted / Remote HTTP MCP server** | **No on the client** (set on the hosted server only) | Hosted `/mcp` URL + optional `Authorization: Bearer mcpk_…` |
| **VS Code direct REST panels** (*CRUD Panel, Endpoint Tester, Seed & Scaffold, CORS Proxy*) | **Yes** (call Maximo REST directly, outside MCP) | — |

### Web desk

With `MCP_TRANSPORT=http` the same port serves a browser desk (dark by default, with a Project / Light / Dark switch):

```bash
ADMIN_USERNAME=admin ADMIN_PASSWORD='choose-a-long-random-password' npm run start:http
# open http://127.0.0.1:8080/health
```

| Page | Content | Access |
| :--- | :--- | :--- |
| `/health` | Server status, Maximo connectivity check, tool and group counts, curl example (`?format=json` for JSON) | open |
| `/tools` | Group cards, the 38-tool catalog and a **Try** button that runs a tool | open to view, sign in to run |
| `/test` | Automated self-check (`?format=json`) and curl commands | open |
| `/help`, `/clients/` | Documentation, endpoints, configuration; client snippets for Bob, Claude Desktop, Cursor and VS Code | open |
| `/clients/browser` | **Browser client**: connect, call any tool from a form (with a dry-run switch), open the event stream, subscribe to `maximo://records/{object structure}`, poll events and run a 13-step read-only self-test | open to view; paste an API key if auth is on |
| `/clients/dashboard` | **Dashboard**: server version, uptime, Maximo connection, sessions and tool count, work orders by status and a live event feed; refreshes every 30 s and when a record event arrives | open to view; paste an API key if auth is on |
| `/log` | Counters, errors, trace and audit with export | admin sign-in |
| `/desk` | Settings (including a runtime *Lock the desk* switch), tool gates/locks/scopes with filter, users, API keys, events, settings and log export/import, *Samples* (generate traffic), *System* (process info, stop and restart) | admin sign-in |

A browser (`Accept: text/html`) gets HTML; `curl` and MCP clients keep getting the JSON described above.

| Rule | Behaviour |
| :--- | :--- |
| Sign-in | `ADMIN_USERNAME` / `ADMIN_PASSWORD` or any user with the `admin` scope. **No default credentials.** Failed sign-ins are audited; 5 failures lock the address and the user name for 60 s |
| Session | Cookie `mcp_admin`: random 256-bit id, `HttpOnly`, `SameSite=Strict`, 8 h, `Secure` behind HTTPS. Held in memory only and re-checked against the user store on every request |
| Forms | CSRF token on every change, plus the `Origin` guard. Every change runs the matching admin tool through the normal call path (authorization, validation, audit, events) |
| Browser hardening | Content-Security-Policy without inline script or style, `X-Frame-Options: DENY`, `nosniff`, no caching, all output HTML-escaped |
| `MCP_UI_AUTH=1` | Puts every desk page behind the sign-in. `/health?format=json`, the assets and `/mcp` stay open |
| API key secrets | Shown once after issuing, never stored in plain text |

> Not included: MQTT. Webhooks and resumable tasks are available (see the `events` and `tasks` extensions above). The VS Code extension opens the desk, the Browser client and the Dashboard from its sidebar (see [`vscode-extension/`](extensions/maximo-mcp/README.md)).

**Interactive clients.** The two client pages are plain pages served by the server itself: no build step, no external scripts, and no inline script (the Content-Security-Policy stays strict). Their scripts come from `/assets/clients/mcp-client.js`, `browser.js` and `dashboard.js`, an allowlist of exactly those three files. `mcp-client.js` is a small Streamable HTTP client (handshake, session header, JSON and event-stream replies, notifications). Code in `lib/clients/` and `lib/desk-clients.js`. The pages read their scripts at server start, so restart the server after editing them.

**Stopping.** On `SIGTERM` or `SIGINT` (Docker, Kubernetes, OpenShift) the server closes its sessions and sockets and exits with code 0; after 10 seconds, or on a second signal, it exits at once.

### MCP Apps (Carbon view)

`render_carbon_table` and `render_carbon_details` link to the view `ui://maximo/carbon-view` (`_meta.ui.resourceUri`, MIME type `text/html;profile=mcp-app`). A host that supports MCP Apps (SEP-1865) shows the result as a sortable, filterable table or a detail view instead of a block of HTML. The view is self-contained (no external scripts or styles) and builds its DOM with `textContent`, so Maximo field values are never interpreted as HTML. Other hosts keep getting the HTML text in `content`, and `structuredContent` now carries the data (`view`, `columns`, `records`). Code in `lib/carbon-app.js`.

### Container (Kubernetes, OpenShift, Podman)

[`Containerfile`](Containerfile) builds a small non-root image on Red Hat's `ubi9/nodejs-22-minimal` (pulling it needs `podman login registry.redhat.io`). It runs `MCP_TRANSPORT=http` on port 8080 as user 1001, works with the OpenShift `restricted` security context and has a `HEALTHCHECK` on `/health?format=json`.

```bash
podman build -t maximo-mcp-server -f Containerfile .
```

The server never binds to `0.0.0.0`. Set `HOST` to the container's own address and list the names clients use in `MCP_ALLOWED_HOSTS`. In Kubernetes take the pod IP from the downward API and keep the Maximo key in a Secret:

```yaml
env:
  - name: HOST
    valueFrom: { fieldRef: { fieldPath: status.podIP } }
  - name: MCP_ALLOWED_HOSTS
    value: maximo-mcp.my-namespace.svc:8080
  - name: MAXIMO_URL
    value: https://your-host/maximo/api
  - name: MAXIMO_API_KEY
    valueFrom: { secretKeyRef: { name: maximo-mcp, key: api-key } }
readinessProbe:
  httpGet: { path: /health?format=json, port: 8080 }
```

Put a TLS-terminating route or ingress in front (see above).

### Tests

```bash
npm test   # Jest; starts the real server (stdio and HTTP) against a fake Maximo (tests/lib/fixture.js); never talks to a real instance
npm run lint
cd vscode-extension && npm test   # extension: env mapping, package.json/source consistency, tool discovery, managed HTTP server and client pages
```

GitHub Actions ([`ci.yml`](.github/workflows/ci.yml)) runs lint, tests and `npm audit` on Node 22 and 24 for every push to `main` and every pull request. Node 18 and 20 are end of life and are not tested.

---

## 💡 Use Cases

### 1. Generate API Calls
> "Get me the last 10 approved work orders from BEDFORD site"

The AI calls `get_schema_details(MXWO)`, understands the fields, and generates:

```http
GET /maximo/api/os/mxwo
    ?oslc.where=status="APPR" and siteid="BEDFORD"
    &oslc.select=wonum,description,status,reportdate
    &oslc.orderBy=-reportdate
    &oslc.pageSize=10
    &lean=1
```

### 2. Generate Python Scripts
> "Write a Python script to export all Priority 1 work orders to CSV"

```python
import requests
import csv

response = requests.get(
    "https://your-host/maximo/api/os/mxwo",
    params={"oslc.where": "wopriority=1", "lean": 1},
    headers={"apikey": "YOUR_KEY"}
)

with open("priority1_workorders.csv", "w") as f:
    writer = csv.DictWriter(f, fieldnames=["wonum", "description"])
    writer.writeheader()
    writer.writerows(response.json()["member"])
```

### 3. Generate SQL Queries
> "Write SQL to find overdue work orders"

```sql
SELECT wonum, description, status, targcompdate
FROM workorder
WHERE status NOT IN ('COMP', 'CLOSE', 'CAN')
  AND targcompdate < CURRENT_DATE;
```

### 4. Build Complete Applications
> "Create an HTML dashboard to display assets"

**Result:** A complete web application with:
- Dark theme with glassmorphism
- Search and filter functionality
- Interactive detail panels
- Pre-loaded data from Maximo

See the [Asset Manager Case Study](docs/Asset_Manager_App_Case_Study.md) for the full walkthrough.

### 5. Create & Update Records (CRUD)
> "Create a corrective maintenance work order for the BEDFORD site, priority 1, description 'Pump failure inspection'."

The AI calls `get_schema_details(MXWO)` to confirm field names, then `create_record`:

```http
POST /maximo/api/os/MXWO?lean=1
apikey: YOUR_KEY
Content-Type: application/json

{ "description": "Pump failure inspection", "siteid": "BEDFORD", "worktype": "CM", "wopriority": 1 }
```

> "Now approve work order 1025 with memo 'Reviewed and approved'."

```http
POST /maximo/api/os/MXWO/1025?action=changeStatus&lean=1
apikey: YOUR_KEY
Content-Type: application/json

{ "status": "APPR", "memo": "Reviewed and approved" }
```

See the full guide: [**Maximo MCP Server Guide — CRUD Workflows**](docs/Maximo_MCP_Server_Guide.md#65-crud-workflows-write-back-to-maximo)

---

## 🧩 VS Code Extensions

This project includes two VS Code extensions for interactive Maximo API development — **no AI agent required**.

### Maximo API Explorer

A full-featured VS Code extension for discovering, testing, and generating code for Maximo REST APIs.

![Maximo API Explorer — Sidebar](images/api-explorer-sidebar.png)

*Connected to a live Maximo instance showing Object Structures (MXWO, MXSR, MXASSET, etc.) and API Endpoints.*

| Feature | Description |
|---------|-------------|
| **Sidebar Tree View** | Browse all Object Structures (MXWO, MXASSET, MXSR, etc.) with attributes, types, and relationships |
| **Interactive API Tester** | Build OSLC queries visually, send raw requests, inspect schemas — all in a WebView panel |
| **Code Snippet Generator** | Generate ready-to-use API calls in cURL, Python, JavaScript, TypeScript, and Java |
| **Carbon App Generator** | Scaffold complete Work Order Browser and Asset Manager web apps with one click |
| **Export for AI Agents** | Export schemas and docs to `.maximo/` for use with Copilot, Cursor, or any AI assistant |

![Maximo API Explorer — API Tester](images/api-explorer-tester.png)

*OSLC Query Builder with live JSON response (200 OK, 20 records from MXWO).*

#### Quick Start

```bash
cd maximo-api-explorer
npm install && npm run compile
# Press F5 in VS Code to launch the Extension Development Host
```

See the full guide: [**Maximo API Explorer Guide**](docs/Maximo_API_Explorer_Guide.md)

### Maximo Cursor Explorer

A fork of the API Explorer optimized for [Cursor](https://cursor.com)'s AI features:

| Feature | Description |
|---------|-------------|
| **.cursorrules Generator** | Auto-generate rules giving Cursor AI deep Maximo API knowledge |
| **AI Context Export** | Export schemas to `.cursor/context/` for use with `@file` references |
| **Prompt Templates** | Pre-built prompts for OSLC queries, CRUD services, dashboards, and more |
| **All Standard Features** | Everything from the API Explorer, plus a dedicated Cursor AI tab |

```bash
cd maximo-cursor-extension
npm install && npm run compile
# Press F5 in VS Code to launch
```

---

## 📁 Project Structure

```
Maximo-MCP/
├── maximo-mcp-server.js       # 🔌 MCP Server implementation (Maximo tools)
├── lib/                       # 🛡 Call path, security, admin tools, profiles, state
│   └── clients/               #    Browser client, Dashboard and the MCP client they share
├── tests/                     # 🧪 Fake Maximo fixture + protocol, ops, desk and client tests
├── vscode-extension/          # 🧩 "IBM Maximo MCP" VS Code extension (setup, config for 6 IDEs, Web Desk links)
├── Containerfile              # 🐳 Non-root image for Kubernetes / OpenShift
├── server.js                  # 🌐 Local proxy server for CORS
├── package.json               # 📦 Dependencies & scripts
├── README.md                  # This file
├── .env.example               # Environment template
│
├── docs/                      # 📚 Documentation
│   ├── Maximo_MCP_Server_Guide.md         # Complete MCP guide
│   ├── Maximo_API_Interaction_Guide.md    # API interaction patterns
│   ├── Asset_Manager_App_Case_Study.md    # Build walkthrough
│   ├── Maximo_API_Explorer_Guide.md       # VS Code extension guide
│   ├── Maximo_MCP_Server_Guide_FR.md      # French translation
│   └── Maximo_API_Interaction_Guide_FR.md # French translation
│
├── maximo-api-explorer/       # 🧩 VS Code Extension
│   ├── package.json                       # Extension manifest
│   ├── src/extension.ts                   # Activation & commands
│   ├── src/api/                           # API client & discovery
│   ├── src/auth/                          # Authentication manager
│   ├── src/views/                         # Sidebar tree & WebView panel
│   ├── src/snippets/                      # Multi-language code generator
│   ├── src/templates/                     # Carbon app generators
│   └── src/export/                        # AI context exporter
│
├── maximo-cursor-extension/   # 🤖 Cursor-Optimized Extension
│   ├── package.json                       # Extension manifest
│   ├── src/extension.ts                   # Activation & commands
│   ├── src/cursor/                        # .cursorrules, prompts, context
│   └── src/...                            # Same structure as api-explorer
│
├── CodeExample/               # 📦 Standalone Carbon App Example
│   └── maximo-workorders-carbon/          # Work Order Browser (reference)
│
├── demos/                     # 🎨 Demo Applications
│   ├── assets.html                        # Asset Manager app
│   ├── carbon_workorders.html             # Carbon table demo
│   └── index.html                         # API visualization demo
│
├── images/                    # 📸 Screenshots & Recordings
│   ├── assets_demo_recording.webp         # Full demo recording
│   ├── assets_loaded.png                  # Dashboard screenshot
│   ├── api-explorer-sidebar.png           # Extension sidebar & tree view
│   ├── api-explorer-tester.png            # OSLC Query Builder & JSON response
│   ├── api-explorer-carbon-app.png        # Generated Work Order Browser app
│   ├── api-explorer-snippets.png          # Carbon App Templates (Examples tab)
│   └── ...                                # More screenshots
│
└── config/                    # ⚙️ Configuration Templates
    └── mcp_config.json.example            # MCP config template
```

---

## 🔒 Security Best Practices

| Practice | Description |
|----------|-------------|
| 🔐 **Local Execution** | MCP server runs on your machine; API keys never leave your environment |
| 📖 **Read-Only Keys for Dev** | Use limited-permission API keys for exploration and development |
| ✏️ **Separate Write Keys** | Only enable write permissions on API keys used for known CRUD workflows |
| 🔒 **Environment Variables** | Never hardcode credentials in config files |
| 🌐 **HTTPS Only** | Always use encrypted connections to Maximo |
| 🧪 **Test Non-Production First** | Always validate CRUD operations on a dev/test instance before production |

---

## 🤝 Contributing

Contributions are welcome! Please read our contributing guidelines before submitting PRs.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

- [Model Context Protocol](https://modelcontextprotocol.io/) for the MCP specification
- [IBM Maximo](https://www.ibm.com/products/maximo) for the enterprise asset management platform
- [Carbon Design System](https://carbondesignsystem.com/) for the UI components


