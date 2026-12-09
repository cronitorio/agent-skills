# CLI and REST equivalents

The hosted MCP tools, CronitorCLI, and the REST API expose the same account resources. Use whichever path is available (see the connection triage in `SKILL.md`). Sources: https://cronitor.io/docs/using-cronitor-cli.md and https://cronitor.io/docs/api.md.

For interactive CLI setup, check `cronitor auth login --help` for PKCE support. Use `cronitor auth login` when the browser is on the same machine. Pass `--timeout 30m` so the CLI waits long enough for a relayed link. Use `--no-browser` only when the browser is on another machine: the human runs `cronitor auth login --no-browser --timeout 30m` in their terminal, signs in or creates an account through the displayed browser URL, then pastes the full callback URL directly into the waiting hidden CLI prompt. Once you open the link, finish signing in within about 5 minutes. Restarting login invalidates the previous URL. Never request the callback URL in chat. `cronitor signup` is an alias. Check `cronitor auth status`, then make a read-only resource call. Use the same config path throughout; see `recipes.md#cli-signup-and-login`. Do not log out automatically: `cronitor auth logout` revokes the machine credential and jobs using it stop authenticating.

REST requests use HTTP Basic auth with the API key as the username and an empty password: `curl https://cronitor.io/api/monitors -u "$CRONITOR_API_KEY:"`. Send `Cronitor-Version: 2025-11-28` for the current schema. CronitorCLI reads its saved config or `CRONITOR_API_KEY` from the environment; explicit keys remain useful for CI and containers. Never pass a literal key as `--api-key`. The installed command's `cronitor <resource> <operation> --help` is authoritative for its version.

## Discovery and status

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| Account status rollup | `get_status({})` | `cronitor status` | `GET /api/monitors` |
| One monitor's status | `get_status({"key": K})` | `cronitor status K` | `GET /api/monitors/K` |
| Currently failing monitors | `list_failing_monitors({})` | `cronitor monitor list --state failing` | `GET /api/monitors?state=failing` |
| List monitors | `list_monitors({...})` | `cronitor monitor list [--type job] [--env production] [--state failing]` | `GET /api/monitors` |
| Search monitors | `search_monitors({"query": Q})` | `cronitor monitor search Q` | `GET /api/monitors?search=Q` |
| Get one monitor | `get_monitor({"key": K})` | `cronitor monitor get K [--with-events] [--with-invocations]` | `GET /api/monitors/K` |
| Export monitors as YAML | `export_monitors({})` | `cronitor monitor export [--format yaml] [--output monitors.yaml]` | `GET /api/monitors?format=yaml` |
| List environments | `list_environments({})` | `cronitor environment list` | `GET /api/environments` |
| List notification lists | `list_notification_lists({})` | `cronitor notification list` | `GET /api/notifications` |
| List groups | `list_groups({})` | `cronitor group list [--with-status]` | `GET /api/groups` |
| List alert destinations | `list_integrations({})` | `cronitor integration list` | `GET /api/integrations` |
| Services the plan allows | `get_integration_services({})` | `cronitor integration services` | `GET /api/integrations/services` |

## Monitors

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| Create one monitor from a description | `setup_monitor({...})` | `cronitor monitor create --data '{...}'` | `POST /api/monitors` |
| Create or upsert many monitors | `create_monitors({"monitors": [...]})` | `cronitor monitor create --file monitors.yaml` | `PUT /api/monitors` (JSON or YAML body) |
| Update a monitor | `update_monitor({"key": K, ...})` | `cronitor monitor update K --data '{...}'` | `PUT /api/monitors/K` |
| Delete monitors | `delete_monitors({"keys": [...]})` | `cronitor monitor delete K` | `DELETE /api/monitors/K` |
| Clone a monitor | `clone_monitor({...})` | `cronitor monitor clone K` | `POST /api/monitors/clone` |
| Pause / unpause | `pause_monitor({"key": K, "hours": H})`, `unpause_monitor({"key": K})` | `cronitor monitor pause K [--hours H]`, `cronitor monitor unpause K` | `GET /api/monitors/K/pause/H`, `GET /api/monitors/K/pause/0` |
| Import local cron jobs | (not available; runs on the host) | `cronitor sync [--dry-run]` | `PUT /api/monitors` with YAML |
| Wrap a scheduled command | (not available; runs on the host) | `cronitor exec --no-stdout K <command>` | Telemetry API `GET https://cronitor.link/p/:pingKey/K?state=run|complete|fail` |
| Send a heartbeat ping | (never through MCP) | `cronitor ping K` | `GET https://cronitor.link/p/:pingKey/K` |

## Metrics

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| Totals over a range | `get_aggregates({"monitors": [K], "time": "7d"})` | `cronitor metric aggregate --monitor K --time 7d` | `GET /api/aggregates?monitor=K&time=7d` |
| Time series | `get_metrics({"monitors": [K], "time": "30d", "fields": ["duration_p90"]})` | `cronitor metric get --monitor K --time 30d --field duration_p90` | `GET /api/metrics?monitor=K&time=30d&field=duration_p90` |

## Alerting and organization

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| Get / update a notification list | `get_notification_list`, `update_notification_list` | `cronitor notification get K`, `cronitor notification update K --data '{...}'` | `GET`/`PUT /api/notifications/K` |
| Create a notification list | `create_notification_list` | `cronitor notification create --data '{...}'` | `POST /api/notifications` |
| Create a key-based alert destination | `create_integration({"service": S, "name": N})`, then the human opens `authorize_url` | `cronitor connect S --add-to default` (prompts for the key) | `POST /api/integrations` |
| Connect Slack or PagerDuty | `connect_integration`, `check_integration_connection` | `cronitor connect slack --add-to default` | `POST /api/integrations/connect`, `GET /api/integrations/connect/:token` |
| Delete an alert destination | `delete_integration({"service": S, "label": L})` | `cronitor integration delete L --service S` | `DELETE /api/integrations?service=S&label=L` |
| Groups | `list_groups`, `get_group`, `create_group`, `update_group`, `delete_group`, `pause_group`, `resume_group` | `cronitor group <list|get|create|update|delete|pause|resume>` | `/api/groups[/K]` |
| Environments | `list_environments`, `get_environment`, `create_environment`, `update_environment`, `delete_environment` | `cronitor environment <list|get|create|update|delete>` | `/api/environments[/K]` |

## Incidents and status

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| Issues | `list_issues`, `get_issue`, `create_issue`, `update_issue`, `resolve_issue`, `delete_issue`, `bulk_update_issues` | `cronitor issue <list|get|create|update|resolve [--no-reset]|delete|bulk>` | `/api/issues[/K]` |
| Maintenance windows | `list_maintenance_windows`, `get_maintenance_window`, `create_maintenance_window`, `update_maintenance_window`, `delete_maintenance_window` | `cronitor maintenance <list|get|create|update|delete>` | `/api/maintenance_windows[/K]` |
| Status pages | `list_status_pages`, `get_status_page`, `create_status_page`, `update_status_page`, `delete_status_page` | `cronitor statuspage <list|get|create|update|delete>` | `/api/statuspages[/K]` |
| Status-page components | `list_status_page_components`, `create_status_page_component`, `update_status_page_component`, `delete_status_page_component` | `cronitor statuspage component <list|create|update|delete> --statuspage K` | `/api/statuspage_components[/K]` |

## Real User Monitoring

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| Sites | `list_sites`, `get_site`, `create_site`, `update_site`, `delete_site` | `cronitor site <list|get|create|update|delete>` | `/api/sites[/K]` |
| Query analytics | `query_site({...})` | `cronitor site query --site K ...` | `POST /api/sites/query` |
| JavaScript errors | `list_site_errors`, `get_site_error` | `cronitor site error list --site K`, `cronitor site error get E` | see https://cronitor.io/docs/sites-api.md |

## Error tracking

| Task | MCP tool | CronitorCLI | REST |
|------|----------|-------------|------|
| List error apps | `list_error_apps({})` | `cronitor errors apps [--json]` (ingest key only in `--json`) | `GET /api/error-apps` |
| Create error app | `create_error_app({"name": N})` | (use MCP or REST) | `POST /api/error-apps` |
| Update error app | `update_error_app({"key": K, ...})` | (use MCP or REST) | `PATCH /api/error-apps/:key` |
| Rotate app ingest key / delete app | `rotate_error_app_key`, `delete_error_app` | (use MCP or REST) | `POST /api/error-apps/:key/rotate-key`, `DELETE /api/error-apps/:key` |
| List / inspect error groups | `list_errors({...})`, `get_error({"key": E})` | `cronitor errors list`, `cronitor errors get E` | `GET /api/errors`, `GET /api/errors/:key` |
| Update error group status | `update_error({"key": E, "status": S})` | (use MCP or REST) | `PATCH /api/errors/:key` |
| List / inspect error events | `list_error_events({"key": E})`, `get_error_event({"key": E, "event_id": ID})` | `cronitor errors events E` | `GET /api/errors/:key/events[/ID]` |
| Create `type=error` alert monitor | `create_monitors({"monitors": [{"type": "error", "error": {...}, "assertions": [...], ...}]})` | `cronitor monitor create --data '{...}'` | `POST /api/monitors` |

CronitorCLI error-tracking subcommands (`cronitor errors apps|list|get|events`) are read-only; CLI create/update/delete commands for error apps are not included yet, so use MCP or the REST API for writes.

Per-resource REST documentation: https://cronitor.io/docs/monitors-api.md, https://cronitor.io/docs/metrics-api.md, https://cronitor.io/docs/groups-api.md, https://cronitor.io/docs/notifications-api.md, https://cronitor.io/docs/integrations-api.md, https://cronitor.io/docs/environments-api.md, https://cronitor.io/docs/issues-api.md, https://cronitor.io/docs/maintenance-windows-api.md, https://cronitor.io/docs/statuspages-api.md, https://cronitor.io/docs/sites-api.md, https://cronitor.io/docs/errors-api.md, https://cronitor.io/docs/telemetry-api.md.
