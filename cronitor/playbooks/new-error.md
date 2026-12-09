# New error

**You own one error group, from "it appeared" to "a person knows what it is and what happens next".**

## 1. Find it and read it

```text
list_errors({"env": "production", "status": "open", "order_by": "-first_seen", "page_size": 25})
get_error({"key": "err_0123456789abcdef", "env": "production"})
list_error_events({"key": "err_0123456789abcdef", "env": "production", "limit": 20})
get_error_event({"key": "err_0123456789abcdef", "event_id": "0123456789abcdef0123456789abcdef"})
```

```bash
curl -su "$CRONITOR_API_KEY:" "https://cronitor.io/api/errors?env=production&status=open&orderBy=-first_seen"
curl -su "$CRONITOR_API_KEY:" "https://cronitor.io/api/errors/err_0123456789abcdef?env=production"
curl -su "$CRONITOR_API_KEY:" "https://cronitor.io/api/errors/err_0123456789abcdef/events?env=production&limit=20"
```

CronitorCLI has no errors command.

- From an alert: take `error.key` and `environment` from the payload. A spike alert has `error.top` instead, up to three groups, each with a `key`.
- From a title only: `list_errors({"q": "KeyError", "env": "production", "status": "open"})`.

| Field on `get_error` | Tells you |
| --- | --- |
| `title`, `type`, `culprit` | What was raised, and where |
| `first_seen`, `last_seen`, `event_count`, `sparkline` | How new, how often, and the last 24 hours by hour |
| `handled` | `false`: it escaped the application's own handling |
| `first_release`, `last_release` | The release it started in, when the SDK sends one |
| `status` | `open`, `resolved` or `ignored` in this environment |
| `latest_event` | Stack trace, breadcrumbs, request, tags. Trimmed and scrubbed |

## 2. Classify

| It is | You can tell because | Do |
| --- | --- | --- |
| New | `first_seen` is recent; the alert is for `error.new` | Report now |
| A regression | It was `resolved` and came back; the alert is for `error.regressed` | Report now, and name the fix that did not hold |
| A spike | The alert is for `error.count` or `error.group_count`, or the sparkline jumps | Report now. Many groups at once usually means a dependency or a deploy |
| Old and steady | `first_seen` is long ago, sparkline flat | Hold for the next sweep |
| Noise | A client aborting, a bot, a health check | Hold, and propose ignoring it |

More urgent: `handled` is `false`, `level` is `fatal`, the code takes money or writes data, or `first_release` just shipped.

## 3. Find the cause

Read-only. Start at the top frame in the application's own code.

```bash
git log --oneline -5 -- billing/charge.py     # what changed at the error location
git diff 2026.12.2..2026.12.3 -- billing/     # what first_release changed
```

```text
list_failing_monitors({"env": "production"})
list_issues({"monitor": ["billing-errors"], "state": ["unresolved"], "detail": "summary"})
```

The first shows whether something else broke at the same minute. The second shows whether a person already has this: an open issue with `assigned_to` set means add your finding to their thread and stop.

## 4. Close it

After the fix is deployed and `get_error` shows no events since:

```text
update_error({"key": "err_0123456789abcdef", "status": "resolved", "env": "production"})
```

```bash
curl -su "$CRONITOR_API_KEY:" -X PATCH -H "Content-Type: application/json" \
  -d '{"status": "resolved", "env": "production"}' https://cronitor.io/api/errors/err_0123456789abcdef
```

`resolved` closes the error's open issues and sends a recovery alert; an event 60 seconds or more later alerts again as a regression. `ignored` closes them with no alert and the error stays silent until reopened: always ask. `open` undoes either.

## Reply

```text
New error in Billing API, production: KeyError: token.
41 events since 14:02 UTC, unhandled, first in release 2026.12.3.
Cause: billing/charge.py:88 reads card["token"]; requests from the 2026.12.3 mobile client send "payment_token". Seen in 5 of 5 events.
I can open a pull request that accepts both fields. Should I?
https://cronitor.io/app/errors/err_0123456789abcdef
```

Line 3 says what you observed and what you infer. No cause yet: say what you ruled out and what you are checking next.

## Mistakes

| Mistake | Fix |
| --- | --- |
| Leaving out `env` on `get_error` or `list_errors` | Counts and status mix every environment |
| `update_error` without `env` | It changes the status in every environment |
| Resolving to stop the alert | Resolve only after the fix is live |
| Wrapping the line in `try/except` and moving on | Fix the condition, or say why it cannot be fixed here |
| Asking a person to paste the request body | Bodies, cookies and sensitive headers are removed on purpose |

No Error App yet (`list_error_apps({})` is empty): "Add error tracking" in `SKILL.md`.
