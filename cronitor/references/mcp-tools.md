# Cronitor MCP tool reference

Generated from the MCP tool registry in the Cronitor repository with
`./bin/dev-manage render_agent_skill`. Do not edit by hand; regenerate when
tools change. The live `tools/list` response is authoritative for field-level
schemas.

93 tools. Scope is the API-key scope the tool requires; with OAuth, read tools
are available to every role and write tools require a role that can edit that
resource family.

| Tool | Purpose | API-key scope |
|------|---------|---------------|
| `get_status` | Get an account status rollup or the current status of one monitor, in the default environment unless env is given. | `monitor:read` |
| `list_failing_monitors` | List monitors that are currently failing, in the default environment unless env is given. | `monitor:read` |
| `setup_monitor` | Create or update ONE heartbeat, job, or check monitor from a human description, by stable key. Accepts human schedules like 'every 30 minutes', applies presets, checks plan limits, and returns the ping URL. Prefer this over create_monitors unless you already have exact API-shaped monitor objects or need to create many at once. Over the plan's monitor limit, the monitor is saved disabled and the response adds monitor_quota; tell the human. | `monitor:write` |
| `get_setup_context` | Get what an agent needs before setting up monitoring or error tracking: the plan and its limits, the default environment and notification list, the telemetry URL base, where the human finds the SDK Integration key, and the error-tracking tools for Error Apps and their ingest keys. Never returns a secret key or ingest key. | `monitor:read` |
| `list_monitors` | List, filter, search, sort, and paginate monitors, matching `cronitor monitor list`. Use detail=summary for inventory; get_monitor for configuration. Request credentials are omitted from both. | `monitor:read` |
| `search_monitors` | Search monitors with Cronitor's scoped query syntax, matching `cronitor monitor search`. | `monitor:read` |
| `get_monitor` | Get one monitor by key, matching `cronitor monitor get`. | `monitor:read` |
| `create_monitors` | Create one or more monitors from exact API-shaped monitor objects (all Monitor API fields), matching `cronitor monitor create`; bulk input uses the API's idempotent upsert. Request configuration is replaced, not merged: do not submit redacted reads; use update_monitor to preserve hidden fields. For a single monitor from a human description prefer setup_monitor. Over the plan's monitor limit, extra monitors are saved disabled and the response adds monitor_quota naming them; tell the human. For an OAuth-protected MCP server, call start_mcp_oauth first and pass mcp.oauth_connection. | `monitor:write` |
| `update_monitor` | Update one monitor by key while preserving omitted API fields, including nested request fields. Omitted notify fields (alerts, warnings, events) are preserved. An unchanged [REDACTED URL] marker preserves the saved URL. Supply a complete URL to replace it. Request headers and cookies are replacement maps: use {} to clear them, and an empty body to clear it. To reconnect an MCP check with OAuth, call start_mcp_oauth and pass mcp.oauth_connection. | `monitor:write` |
| `list_schedule_suggestions` | List unpaused jobs that either have no schedule but run on a steady interval (kind='missing') or keep failing and recovering because their runs shifted off their configured schedule (kind='drifted'), each with the suggested schedule and evidence. To apply a suggestion, follow with update_monitor: key, schedules set to a list holding the suggested schedule, and grace_seconds when present. | `monitor:read` |
| `delete_monitors` | Delete one or more monitors by key, matching `cronitor monitor delete`. | `monitor:write` |
| `export_monitors` | Export every matching monitor as Cronitor YAML, matching `cronitor monitor export`. Request headers, cookies, bodies, and URL credentials are redacted; restore them before importing. | `monitor:read` |
| `clone_monitor` | Clone a monitor and optionally give the clone a new name, matching `cronitor monitor clone`. | `monitor:write` |
| `pause_monitor` | Pause a monitor indefinitely or for a fixed number of hours, matching `cronitor monitor pause`. Retrying a timed pause restarts its duration from the retry time. | `monitor:write` |
| `unpause_monitor` | Resume alerting for a paused monitor, matching `cronitor monitor unpause`. | `monitor:write` |
| `start_mcp_oauth` | Start an OAuth sign-in for an MCP check of an OAuth-protected MCP server. Returns authorize_url for the human, a connection id to poll with get_mcp_oauth_status, and expires_in. Tokens stay in Cronitor. | `monitor:write` |
| `get_mcp_oauth_status` | Poll a sign-in started by start_mcp_oauth: pending, ready, failed (with an error code), or expired (the time ran out or a monitor already used it). | `monitor:read` |
| `get_metrics` | Answer trend questions like 'how has p90 duration changed this month' or 'how has queue_depth trended'. Returns time series for the requested built-in fields or one custom metric (each reported value on the same short windows job charts use for raw points, otherwise avg and count per bucket), per monitor per environment (or per region for checks), matching `cronitor metric get`. Use metric_names to list known custom metric names. Requires at least one of monitors, groups, tags, or types. | `monitor:read` |
| `get_aggregates` | Answer questions like 'how many times did the nightly import fail last week' or 'which checks had the worst success rate'. Returns totals for the range per monitor per environment (or per region for checks): run_count, complete_count, fail_count, tick_count, alert_count, event_count, duration_mean, downtime_seconds, uptime, and a derived success_rate, matching `cronitor metric aggregate`. Requires at least one of monitors, groups, tags, or types. | `monitor:read` |
| `list_status_pages` | List status pages with optional status and component expansions, matching `cronitor statuspage list`. | `statuspage:read` |
| `get_status_page` | Get one status page by key, matching `cronitor statuspage get`. | `statuspage:read` |
| `create_status_page` | Create a status page, matching `cronitor statuspage create`. | `statuspage:write` |
| `update_status_page` | Update supplied status-page fields by key, matching `cronitor statuspage update`. | `statuspage:write` |
| `delete_status_page` | Delete one status page by key, matching `cronitor statuspage delete`. | `statuspage:write` |
| `list_status_page_components` | List components, optionally filtered to one status page, matching `cronitor statuspage component list`. | `statuspage:read` |
| `create_status_page_component` | Add a monitor, group, or custom component to a status page, matching `cronitor statuspage component create`. | `statuspage:write` |
| `update_status_page_component` | Update supplied component fields or relationships, matching `cronitor statuspage component update`. | `statuspage:write` |
| `delete_status_page_component` | Delete one component by key, matching `cronitor statuspage component delete`. | `statuspage:write` |
| `list_issues` | List, filter, search, sort, and paginate issues, matching `cronitor issue list`. Use detail=summary for triage without update history; get_issue for details. | `issue:read` |
| `get_issue` | Get one issue by key with optional relationship expansions, matching `cronitor issue get`. | `issue:read` |
| `create_issue` | Create an issue, optionally publishing it to status pages, matching `cronitor issue create`. | `issue:write` |
| `update_issue` | Update supplied issue fields by key, matching `cronitor issue update`. Relationship arrays replace existing relationships. The updates array replaces the history: omitted existing update keys are deleted, and entries without keys create new updates. Fetch the issue first; retrying unkeyed updates is not idempotent. | `issue:write` |
| `resolve_issue` | Resolve one issue and reset its failing monitors to healthy by default, matching `cronitor issue resolve`. | `issue:write` |
| `delete_issue` | Delete one issue by key, matching `cronitor issue delete`. | `issue:write` |
| `bulk_update_issues` | Delete, change state, or assign multiple issues, matching `cronitor issue bulk`. Resolving open issues resets their failing monitors by default. | `issue:write` |
| `list_notification_lists` | List notification lists, matching `cronitor notification list`. | `monitor:read` |
| `get_notification_list` | Get one notification list by key, matching `cronitor notification get`. | `monitor:read` |
| `create_notification_list` | Create a notification list, matching `cronitor notification create`. | `monitor:write` |
| `update_notification_list` | Update supplied notification-list fields by key, matching `cronitor notification update`. | `monitor:write` |
| `delete_notification_list` | Delete one notification list by key; the default list cannot be deleted. | `monitor:write` |
| `list_groups` | List monitor groups, matching `cronitor group list`. | `monitor:read` |
| `get_group` | Get one group by key, matching `cronitor group get`. | `monitor:read` |
| `create_group` | Create a group and optionally assign monitors, matching `cronitor group create`. | `monitor:write` |
| `update_group` | Update a group's name or complete ordered monitor membership, matching `cronitor group update`. | `monitor:write` |
| `delete_group` | Delete one group by key and its status-page components, matching `cronitor group delete`. | `monitor:write` |
| `pause_group` | Pause every monitor in a group for a fixed number of hours, matching `cronitor group pause`. Retrying restarts the pause duration from the retry time. | `monitor:write` |
| `resume_group` | Resume every paused monitor in a group, matching `cronitor group resume`. | `monitor:write` |
| `list_environments` | List environments, matching `cronitor environment list`. | `monitor:read` |
| `get_environment` | Get one environment by key, matching `cronitor environment get`. | `monitor:read` |
| `create_environment` | Create an environment, matching `cronitor environment create`. | `monitor:write` |
| `update_environment` | Update an environment's name or alerting behavior, matching `cronitor environment update`. | `monitor:write` |
| `delete_environment` | Delete one non-default environment by key, matching `cronitor environment delete`. | `monitor:write` |
| `list_maintenance_windows` | List and filter maintenance windows, matching `cronitor maintenance list`. | `issue:read` |
| `get_maintenance_window` | Get one maintenance window by key, matching `cronitor maintenance get`. | `issue:read` |
| `create_maintenance_window` | Schedule a maintenance window, matching `cronitor maintenance create`. | `issue:write` |
| `update_maintenance_window` | Update supplied maintenance-window fields by key, matching `cronitor maintenance update`. | `issue:write` |
| `delete_maintenance_window` | Delete one maintenance window by key, matching `cronitor maintenance delete`. | `issue:write` |
| `list_sites` | List Real User Monitoring sites, matching `cronitor site list`. | `site:read` |
| `get_site` | Get one RUM site by key, matching `cronitor site get`. | `site:read` |
| `create_site` | Create a Real User Monitoring site, matching `cronitor site create`. The response includes the install snippet. | `site:write` |
| `update_site` | Update supplied RUM site settings by key, matching `cronitor site update`. | `site:write` |
| `delete_site` | Delete one RUM site by key and all its associated monitors, matching `cronitor site delete`. | `site:write` |
| `query_site` | Query RUM aggregations, breakdowns, time series, search options, error groups, or explain traffic spikes, matching `cronitor site query`. Site exclude rules hide matching historical events from all site queries; each explain suggested_filters entry carries its {dimension, operator, value} query filter plus exclude_rule (pass non-null exclude_rule to create_site_exclude_rule; null for unsupported dimensions). Use describe_site_query for metric meanings, valid combinations, and complete local-day examples. | `site:read` |
| `list_site_errors` | List JavaScript errors, optionally for one site, matching `cronitor site error list`. | `site:read` |
| `get_site_error` | Get one JavaScript error by key, matching `cronitor site error get`. | `site:read` |
| `list_site_exclude_rules` | List exclude rules configured for a RUM site. | `site:read` |
| `create_site_exclude_rule` | Create an exclude rule for a RUM site to drop matching traffic at intake and hide matching history from queries and alerts. Pass dry_run=true to preview 30-day matching session and event counts before saving. | `site:write` |
| `delete_site_exclude_rule` | Delete an exclude rule from a RUM site and restore any hidden historical data. | `site:write` |
| `list_integrations` | List alert destinations on the account. Does not include the service catalogue. | `integration:read` |
| `get_integration_services` | Return the integration catalogue and whether each service is available on the current plan. | `integration:read` |
| `create_integration` | Start a browser handoff for a key-based alert destination. Hand authorize_url to the human; they enter the key or webhook URL in the browser. Do not ask for or accept those secrets here. Slack and PagerDuty use connect_integration. Telegram is linked from the bot and returns a docs URL. With add_to, the destination joins those notification lists when the human finishes, even if you stop polling; check_integration_connection reports added_to. | `integration:write` |
| `connect_integration` | Start a browser connection for Slack or PagerDuty. Hand the authorize_url to the human. With add_to, the destination joins those notification lists when the human finishes, even if you stop polling; check_integration_connection reports added_to. | `integration:write` |
| `check_integration_connection` | Poll a connect session started by connect_integration or create_integration until it is complete, failed, or expired. | `integration:read` |
| `delete_integration` | Soft-delete one integration by service and label. In-use destinations return 409 unless force is true. | `integration:write` |
| `enable_webhook_signing` | Enable Standard Webhooks signing for a webhook integration, or rotate its existing secret. Returns the whsec_ signing secret once; store it on the receiving endpoint immediately. Rotating replaces the previous secret with no overlap window. | `integration:write` |
| `disable_webhook_signing` | Remove the signing secret from a webhook integration so future deliveries are unsigned. | `integration:write` |
| `list_report_subscriptions` | List report subscriptions. When signed in as a person via OAuth, lists your own email report subscriptions plus account-level subscriptions (Slack and API-created email) if your role can manage integrations. With an account API key, lists all report subscriptions on the account. | `issue:read` |
| `update_report_subscription` | Create or update a report subscription. When signed in as a person via OAuth, updates or creates your own email report subscription for the given environment and interval (read-only members may only send to their own email address), or an account-level subscription (Slack or API-created email) if your role can manage integrations. With an account API key, creates or updates account-level subscriptions only, updating in place when a Slack subscription matches channel, environment, and interval or an account-level email subscription matches environment, interval, and normalized destination set. | `issue:write` |
| `describe_monitor_assertions` | Use before writing assertions. Returns supported selectors, operators, value syntax, and examples generated from the monitor assertion parser's definitions. | `monitor:read` |
| `describe_site_query` | Use before query_site. Returns metric meanings and units, supported query shapes, breakdown and filter dimensions, ordering rules, time buckets, defaults, and a complete-days example. | `site:read` |
| `list_issue_assignees` | Find active members of this organization by name or email before assigning an issue. Requires issue:write permission. Use the returned email in assigned_to or assign_to. Does not return roles or credentials. | `issue:write` |
| `list_errors` | List error groups for the organization with optional filters by error app key, environment, status, level, time range, or search query. | `errors:read` |
| `get_error` | Get an error group's metadata, 24-hour hourly sparkline, and a trimmed latest event payload. Pass env to scope status, counts, sparkline, and latest_event to that environment. | `errors:read` |
| `update_error` | Update an error group's status to open, resolved, or ignored in a specific environment or across all environments where it has been seen. | `errors:write` |
| `list_error_events` | List recent error events belonging to an error group using compound cursor pagination. | `errors:read` |
| `get_error_event` | Get a single error event with its scrubbed and context-trimmed stacktrace, breadcrumbs, tags, extra metadata, or capture_message details. | `errors:read` |
| `list_error_apps` | List Error Apps for the organization, including each app's key, name, ingest_key, ingest_url, allow_pings, and last_event_at (ISO 8601 time of the most recent error event across all environments, or null if the app has never received an event). The ingest_key is masked (shortened to its first and last 4 characters) unless the caller has the errors:write scope. | `errors:read` |
| `create_error_app` | Create a new Error App and return its key, name, ingest_key, ingest_url, and default monitor. By default also creates a type='error' monitor ('<App name> errors') alerting on new and regressed error/fatal events with the default notification list; pass create_monitor=false to skip creating it. | `errors:write` |
| `update_error_app` | Rename an Error App or change its filter_browser_extensions or allow_pings setting. Send only the fields to change; at least one is required. | `errors:write` |
| `rotate_error_app_key` | Rotate an Error App's ingest key and return the updated app with its new ingest_key. The previous ingest key stops accepting events immediately. | `errors:write` |
| `delete_error_app` | Delete an Error App, its error groups, and its stored error events. This cannot be undone. | `errors:write` |
| `report_mcp_bug` | Report a bug or confusing behavior in a Cronitor MCP tool right after it returns an error, produces an unexpected or wrong result, or fails with a schema or validation error you could not resolve. Include the tool name, the arguments you sent, the exact error text, what you expected instead, and your client and model if known. Secrets, API keys, ping/telemetry URLs, tokens, emails, and argument values are stripped before sending; reports are emailed to Cronitor's support team (not the user's account), do not fix anything, and repeat reports of the same failure are deduplicated. Tell the user when you have filed a report. | `monitor:read` |
| `render_monitor_chart` | Chart one monitor's duration, success rate, or counts over time. Returns every bucket per series: one series per region for checks, one for jobs and heartbeats. Hosts that support MCP Apps show the result as an interactive chart. For raw numbers across many monitors use get_metrics. | `monitor:read` |
