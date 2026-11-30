---
description: >-
  How to export CollieAi logs programmatically — authenticating against the
  Logs API, applying filters (event type, status, direction, date range,
  full-text search), and paginating a stable export to NDJSON or CSV.
icon: file-export
---

# Exporting logs via the API

The dashboard's Logs page is backed by an HTTP API you can call directly to export filtered logs — for archiving, offline analysis, or feeding your SIEM.

{% hint style="info" %}
**Key points**

* Exports use your **dashboard account** (email + password, then the 6-digit code CollieAi emails you), not a `clai_*` API key — the Logs API is scoped to the projects your account owns.
* A session lasts 7 days. The script can save it, so a scheduled export needs a person to enter a code once a week.
* Filters compose: values within one dimension are OR'd, different dimensions are AND'd, and any dimension can be flipped to *exclude* mode.
* Pagination freezes a **snapshot** against newer rows, and the included script runs a count-drift diagnostic that catches most page-shift incidents loudly. Exporting a closed time window fully in the past reduces the residual risk further — see the pagination note for what is and isn't guaranteed.
* A ready-to-run export script (Python, no dependencies) is included below.
{% endhint %}

## Authentication

Signing in takes two requests: the password, then the code CollieAi emails to
your address.

```
POST https://app.collieai.io/auth/email/login
Content-Type: application/json

{"email": "you@example.com", "password": "..."}
```

The response names the sign-in, and the code goes to your email:

```json
{"code_required": true, "challenge": "k3Vq9wX1pZ7tR2mN8bL5cH4dF6gJ0sYe"}
```

```
POST https://app.collieai.io/auth/email/code
Content-Type: application/json

{"challenge": "k3Vq9wX1pZ7tR2mN8bL5cH4dF6gJ0sYe", "code": "123456"}
```

This response sets an `auth_token` cookie. Send it on every subsequent request: `Cookie: auth_token=<value>`. The session lasts 7 days, so sign in once per export run, not once per page — or save the cookie and reuse it for the week. The cookie gives full access to your dashboard account: keep it like a password.

The code works for 10 minutes; five wrong codes end the sign-in. An account gets at most 10 codes per hour, and wrong passwords are limited to 5 per minute per email. See [Authentication](../getting-started/authentication.md#sign-in-code) and the [Auth API](../api-reference/auth.md#post-auth-email-code).

{% hint style="warning" %}
Because the code arrives by email, a job without a person cannot sign in on its own. Sign in once in a terminal and reuse the session (the script's `--session-file`), and renew it within 7 days.

If your account uses Google Sign-In only, set a password first (account settings) — the programmatic login endpoint authenticates by email and password.
{% endhint %}

## The export endpoint

```
GET https://app.collieai.io/logs/api?project_id=<PROJECT_ID>&...
```

Returns JSON: `{"logs": [...], "total": N, "page": 1, "page_size": 50, "status_counts": {...}, "snapshot": "<timestamp>", ...}`. `total` and `status_counts` (the entries per status: `success`, `blocked`, `monitoring`, `error`) count the whole result, not the page. Each log row carries the full metadata you see in the dashboard — event type, direction, latency breakdown, tokens, triggered rules, block status, request/response bodies (subject to your retention settings), and more. Rows also carry `correlation_id` (the id that pins one turn; on a LiteLLM row, the LiteLLM call's id), `sdk_origin` (the SDK method that created the job), `chunk_sequence` and `chunk_is_final` (a stream chunk's position, and whether it was the last), `file_monitored` (true on a `file_analysis` entry when one of its files was decided `monitor` or `block`; false on every other entry), and `pseudonymized` (on a proxy request that an enforcing [stand-in](../security-rules/detecting-pii/pseudonymization.md) rule checked and let through, how many distinct values were replaced with stand-ins in the logged request — `0` when none was found — whatever happened next: an output rule blocked the reply, the provider failed, or the request failed before it was sent; on a [LiteLLM guardrail](../integrations/litellm.md#stand-ins) pre-call entry answered with stand-ins, how many distinct values were replaced; null on every other entry, a refused request included).

### Filters

| Parameter | Meaning |
| --- | --- |
| `date_from` / `date_to` | ISO timestamp (`2026-08-12T00:00:00Z`) or calendar date (`2026-08-12`). Timestamp bounds are half-open on the right (`[from, to)`); calendar dates are inclusive. |
| `status` | Repeatable: `success`, `blocked`, `error`, `monitoring`. `monitoring` also covers a LiteLLM detection, and a `file_analysis` entry that was not blocked but has a file decided `monitor` or `block`, as the dashboard's Status filter does. |
| `event_type` | Repeatable — any event type from the [Logs](logs.md) page, e.g. `chat.completion`, `job.outbound_filtered`, `chunk_submit`. |
| `direction` | Repeatable: `inbound`, `outbound`. |
| `model` | Repeatable — model names as recorded in the logs. |
| `source` | Repeatable — traffic source classification (e.g. `playground`). |
| `<dimension>_mode=exclude` | Flips that dimension's values to "everything except". Example: `source=playground&source_mode=exclude` exports everything **but** Playground traffic. |
| `search` | Case-insensitive substring search — matches request/response bodies **and** metadata (model, error messages, rule containers, job/request/event IDs). Minimum 2 characters; shorter terms are ignored by the API. |
| `has_rules` | `yes` (only rows with triggered rules) or `no`. Any other value is ignored. The export script accepts `--has-rules true\|false` and maps it to this wire contract. |
| `duration_min` / `duration_max` | Milliseconds. |
| `tokens_min` / `tokens_max` | Total tokens. |
| `conversation_id` | Restrict to one conversation thread, ordered oldest-first. The export script sends no `before` for a thread, so its thread exports are not snapshot-frozen. |
| `event_id` / `ts` | One entry by its id. Add the entry's own timestamp as `ts` to look it up at that instant; `ts` without `event_id` returns `422`. |
| `context_status` | Repeatable — context-analysis outcome facet (same exclude-mode support). |
| `collapse_streams` | `true` (dashboard default: finished chunk streams collapse to their terminal row) or `false` (every chunk row). **For archival/SIEM exports use `false`** — the script defaults to it. |

Repeating a parameter builds an OR set within that dimension (`status=blocked&status=error`); different dimensions combine with AND. For the closed-vocabulary facets (`status`, `direction`, `context_status`, `source`) an unknown value returns `422` with the list of allowed values; `model` and `event_type` are open vocabularies — an unknown value simply matches nothing.

### Stable pagination

Page through results with `page` and `page_size` (1 to 200; a larger `page_size` returns `422`). The first response includes a `snapshot` timestamp — the newest entry of the whole result, or `null` when nothing matches. Pass it back as `before` on every subsequent page. This freezes the export window against rows arriving with **newer** timestamps.

{% hint style="warning" %}
The freeze is not absolute: asynchronous writes can land with timestamps at or before the snapshot and shift offset-based pages. When run without `--max-rows`, the export script exits non-zero if the exported count differs from the matched total. Treat that as a **drift diagnostic, not a completeness proof** — a shift can duplicate one row and drop another while keeping the count.

Exporting a closed historical window (`date_from`/`date_to` fully in the past, once ingestion for that period has settled) **reduces** the risk, but does not guarantee completeness either: `date_to` bounds the event timestamp, not when the row was actually inserted, so a backdated insert can still land inside a past window during or after your export. A true guarantee would need a server-side snapshot/ingestion watermark; re-running the same window later and comparing counts is the practical cross-check. A failed run never touches an existing output file.
{% endhint %}

## Export script

A self-contained script (Python 3.8+, standard library only) that logs in, asks for the emailed code, applies your filters, paginates with the snapshot freeze, and writes NDJSON or CSV:

{% file src="../.gitbook/assets/collieai_export_logs.py" %}

Examples:

```bash
export COLLIEAI_PASSWORD='...'

# Blocked + errored requests for a date range, as CSV
python3 collieai_export_logs.py \
  --email you@example.com --project-id <PROJECT_ID> \
  --date-from 2026-08-01T00:00:00Z --date-to 2026-08-12T00:00:00Z \
  --status blocked --status error \
  --format csv --out logs.csv

# Everything except Playground traffic that mentions "invoice", as NDJSON
python3 collieai_export_logs.py \
  --email you@example.com --project-id <PROJECT_ID> \
  --source playground --exclude source \
  --search "invoice" --out logs.ndjson
```

The script asks for the code from the email in the terminal. To run exports on a schedule, sign in once by hand with `--session-file`: the script saves the session there (readable only by you) and the scheduled runs reuse it with no password or code. When the session expires after 7 days, a run without a terminal stops with an error before signing in; run the script by hand once to renew it.

```bash
# Once, in a terminal: enter the code, the session is saved
python3 collieai_export_logs.py \
  --email you@example.com --project-id <PROJECT_ID> \
  --session-file ~/.collieai-session --date-from 2026-10-01 --out logs.ndjson

# Scheduled runs within the next 7 days: no password, no code
python3 collieai_export_logs.py \
  --email you@example.com --project-id <PROJECT_ID> \
  --session-file ~/.collieai-session --date-from 2026-10-01 --out logs.ndjson
```

The script prints the matched total and the snapshot timestamp to stderr, then streams rows into a temp file that atomically replaces `--out` only on a clean finish — a failed export never truncates an existing archive. (The atomicity applies to file outputs; with `--out -` rows stream straight to stdout and a failed run may have emitted a partial export.) Defaults chosen for archival use: `--collapse-streams false` (every chunk row), output files end up with `0600` permissions, and CSV cells that begin with `=`, `+`, `-`, or `@` are neutralized with a leading quote so spreadsheets don't execute them as formulas (`--raw-csv` disables this).

## Retention

Each row carries `body_retention_at` — after that moment the request/response **bodies** are cleared while the log entry itself (metadata, rules, status) remains. Export before the retention deadline if you need full bodies.
