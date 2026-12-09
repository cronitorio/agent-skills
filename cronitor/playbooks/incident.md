# Incident

**You own the thread. One per problem. Say what broke, why and what happens next, and speak again only when something changes.**

## 1. Read the state now

The alert may be minutes old.

```text
get_status({"key": "checkout-api", "env": "production"})
get_monitor({"key": "checkout-api", "env": "production", "with_events": true})
get_issue({"key": "K3xQ9", "with_monitor_details": true})
```

```bash
cronitor monitor list --search checkout-api --with-events --env production
cronitor issue get K3xQ9 --with-monitor-details
```

From an alert payload: `id` is the monitor key, the last segment of `issue_url` is the issue key, `type` is `Alert` or `Recovery`. Both carry the same `dedup_key`: same key, same problem, same thread. `get_status` returns `state` (`passing`, `failing`, `paused`), `latest_event` and `failing_rules`. Passing already: go to step 6.

## 2. Who already knows, and how fast

```text
get_monitor({"key": "checkout-api"})
get_notification_list({"key": "default"})
list_issues({"state": ["unresolved"], "env": "production", "detail": "summary"})
```

```bash
cronitor monitor get checkout-api
cronitor notification get default
cronitor issue list --state unresolved --env production
```

`notify` on the monitor lists its notification lists; empty means `default`. Those people have the alert: reply in the same place.

| Tier | Do | When |
| --- | --- | --- |
| Wake a person | Reach them the way the `Wake a person` setting says, now | Only what that setting names |
| Tell the team now | One message to `Report to` | A monitor failing, or a new or regressed error, in a watched environment; an open issue nobody has |
| Hold | Put it in the next sweep report | Other environments; a failure that recovered; a paused monitor; a number that drifted |

`failing_since` and `tags` from `list_failing_monitors` answer "tagged critical, failing for 10 minutes". An issue row with `state` `unresolved` and no `assigned_to` answers "nobody on it". Cronitor has no tool that pages someone: use the messaging tool your human gave you, or say you have none.

## 3. First notice

Send it when you know the cause, or after a few minutes of looking. Do not repeat the alert. Several monitors failing from one cause get one message.

```text
checkout-api is failing from Frankfurt and Dublin only, since 08:32 UTC.
The 08:30 deploy renamed the health check path the EU load balancer uses, so the app is up and the balancer marks it down. Observed in the deploy diff and the check's failing regions.
Should I open a pull request that changes the path back?
```

No cause yet: say what you checked, what you have not confirmed, and what you are checking next.

## 4. Keep the issue current

`update_issue` replaces `updates` whole. Send every existing update back with its `key`, plus the new one without a key:

```text
get_issue({"key": "K3xQ9"})
update_issue({"key": "K3xQ9", "state": "identified", "updates": [{"key": "EXISTING_UPDATE_KEY", "timestamp": "2026-12-05T08:41:00Z", "state": "investigating", "message": "Failing from EU regions only."}, {"timestamp": "2026-12-05T08:52:00Z", "state": "identified", "message": "The 08:30 deploy renamed the EU health check path."}]})
```

```bash
cronitor issue update K3xQ9 --data '{"state": "identified", "updates": [{"key": "EXISTING_UPDATE_KEY", "timestamp": "2026-12-05T08:41:00Z", "state": "investigating", "message": "Failing from EU regions only."}, {"timestamp": "2026-12-05T08:52:00Z", "state": "identified", "message": "The 08:30 deploy renamed the EU health check path."}]}'
```

States: `unresolved`, `investigating`, `identified`, `monitoring`, `resolved`. Who has it: `list_issue_assignees({"search": "dana"})`, then `update_issue({"key": "K3xQ9", "assigned_to": "dana@example.com"})`.

## 5. Status page

Public. Show the exact words, publish after a yes.

```text
list_status_pages({})
list_status_page_components({"statuspage": "STATUS_PAGE_KEY", "with_status": true})
update_issue({"key": "K3xQ9", "statuspages": ["STATUS_PAGE_KEY"], "affected_components": ["COMPONENT_KEY"], "updates": [{"timestamp": "2026-12-05T09:00:00Z", "state": "investigating", "message": "Checkout is failing for some customers in Europe. Orders already placed are not affected. Next update by 09:30 UTC."}]})
create_issue({"name": "Checkout failing in Europe", "state": "investigating", "severity": "minor_outage", "statuspages": ["STATUS_PAGE_KEY"], "affected_components": ["COMPONENT_KEY"], "updates": [{"timestamp": "2026-12-05T09:00:00Z", "state": "investigating", "message": "Checkout is failing for some customers in Europe."}]})
```

```bash
cronitor statuspage list --with-components
cronitor statuspage component list --statuspage STATUS_PAGE_KEY --with-status
```

`update_issue` when the issue exists; `create_issue` when no monitor covers the problem. `severity`: `outage`, `minor_outage`, `degraded_performance`, `maintenance`, `operational`, `missing_data`. Customer wording has no hostnames, stack traces, names or guesses.

## 6. Recovery

`get_status({"key": "checkout-api", "env": "production"})`, then:

```text
checkout-api is passing again from Frankfurt and Dublin since 08:56 UTC, after 24 minutes. The path change is merged and deployed.
Left to do: add the EU health check to the deploy checklist.
```

A monitor's recovery resolves its own issue. Resolving an open issue manually resets its failing monitors to healthy by default (pass `reset_monitors: false`, or `--no-reset` in the CLI, to leave them failing). If the incident was public, draft the `resolved` update and ask before publishing.

## Planned work

A maintenance window stops alerts for a set time and ends by itself. Ask first.

```text
create_maintenance_window({"name": "Database upgrade", "start": "2026-12-06T02:00:00Z", "end": "2026-12-06T03:00:00Z", "monitors": ["nightly-export", "checkout-api"]})
```

```bash
cronitor maintenance create --data '{"name": "Database upgrade", "start": "2026-12-06T02:00:00Z", "end": "2026-12-06T03:00:00Z", "monitors": ["nightly-export", "checkout-api"]}'
```

## Mistakes

| Mistake | Fix |
| --- | --- |
| "checkout-api returned 503." | That is the alert again. Say why, and what happens next |
| `updates` with only the new entry | Every update you leave out is deleted |
| Retrying `update_issue` after a timeout | An update without a `key` is created again. `get_issue` first |
| `statuspages: []` by habit | `[]` unpublishes. Leave the field out to keep it |
| `resolve_issue` on a monitor's issue | Let the monitor's recovery resolve it; manual resolve resets failing monitors unless `reset_monitors: false` |
| A second status page incident | A component with `autopublish` publishes by itself. Check `list_issues({"statuspage": "STATUS_PAGE_KEY", "state": ["unresolved"]})` first |
| Ranking issues by `severity` | Issues a monitor opens have none until a person sets it |
| Adding a person to a notification list so they see it | That changes who is alerted. Ask |
| Pausing a monitor during planned work | A maintenance window, after a yes |

Finding the cause: "Investigate a failure" in `SKILL.md`, or `new-error.md` for an error alert.
