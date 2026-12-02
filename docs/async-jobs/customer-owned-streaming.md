---
description: >-
  How to filter streaming output from your own LLM with CollieAi — push chunks
  to a job for real-time guardrails on self-hosted, open-source, or
  multi-provider models.
icon: signal-stream
---

# Customer-owned streaming

When you call your own LLM (a model you host, a non-OpenAI provider, or an OpenAI call you make directly without going through CollieAi as a proxy), you can still get streaming output filtering by **pushing chunks** into a job as they arrive from the upstream model. CollieAi filters each chunk through the project's policy and either returns the safe text inline or publishes it on a Server-Sent Events stream you can connect to from a browser.

This is the pattern to use when **the** [**drop-in proxy**](../proxy-integration/streaming.md) **doesn't fit** — typically because you're not on OpenAI/Anthropic, or you need control over the upstream call that the proxy doesn't expose.

## When should you use customer-owned streaming?

| Scenario                                                                                                         | What to use                                                                                    |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| You're calling OpenAI or an OpenAI-compatible API and want filtered streaming                                    | [Drop-in proxy streaming](../proxy-integration/streaming.md) — set `stream: true`, you're done |
| You're calling Anthropic directly and want filtered streaming                                                    | [Drop-in proxy streaming](../proxy-integration/streaming.md) — works for `/v1/messages` too    |
| You're calling **any other model** (open-source, self-hosted, multi-provider router) and want filtered streaming | **This page** — push chunks to `POST /v1/jobs/{id}/chunks`                                     |
| You want filtering but no streaming                                                                              | [Creating jobs](creating-jobs.md) (legacy `message` / `message_output` flow)                   |

## Architecture

```mermaid
sequenceDiagram
    participant U as Your end user
    participant B as Your backend
    participant M as Your model
    participant C as CollieAi
    U->>B: HTTP request
    B->>C: POST /v1/jobs (create the job)
    C-->>B: 202 (job_id)
    U->>B: SSE subscribe
    B->>C: GET /v1/jobs/{id}/stream
    B->>M: start streaming
    M-->>B: chunk 0
    B->>C: POST /chunks (sequence 0, content)
    C-->>B: emits safe text
    B-->>U: SSE event (backend relays safe text)
    M-->>B: chunk 1
    B->>C: POST /chunks (sequence 1, content)
    Note over B,C: ...continues...
    M-->>B: final chunk
    B->>C: POST /chunks (sequence N, is_final true)
    C-->>B: emits final, finished true
    B-->>U: SSE end event (relayed)
```

You always have two delivery paths to the end user:

1. **Inline** — read `emits[].content` from each `POST /chunks` response and forward it from your backend to the end user yourself (any transport: SSE, WebSocket, polling). The chunk response contains everything you need; the SSE endpoint is optional.
2. **SSE relay** — let your end user subscribe to `GET /v1/jobs/{id}/stream` (proxied through your backend for auth) and only `POST /chunks` from the backend. CollieAi publishes each accepted emit on the SSE stream automatically.

Most apps pick one. The SSE relay is convenient when the end user is a browser; the inline path is simpler when the consumer is also a backend service.

## Quick start

### 1. Create the job

Same as any async job — `POST /v1/jobs`:

```bash
curl -X POST https://app.collieai.io/v1/jobs \
  -H "Authorization: Bearer clai_xxx" \
  -H "Content-Type: application/json" \
  -d '{
    "message_input": "Tell me about quarterly earnings",
    "webhook_url": "https://your-app.com/webhooks/collieai"
  }'
```

You don't need a separate "this job will receive chunks" flag — any job is eligible for chunk submission as long as the project's policy is streaming-eligible.

{% hint style="info" %}
**Note on webhooks:** terminal webhooks (`job.outbound_complete` / `job.outbound_blocked`) fire for the **webhook async-job flow** (legacy `message`/`message_output` submission). For chunk-ingestion jobs, terminal state is signaled by the `finished: true` flag on the last `POST /chunks` response and by the `event: end` frame on `GET /stream` — no webhook is fired at the end of a chunk stream. The `webhook_url` field is optional at creation time and isn't used for chunk-ingestion sessions — omit it for chunk streaming.
{% endhint %}

### 2. Push chunks as the upstream model streams

```python
import httpx
import uuid

API_KEY = "clai_xxx"
JOB_ID = "job_abc123def456"  # from step 1

async def stream_upstream_through_collieai(job_id: str):
    async with httpx.AsyncClient() as client:
        sequence = 0
        async for raw_chunk in your_upstream_model_stream():
            r = await client.post(
                f"https://app.collieai.io/v1/jobs/{job_id}/chunks",
                headers={"Authorization": f"Bearer {API_KEY}"},
                json={
                    "sequence": sequence,
                    "content": raw_chunk.text,
                    "is_final": False,
                },
                timeout=10.0,
            )
            r.raise_for_status()
            body = r.json()
            for emit in body["emits"]:
                if emit["blocked"]:
                    # A rule blocked — terminate your upstream
                    # generation, surface the block to the user.
                    handle_block(emit["triggered_rules"])
                    return
                if emit["content"]:
                    yield emit["content"]
            sequence += 1
            if body["finished"]:
                return

        # Final flush — empty content with is_final=true tells the
        # engine to drain its stable-window buffer.
        r = await client.post(
            f"https://app.collieai.io/v1/jobs/{job_id}/chunks",
            headers={"Authorization": f"Bearer {API_KEY}"},
            json={"sequence": sequence, "content": "", "is_final": True},
            timeout=10.0,
        )
        for emit in r.json()["emits"]:
            if emit["content"]:
                yield emit["content"]
```

### 3. (Optional) Subscribe to the SSE stream

```python
async with httpx.AsyncClient() as client:
    async with client.stream(
        "GET",
        f"https://app.collieai.io/v1/jobs/{JOB_ID}/stream",
        headers={
            "Authorization": f"Bearer {API_KEY}",
            "Accept": "text/event-stream",
        },
        timeout=None,
    ) as r:
        async for line in r.aiter_lines():
            if line.startswith("data: "):
                event_data = json.loads(line[len("data: "):])
                # Forward to your end user...
```

## Sequence numbers and idempotency

Chunks are numbered `0, 1, 2, ...`. The contract is **monotonic with no gaps** — submitting `sequence=2` before CollieAi sees `sequence=1` returns `409 chunk_sequence_conflict` with `expected_sequence` and `received_sequence` fields.

Re-submitting the **last** sequence with the **same body** is an idempotent retry — you get the cached response back, no double-filtering. This is what lets you retry safely on network errors without producing duplicate emits.

Re-submitting the same sequence with a **different body** is a contract violation — you get `409 chunk_idempotency_conflict`. If you need to send different content, use a new sequence.

## Terminal state

A session is terminal when:

* You submit a chunk with `is_final=true` and the response comes back with `finished=true`.
* A rule fires a block on any chunk. The response has an emit with `blocked=true` and `finished=true`.

Once terminal, subsequent submits return `409 chunk_session_finished` — create a new job to start a new stream. The terminal state is also published as the SSE `end` event with `reason: final` (`is_final` flush), `reason: blocked` (rule block), or `reason: session_unrecoverable` (rare: the session entered a state no retry can repair — a stream gap from a prior commit failure, lost or foreign emit history, lost session state, or corrupt/unreadable session state).

## URL reputation on a customer-owned stream

A [URL reputation](../security-rules/blocking-threats/url-reputation.md) rule
cannot judge a partial URL, and on this path CollieAi does not hold your
chunks — you release them to your own client. What happens depends on whether
the rule on output is enforced:

* **Enforced** — the policy and the rule are in Enforce, and your deployment
  does not restrict the rule's feed to Monitor. The rule needs the complete
  response before anything is released, so this route cannot serve the
  policy: a new chunk session is refused with `400 chunk_streaming_unsupported`.
  Send the completed response to the
  [`/response` endpoint](../api-reference/jobs.md#post-v1jobsjob_idresponse)
  instead — it is checked before you release it — or put the rule on input
  only (`direction: "inbound"`).
* **Monitor** — the policy's, the rule's own, or a feed your deployment
  restricts to Monitor (URLhaus on the hosted service today). The stream is
  served. The check runs at **finalize**, over the completed response, and its
  result is recorded rather than applied to bytes that are already gone. Plan
  for it the way you plan for any monitor-mode finding: the log may tell you
  that a released response contained a known-malicious link, and what you do
  about it is your application's decision.

Two properties of that are worth knowing precisely, because they are narrower
than "the check always runs and is always recorded":

* **A failure before the terminal commit leaves nothing stored** — no response
  and no record of which feed generation was consulted. Your retry is a new
  finalize attempt, and it may bind whatever generation is current by then.
  Only the attempt that reaches the terminal commit becomes durable, so there
  is nothing to compare two attempts against.
* **Replay after the terminal commit** returns the stored response and the
  generation recorded with it. It does not re-bind and does not re-evaluate, so
  a feed published between your two requests does not change the answer you
  get — which is the point: a committed terminal result is stable.

The finalize observation itself is **best effort**. It is produced after the
terminal commit, it is not re-produced by a replay, and if the process fails in
that interval it is simply absent. Treat a missing observation on a terminal
chunk row as "not recorded", never as "nothing was found".

## Stand-ins on a customer-owned stream

When the project's policy has an enforcing [stand-in rule](../security-rules/detecting-pii/pseudonymization.md#the-jobs-api)
and the deployment uses stand-ins on the jobs API (a preview, on at app.collieai.io; other
deployments turn it on separately), the input check returns your values replaced with stand-ins,
and you send the model that text.
Stream the model's reply to the **same job** — or to a session that claimed the input check with
`input_job_id` — and the emits come back with your original values where the model wrote their
stand-ins:

* The output rules let the stand-ins through; a value the model wrote itself is checked as usual.
* Text that could still be the start of a stand-in is held back until the next chunk shows how it
  goes on; the final chunk (`is_final: true`) lets out the rest, and so does a block, just before
  its blocked emit. Forward `emits[].content` as it comes, and always send the final chunk.
* Every chunk of such a job waits for the job's own input check to finish, since it restores from
  what that check returned: start streaming only once you have sent the model the input check's
  text. A session that claimed an input check never waits.
* A retry of a sequence returns the same emits, restored the same way.
* A stand-in inside a link is restored only when your input carried that link.
* The chunk entries in the logs hold the reply as the model wrote it, with its stand-ins, and
  how many values the input check replaced; the SSE stream and the chunk answers hold the restored
  text until the session expires.

The policy must be one this route can stream. A policy whose only rules check input — stand-in
rules of Direction Input among them — has nothing to filter on output, and its chunks are refused
with `400 chunk_streaming_unsupported`: send the completed reply to the
[`/response` endpoint](../api-reference/jobs.md#post-v1jobsjob_idresponse) instead. A stand-in
rule of Direction All also masks output, so beside another output rule it makes a multi-rule
policy that can change text, which this route does not serve either.

A job that only checks output (no input) has no stand-ins to restore. Where the deployment does
not use stand-ins on the jobs API, a stand-in rule masks the job's input with a label like any mask
rule, the chunks stream as for any job, and nothing is restored.

## Error handling

The error envelope is the same OpenAI-compatible shape used elsewhere: `{"error": {"message", "type", "code"}}`. The full list lives in the [`POST /chunks` API reference](../api-reference/jobs.md#post-v1jobsjob_idchunks). The codes you'll handle most often:

| Code                           | What to do                                                                                                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `chunk_sequence_conflict`      | Re-sync to the `expected_sequence` field in the error body.                                                                                                                                      |
| `chunk_filter_timeout` (`504`) | Retry the SAME sequence with backoff. The chunk wasn't accepted; retries are safe via idempotency.                                                                                               |
| `chunk_concurrent_submit`      | Another submit is in flight. Serialize submissions per job\_id.                                                                                                                                  |
| `chunk_session_finished`       | The session is over (final or block). Stop submitting; this job is done.                                                                                                                         |
| `chunk_streaming_unsupported`  | The project's policy can't stream (e.g. has no output rule at all, an LLM-detection rule, or an enforced URL reputation rule on output). Use the [synchronous `/response` endpoint](../api-reference/jobs.md#post-v1jobsjob_idresponse) instead, or split the policy. |
| `chunk_session_unrecoverable`  | The session entered a state no retry can repair — a stream gap from a prior commit failure, lost or foreign emit history, lost session state, or corrupt/unreadable session state (very rare). Create a new job.                                   |
| `chunk_idempotency_conflict`   | You re-submitted a sequence with a different body. Use a new sequence number for new content.                                                                                                    |
| `chunk_policy_changed`         | The project's policy changed mid-stream. Create a new job — it picks up the updated policy.                                                                                                      |
| `chunk_persistence_unavailable` (`503`) | A storage step ended in an uncertain state. Retry the SAME sequence with backoff — always safe; the SDKs do this automatically. Depending on the branch (the error `message` says which), the retry re-processes/replays the chunk, records or lands on the session's terminal state (possibly a `409 chunk_session_unrecoverable`), or repairs the job's status record. |
| `chunk_resolution_unavailable` (`503`) | The server couldn't **resolve** the policy (a dependency outage, not a policy problem). Retry the SAME sequence with backoff; the SDKs do this automatically.                             |
| `chunk_inbound_pending` (`503`) | On the final chunk, which completes the job — and on every chunk when an enforcing stand-in rule checked the input on a deployment that uses stand-ins on the jobs API ([above](#stand-ins-on-a-customer-owned-stream)): the chunk waits a few seconds for the job's input check, which has still not passed. Seen when a job created with `message_input` and no `input_job_id` streams faster than its own input check. Retry the SAME sequence with backoff; the SDKs do this automatically. |

## SSE consumer semantics

The SSE endpoint publishes **only emits the API has accepted** — partial-write entries from a failed commit pipeline are never visible. Subscribers may freely disconnect and reconnect using the standard `Last-Event-ID` HTTP header:

```bash
curl -N https://app.collieai.io/v1/jobs/job_abc123def456/stream \
  -H "Authorization: Bearer clai_your_api_key" \
  -H "Accept: text/event-stream" \
  -H "Last-Event-ID: 5-2"
```

Server resumes from the event after `5-2`. Without the header, the full backlog from chunk 0 is replayed — useful for first-time subscribers connecting late.

Periodic `: keepalive\n\n` comments are sent when no new emits arrive; treat them as no-ops. The stream always closes with a single `event: end` carrying a `reason` field — see the [API reference](../api-reference/jobs.md#get-v1jobsjob_idstream) for the full list.

## Limits

* **Per-chunk filter budget**: 2 seconds by default. Exceeding returns `504 chunk_filter_timeout`; retry with backoff.
* **Per-chunk content size**: 64 KB. Larger chunks should be split client-side.
* **Concurrent submits per job**: 1. Submissions must be serial.
* **Job state TTL**: 1 hour after the last activity. Long-running streams that idle past the TTL need a fresh job.
* **Stream retention**: 10,000 emits per job. Real-time consumers don't hit this; consumers that catch up from history may, in which case earlier emits are no longer replayable.

## Compared to the drop-in proxy

| Aspect              | Drop-in proxy streaming                             | Chunk ingestion (this page)                               |
| ------------------- | --------------------------------------------------- | --------------------------------------------------------- |
| Who calls the LLM   | CollieAi (you point your SDK at `app.collieai.io`)  | You (CollieAi never sees your provider credentials)       |
| Models supported    | OpenAI-compatible, Anthropic                        | Any model — you do the inference                          |
| Streaming format    | Native OpenAI / Anthropic SSE on the proxy response | CollieAi-shaped SSE on `/v1/jobs/{id}/stream`             |
| Filter timing       | Per-token, transparent                              | Per-submitted-chunk; you control batching                 |
| Mid-stream block UX | Provider's native error event                       | `blocked: true` emit + `reason: blocked` SSE end          |
| Best for            | Drop-in replacement for OpenAI/Anthropic            | Multi-provider stacks, self-hosted models, custom routers |

## Next steps

* [`POST /v1/jobs/{id}/chunks` API reference](../api-reference/jobs.md#post-v1jobsjob_idchunks) — full request/response/error shapes
* [`GET /v1/jobs/{id}/stream` API reference](../api-reference/jobs.md#get-v1jobsjob_idstream) — SSE event format and resume semantics
* [Webhooks](webhooks.md) — terminal-state durable notifications for the webhook async-job flow (chunk-ingestion sessions terminate via `finished: true` on the chunk response and `event: end` on the SSE stream instead)

### Frequently asked questions

**Can I filter streaming output from a self-hosted or custom model?** Yes. CollieAi's customer-owned streaming lets you push your model's output chunks to a job and receive real-time, rule-filtered text back — for self-hosted, open-source, or multi-provider models that don't go through the drop-in proxy.

**How is customer-owned streaming different from the drop-in proxy?** With the drop-in proxy, CollieAi calls the LLM for you and streams the filtered response. With customer-owned streaming, you call your own model and push chunks to CollieAi for filtering, so CollieAi never sees your provider credentials.
