---
description: >-
  How CollieAi logs work — a per-project history of every API call with event
  type, latency breakdown, tokens, triggered rules, and block status, stored in
  ClickHouse — and the Logs page where you review it: tabs and saved views, one
  row per message or per event, a details panel, conversations as a chat,
  attached files, and machine translation that stays on the server.
icon: laptop-binary
---

# Logs

Every request that passes through CollieAi is recorded as a log entry with detailed metadata. Logs give you a complete, searchable history of all API activity for a project, and the **Logs** page in the dashboard is where you review it.

{% hint style="info" %}
**Key points**

* CollieAi records every request through the proxy as a searchable log entry with detailed metadata.
* Each entry includes event type, direction, latency breakdown, model, tokens, triggered rules, and block status.
* Logs are classified by event type for chat and job flows (e.g. `chat.inbound_blocked`, `job.outbound_filtered`).
* The Logs page opens on the last 24 hours with one row per message (**Messages**); **Events** lists every log entry.
* You work in tabs: each tab keeps its own filters, page, selected row and scroll, and every drill-down opens a new tab.
* A conversation opens as a chat, and attached files have a **Files** tab of their own.
* **Translate** shows a machine translation of one message when you click it. Your deployment's own model makes it on the server, so the text never leaves it.
* You can also query logs via the Logs API, and they're stored in ClickHouse for fast search.
{% endhint %}

## Event types

Each log entry is classified by event type, which tells you exactly what happened:

### Chat events

| Event type              | Description                                                                           |
| ----------------------- | ------------------------------------------------------------------------------------- |
| `chat.completion`       | A chat completion request was processed successfully.                                 |
| `chat.inbound_blocked`  | The incoming request was blocked by an input rule before reaching the upstream model. |
| `chat.outbound_blocked` | The model response was blocked by an output rule before being returned to the caller. |
| `chat.error`            | The request resulted in an error (upstream failure, timeout, etc.).                   |

### Job events

| Event type               | Description                                       |
| ------------------------ | ------------------------------------------------- |
| `job.created`            | A new asynchronous job was created.               |
| `job.response_submitted` | The job completed and its response was submitted. |
| `job.inbound_filtered`   | The job's input was filtered by an input rule.    |
| `job.outbound_filtered`  | The job's output was filtered by an output rule.  |
| `job.error`              | The job encountered an error during processing.   |

## What does each log entry contain?

Every log entry includes the following fields:

* **Event type** - One of the event types listed above.
* **Direction** - **Input** or **Output**, indicating which stage of the request the event occurred at.
* **Timestamp** - When the event was recorded.
* **Duration** - Total request or event duration in milliseconds.
* **Input filter latency** - When input filtering ran, the time spent evaluating input rules before the prompt reached the model.
* **LLM latency** - For drop-in proxy requests that reached an upstream model, the time spent waiting for the provider response. Input-blocked requests and async filtering events do not have this value.
* **Output filter latency** - When output filtering ran, the time spent evaluating output rules.
* **Queue wait** - For async-job filtering events, the time spent waiting in the worker queue before filtering started.
* **Model** - The model that was called (e.g. `gpt-4o`, `claude-3-opus`).
* **Tokens used** - Input and output token counts.
* **Triggered rules** - Which rules fired during processing.
* **Blocked status** - Whether the request or response was blocked.
* **Stand-ins** - For a proxy request whose values were replaced with [stand-ins](../security-rules/detecting-pii/pseudonymization.md) (preview), how many distinct values were replaced, shown when at least one was. Its request and response bodies are logged with the stand-ins, as the model receives them. A [LiteLLM guardrail](../integrations/litellm.md#stand-ins) pre-call entry shows the count too; it stores no text of the call. So do the [jobs API](../security-rules/detecting-pii/pseudonymization.md#the-jobs-api)'s entries that log text with stand-ins: the input check, the reply's output check and its `/response` call, and the entries of a chunk session.

## Using the Logs page

Select a project with the project selector at the top of the page. Everything the page shows belongs to that project.

### Tabs

The tabs above the list are your workspace. Each tab keeps its own place: its filters, its list mode, its page, the selected row, the open sections of the details panel, and its scroll.

* **New tab** (**+**) opens a tab on the last 24 hours.
* Every drill-down — **Open conversation**, **Open files**, **Open as chat**, **Details** in a chat — opens a new tab next to the one you came from, and leaves that tab as it was. A tab opened this way shows **Back to** and the name of the tab it came from. Closing it also takes you back, to the same page, row and scroll.
* The tab menu — the tab's **⋯**, or a right-click on the tab — has **Rename** (or double-click the tab), **Duplicate**, **Close**, **Close other tabs**, and **Reopen closed tab** with the last five tabs you closed.
* The browser's Back button returns to the tab you were on before.
* The page address is always the shown tab's. It carries the tab's filters and page, so you can bookmark or share the list; to share one entry, use **Copy link** in its details panel. Tabs are links, so Cmd/Ctrl-click or a middle click opens one in a new browser tab.
* Three filters are never in the address, because they can name your users' data: the search text, a conversation ID and a LiteLLM call ID. The tab keeps them, and so do the browser's Back, Forward and reload, but a bookmark or a shared address opens the list without them. A tab or drill-down that needs one of them — a search tab, **Open conversation**, **All rows of this call** — opens in the page on any click, not in a new browser tab. A link that names one, such as `…/app/logs?litellm_call_id=<id>`, still opens it; the address then drops it.

Tabs stay in the browser tab until you close it — a reload keeps them — separately for each account you work in. They hold filters, never message text. Up to 12 tabs can be open at once; to open another, close one.

### Saved views

A saved view is a named set of filters. Open the **Views** menu at the end of the filter bar:

* Click a view to open it. If a tab already shows it, that tab comes forward where you left it; otherwise a new tab opens, named after the view. The menu says which: **this tab**, **open in a tab** or **opens a new tab**.
* **Apply a view to this tab** puts a view's filters on the current tab instead.
* **Save current filters as a view…** asks for a name. Saving under an existing name updates that view. The tab you saved from then shows the view.
* The **×** beside a view deletes it. Tabs that showed it keep their filters.

A tab that shows a view has a bar under the filters: **View:** and the view's name. Once you change the tab's filters, the bar says **· modified** — and the tab shows a dot after its name — with **Save changes**, **Save as new view** and **Reset to view**.

Views keep filters only — never search text or ids: a view holds the time window, the filters and **All stream chunks**, not the search, a conversation or the list mode. Views are stored in this browser, for you, separately in each account, up to 20 of them.

### Filters

The filter bar starts with the **Messages** / **Events** control (see [Messages and Events](#messages-and-events)), then the conditions you use most:

| Filter          | Choices                                                                                                  |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| Time window     | **All time**, **Last hour**, **Last 6 hours**, **Last 24 hours**, **Last 7 days**, **Last 30 days**, **Custom interval** |
| **Status**      | **Passed**, **Blocked**, **Monitoring**, **Error**                                                       |
| **Direction**   | **Input**, **Output**                                                                                    |
| **Source**      | **Chat**, **Job**, **Job Input**, **Job Output**, **Job Response**, **Playground**, **LiteLLM**          |
| **Search logs...** | Text in request and response bodies and in metadata (model, error messages, ids, the rules that fired). Type at least 2 characters. Bodies are searched only while they are kept; the text a rule matched is only in the bodies (see [Data retention](../projects-and-policies/data-retention.md#what-a-log-entry-keeps-of-a-rule) for the one exception). |

**More filters** holds the rest: **Model**, **Event**, **Context**, **LLM stage**, **URL reputation**, **Duration**, **Tokens** and **Rules**. Its button shows how many of them are set.

A filter with a list of values takes several of them: **Show** keeps the entries that have any of the checked values, **Hide** leaves them out.

Every active condition is a chip in the **Filters:** row under the bar, the time window included (**Time: Last 24 hours**). The **×** on a chip removes that condition, and **Clear all** removes them all. Removing the time chip shows all time.

A new tab, or the Logs page opened with nothing to resume, starts on **Last 24 hours**. A link that names dates keeps them.

The row above the filter bar has **Open files** (the files of the current search, see [Files](#files)), **Refresh**, **Auto (5s)** and, in Events, **All stream chunks**.

### Messages and Events

**Messages**, the default, lists one row per message: an input and its answer, as CollieAi checked them. The checks of one message — the input check, the output check, the chunks of a streamed reply, the analysis of attached files, a step that failed — fold into that one row. Jobs fold into one message when your client sends the same `correlation_id` for them in one conversation (the SDK's `correlation_id` argument, which pins one turn); without it, each job is a row of its own.

| Column       | What it shows                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------ |
| **Time**     | When the message started.                                                                              |
| **Verdict**  | The worst verdict among the message's events.                                                          |
| **Reason**   | Why, in plain words — for example "Card number found" or "Prompt injection suspected" — then the rule's name. "Reason not recorded" when a flagged message carries no rule data. When a rule's check could not run, the reason says so instead of naming a detection: "Check did not run — let through", or "Check did not finish — rule applied" when the rule blocked or masked the message anyway (its [`decision_on_error: block`](../api-reference/rules.md#when-a-check-cannot-run), or a regex rule's fail-closed), in a job's context analysis too; **Matched policies** in the details panel marks that rule the same way. |
| **Message**  | The start of the message text, while the text is kept. The **Message text** switch hides this column. |
| **Checks**   | How many events, and jobs when there are several: "4 events · 2 jobs".                                 |
| **Files**    | How many files were attached.                                                                          |
| **Duration** | How long the message took, from the start of its first event to the end of its last.                  |

Messages reads at most 30 days. With **All time**, or a custom interval longer than that, the tab shows Events and a line says why.

**Events** lists every log entry on a row of its own, for forensic work. Its default columns are Time, Event, Status, Context, Rules, Duration and Source. **Columns** adds Model, Tokens and Direction, or hides any column but Time; your choice is saved for you. A finished stream shows as its final chunk; switch on **All stream chunks** to see every chunk of it.

The line above the list counts the whole result, not only the page. In Messages it reads like "326 messages · 3 blocked · 38 monitored · 1,284 events in them", and a message counts once, by its worst event. In Events it gives the events, the blocked and monitored ones, and the 95th-percentile duration.

### Frozen pages and new events

A list is frozen at the moment it loads: new traffic does not shift the rows from one page to the next, and when the list has more than one page, the line under it says **frozen at** with that time. With **Auto (5s)** on, the list still does not move: CollieAi checks for newer rows and shows **New events since** that time, with **Show**. When you come back to a tab, it checks once. **Show** and **Refresh** load the newest rows, from page 1.

### The details panel

Click a row, or press Enter on it, to open the details panel on the right. The list keeps its scroll. Drag the panel's edge, or use the arrow keys on it, to change its width; the width is saved for you.

The panel's header shows the verdict, the event and its time, a one-sentence summary, and these actions:

* **Open conversation** — the event's conversation as a chat, on this turn (see [Conversations as a chat](#conversations-as-a-chat)).
* **Open files** — the files of this turn, for a job.
* **Open as chat** — a Chat Completions or Anthropic Messages request, as a chat.
* **Filter by this rule** — when one rule fired.
* **Copy link** — a link that opens this event, selected, in a tab.

| Section     | What it shows |
| ----------- | ------------- |
| **Summary** | Status (with the HTTP status code), event, direction, time, model, rules, conversation, how many values were replaced with stand-ins, and any error. **Filter** beside a value narrows the list to it; **Exclude** leaves it out. |
| **Message** | The input and the output, as plain text. When masking changed a text, **Show delivered text** shows what was passed on. Also **Translate** (see [Translate](#translate)), how long the text is still kept, and **Attachments of this turn**. When there is no text, the section says why — for example "Text expired (kept 48 h)" or "Text is not logged on this route". |
| **Checks**  | One line per check: **Matched policies**, **Would-have-matched (not applied)**, **LLM detection**, **Context analysis**, **URL reputation** and **LiteLLM**. Click a line for its details. "not recorded" means the entry has no record of that check, not that the check found nothing. |
| **Timing**  | The duration and where it went: input filter, model, output filter, queue. |
| **Raw**     | Ids, bodies and JSON: the event, request, job, correlation and conversation ids with copy buttons, then the request and response bodies. |

In **Messages**, the panel lists the message's events under **Events in this message** and opens on the event that decided the message. When only some of the events match your filters, those are marked **matches**. Click an event to see its sections.

Keys work on the list when you are not typing in a box:

| Key       | Action                                              |
| --------- | --------------------------------------------------- |
| `j` / `k` | Next / previous row                                 |
| `Enter`   | Open the details panel on the focused row           |
| `Esc`     | Close the panel and return to its row               |
| `o`       | Open the selected row's conversation                |
| `n` / `p` | In a chat: next / previous flagged turn             |

### Conversations as a chat

If your client sends a `conversation_id` when it creates a job — the SDK's `conversation_id` argument, or the `conversation_id` field on `POST /v1/jobs` — CollieAi stores it on that job's log entries. **Open conversation** (or `o`) then opens the conversation in a tab of its own, as a chat:

* **Input** — what came in to your application — sits on one side, and **Output** — the answer — on the other.
* Each bubble shows its time and duration, the verdict with the rules that fired, the block message sent when there was one, its attachments, **Translate**, and **Details**, which opens that event with its details panel in a new tab. A text checked twice shows once, marked "checked twice"; **Show delivered text** shows a masked text as it was passed on.
* A bubble without text says why: "Text not stored", "Text expired (kept 48 h)", "Text is not logged on this route", or "No record of this step" when an expected entry is missing. A streamed reply shows the fragments that are stored.
* The header shows the conversation id with **Copy**, the number of turns, the time span and the worst verdict, and has **Only flagged turns**, **‹ Previous flagged** and **Next flagged ›**, **Refresh**, **Events of this conversation**, and **Translate to:**.

A chat shows 50 turns at a time, with **Load earlier turns** and **Load later turns**. It reads the 30 days up to the turn you opened it on; **Search older** looks back as far as logs are kept.

The chat is built from log entries only, so it shows a text only while your project keeps message bodies (see [Retention and storage](#retention-and-storage)).

**Events of this conversation** opens the conversation's entries in the Events list. Entries that carry only a job id — a file check, a failed step — are not in that list; the chat shows them in their turns.

{% hint style="info" %}
`conversation_id` is captured for **async jobs and SDK streaming**. Synchronous drop-in proxy requests (`/v1/chat/completions`, `/v1/messages`) don't carry it. To read one of them as a chat, open it and click **Open as chat**: it shows the request's messages with their roles (system, user, assistant, tool) and the reply. In a request whose values were replaced with [stand-ins](../security-rules/detecting-pii/pseudonymization.md), the header says how many, so you do not take one for the real value, and each stand-in a rule placed is marked. There are no marks on an error entry, which keeps no rule results to place them, nor for values declared in the [`X-CollieAi-Pseudonymize`](../security-rules/detecting-pii/pseudonymization.md#declaring-values-for-a-request) header, which are not a rule: they are in the count only.
{% endhint %}

### Files

When files are attached to jobs — a preview, see [Files](../api-reference/files.md) — the Logs page shows them:

* **Attachments of this turn**, in the details panel's Message section, and the attachments on a chat bubble. Each chip shows the file's detected class and its verdict; in the details panel, also until when a copy is kept. A chip opens the turn's Files tab on that file.
* **Open files** opens a Files tab: from the row above the filter bar, the files of the current search; from the details panel, the files of that turn.

A **Files** tab lists the files of the messages its scope matches — a search, one turn, or a conversation; the line at the right says which. A file is listed when its message matches the search, even if the file's own entry does not. The tab has the time window (except for one turn's files), **Verdict** (**Verdict: any**, **monitor**, **blocked**, **passed**), **Retained only** and **Refresh**. Its columns are Time, File, Size, Coverage, Verdict, Findings and Retention.

Click a file to open its panel:

* **File** — class, size, sha256, state, coverage, the checks that did not run, and the job (and conversation) it belongs to.
* **Findings** — each finding's detector, verdict and place in the file (page, sheet, cell, row and column). No file text is stored, so the panel never shows content.
* **Retention** — until when a copy is kept, if one is.
* **Access history** — who downloaded the file or deleted its retained copy, and when.

While a copy of the file is kept (see [Retained files](../api-reference/files.md#retained-files-preview)), owners and editors have two actions:

* **Download…** asks first: **Download a flagged file?** The download is recorded with your name. **Download** saves the file.
* **Delete retained copy…** asks first: **Delete the retained copy?** The kept bytes are deleted; the verdict, the findings and the access history stay. The deletion is recorded with your name and cannot be undone. **Delete copy** confirms.

While a new job uses a kept file, the panel says "In use by a job: download once it ends". You can delete its copy already; the deletion takes effect when that job ends. A file without a copy says "Not retained".

Viewers see the analysis, the findings, the first 12 characters of the sha256 and the access history without the members' names. They do not see file names, and they cannot download a file or delete its copy.

### Translate

{% hint style="info" %}
**Status: available at app.collieai.io; other deployments need enabling.** Where translation is off, the page shows no **Translate**.
{% endhint %}

**Translate** shows a machine translation of one message, as a reading aid. It runs only when you click it: opening a conversation or the details panel, or changing the language, never translates anything.

* Under a message with text — a chat bubble, a request's messages and its reply, the details panel's Message section — click **Translate to English**. The button names your language.
* **Translate to:**, in a chat's header and in the details panel's Message section, sets your language: English, German, Polish or Russian. It is saved for you and applies from the next click.
* The **▾** next to the button translates this one message into another of those languages, and leaves your language as it was.
* The translation appears under the original, marked **Machine translation (judge) · may be wrong**, with **Copy** and **Hide**. The original never changes. A long text is translated a part at a time: **Translate next part**. While a part is translating, **Cancel** stops it.

The translation is made by your deployment's own model — the judge model that runs phase 2 of [LLM detection](../security-rules/blocking-threats/llm-detection.md) — on the same server. The text is not sent to any other service. Nothing is stored: a translation is not saved, searched, exported or logged, and your browser keeps it only until you close the tab.

Limits:

* Owners and editors can translate. Viewers do not see **Translate**.
* Only a text that is still kept can be translated (see [Retention and storage](#retention-and-storage)).
* Production checks come first. A translation starts only while the model is not busy; otherwise the message reads "The judge is busy with production checks — try again in a moment.", with **Retry**.
* Other messages you may see: "Translation unavailable. The original is unaffected." (with **Retry**), "Text expired — there is nothing to translate.", "Translation is off on this host." and "This text cannot be translated."

## URL reputation outcomes

When a policy has a [URL reputation](../security-rules/blocking-threats/url-reputation.md)
rule, every evaluation on the proxy, native and job paths is recorded —
including the ones that found nothing — so a log reader can always tell "the
check found nothing" from "the check did not happen". (On the customer-owned
chunk path the finalize observation is best-effort; that page says why.) Open
an event's details and expand **URL reputation** under **Checks** to see, per
rule: the feed it used, the verdict, how much of the message was examined, the
feed's generation and age, and — on a hit — the feed's own evidence (its IOC
id, the IOC type, the confidence and the malware label).

The **URL reputation** filter, under **More filters** on the Logs page, filters
by those outcomes, and can exclude them as well as include them:

| Facet value              | Shows requests where                                            |
| ------------------------ | ---------------------------------------------------------------- |
| IOC found                | a URL matched the feed                                           |
| No match                 | the check ran and found nothing                                  |
| Nothing to check         | the message had no supported URL                                 |
| Check unavailable        | the check could not run                                          |
| Blocked on failure       | a fail-closed rule blocked because the check could not run       |
| Reused verdict (cache)   | the answer came from a recent identical request                  |
| Observations truncated   | the request produced more evaluations than one row stores        |

Two boundaries hold in that evidence: the URL from your own traffic is never
copied into it, and the feed's free text (a malware label, a provider
reference) is shown as text, never as a link. A numeric IOC id whose shape has
been verified does link to that feed's own entry on abuse.ch.

## Logs API

You can also query logs programmatically:

```http
GET /logs/api?project_id=<PROJECT_ID>&event_type=chat.completion
```

It returns the log entries the Events list shows, in JSON, with the same filters as the page — for example `event_type`, or `conversation_id` for all entries of one conversation. A page holds up to 200 entries. `total` and `status_counts` count the whole result, and `snapshot`, passed back as `before`, freezes the following pages as the page does. `event_id`, with the entry's timestamp as `ts`, returns that one entry. See [Exporting logs via the API](exporting-logs.md) for signing in, every filter and a ready-made export script.

## Retention and storage

Logs are stored in ClickHouse, which is optimized for fast querying over large volumes of time-series data. This means searches and filters remain responsive even as your log volume grows.

{% hint style="info" %}
**Body retention vs. metadata retention.** Request and response **bodies** are kept only for your project's `body_retention_hours` (default 48h) and then blanked, while log **metadata** (timing, model, which rules fired and where they matched — not the text they matched, with one exception given in Data retention — blocked/allowed) is retained for `log_retention_days` (default 90). Set body retention to 0 to never persist prompt/response bodies. See [Data retention](../projects-and-policies/data-retention.md).
{% endhint %}

Message text on the Logs page — the Message column, the details panel, the chat, search and Translate — follows body retention: once the bodies are blanked, the text is gone from all of them (the panel and the chat say it expired), while the verdicts, rules and timings stay. The one exception, a deployment set up to keep the Streaming Guard's flagged text, is in [Data retention](../projects-and-policies/data-retention.md#what-a-log-entry-keeps-of-a-rule).

### Frequently asked questions

**What does CollieAi log for each request?** CollieAi logs the event type, direction, timestamp, latency breakdown (input filter, LLM, output filter, queue wait), model, tokens used, which rules fired, and whether the request was blocked.

**Can I query CollieAi logs programmatically?** Yes. The Logs API returns the same data as the dashboard's Events list in JSON, and you can filter by event type — for example `GET /logs/api?project_id=<PROJECT_ID>&event_type=chat.completion`.

**Does Translate send my messages to an outside service?** No. Your deployment's own model translates on the same server, only when you click **Translate**, and the translation is not stored.
