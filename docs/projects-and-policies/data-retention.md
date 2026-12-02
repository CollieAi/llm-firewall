---
description: >-
  How CollieAi data retention works — set per-project body and log retention to
  balance confidentiality with the audit trail needed for GDPR, PCI, and
  compliance.
icon: input-numeric
---

# Data retention

Each project controls how long its log data lives in CollieAI. Two settings, two distinct lifecycles:

| Setting                | Default | Purpose                                                                                                          |
| ---------------------- | ------- | ---------------------------------------------------------------------------------------------------------------- |
| `body_retention_hours` | **48**  | How long `request_body` and `response_body` are kept before being nulled.                                        |
| `log_retention_days`   | **90**  | How long the rest of the log row (metadata, rule firings, tokens, status) is kept before being deleted entirely. |

The split is intentional: bodies are **evidence** for active investigation (false positives, prompt-injection attempts, debugging); metadata is the **audit trail**. They have very different sensitivity profiles, so they get different lifecycles.

{% hint style="info" %}
**Key points**

* Each CollieAi project sets its own data retention, with two independent lifecycles.
* `body_retention_hours` (default 48) controls how long request and response bodies are kept; `log_retention_days` (default 90) controls the metadata audit trail.
* Short body retention protects confidentiality while long metadata retention supports compliance — set `body_retention_hours = 0` to never persist bodies.
* The invariant `body_retention_hours ≤ log_retention_days × 24` is enforced, and changes apply to new logs only.
{% endhint %}

## Why does CollieAi split body and log retention?

Storing every body for 90 days is the worst case for confidentiality — bodies can contain the very secrets a security rule was hired to redact. Conversely, deleting metadata after 48 hours destroys the audit trail you need for compliance.

Keeping bodies short and metadata long lets you investigate something within hours of it happening (false-positive triage, support tickets) while keeping a clean audit trail of _what fired and when_ for as long as your compliance regime requires.

## What a log entry keeps of a rule

A log entry lists the rules that fired — name, type, policy, decision and mode — with what places and counts each
match: where in the message it was (`start`, `end`, the stand-ins' `positions`), how many there were, and what kind
of value it was (the ID type of a card or IBAN, the entity type of a stand-in, the kind of URL violation such as
`denied_domain`), plus a check's verdict, confidence and failure flags. It does not keep the text a rule matched: not
a regex match, a dictionary word, a card number, IBAN or national ID — nor its masked form — a URL, the rule's own
pattern, or a model's explanation. So these details stay for `log_retention_days` without the value itself.

Where the matched text is kept at all, it is only in the request or response body, for as long as the project keeps
bodies — with `body_retention_hours = 0` it is not stored at all. On `/v1/chat/completions` and `/v1/messages` a body
is logged as it was passed on: a value a rule masked appears there masked, and a blocked response is logged without
its text; a blocked request, and text a Monitor rule matched, are logged as received. A job's log entries — the input
and output checks, and each logged chunk of a stream — keep the text as you submitted it, next to the filtered
result, so there the original stays until the body expires — except under an enforcing stand-in rule, whose input
entry logs the stand-ins, or no text for a blocked input. By default (`CHUNK_AUDIT_MODE=summary`) a stream's
accepted chunks are logged only for its first and final submission, so the text of an accepted middle chunk is not
kept; every submission the service refused is logged, with its text; a deployment set to `per_chunk` logs every
submission. On app.collieai.io no other place in the log holds the matched text,
for any rule. The one exception is
a dedicated deployment set up to keep the text the
[Streaming Guard](../security-rules/blocking-threats/streaming-guard.md) flagged, for reviewing false positives:
there that text is in the log entry, stays for `log_retention_days` whatever the body retention, and the Logs search
finds it. The [rule tester](../api-reference/rules.md) and the Playground
still show a rule's full match details at the time of the call, and a job's `triggered_rules` keep them until the
job's content is cleared ([below](#job-records-async-jobs-api)).

## The invariant

```
body_retention_hours ≤ log_retention_days × 24
```

Bodies cannot outlive the log row that holds them. The API returns `422 retention_invariant_violated` if you try to violate this — including for partial updates that would push you over (e.g., reducing `log_retention_days` below the row hours of `body_retention_hours`).

## Special values

* **`body_retention_hours = 0`** — bodies are never persisted. The next ClickHouse merge nulls them within seconds. Useful for high-sensitivity tenants where any pre-redaction storage is unacceptable.
* **`log_retention_days = 365`** — the maximum. Beyond this, customers should be exporting to cold storage rather than relying on the proxy.

## Behavior on change

**Retention changes apply to new logs only.** Existing rows keep the `body_retention_at` and `log_retention_at` they were written with. This avoids a costly mutation across the whole `request_logs` table on every settings change. If you need to _retroactively_ shorten retention on existing rows, contact support — that's a one-shot manual operation, not a setting.

## How it interacts with the dashboard

* **Body search** in the logs UI matches against `request_body` / `response_body`. Once a row's bodies have been nulled, it stops appearing in body searches — but its metadata, rule firings, event ID, job ID, and request ID remain searchable for the full `log_retention_days` window. A value a rule matched is found only through the bodies, since rule firings do not hold it — with the one exception [above](#what-a-log-entry-keeps-of-a-rule).
* **Body expiry hint**: every log detail shows when the body expires (`Body expires: in 36h` / `expired`). When a body has already been nulled, you'll see "expired" instead of the JSON.
* **Project-scoped**: each project has its own retention. Changing one project's retention doesn't affect any other.

## Job records (async jobs API)

A job of the [async jobs API](../async-jobs/overview.md) is kept in CollieAi's database, apart from the logs, so that
you can read its result with `GET /v1/jobs/{job_id}`. The project's `body_retention_hours` applies to its content too:

* **What is cleared:** the job's input and output text — as you sent it and as filtered — the earlier turns and
  stand-ins of a [stand-in rule](../security-rules/detecting-pii/pseudonymization.md#the-jobs-api), and the bodies
  of the webhooks sent for it (the request CollieAi sent and your endpoint's answer). A delivery error that quoted
  the start of your endpoint's answer keeps only its status (`HTTP 400`). The rules that fired keep their name,
  type and decision, without the matched text. All of it is cleared together; a webhook attempt made after that
  stores no body.
* **When:** once the job has reached a final status (`completed`, `failed`, `expired`, `inbound_blocked` or
  `outbound_blocked`) and is past both its `expires_at` and `body_retention_hours` counted from when it ended. A job
  with a webhook also waits until an hour has passed since it ended and since its last delivery attempt, so that no
  retry is still to come. With `body_retention_hours = 0` that is as soon as the job is final, delivered and past
  `expires_at`; an input check that a stream session may still claim keeps its text until its `expires_at`,
  whatever the retention.
* **After that,** `GET /v1/jobs/{job_id}` and `GET /v1/jobs` still return the job: its status, timestamps,
  metadata, and each result's verdict (`allowed`, `blocked`, `block_message`) and `triggered_rules`, with
  `filtered_content` and `filtered_history` `null`. The job record itself stays until the project is deleted.
* **Conversations:** a job whose content was cleared is no longer one of the earlier messages that
  [LLM Detection](../security-rules/blocking-threats/llm-detection.md) reads with a new message of the same
  `conversation_id`.
* **Not yet final:** a job still waiting — for example for a response you never submit — keeps its content.
* **Backups:** database backups keep job records, content included, until they age out — 14 days by default.

app.collieai.io clears job content this way; a self-hosted deployment turns it on in its configuration. Content
cleared is not recoverable.

## Choosing values

Some starting points by use case:

| Use case                   | `body_retention_hours` | `log_retention_days` | Notes                                                    |
| -------------------------- | ---------------------- | -------------------- | -------------------------------------------------------- |
| **PCI / strict regulated** | 0 or 24                | 365                  | Bodies briefly retained or never; long audit trail.      |
| **GDPR-conscious SaaS**    | 24                     | 90                   | Tight body window aligns with data-minimization.         |
| **Active rule tuning**     | 168 (7d)               | 90                   | Longer body window for FP investigation while iterating. |
| **Default (general use)**  | 48                     | 90                   | Balanced; enough body window for most FP triage.         |

## Configuring retention

### Via the dashboard

Project settings → **Data retention** section. Inline validation prevents invariant violations.

### Via the API

```bash
curl -X PATCH https://app.collieai.io/api/v1/projects/{project_id} \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"body_retention_hours": 24, "log_retention_days": 30}'
```

Response includes the updated values in the `ProjectResponse` shape.

## Migration note (existing deployments)

If you're upgrading an existing CollieAI deployment, the `04-retention-ttl.sql` migration adds the per-row retention columns to ClickHouse and switches the table TTL from `date + 90 DAY` to `log_retention_at`.

The migration includes a one-time `UPDATE` that pushes `body_retention_at` out by **30 days from now** for any pre-existing row that still has body content. This grace window lets operators decide which projects need longer body retention before the column TTL claims the data. After 30 days, bodies on legacy rows are nulled at the next merge.

To extend the grace window (or shorten it) before applying the migration, edit step 2b in `clickhouse/init/04-retention-ttl.sql`. Once applied, you can re-run a similar `UPDATE` against the project rows you want to preserve.

Log entries written before the 2026-12 release that stopped storing matched text still hold it in their rule
firings until they reach `log_retention_days`. To remove it from them, run `scripts/redact_policy_decisions_c24.py`
on the deployment after that release: by default it only counts the entries it would change; with `--confirm` it
rewrites their rule firings to the shape new entries have and changes nothing else.

## Related

* [Projects](projects.md) — project settings overview
* [Logs](../monitoring/logs.md) — how the logs UI uses retention info
* [Projects API](../api-reference/projects.md) — full schema reference

### Frequently asked questions

**Can I control how long CollieAi stores my data?** Yes. Each project sets `body_retention_hours` for request and response bodies and `log_retention_days` for metadata, so you can keep bodies briefly for confidentiality while retaining the audit trail as long as compliance requires.

**Does body retention apply to async jobs?** Yes. A job's input and output text, its stand-ins and its webhook bodies are cleared once the job is final and past both its `expires_at` and `body_retention_hours`; the job's status, verdicts and the rules that fired stay readable. See [Job records](#job-records-async-jobs-api).

**Can CollieAi avoid storing request bodies for sensitive workloads?** Yes. Set `body_retention_hours = 0` and bodies are never persisted — the next storage merge nulls them within seconds, which suits high-sensitivity or strictly regulated tenants.
