# Changelog

All notable changes to this project will be documented in this file.

## [1.4.0] - 2026-12-30
### Added
- **Record IDs that work on real Maximo.** `query_maximo` returns a `resourceId` (from the record's `href`) on every record. `update_record` and `run_action` accept that ID, a full `href` or a path as `recordId`, and the tool texts no longer tell the model to pass a work order number. A 404 now explains this.
- **Optimistic locking**: optional `rowstamp` on `update_record` and `run_action`, sent as `If-Match`; a 412 explains how to retry.
- **`dryRun: true`** on `create_record`, `update_record` and `run_action`: validates (including field names against the schema) and returns the exact method, endpoint, headers (no API key) and payload without sending anything. A dry run publishes no events and does not touch the idempotency store.
- `query_maximo`: `pageNumber` (Maximo `pageno`), `savedQuery` and `searchTerms` (`oslc.searchTerms`).
- `get_schema_details`: `includeChildren: true` lists child collections (`worklog`, `wostatus`, `doclinks`, ...) from `/apischema` with `nested: true` (Maximo 9.2+).
- `SmartValidator` also uses the `/apischema` result when no OpenAPI spec is loaded, so unknown `select` fields are reported there too.
- **Always-available discovery tools**: `describe_server` and `search_tools` are now always advertised in `tools/list` even when `MCP_ENABLED_GROUPS` is set, and `OPEN_TOOLS` (`describe_server`, `search_tools`, `get_schema`) are cleanly separated from `ADMIN_TOOLS` (the 22 admin-credential tools) in `lib/catalog.js` and the documentation.
- **Interactive client pages** on the web desk: `/clients/browser` (connect, call any tool from a form with a dry-run switch, event stream, resource subscriptions, event polling, 13-step read-only self-test) and `/clients/dashboard` (server version, uptime, Maximo connection, sessions, tool count, work orders by status and a live event feed; refreshed every 30 s and when a record event arrives). Plain pages with no inline script; their scripts are served from `/assets/clients/` (allowlist: `mcp-client.js`, `browser.js`, `dashboard.js`). Code in `lib/clients/` and `lib/desk-clients.js`; `tests/clients.test.js` covers the pages, the allowlist, path traversal and a live stream, subscribe and poll run. Resource URIs are compared in lower case, because the server lists `maximo://records/mxwo`.
- **VS Code extension** (`vscode-extension/`): new settings `enabledGroups`, `logLevel`, `uiAuth` and `sessionIdleMs`; commands *Open Interactive Browser Client* and *Open Live Dashboard* (sidebar and setup panel); one shared environment mapping for the stdio config, the IDE config files and the managed HTTP server; and real tests (`npm test` in `vscode-extension/`: env mapping, `package.json`/source consistency, tool discovery, managed server and client pages). The package `test` script used to point to a file that did not exist.
- **MCP Apps view** `ui://maximo/carbon-view` (`text/html;profile=mcp-app`) for `render_carbon_table` and `render_carbon_details`: a self-contained, sortable and filterable Carbon-style table and detail view. The tools declare `_meta.ui.resourceUri`, still return the HTML text, and now also return `structuredContent` (also `query_maximo` with `formatted: true`).
- **Idle HTTP session eviction** (`MCP_SESSION_IDLE_MS`, default 30 minutes): sessions of clients that left without `DELETE /mcp` no longer fill the 200-session limit.
- **Graceful shutdown** on `SIGTERM` and `SIGINT` for stdio and HTTP (sessions and sockets are closed, exit code 0; forced exit after 10 seconds).
- **`Containerfile`** (Red Hat `ubi9/nodejs-22-minimal`, non-root user 1001, `HEALTHCHECK` on `/health?format=json`) and `.dockerignore`, for Kubernetes and OpenShift.
- **GitHub Actions CI** (`.github/workflows/ci.yml`): lint, tests and `npm audit` on Node 22 and 24. Node 18 and 20 are end of life and are not tested.
- **Admin tools** (22, all need an admin credential): `get_settings`, `update_settings`, `list_users`, `create_user`, `update_user`, `delete_user`, `list_api_keys`, `issue_api_key`, `revoke_api_key`, `set_auth_mode`, `get_tool_controls`, `set_tool_gate`, `set_tool_lock`, `set_tool_scope`, `set_tool_profile`, `set_rate_limit`, `set_audit_mode`, `set_log_level`, `get_logs`, `get_events`, `export_settings`, `import_settings`.
- **Open discovery tools**: `describe_server` and `get_schema` (definition of any tool, including hidden ones).
- **Read-only helper tools** in two new groups, `lookup` and `analytics`: `get_domain_values`, `get_current_user`, `count_records` and `count_by_field`. They are in the `developer` profile (now 15 tools; `core` unchanged). Tool total is now 38.
- Fix: `get_instance_details` returned `latestWorkOrderDate: "Unknown"` because it parsed the default HTML table. It now returns the report date of the newest dated work order.
- `list_object_structures` ignores spaces, underscores and hyphens and also checks the title, so `work order` finds `WORKORDER` structures. Everything that matched before still matches.
- **`search_tools`** (open, discovery only, never executes a tool): finds tools by keywords, exact name or a safe regex, with BM25F ranking, light stemming, server-side hidden keywords, two-layer output (`limit`, `schema_limit`: only the top results carry `inputSchema`), a groups overview when nothing matches, and server-side telemetry (query, returned tools, top 10 scores). Listed in the `core` and `developer` profiles and at the top level for clients that negotiate groups; always on (cannot be disabled). Code in `lib/search-engine.js`, `lib/search-tools.js`, `lib/search-meta.js`.
- Single call path (`lib/call-tool.js`): authorization, argument validation with examples and did-you-mean, idempotency, trace and audit for every tool.
- Result contract: `structuredContent` with a `next` hint on JSON results; failures carry `failure_code` and `io.modelcontextprotocol/toolFailure` metadata.
- Auth modes (`off`, `write`, `all`), scopes (`read`, `write`, `pii`, `admin`), scrypt passwords, hashed API keys with expiry, per-tool gates, locks and scope overrides, per-caller rate limit.
- Tool profiles (`core`, `developer`, `all`) and groups; `tools/list` annotations; `tools.listChanged` notification when the profile changes.
- Optional `idempotency_key` on `create_record`.
- Optional `MCP_STATE_FILE` to persist admin state (hashes only, mode 0600).
- **Resources, templates, prompts, skills and completions**: `maximo://objectstructures`, `maximo://records/{os}`, `skill://{name}/SKILL.md`, prompts `query_work_orders`, `create_work_order`, `diagnose_asset`.
- **Resource subscriptions** and an **event bus**: write tools notify subscribers; record events are pushed as `notifications/message` after `logging/setLevel` (identifiers only); admin events are readable only through `get_events`.
- **Streamable HTTP transport** (`MCP_TRANSPORT=http`): loopback binding, Host/Origin guard, 1 MB limit, per-request identity from `Authorization`/`X-API-Key`, `/health`, server card, admin-only `/tools` and `/log`.
- **Web desk** on the same port: `/health` (with Maximo connectivity check), `/tools` (catalog and Try), `/test` (self-check), `/help`, `/clients/`, `/log` and `/desk` (settings, tool controls, users, API keys, events, settings export/import). Admin sign-in with no default credentials, `HttpOnly` `SameSite=Strict` session, CSRF tokens, sign-in lockout, strict CSP, escaped output, optional `MCP_UI_AUTH=1`. Browsers get HTML, other clients keep the JSON.
- Admin tools can now be disabled with `set_tool_gate` (as in the Code Engine server). `describe_server`, `get_schema` and `set_tool_gate` stay always on, and the desk ignores gates, so an administrator can never be locked out. Lock and scope still apply to the Maximo tools only.
- Desk: tool filter and group sections on *Tool controls*, runtime *Lock the desk* switch, *Export logs* (`/log/export?kind=all`), *Samples* tab (generate traffic, no Maximo calls) and *System* tab (process info, environment variable names only, stop and restart).
- `get_schema_details` asks Maximo 9.2+ (`POST /api/apischema`) for just the requested object structure when no OpenAPI spec is loaded, or the spec lacks it, instead of downloading the whole spec first. Same result shape; cached per object structure; older Maximo versions fall back as before.
- `tools/list`, `resources/list`, `resources/templates/list` and `prompts/list` now carry `ttlMs` (60000) and `cacheScope` (`private`) at the top level (SEP-2549).
- A missing resource now returns JSON-RPC code `-32002` (was `-32602`), for `resources/read` and `resources/subscribe` (SEP-2164). Malformed names still return `-32602`.
- MCP extensions under `capabilities.extensions`: **groups** (`groups/list`, `groups/get`, progressive disclosure in `tools/list`), **skills** (`skills/list`, `skills/get`), **tasks** (`tasks/list`, `tasks/get`, `tasks/cancel`, `tasks/result`, `tasks/stream`, and `task` on `tools/call`) and **events** (`events/list`, `events/poll`, `events/stream`, `events/subscribe`, `events/unsubscribe`) with SSRF-guarded admin-only webhooks. Code in `lib/extensions.js`, `lib/tasks.js`, `lib/webhooks.js`.
- `prompts/get` with a missing required argument now returns the prompt with a visible `<name>` placeholder and a line telling the model to ask for it, instead of error -32602. Values that are present are still validated (quotes and other unsafe characters are rejected).
- `tasks/stream` now follows SEP-2694: events are sent as `notifications/tasks/event` (with `io.modelcontextprotocol/related-task` metadata) on the request's connection and the request then returns. Event types use the prefix `io.github.markusvankempen.maximo.task.*` (unprefixed and `io.modelcontextprotocol/*` names are reserved by the SEP). A second stream for the same task on one connection is `-32602`. The result still repeats the events for older clients.
- Tool list kept lean: `get_schema` is no longer in the default `developer` and `core` lists (still callable, still in `all`); clients that negotiate groups see only `describe_server`. Every tool now has a `title` (also in `annotations`). `update_record`, `run_action` and `import_settings` are now `destructiveHint: true`. Clearer descriptions for `query_maximo`, `update_record` and `run_action` (names and arguments unchanged).
- `npm run start:http`.
- Settings export/import (no secrets).
- Failures from Maximo now include Maximo's own message (for example `BMXAA9549E`, invalid API key).
- Jest suites against a fake Maximo backend (`tests/`): protocol, admin tools, resources/prompts/subscriptions/events, HTTP transport.

### Changed
- **`query_maximo` now returns JSON by default** (`formatted` defaults to `false`; it was `true`). The HTML table needs far more tokens, hid `structuredContent` and dropped the validator warnings. Pass `formatted: true` or use `render_carbon_table` for a table.
- The `pii` scope is documented as an admin-assigned scope (`set_tool_scope`); it is not applied to any tool by default and fields are not masked.
- `X-Forwarded-Proto` is now trusted the same way everywhere (HTTP transport, server card, web desk): only from loopback, or from any proxy when `MCP_TRUST_PROXY=1`.
- The nine Maximo tools keep their names and existing arguments (new arguments are optional). Apart from the `query_maximo` default above and the `recordId` guidance, results are unchanged. Default auth mode is `off`, so existing setups behave as before.
- Updated `@modelcontextprotocol/sdk` to ^1.32.2, `zod` to ^4.6.7 and `express` to ^4.22.3 (fixes `npm audit` findings in production dependencies).
- The demo proxies (`server.js` and `CodeExample/maximo-workorders-carbon/server.js`) now bind to `127.0.0.1` instead of all interfaces. They forward requests (and API keys) to Maximo, so they should not be reachable from the network.



## [1.2.1] - 2026-09-16
### Changed
- Refreshed the documentation date shown on the npm package page.
- Aligned the VS Code extensions onto the same version line as the MCP server, so `maximo-mcp-server`, IBM Maximo MCP for AI and Maximo API Explorer all report 1.2.1.

## [1.2.0] - 2026-09-16
### Added
- `create_record` — create Work Orders, Assets and Service Requests via REST POST.
- `update_record` — partially update any Maximo record by ID.
- `run_action` — trigger Maximo business actions such as status changes and approvals.
- `SmartValidator` pre-flight validation: OSLC syntax checks, fuzzy field matching, site and worktype validation, and status transition checks.

### Fixed
- `renderCarbonDetails` was truncated and left the file unparseable, which prevented the server from starting.
- The server reported a hardcoded version of 1.0.0 regardless of the released version.

## [1.0.2] - 2026-02-05
### Changed
- Documentation improvements and path standardization for easier installation.
- Updated documentation dates.

## [1.0.0] - 2026-02-03
### Added
- Initial release of Maximo MCP Server.
