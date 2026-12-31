# Changelog

All notable changes to the **Maximo API Explorer** extension.

## [1.2.1] – 2026-09-16

### Changed
- **Version realigned with the Maximo MCP Server.** The extension jumps from `0.19.0` to `1.2.1` so that the MCP server (npm `maximo-mcp-server`), the IBM Maximo MCP for AI extension and this extension all share one version line. No functional change accompanies the jump.

---

## [0.19.0] – 2026-08-13

### Security
- **API keys no longer stored in VS Code settings** (`settings.json`). All credentials (API Key, Basic Auth password, OAuth token) are now stored exclusively in VS Code's encrypted `SecretStorage`. Previously, `apiKey` was written into the `maximoExplorer.environments` array in plain-text settings.
- **Auto-migration on activate** — when an environment with a legacy plain-text `apiKey` in settings is activated, the key is silently moved to `SecretStorage` and stripped from the settings object.
- **Save handler hardened** — `environmentManagerPanel` now strips `apiKey` from the environment profile object before calling `config.update('environments', ...)`, and writes only `{ name, url, authMethod }` per entry.
- **`.vscodeignore` tightened** — added explicit exclusions for `.env`, `*.env`, `**/settings.json`, `**/mcp.json`, `**/*.key`, `**/*.pem`, `**/*.p12`, `**/*.pfx`, `*.vsix` so no credential-adjacent files can be bundled into the `.vsix`.

## [0.18.0] – 2026-08-13

### Added
- **Gallery banner** — dark IBM Carbon `#161616` background on the VS Code / Open VSX marketplace listing page.
- **`Data Science` category** — added to marketplace category list for broader discoverability.

### Changed
- **`displayName`** — expanded to full descriptive title: *"Maximo API Explorer — IBM Maximo REST API Browser, Tester & Scaffold Generator"* for better search indexing.
- **`description`** — rewritten with full keyword coverage: MAS 8/9, Maximo 7.6.x, OSLC, Carbon Design, Object Structure, scaffold, multi-language snippets, no-AI.
- **`keywords`** — expanded from 17 to 37 tags: `ibm-maximo`, `maximo-application-suite`, `mas`, `maximo-7`, `maximo-manage`, `oslc`, `rest-api`, `api-explorer`, `api-browser`, `object-structure`, `service-requests`, `eam`, `cmms`, `enterprise-asset-management`, `facilities`, `carbon-design-system`, `scaffold`, `snippet`, `crud`, `vscode-extension`, `copilot`, `cursor`, `windsurf`, `bob-ide`, `multi-environment`, `dev-qa-prod`, `mcp`, `model-context-protocol`.
- **README** — complete rewrite: 8 shield badges (version, license, VS Code, IBM Maximo, OSLC, Carbon Design, Open VSX, GitHub), "What is this?" intro section, per-feature sections with tables, full OSLC filter reference, updated architecture diagram showing all tree providers and webview panels, updated Getting Started for v0.18 flow.

## [0.17.0] – 2026-08-13

### Added
- **Live Seed & Scaffold webview panel** (`ScaffoldPanel`) — full-form UI replacing the 5-step QuickPick wizard. Identical to the MCP extension's `SeedPanel`: clickable OS preset cards (MXWO, MXASSET, MXSR, MXLABOR, MXINVENTORY, MXLOCATION, MXITEM, MXPO), quick-filter pills, field preset pills, 3 clickable theme cards (Carbon Dark / Light / IBM Blue), full-width IBM-blue launch button with disabled/busy state, inline status/error/ok feedback bar, "How it works" callout, GitHub docs link, output info box.
- **API Endpoints tree view restored** — `maximoEndpoints` tree view re-added to the activity bar container. `EndpointsTreeProvider` re-registered and disposed. Refresh button added to endpoint tree toolbar.
- **Scaffold panel pre-fill** — Right-clicking any Object Structure in the tree and selecting *Quick Seed* opens the scaffold panel with the OS name pre-filled and the matching preset card highlighted.

### Changed
- **Sidebar Prompts tab** — Replaced AI-chat prompt cards (which required the MCP extension) with 4 direct action cards: *Browse Object Structures*, *Seed & Scaffold App*, *CRUD Operations*, *Run Diagnostics* — each with a single **▶ Open** button that launches the corresponding tool.
- **`maximoExplorer.liveScaffold` command** — Now opens `ScaffoldPanel` webview instead of the sequential QuickPick wizard.
- **`maximoExplorer.quickSeed` command** — Now opens `ScaffoldPanel` pre-filled with the selected OS instead of running a one-click scaffold directly.

### Fixed
- Removed dead `promptsMap` / `copyPrompt` / `sendToChat` JS references from sidebar webview after prompt cards were replaced.

## [0.16.0] – 2026-08-13

### Added
- **Live Seed & Scaffold webview panel** (`ScaffoldPanel`) — initial version with form grid UI (superseded by 0.17.0 rich UI).
- **API Endpoints tree view** — restored `maximoEndpoints` view and `EndpointsTreeProvider`.

### Changed
- **Sidebar Prompts tab** — replaced AI prompts with direct action cards.

## [0.15.0] – 2026-08-12

### Changed
- **UI simplification pass** — removed redundant *API Endpoints* tree view, reduced Connection tree toolbar from 6 icons to 2 (Connect + Manage Systems), removed duplicate CRUD icon from Object Structures toolbar, merged *Manage Systems* button inline with the Connect/Disconnect row in the sidebar webview, removed emoji from sidebar header title.

## [0.14.0] – 2026-08-12

### Added
- **Sidebar Webview Panel** — New `maximoExplorerSidebar` webview view (top of the activity bar) matching the IBM Maximo MCP extension's design language: tabbed layout (Connect / Tools / Prompts / Docs), compact section+body structure, status dots, and action buttons. Replaces flat tree items with a richer, consistent UI.
- **Docs & Resources tree section** — Collapsible `Docs & Resources` category added to the Connection tree, available both when connected and disconnected. Links: IBM Maximo MCP Extension, IBM REST API Docs, GitHub Repository, OSLC Query Syntax Guide, Carbon Design System, Extension Settings.
- **Smart Connect flow** — When no environments are defined, clicking *Connect* now opens the Environment Manager panel directly instead of raw input-box prompts, with an inline notification guiding the user.
- **First-environment auto-activate** — Saving the first environment in the Environment Manager automatically sets it as the default (active) system and shows a *Connect Now* notification.
- **Scaffold app Carbon navigation** — Generated `index.html` apps (Live Seed & Scaffold) now use a full `cds--header` Carbon navigation bar matching the `carbonWorkOrders` / `carbonAssets` templates: IBM prefix, OS badge, nav links (All Records, Detail View, Filter Active), Export CSV icon button, and info icon with seed metadata.

### Changed
- **UI consistency pass** — `endpointPanel.ts` and `environmentManagerPanel.ts` webview CSS/HTML aligned with the MCP extension's design tokens: `3px` border radius, `2px` buttons, `var(--vscode-*)` variables throughout, section header bars, `#89d185` / `#f48771` status colours, UPPERCASE 10px labels.
- **Environment card layout** — Cards in the Environment Manager now use section-header-style card headers (filled background, compact padding) matching the MCP sidebar section style.

### Fixed
- `package.json` `"menus"` object was missing the `"view/title":` key — caused a JSON parse error on install. Fixed.

## [0.13.0] – 2026-08-12

### Added
- **Interactive Quick Tools Sidebar View (When Connected)**:
  - Replaced static text labels (`API Key`, `Active Profile`, `URL`) with direct action tools:
  - **`✏️ CRUD Operations Studio`** — Open Create, Update, Delete & Workflow Action Webview
  - **`⚡ Live App Seed & Scaffold`** — Launch visual wizard to scaffold Carbon Design System HTML/JS web apps
  - **`🧪 API Endpoint Tester`** — Interactive OSLC query and request tester
  - **`📡 CORS Development Proxy`** — Toggle local CORS proxy server
  - **`🤖 IBM Maximo MCP Extension`** — Open VSX link
  - **`📚 Maximo REST API Documentation`** — Official IBM Docs

## [0.12.0] – 2026-08-12

### Added
- **Direct Links to Open VSX & Documentation**:
  - `🤖 IBM Maximo MCP Extension (Open VSX)` added directly to the sidebar tree view (opens `https://open-vsx.org/extension/markusvankempen/maximo-mcp`).
  - `📚 Maximo REST API Documentation` added to the sidebar tree view (opens official IBM Docs & OSLC REST API reference).

## [0.11.0] – 2026-08-12

### Added
- **Direct Sidebar Navigation for CRUD Operations Studio**:
  - `✏️ CRUD Operations Studio` added directly as a clickable tree item in the Connection sidebar when connected.
  - Edit icon (`$(edit)`) added to the top sidebar title bar (`maximoConnection` view) to open the CRUD panel with 1 click.
  - Right-click context menu entry added on any Object Structure in the sidebar (`Open CRUD Studio for <OS>`).

## [0.10.0] – 2026-08-12

### Added
- **Guided Sidebar Workflow (`Define -> Connect -> Explore`)** — Clear 3-step setup guide displayed directly in the sidebar tree when disconnected:
  1. `1. Manage Systems / Environments` (Opens Environment Manager UI)
  2. `2. Connect to Active System` (Shows System Selection Picker)
  3. `3. Explore APIs & Scaffold Apps`
- **Interactive System Connection Picker** — Clicking `Connect` presents a visual list of all defined system profiles (`DEV`, `QA`, `PROD`, etc.) with their URLs, active status checkmark, and a direct link to add/manage systems.

## [0.9.0] – 2026-08-12

### Added
- **System Environment Manager UI Panel** — Full visual webview for managing Maximo environments. Add, edit, delete and activate `DEV`, `QA`, `STAGING`, `PROD` (or any custom name) without ever touching the command palette or settings JSON.
  - Name, URL, Auth Method and API Key fields in a clean form
  - 1-click **Test Connection** validates the URL + API Key before saving
  - **⚡ Use This** button activates the selected environment and reconnects automatically
  - **✏️ Edit** pre-fills the form with existing values for quick updates
  - Active environment highlighted with a blue card + `ACTIVE` badge
- Accessible via sidebar `$(server)` title-bar button or Command Palette: `Maximo: Open System Environment Manager`

## [0.8.0] – 2026-08-12

### Added
- **Open Extension Settings Screen (`maximoExplorer.openSettings`)** — 1-click launcher for the VS Code Extension Settings screen directly from the sidebar title bar (`$(gear)` icon) or Command Palette.
- **Enhanced Settings Documentation** — Comprehensive guide added to `README.md` covering Multi-Environment setup (`DEV`, `QA`, `PROD`), Cross-Extension Credential Auto-Sync, and Settings screen navigation.
- **Webview Settings Integration** — Added `⚙️ Open Extension Settings` buttons to the System Diagnostics and CRUD Webview headers.

## [0.7.0] – 2026-08-12

### Added
- **System Diagnostics & Health Check Dashboard (`maximoExplorer.runDiagnostics`)** — Interactive Webview dashboard running latency timing and endpoint health checks (`/whoami`, `/os`, `/os/mxdomain`).
- **Enhanced UI Panels** — Upgraded Webview interfaces with health status pills (`🟢 Healthy`, `⚠️ Warning`, `🔴 Error`), 1-click log copying, and latency stats.

## [0.6.0] – 2026-08-12

### Added
- **Multi-Environment System Switcher (`maximoExplorer.switchEnvironment`)** — Define and switch between multiple Maximo system profiles (e.g., `DEV`, `QA`, `PROD`) with dedicated URLs and API Keys.
- **Cross-Extension Credential Auto-Sync** — Automatically sync and fall back to credentials defined in the `maximo-mcp` extension (`maximoMcp.url`, `maximoMcp.apiKey`), so setup only needs to be completed once.
- **Environment Profile Builder (`maximoExplorer.addEnvironment`)** — Add new Maximo system profiles directly from the sidebar title bar button `$(server)`.

## [0.5.0] – 2026-08-12

### Added
- **CRUD Operations Studio (`maximoExplorer.openCrudPanel`)** — Full interactive webview for Create (`POST`), Read (`GET`), Update (`PATCH`), Delete (`DELETE`), and Workflow Action execution.
- **Built-in CORS Development Proxy (`maximoExplorer.startProxy`)** — Lightweight local proxy server to bypass CORS restrictions when testing generated front-end applications locally against remote Maximo servers.

## [0.4.0] – 2026-07-20

### Added
- **Live Seed & Scaffold** — Generate a fully working HTML app seeded with real data from any Maximo Object Structure
  - **Full wizard** (`Maximo: Live Seed & Scaffold`) — 5-step guided flow: pick Object Structure, enter optional `oslc.where` filter, select fields, choose record count (5/10/20/50), pick theme
  - **Quick Seed** — Right-click any Object Structure in the sidebar → *Quick Seed & Scaffold* — seeds 10 records instantly with the dark theme
  - **Three themes**: Dark (IBM Carbon), Light, IBM Blue — selected during the wizard
  - Generated `index.html` includes: dynamic data table, client-side search/filter, column sorting, clickable row detail panel, and CSV export — all self-contained with no runtime API calls
  - Generated `README.md` explains what was seeded and how to reconnect to live data
  - `$(zap)` toolbar button on the Object Structures view for the wizard
  - `$(rocket)` inline and context menu button on each Object Structure item for Quick Seed

## [0.3.0] – 2026-02-09

### Added
- **Carbon Design System App Templates** — Generate complete, ready-to-run web applications:
  - **Work Order Browser** — Data table, CRUD, search/filter, status dashboard, detail panel
  - **Asset Manager** — Grid/Table/Hierarchy views, search, related work orders, detail panel
- **Examples tab** in the API Tester webview — Browse and generate app templates
- **Generate Carbon App** command (`Maximo: Generate Carbon App` in Command Palette)
- **Preview App Template Code** command — View generated code before exporting
- Apps use IBM Carbon Design System via CDN — no build tools required
- Each template includes `index.html`, `styles.css`, `app.js`, and `README.md`

## [0.2.0] – 2026-02-09

### Added
- **Export for AI Agents** — Download schemas, endpoints, docs, and code snippets to a `.maximo/` directory
- `AI_CONTEXT.md` auto-generated context file for AI assistants
- `Export Project Context for AI` command (full multi-OS export)
- `Export Object Structure` command (single OS quick-export)
- Export button in the API Tester webview (⬇ Export for AI)
- Context menu "Export for AI Agent" on Object Structure items

## [0.1.0] – 2026-02-09

### Added
- Initial release
- Connect to Maximo instances with API Key, Basic Auth, or OAuth
- Browse Object Structures in sidebar tree view
- Inspect attributes and relationships for any Object Structure
- Interactive API Tester with OSLC query builder and raw request modes
- Schema inspector tab
- Code snippet generation (cURL, Python, JavaScript, TypeScript, Java)
- Insert snippet at cursor
- Search/filter Object Structures
- Copy endpoint URL to clipboard
- Open Swagger UI in browser
- Secure credential storage via VS Code SecretStorage
