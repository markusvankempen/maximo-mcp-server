# Changelog

All notable changes to the **IBM Maximo MCP for AI** extension will be documented in this file.

## [1.4.0] – 2026-12-30

### Added
- **Browser client and Dashboard:** new commands `maximoMcp.openBrowserClient` (`/clients/browser`) and `maximoMcp.openDashboard` (`/clients/dashboard`) in the sidebar *Quick Actions* and the Setup panel. They start the managed HTTP server on request, like *Open MCP Web Desk*.
- **New settings** `maximoMcp.enabledGroups` (`MCP_ENABLED_GROUPS`), `maximoMcp.logLevel` (`MCP_LOG_LEVEL`), `maximoMcp.uiAuth` (`MCP_UI_AUTH`) and `maximoMcp.sessionIdleMs` (`MCP_SESSION_IDLE_MS`).
- **Tests:** `npm test` runs `node --test` against the env mapping, `package.json`/source consistency, tool discovery and the managed HTTP server (no VS Code needed).
- **Aligned with `maximo-mcp-server@1.4.0` (38 tools across 9 groups):** Updated the sidebar tree, prompt library, and docs for the 4 new read-only helper/analytics tools (`get_domain_values`, `get_current_user`, `count_records`, `count_by_field`), open discovery tools (`describe_server`, `search_tools`, `get_schema`), and 22 admin tools.
- **Streamable HTTP transport & Web Desk manager (`mcpHttpManager.ts`):** Added commands `maximoMcp.toggleHttpServer` and `maximoMcp.openWebDesk`, status bar indicator, Output channel logs, health polling, graceful `SIGTERM` cleanup on `deactivate()`, and **Start / Stop HTTP** / **Open Web Desk** buttons in the Setup panel and sidebar Quick Actions.
- **Hosted / Remote HTTP MCP Server UX:** Added a **Remote MCP Server URL** (`maximoMcp.httpUrl`) field directly in the Setup panel (shown when `Transport` is set to `http`), a **🔗 Test Hosted MCP** button (`/health?format=json` + `/mcp` `tools/list`), and remote HTTP tool discovery inside `Install / Re-install MCP Server` without requiring local `npx` or direct Maximo credentials. Added a live `Remote MCP Endpoint` check in `runDiagnostics()` when `transport` is `http`.
- **New extension settings:** Added `maximoMcp.transport` (`stdio` / `http`), `maximoMcp.httpPort`, `maximoMcp.httpUrl`, `maximoMcp.serverPath` (run a local `maximo-mcp-server.js` via `node` for testing unpublished builds), `maximoMcp.toolProfile` (`core` / `developer` / `all`), `maximoMcp.authMode` (`off` / `write` / `all`), `maximoMcp.timeoutMs` (`MAXIMO_TIMEOUT_MS`), `maximoMcp.mcpApiKey` (`MCP_API_KEY`), `maximoMcp.adminUsername`, `maximoMcp.adminPassword`, `maximoMcp.mcpUsername`, `maximoMcp.mcpPassword`, and `maximoMcp.stateFile`. All are forwarded to both the native VS Code MCP provider (`McpStdioServerDefinition` / `McpHttpServerDefinition`) and IDE config generators (including `mcp-remote` for Claude Desktop in HTTP mode).
- **Helper actions in UI panels:** Added **🔢 Count Only** and **📋 Lookup Domain** to `EndpointPanel`, and **👤 Check User / Insert Site** (`whoami`) plus a **📖 Read / List** tab (with record table, **Count Records**, and 1-click **Update** / **Action** / **Delete** row buttons) to `CrudPanel`.
- **Fixed `CrudPanel` tabs and buttons:** Escaped newlines inside the webview script (unescaped `\n` inside single-quoted JS strings caused a `SyntaxError` that broke all tabs/buttons) and replaced blocked webview `alert()`/`confirm()` calls with inline validation errors and a native VS Code modal confirmation dialog for deletes.
- **New AI prompt shortcuts:** Added quick prompts for domain/status counts (`get_domain_values` + `count_by_field`), current Maximo user & insert site (`get_current_user`), and server diagnostics / tool search (`describe_server` + `search_tools`).
- **Windsurf button** added to the Setup panel's Diagnostics tab IDE Config grid.

### Fixed
- **`npm test`** pointed to `out/test/runTest.js`, which never existed.
- **One environment builder:** the stdio config, the IDE config files and the managed HTTP server each built their own environment and had drifted apart; they now share `src/serverEnv.ts`.
- Node.js requirement corrected to 22+ in the docs and the diagnostics message (Node 18 and 20 are end of life).
- **`createRecord` header bug:** Removed `'x-method-override': 'BULK'` from single-record POST requests (matching `maximo-mcp-server@1.4.0`).
- **Request timeouts:** Added `AbortSignal.timeout` using `maximoMcp.timeoutMs` (default 30s) in `MaximoService.request()` so stalled Maximo endpoints fail cleanly instead of hanging.
- **Fixed `▶ Send to AI Assistant` across IDEs:** Replaced the hardcoded `workbench.action.chat.open`-first chain (which silently no-oped in VS Code forks) with IDE-aware detection using `vscode.commands.getCommands(true)` — supporting Antigravity (`antigravity.sendTextToChat` / `antigravity.prioritized.chat.openNewConversation`), Cursor (`composer.startComposerPrompt` / `composer.newAgentChat` + paste), IBM Bob (`IBM.bob-code` extension API `startNewTask`/`sendMessage` + dynamic sidebar focus), Windsurf, Continue, and VS Code Copilot (`workbench.action.chat.open` with `query` + `isPartialQuery: false`). Also restored `▶ Send to AI Assistant` in `ExamplesPanel`.
- **Antigravity native config path & HTTP format:** Updated Antigravity config detection/writing to target `~/.gemini/antigravity/mcp_config.json` (keeping legacy `~/.gemini/antigravity-ide/mcp_config.json` synced if present) and emit `serverUrl` for HTTP MCP entries.
- **Windsurf & VS Code config detection:** Added Windsurf (`~/.codeium/windsurf/mcp_config.json`) detection in `getMcpConfigFilePath()` and `getIdeConfigPath()`, and recognized VS Code's `"servers"` key alongside `"mcpServers"` in `isMcpServerRegistered()` and `syncCredentialsFromIde()`.
- **ESLint v8 compatibility:** Updated the `lint` script to pass `ESLINT_USE_FLAT_CONFIG=false` so it uses `vscode-extension/.eslintrc.json` under the repo's ESLint v9 flat config, and fixed all `no-empty` and `no-useless-escape` errors.

### Security & Packaging
- **CORS proxy hardening (`proxyServer.ts`):** Bound the local dev proxy strictly to `127.0.0.1` and honored `maximoMcp.sslVerify` instead of hardcoding `rejectUnauthorized: false`.
- **HTML escaping (`setupPanel.ts`):** Escaped all dynamic config values and diagnostic messages rendered in the Setup webview.
- **`.vscodeignore` cleanup:** Excluded `*.vsix` and `**/.DS_Store` from packaged `.vsix` archives.

---

## [1.2.1] – 2026-09-16

### Changed
- **Version realigned with the Maximo MCP Server.** The extension jumps from `0.27.0` to `1.2.1` so that the MCP server (npm `maximo-mcp-server`), this extension and the Maximo API Explorer extension all share one version line. No functional change accompanies the jump.

---

## [0.26.0] – 2026-08-12

### Fixed
- **MCP install promise race condition** — `fetchMcpTools` could double-settle (resolve + reject) when the spawned `maximo-mcp-server` process exited after tools were already resolved. Introduced a `settled` guard + `settle()` helper so only the first resolution wins across all exit, error, and timeout paths.
- **Windsurf missing from `installMcpServer`** — When running inside Windsurf, the IDE detection branch fell through to `generateVsCodeConfig()` (writing `.vscode/mcp.json`) instead of the correct `generateWindsurfConfig()` (`~/.codeium/windsurf/mcp_config.json`). Added `isWindsurf` detection.
- **`maximo-mcp-server` without `@latest` in written configs** — `getMcpConfigObject()` wrote `args: ["-y", "maximo-mcp-server"]` to all IDE config files. `npx` would reuse a cached old version. Changed to `"maximo-mcp-server@latest"` — consistent with the native VS Code MCP provider.

### Changed
- **UI consistency** — `endpointPanel.ts` and `environmentManagerPanel.ts` in `maximo-api-explorer` aligned with the MCP extension's design language (shared session).

---

## [0.23.0] - 2026-08-12

### Release Highlights
- **Cross-Extension Credential Auto-Sync**: Automatically read and share connection details (`url`, `apiKey`) with `maximo-api-explorer` if credentials are not explicitly specified, eliminating duplicate configuration steps across extensions.

---

## [0.22.0] - 2026-08-12

### Release Highlights
- **API Endpoint Tester (`maximoMcp.openEndpointTester`)**: Interactive webview panel to construct, test, and preview Maximo OSLC REST API queries (`oslc.where`, `oslc.select`, `oslc.orderBy`, `oslc.pageSize`) directly within VS Code.
- **Enhanced CRUD Operations Panel**: Expanded Webview CRUD Studio to support full Create (`POST`), Read (`GET`), Update (`PATCH`), Delete (`DELETE`), and Workflow Action execution.
- **Built-in CORS Development Proxy (`maximoMcp.startProxy`)**: Built-in HTTP proxy server to forward API requests and bypass browser CORS limitations during local web app development.
- **Sidebar Quick Actions**: Added 1-click launchers for API Endpoint Tester and Toggle CORS Proxy in the sidebar tree view.

---

## [0.9.0] - 2026-08-11

### Release Highlights
- **New Architecture Explorer Sidebar Item & Webview Panel**: Added an interactive guide exploring the relationships between **Entity Roles** (MBOs, Object Structures, parent-child hierarchies), **Business Rules** (status lifecycles like `WAPPR` -> `APPR`, validations, site security), and **Mappings** (OSLC REST API and MCP Tool parameter mappings).
- **1-Click AI Prompt Dispatcher**: Integrated prompt action buttons directly within the Architecture Explorer to send entity relationship prompts to AI assistants (VS Code Copilot, Antigravity, IBM Bob, Cursor, Continue).
- **Enhanced Sidebar Navigation**: Registered **Architecture & Models** in the sidebar tree provider.

---

## [0.8.0] - 2026-08-11

### Release Highlights
- **Code-Engine Style UI**: Replaced the multi-panel tree sidebar with a single embedded **Setup & Diagnostics webview** with 3 tabs (Setup, Diagnostics, Quick Start) — compact, clean, sidebar-native.
- **New Activity Bar Icon**: Clean IBM "M" lettermark SVG — minimal, readable at 24px, monochrome.
- **Unified Setup Panel**: All connection config, MCP install, diagnostics, IDE config generators, and AI prompt examples are now in one organised webview — no more scattered panels.
- **Simplified Tools Tree**: Condensed to 2 categories — IDE Integrations & Docs — removing all duplication.

---

## [0.7.0] - 2026-08-11

### Release Highlights
- **1-Click "Install & Register MCP Server"**: Added buttons in the sidebar tree, title bar, and settings webview to run `npx -y maximo-mcp-server@latest` and register the MCP server definition dynamically with the IDE.
- **Streamlined Sidebar Layout**: Cleaned up duplicated panels by merging Diagnostics & Health actions directly into **Connection & Config**, and condensing the AI Prompts tree into a single interactive **"Open AI Prompts Guide"** link.
- **Multi-IDE "Send to AI Chat" Support**: Enhanced prompt dispatcher to support VS Code Copilot, Antigravity, Cursor, and Continue IDE chat panels with direct clipboard fallback.

---

## [0.6.0] - 2026-08-11

### Release Highlights
- **Unified Connection Settings Webview Dashboard (`ConfigPanel`)**: Single visual form for URL, API Key with 👁️ password toggle, SSL verification switch, and OpenAPI schema file picker.
- **Dual-Scope Settings Persistence**: Fixed workspace setting override issues by updating both Global and Workspace configuration targets in `MaximoService.updateConfiguration()`.
- **Activity Bar Sidebar UI**: Custom SVG icon (`resources/maximo-mcp.svg`) and sidebars (`Connection & Config`, `Diagnostics & Health`, `MCP Tools & Generators`).
- **Live System Diagnostics**: Real-time endpoint latency timing in ms (`/whoami`, `/os`, `/os/mxdomain`) and webview dashboard (`DiagnosticsPanel`).
- **Interactive Live Seed & Scaffold Webview**: Visual dashboard (`SeedPanel`) for scaffolding Carbon Design web apps from live Maximo data with theme selectors (Carbon Dark, Light, IBM Blue).
- **AI IDE Exporters**: Automated configuration generators for **VS Code / Copilot** (`.vscode/mcp.json`), **IBM Bob IDE** (`~/.bob/mcp.json`), Cursor AI, Antigravity AI, and Claude Desktop.
- **AI Chat Prompt Examples Suite**: Webview dashboard (`ExamplesPanel`) and 1-click prompt copy actions from sidebar.

---

## [0.5.0] - 2026-08-11

### Changed & Fixed
- **Consolidated Configuration & Settings Persistence**:
  - Implemented `updateConfiguration()` in `MaximoService` to inspect active configuration scopes and reliably update both Global (User settings) and Workspace (`.vscode/settings.json`) targets.
  - Added 1-click **"Save & Test Connection"** button with live visual feedback banner.

---

## [0.4.0] - 2026-08-11

### Added
- **Activity Bar Sidebar UI & Custom Vector Icon**: Dedicated `IBM Maximo MCP` container with vector SVG icon.
- **System Diagnostics & Health Check Suite**: Live network latency timing across endpoints.
- **Interactive Live Seed & Scaffold Webview UI**: Webview panel for visual app scaffolding.
- **AI IDE Exporters**: Config generators for VS Code, IBM Bob IDE, Cursor, Antigravity, and Claude.

---

## [0.3.0]

- Native VS Code MCP Server Definition Provider integration (`vscode.lm.registerMcpServerDefinitionProvider`).
- Initial Live Seed & Scaffold engine.
- Interactive CRUD Panel for write operations.
