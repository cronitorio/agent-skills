# Sweep

**You own the report. Read the whole account, change nothing, say what changed.**

## 1. Read

```text
list_failing_monitors({"env": "production"})
list_issues({"state": ["unresolved"], "env": "production", "order_by": "-started", "detail": "summary"})
list_errors({"env": "production", "status": "open", "order_by": "-first_seen", "page_size": 25})
get_aggregates({"types": ["job", "check", "heartbeat"], "time": "24h", "env": "production"})
list_monitors({"state": ["paused"], "env": "production", "detail": "summary"})
list_maintenance_windows({"ongoing": true, "upcoming": true, "with_monitors": true})
```

```bash
cronitor monitor list --state failing --env production
cronitor issue list --state unresolved --env production
cronitor metric aggregate --type job,check,heartbeat --time 24h --env production
cronitor monitor list --state paused --env production
cronitor maintenance list --ongoing --with-monitors
curl -su "$CRONITOR_API_KEY:" "https://cronitor.io/api/errors?env=production&status=open&orderBy=-first_seen&pageSize=25"
```

CronitorCLI has no errors command, hence the `curl`. Add `--format json` to a CLI line for the API response.

## 2. Pick out what matters

| From | Report when |
| --- | --- |
| `list_failing_monitors` | Always. `failing_since` (unix seconds) inside the window means it is new |
| `list_issues` | A row's own `state` is `unresolved` and `assigned_to` is empty: nobody has it |
| `list_errors` | `first_seen` is inside the window, or `sparkline` is climbing |
| `get_aggregates` | Against the window before: `success_rate` fell, `fail_count` rose, `duration_mean` is 1.5 times higher, or `run_count` halved |
| Paused monitors | Every time, until a person says the pause is meant to stay |
| Maintenance windows | One is open or starts soon |

## 3. What changed since last time

```bash
mkdir -p .cronitor && touch .cronitor/failing.last
cronitor monitor list --state failing --env production --page-size 1000 --format json \
  | jq -r '.monitors[].key' | sort > .cronitor/failing.now
comm -13 .cronitor/failing.last .cronitor/failing.now   # failing now, was not last time
comm -23 .cronitor/failing.last .cronitor/failing.now   # was failing, is not now
mv .cronitor/failing.now .cronitor/failing.last
```

With MCP only, write the `key` values from `list_failing_monitors` to the same file. A key that left the list recovered or was paused: check the paused list first.

## Variations

**Is anything wrong right now?** `get_status({"env": "production"})`, or the first CLI line above.

**One monitor moved.**

```text
get_metrics({"monitors": ["checkout-api"], "fields": ["duration_p95", "success_rate"], "time": "7d", "env": "production"})
get_monitor({"key": "checkout-api", "env": "production", "with_events": true})
```

```bash
cronitor metric get --monitor checkout-api --field duration_p95,success_rate --time 7d --env production
cronitor monitor list --search checkout-api --with-events --env production
```

**After a deploy.** Steps 1 and 2 for the last hour: leave `time` out of `get_aggregates` (it then covers the last hour), and use `--time 1h` on the CLI.

**Weekly.** `"time": "7d"` and `--time 7d`.

**The account has sites.**

```text
describe_site_query({})
query_site({"site": "SITE_KEY", "type": "aggregation", "time": "24h", "metrics": ["session_count", "error_count", "web_vital_lcp_p50"], "compare": true})
query_site({"site": "SITE_KEY", "type": "explain", "time": "24h", "metrics": ["session_count"]})
```

```bash
cronitor site query --site SITE_KEY --type aggregation --metric session_count,error_count,web_vital_lcp_p50 --time 24h --compare
```

`explain` is MCP only.

## Reply

One message. Lead with what changed. Leave out empty sections.

```text
Cronitor sweep, production, last 24h

Needs a person:
- nightly-export failing since 02:00 UTC, exit code 1: db-replica-2 refused connections. Nobody has it.

Changed since last sweep:
- New error in Billing API: KeyError: token, 41 events, unhandled.
- checkout-api fail_count 4, was 0.

Quiet on purpose:
- weekly-report paused.

Checked: 42 monitors, 1 failing, 1 paused; 1 open issue; 1 new error.
```

All clear is one line: `Cronitor sweep, production, last 24h: 42 monitors passing, no open issues, no new errors.`

## Mistakes

| Mistake | Fix |
| --- | --- |
| Treating `state: ["unresolved"]` as "nobody has it" | That filter returns every open issue. Read each row's own `state` and `assigned_to` |
| Leaving out `env` | You get the default environment only |
| `cronitor status` or `cronitor monitor get` with `--env` | Both read the default environment whatever `--env` says. Use `cronitor monitor list --search KEY --env ENV` |
| `get_aggregates` with no selector | Pass one of `monitors`, `groups`, `tags`, `types` |
| `list_errors` `start`/`end` to find new errors | They filter on `last_seen`. Sort by `-first_seen` and compare `first_seen` |
| `get_metrics` with `fields` and `metric` together | One of `fields`, `metric` or `metric_names` per call |
| Reporting a paused monitor as recovered | It left the failing list because it was paused |
| An all-clear after a call failed | Say which check did not run |

Next: `new-error.md` for each new error, `incident.md` for what needs a person, `routines.md` to run this on a schedule.
