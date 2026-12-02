---
icon: python
---

# Python SDK

The `collieai` Python SDK is the recommended way to do customer-owned
streaming. You run your own model; the SDK checks the prompt before you call it
and lets you stream back **only CollieAi-released text** — never raw model
output. It owns the chunk protocol (sequence numbers, retries, idempotency,
finalization), so you don't touch the [raw chunk endpoints](../async-jobs/customer-owned-streaming.md).

{% hint style="warning" %}
**Forward `SafeDelta.text`, never the raw model delta.** The whole point of the
SDK is that your users only ever see text CollieAi has released. The examples
below keep the raw provider stream inside the `raw_stream_factory`; you only
yield SDK events.
{% endhint %}

## Install

```bash
pip install collieai
```

## Construct the client

```python
from collieai import AsyncCollie

collie = AsyncCollie(
    api_key="clai_...",
    base_url="https://app.collieai.io",
    project_id="project_123",
)
```

One pooled HTTP connection set is reused across calls. Close it with
`await collie.aclose()` when done, or use it as an async context manager.

## Check an input before calling your LLM

```python
result = await collie.moderate.input(
    prompt=user_prompt,
    conversation_id=conversation_id,   # optional: groups a conversation
    correlation_id=chat_turn_id,       # optional: pins one turn
)

if result.blocked:
    return result.block_message or "Input blocked by policy."

# If your input policy MASKS, send the FILTERED prompt to your model —
# `is not None`, never truthiness: "" is a legitimate full wipe.
prompt_for_model = (
    result.filtered_text if result.filtered_text is not None else user_prompt
)
```

A policy block is a normal result (`result.blocked is True`), not an exception.
No webhook is required — the SDK polls for you. `filtered_text` is the
post-mask prompt: the raw values a mask rule removed must never reach your
model, so `prompt_for_model` — not `user_prompt` — goes into your LLM call.
When the wrapper's own gate masks a prompt or replaces values in it with
[stand-ins](#stand-ins-preview), `protect_stream` /
`protect_buffered` raise `MaskedInputError` before your factory runs; the
recipe is to gate manually as above, build the factory over
`result.filtered_text`, and pass `input_result=result` (keep
`check_input` at its default `True` — combining `input_result` with
`check_input=False` is a contradiction and raises `ValueError`; in
2.0 it was silently ignored).

## Stand-ins (preview)

Under a [stand-in rule](../security-rules/detecting-pii/pseudonymization.md#the-jobs-api), the input check replaces personal data and secrets with
realistic stand-ins — in the prompt and in the earlier turns you send as `history` — and the
model's reply comes back with your values restored. Keep your transcript as your user saw it,
send it as `history`, and send your model only what the check returned.

It needs a deployment that uses stand-ins on the jobs API — a preview, on at app.collieai.io;
other deployments turn it on separately. Against one that does not, `moderate.input` with
`history` raises `HistoryUnsupported` (the turns were not checked: do not send them to your
model), and without `history` the result's `pseudonymized` is `None`, with the values masked by a
label; `protect_buffered` then keeps its output-only check and restores nothing.

The flow:

```python
history = [  # your transcript, as your user saw it
    {"role": "system", "content": system_prompt},
    {"role": "user", "content": "My e-mail is anna.berg@example.com"},
    {"role": "assistant", "content": "Thanks, I have noted anna.berg@example.com."},
]
result = await collie.moderate.input(
    user_prompt, history=history, conversation_id=conversation_id,
)
if result.blocked:
    return result.block_message or "Input blocked by policy."

# Send your model what the check returned — never your own text.
messages = [
    *(result.filtered_history if result.filtered_history is not None else history),
    {"role": "user",
     "content": result.filtered_text if result.filtered_text is not None else user_prompt},
]
reply = await collie.streaming.protect_buffered(
    input=user_prompt,                   # the original: the wrapper claims this check
    input_result=result,
    raw_stream_factory=lambda: model_deltas(messages),  # your provider stream
)
answer = reply.block_message if reply.blocked else reply.filtered_text  # your values restored
```

* `result.pseudonymized` counts the values replaced. When it is `None`, no rule enforces stand-ins:
  `filtered_history` is `None` too, and you send your own turns, as the example does.
* Use one `conversation_id` per conversation: a value keeps its stand-in on every turn, and a turn you
  send again comes back exactly as the model saw it, so provider prompt caches keep working.
* With `input_result`, `protect_buffered` and `protect_stream` claim the input check before they call your model — its
  `input_gate_*` errors surface to you — and return the reply with your values where the model
  wrote their stand-ins. Pass the original prompt as `input`.
* A stand-in result is single-use: the first wrapper you give it claims the input check, and the
  other wrapper cannot claim it again (`409 input_gate_claimed`). Choose before you claim: when the
  policy may not stream (stand-in rules of Direction Input with no other output rule, for example),
  pass `require_streaming=True` to `protect_stream` — it raises `BufferedFallbackRequired` before it claims, and `protect_buffered` then takes the same result — or
  branch on [preflight](#choose-the-ux-up-front-preflight). After `ChunkStreamingUnsupported` from `protect_stream`, run `moderate.input` again and give the new result
  to `protect_buffered`.
* `moderate.input` raises `HistoryUnsupported` when the server does not read `history`: your turns were not
  checked, so do not send them to your model as if they had been. A result that reports
  stand-ins without the turns you sent raises `CollieAPIError` with code `invalid_response`.
* Without `input_result`, the wrappers refuse an input with stand-ins (`MaskedInputError`): their factory
  holds your original text.
* `moderate.output` restores nothing: it has no input check to restore from.

## Analyze context alongside the prompt

Pass `context` to analyze the data you're about to send the model — retrieved
documents, tool output, a record — alongside the prompt, so an injection hidden in
that data is caught too. Structured `context` travels as JSON; `context_format`
(`"auto"` | `"json"` | `"text"`) is an optional hint for a raw string.

```python
result = await collie.moderate.input(
    prompt=user_prompt,
    context={"transaction": {"memo": retrieved_memo}},
)

if result.context and result.context.status in ("monitored", "blocked", "degraded"):
    print(result.context.status,
          result.context.triggering_pointer,     # e.g. "/transaction/memo" — a path, never a value
          result.context.triggering_rule_type)

if result.blocked:
    # result.blocked_by is "prompt" or "context"
    return result.block_message or "Blocked by policy."
```

`result.context` carries the closed `status` enum, the triggering JSON Pointer +
rule, and degraded-coverage markers; the pointer is a **path, never a value**. The
same `context` works on `protect_stream` / `protect_buffered` when input checking
is enabled. See [Context analysis](../security-rules/context-analysis.md).

{% hint style="info" %}
Until context analysis is enabled (the deployment's host flag **and** the policy
switch), `context` is inert — a safe no-op (`status` `disabled` / `not_provided`).
{% endhint %}

## Check attached files (preview)

{% hint style="info" %}
**Status: preview — on at app.collieai.io.** On other deployments these calls raise
`FileAnalysisUnavailable` until the deployment enables file analysis. An attached PDF, CSV,
XLSX, JPEG or PNG file is read and checked by your policy's rules once the policy turns file
analysis on — in this step its findings are recorded, not blocked. At app.collieai.io scans,
photos and images are read with OCR (the full coverage profile); a type the deployment does not
read reports `admission.status: "rejected"` (`unsupported_media_type`) in the file result. The
SDK needs no update for this: the file result reaches you as it comes. From SDK 2.3.0.
{% endhint %}

Upload a file once, then check it with the prompt — or alone (`prompt` may be omitted):

```python
file = await collie.files.upload("invoice.pdf")      # FileObject; retain=False by default
result = await collie.moderate.input("Summarize the attached invoice", attachments=[file.id])

if result.blocked:
    # result.blocked_by is "file" when an attachment decided it
    return result.block_message or "Blocked by policy."
print(result.file_result["status"], result.file_result["decision"])

await collie.files.delete(file.id)   # the bytes go once no job needs them
```

`result.file_result` is the server's summary as a mapping — see
[File result](../api-reference/jobs.md#file-result-preview). With attachments the SDK tells the
server when this call stops waiting: `client_deadline_at` = now + the client's `timeout` +
`timeout_s`, computed before the job is created. A client built with `timeout=None` (or an
`httpx.Timeout` without a read timeout) sends `timeout_s` as the files' budget instead, at
most 90 seconds. What a file that could not be checked decides comes from the policy's
[`file_analysis`](../api-reference/files.md#file-analysis-in-a-policy) settings. The files
client: `collie.files.upload(path, *, retain=False)`, `.get(file_id)`, `.delete(file_id)`
([Files API](../api-reference/files.md)).

## Check an output produced outside a wrapper

`protect_stream` / `protect_buffered` already moderate the streamed answer. Use
`moderate.output` for assistant text that never went through a wrapper —
proactive notifications, escalation messages, any side channel. Don't route
such text through `moderate.input`: that evaluates it with **input** rules, so
output-safety and masking rules silently never run, and injection detectors can
false-block assistant-style imperatives ("You need to submit…").

```python
result = await collie.moderate.output(
    response=assistant_text,
    conversation_id=conversation_id,   # optional
    correlation_id=notification_id,    # optional
)

if result.blocked:
    return  # don't send it
# `is not None`, NOT `or`: an empty filtered_text is a real mask result
# (a rule may replace the whole match with "") — `or` would send the
# original, unmasked text.
safe = result.filtered_text if result.filtered_text is not None else assistant_text
send(safe)
```

`filtered_text` carries the **masked** output — send it, not the original, or
masking rules silently do nothing. `moderate.output` takes no `context`:
context is an input surface; for context-aware output filtering use
`protect_buffered` / `protect_stream`. It has no input check, so it restores no
[stand-in](#stand-ins-preview): a stand-in rule masks the text like any mask rule.

## Stream safely (FastAPI)

`protect_stream` checks the input, calls your LLM **only if it passes**, batches
the output, and yields only safe events. Pass a *factory* (a zero-arg callable
returning your stream), not an already-started stream — the SDK calls it once,
after the check.

By default it streams optimistically — if the policy can't stream, the first
push raises `ChunkStreamingUnsupported`. To choose the UX *before* generating,
use [preflight](#choose-the-ux-up-front-preflight) or pass `require_streaming=True`.

```python
import os
from contextlib import asynccontextmanager
from fastapi import FastAPI
from fastapi.responses import StreamingResponse
from openai import AsyncOpenAI
from collieai import AsyncCollie, SafeDelta, Blocked, InputBlocked

collie = AsyncCollie(api_key=os.environ["COLLIEAI_API_KEY"], project_id="project_123")
openai_client = AsyncOpenAI()


@asynccontextmanager
async def lifespan(app: FastAPI):
    yield
    await collie.aclose()          # release the SDK's pooled connections
    await openai_client.close()    # ...and OpenAI's


app = FastAPI(lifespan=lifespan)


async def openai_deltas(prompt: str):
    stream = await openai_client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": prompt}],
        stream=True,
    )
    try:
        async for chunk in stream:
            delta = chunk.choices[0].delta.content if chunk.choices else None
            if delta:
                yield delta
    finally:
        await stream.close()   # stop generation if the stream is abandoned early


@app.post("/chat")
async def chat(body: dict):
    prompt = body["prompt"]

    async def events():
        async for event in collie.streaming.protect_stream(
            input=prompt, raw_stream_factory=lambda: openai_deltas(prompt),
        ):
            if isinstance(event, SafeDelta):
                yield event.text
            elif isinstance(event, (Blocked, InputBlocked)):
                yield event.block_message or "Blocked by policy."
                return

    return StreamingResponse(events(), media_type="text/plain")
```

That's the whole integration. You never touch chunk sequence numbers, retries,
or batching.

{% hint style="info" %}
**Provider adapters.** Instead of writing `openai_deltas` by hand, install an
extra and use the packaged factory:

```python
from collieai.adapters.openai import openai_factory       # pip install "collieai[openai]"
# or: from collieai.adapters.anthropic import anthropic_factory  # "collieai[anthropic]"

factory = openai_factory(openai_client, model="gpt-4o-mini",
                         messages=[{"role": "user", "content": prompt}])
async for event in collie.streaming.protect_stream(input=prompt, raw_stream_factory=factory):
    ...
```

The factory opens the provider stream lazily (only after the input check passes)
and closes it on early exit.
{% endhint %}

## Choose the UX up front (preflight)

Ask whether the policy can stream **before** calling the LLM, and branch into a
token-stream UI or a "checking response…" UI:

```python
cap = await collie.streaming.preflight()   # cached until cap.valid_until

if cap.recommended_client_behavior == "stream":
    async for event in collie.streaming.protect_stream(
        input=user_prompt, raw_stream_factory=lambda: openai_deltas(user_prompt),
    ):
        ...   # token-stream UI
elif cap.recommended_client_behavior == "buffer_then_show":
    result = await collie.streaming.protect_buffered(
        input=user_prompt, raw_stream_factory=lambda: openai_deltas(user_prompt),
    )
    ...       # "checking response…", then show result
else:
    raise RuntimeError(cap.reason_detail or cap.reason)   # fail_fast
```

Prefer not to branch yourself? Pass `require_streaming=True` to `protect_stream`:
it preflights first and raises `BufferedFallbackRequired` (policy must buffer)
or a `PreflightError` (can't be served) **before** calling your LLM.

### Which rule is responsible — `cap.rules`

`cap.rules` explains the verdict rule by rule. Each entry carries
`execution_role`, the role that rule plays in a streaming request:

| `execution_role` | meaning |
| --- | --- |
| `enforce_streaming` | blocks or masks **as tokens arrive** |
| `enforce_postflight` | blocks or masks, but needs the **whole** response first — a policy containing one always buffers |
| `stream_observed` | monitor-only; observed **as tokens arrive** while the text streams through untouched |
| `postflight_observed` | monitor-only; observed after the response completes |
| `null` | the rule could not be planned at all (e.g. an unrecognised type) |

```python
blockers = [r for r in cap.rules if r.execution_role == "enforce_postflight"]
if blockers:
    print("buffered because:", ", ".join(r.rule_name for r in blockers))
```

{% hint style="info" %}
`streaming_supported` is `False` for **every** monitor rule, so it cannot tell a
`stream_observed` rule from a `postflight_observed` one. Use `execution_role`
when you need that distinction — typically while running a policy in monitor
mode before turning on blocking.
{% endhint %}

Three things `execution_role` does not tell you. It is **per-rule** and ignores
policy-level gates, so a rule can say `stream_observed` while the request still
buffers — `cap.mode` remains the answer to "does this request stream at all".
It reflects your project's current streaming setting, so a project set to
`buffered` reports full-context roles throughout. And it reflects the **server
that answered**: on current servers a monitor-only policy streams — monitor
rules observe the text as it passes and their findings appear in your CollieAi
audit log only, never in the chunk responses your users see. A server that has
not been upgraded yet still buffers any policy containing a monitor rule and
answers `cap.mode = "buffered"`, `cap.reason = "monitor_mode"`; the SDK
handles both, and `cap.mode` is always the delivery verdict. The roles are
what let you see, ahead of time, whether monitor→enforce will be a config flip
or a re-integration.

Treat the value as an open string: compare against the names you know and fall
through on anything else, so a role added later doesn't break your branch.


## Buffered fallback

When a policy can't stream, check the whole response at once — same input gate
and factory contract, but it returns a single result instead of events:

```python
result = await collie.streaming.protect_buffered(
    input=user_prompt, raw_stream_factory=lambda: openai_deltas(user_prompt),
)
return result.block_message if result.blocked else result.filtered_text
```

One difference from `protect_stream` matters if you reuse an input result:
on the streaming path a passed `input_result` carrying a `job_id` becomes,
against a 2.1+ server, a **server-verified, expiring, single-use claim**
(the `input_gate_*` 409s can surface; without a `job_id` or on an older
server the session runs claimless and re-filters the input in its own
async pass — the pre-2.1 shape: billed, and the verdict can land after
streaming has started); on the
buffered path it is a **trusted-client reuse** — the server neither verifies
nor consumes it, and no `input_gate_*` error can occur. Because nothing
server-side checks freshness there, obtain the result in the same turn, from
the same client and project, immediately before the call — never cache or
reuse it. The exception is a result with [stand-ins](#stand-ins-preview)
(`pseudonymized` greater than 0): the buffered path then claims the input check
like the streaming path, so the reply can be restored.

## Relay safe output to a browser (SSE)

When your backend submits chunks for a job, it can also **subscribe** to that
job's CollieAi SSE stream and relay safe events to a browser — with automatic
reconnect. `session.stream_events()` yields the same typed events as
`protect_stream`, plus `StreamInterrupted` on idle-timeout / disconnect.

```python
from collieai import SafeDelta, Blocked, Finished, StreamInterrupted, to_sse

async def relay():
    async for event in session.stream_events():     # auto-resumes from Last-Event-ID
        if isinstance(event, StreamInterrupted):
            continue                                 # reconnecting; nothing to forward
        yield to_sse(event)                          # framework-friendly SSE bytes
        if isinstance(event, (Blocked, Finished)):
            return
```

On a dropped connection or server idle-timeout the SDK reconnects from the last
seen event id and **deduplicates replayed frames**, so a delta is never shown
twice. To handle resume yourself, pass `auto_resume=False` — iteration then stops
at the first `StreamInterrupted`, whose `last_event_id` you pass back to
`stream_events(last_event_id=...)` later.

`to_sse(event)` re-encodes an event as an SSE frame you can write straight to
your own `text/event-stream` response.

### Let a browser subscribe directly (stream tokens)

To skip the backend relay, mint a short-lived, job-scoped **stream token** and
hand it to the browser — your API key stays server-side. The token authorizes
read-only SSE access to **one** job's stream and expires quickly; re-mint before
it lapses.

```python
# Backend: mint and return a token for the browser.
st = await session.mint_stream_token()
return {"url": st.url, "expires_in": st.expires_in}
```

```javascript
// Browser: subscribe with the token in the query string.
const es = new EventSource(url);   // .../v1/jobs/{id}/stream?stream_token=...
es.addEventListener("chunk", (e) => {
  const chunk = JSON.parse(e.data);
  if (chunk.content) append(chunk.content);
  if (chunk.blocked) {
    append(chunk.block_message ?? "Blocked by policy.");
    es.close();
  }
});
es.addEventListener("end", () => es.close());
```

{% hint style="info" %}
**Token scope & delegation.** A stream token is read-only and valid only for its
one job's stream — it can't submit chunks or call any other endpoint, and it
can't be used for a different job. *Minting* is fully authenticated (active user
+ IP allowlist, via your API key); the token is then a **delegated capability**
that the browser redeems from its own IP, so it is *not* re-checked against the
IP allowlist. Keep the API key server-side; give the browser only the token.
Operators can disable browser tokens entirely with `STREAM_TOKEN_ENABLED=false`
(then use backend relay).
Turning the project off ([disabling a
project](../getting-started/api-keys.md#disabling-a-project)) stops new mints;
a token minted before stays valid until it expires, and a stream already open
runs until its job ends or it goes idle.
{% endhint %}

{% hint style="warning" %}
**The token is a credential in the URL.** Treat the full `?stream_token=...` URL
as secret: serve it over HTTPS, don't log it, and redact `stream_token` at your
proxy/access-log layer.

**CORS.** A direct browser `EventSource` to CollieAi is **cross-origin**, so your
site's origin must be in the API's CORS allowlist (`CORS_ORIGINS`). If you can't
configure that, use the **backend relay** above instead — it's same-origin and
needs no CORS setup.
{% endhint %}

## Errors

Catch typed exceptions instead of parsing strings. All inherit from
`CollieError`.

| Exception | When | What to do |
|---|---|---|
| `InputBlocked` *(event)* / `Blocked` *(event)* | input or output blocked by policy | show `block_message`; not an error — it's a terminal event from `protect_stream` |
| `ChunkRetryExhausted` | transient failures exceeded the retry budget | retry the turn, or fall back to a non-streaming path |
| `ChunkPolicyChanged` | policy changed mid-stream | start a new stream/session (it picks up the new policy) |
| `ChunkSessionUnrecoverable` | the stream entered an unrepairable state | start a new stream/session |
| `ChunkQuotaExceeded` | rate-limited with no usable `Retry-After` | back off and retry later |
| `ChunkStreamingUnsupported` | the policy can't be served by the streaming engine | use `protect_buffered` instead (with a [stand-in](#stand-ins-preview) `input_result`, run `moderate.input` again first) |
| `ChunkResolutionUnavailable` | `503 chunk_resolution_unavailable` — the server couldn't **resolve** the policy (a dependency outage, not a policy shape) | nothing at first: the SDK retries it automatically; if the outage outlasts the retry budget it is the `__cause__` of `ChunkRetryExhausted` |
| `BufferedFallbackRequired` | `require_streaming=True` but the policy must buffer | switch to `protect_buffered` |
| `ProjectNotFound` / `StreamingFeatureDisabled` / `PlanNotEntitled` / `UnknownRuleType` / `PolicyNotStreamable` *(`PreflightError`)* | preflight says the policy can't be served | fix project/policy configuration; other reason codes (e.g. `rule_unplannable`, `resolution_error:<cause>`) surface as the base `PreflightError` — treat the code as an open string |
| `ProviderStreamFactoryRequired` | passed a started stream (or non-async-iterable) instead of a factory | pass a zero-arg callable: `lambda: my_stream()` |
| `ConcurrentSessionUseError` | overlapping `push()` calls on one low-level session | serialize submits per session |
| `ModerationError` | a `moderate.input` / `moderate.output` job failed/expired or timed out | retry the check |
| `ModerationTimeout` *(a `ModerationError`, from 2.3.0)* | `timeout_s` ran out before the verdict; `job_id` names the job | retry the check, or raise `timeout_s` |
| `MaskedInputError` | the wrapper's own input gate MASKED the prompt or replaced values in it with stand-ins — streaming would send the original to your model | gate manually with `moderate.input`, build the factory over `result.filtered_text` (`""` is a legitimate full wipe), pass `input_result=result` |
| `HistoryUnsupported` | `moderate.input` sent `history`, and the server does not read it (code `history_unsupported`) — the turns were not checked | do not send those turns to your model as checked; use a server with stand-ins on the jobs API |
| `CollieConnectionError` | transport failure (timeout, connection refused) | retry; check connectivity to `base_url` |
| `CollieAPIError` | unexpected HTTP error or malformed response (`code="invalid_response"`) | inspect `status_code`/`code`; retry or report |
| `FileAnalysisUnavailable` *(a `CollieAPIError`, from 2.3.0)* | file analysis is off on this deployment (`422 file_analysis_unavailable`), or the server ignored the attachments (`code="file_result_missing"`) | check without the files, or have file analysis enabled |

## Retry behavior

The SDK retries the **same** chunk sequence on transient failures (network
timeouts, `503` — including the typed `chunk_resolution_unavailable` —
`504 chunk_filter_timeout`, `429` with a usable `Retry-After`)
with exponential backoff + jitter — default base 250 ms, max 4 s, 3 attempts per
chunk, 10 s ceiling (`AsyncCollie(retry_max_per_chunk_s=...)`). A retried chunk
never produces a duplicate visible delta.

## Failure policy: fail-closed by default

When retries are exhausted the SDK **fails closed** — it raises and releases no
text. There is no fail-open switch: shipping unchecked model output is a risk
decision only you can make, so it has to be your explicit code, not a default.

Two things decide what that code should do.

**1. Where you caught it.** `raw_stream_factory` is a deferred factory: the SDK
calls it exactly once, *after* the input check passes and the session exists. So
if CollieAi is unreachable, the failure lands before your LLM ever ran — nothing
was generated, nothing reached the user, and passing through is a clean choice.
A failure *mid-stream* is different: some text is already on screen and the
engine is holding more, so re-running the model would duplicate output. Track it
with one flag.

**2. Not every `CollieError` is an outage.** `ChunkStreamingUnsupported` means
the policy demands buffered checking, and `ChunkRetryExhausted` means a
mid-stream abort. Catching the base class and passing through would bypass a
policy that deliberately asked to inspect the whole answer. Catch the transport
failures — `CollieConnectionError` and `CollieAPIError` with a 5xx — and nothing
else.

```python
from collieai.errors import (
    BufferedFallbackRequired, ChunkStreamingUnsupported,
    CollieAPIError, CollieConnectionError, CollieError,
)

started = False

def factory():
    return customer_llm(prompt)          # zero-arg: returns an async iterable

try:
    async for ev in collie.streaming.protect_stream(
        input=prompt, raw_stream_factory=factory
    ):
        if ev.type == "delta":
            started = True
            await write(ev.text)
        elif ev.type == "input_blocked":
            await write(ev.block_message or "Request rejected."); return
        elif ev.type == "blocked":
            await write(ev.block_message or "Response rejected."); return

# Fail-open ONLY on infrastructure failure AND only before the first delta.
except CollieConnectionError:
    if not (FAIL_OPEN_ALLOWED and not started):
        raise
    async for delta in customer_llm(prompt):     # your own LLM, unfiltered
        await write(delta)
except CollieAPIError as e:
    if not (FAIL_OPEN_ALLOWED and not started
            and e.status_code is not None and e.status_code >= 500):
        raise
    async for delta in customer_llm(prompt):
        await write(delta)

# Policy demands buffered checking -- an instruction, not an outage. The
# `started` guard avoids re-emitting an answer the user has already partly seen.
# NOTE: protect_buffered re-invokes your LLM — a second, billable generation.
except (BufferedFallbackRequired, ChunkStreamingUnsupported):
    if started:
        await write("Could not verify the response. Please try again.")
    else:
        r = await collie.streaming.protect_buffered(
            input=prompt, raw_stream_factory=factory
        )
        await write((r.block_message or "Response rejected.") if r.blocked
                    else (r.filtered_text or ""))

# Everything else, including a mid-stream abort.
except CollieError:
    await write("Could not verify the response. Please try again.")
```

`asyncio.CancelledError` does not inherit `CollieError`, so a client disconnect
never triggers fail-open.

If you need fail-open **mid-stream** too, you must tee the provider stream: wrap
your LLM iterable so deltas also accumulate in a local buffer, then on failure
emit `buffer[already_written_chars:]` and continue raw. Without the tee the text
the engine was still holding is lost and the answer has a hole in the middle.

Whatever you choose, make fail-open **observable**: log every occurrence and put
it behind a flag you can turn off. A silent `except` means an outage can leave
you serving unchecked model output for hours with everything looking healthy.

## Advanced: low-level session

If you need to drive batching yourself, use the session directly. It does
**not** check the input — call `moderate.input(...)` first.

```python
check = await collie.moderate.input(prompt=user_prompt)
if check.blocked:
    return check.block_message or "Input blocked by policy."

# The split that matters when your input policy masks:
# - the SESSION gets the ORIGINAL prompt (it must byte-match the gate);
# - your MODEL gets the FILTERED prompt (`is not None`, never truthiness —
#   "" is a legitimate full wipe).
prompt_for_model = (
    check.filtered_text if check.filtered_text is not None else user_prompt
)

# input_job_id: proves the prompt was just gated, so the server skips
# re-filtering it on the session job (one input pass per turn).
async with collie.streaming.session(
    input=user_prompt, input_job_id=check.job_id
) as session:
    async for raw_delta in your_llm_stream(prompt_for_model):
        result = await session.push(raw_delta)
        for emit in result.emits:
            yield emit.text          # forward ONLY safe emits
        if result.finished:
            break
    await session.finish()
```

Manual sessions do not auto-retry the claim protocol: `input_gate_stale`
means the policy changed since your gate ran — re-run `moderate.input`
(with the same context, if any) and open a new session with the fresh job
id; `input_gate_unverifiable` means retry without the gate reference;
`input_gate_claimed` means that gate was already consumed.
`protect_stream` handles all of this for you — but ONLY when it runs its own gate: with an external `input_result` (this very recipe) the typed errors surface to YOUR code by design, since the wrapper cannot re-check a context it never saw.
