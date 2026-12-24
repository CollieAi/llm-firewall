---
description: >-
  CollieAi native Anthropic Messages API — the POST /v1/messages endpoint that
  matches api.anthropic.com verbatim for Claude, with CollieAi auth, filtering,
  and audit logging.
icon: claude
---

# Messages (native Anthropic)

## POST /v1/messages

Create a Claude completion through CollieAi using Anthropic's native Messages API shape. Use this route when your application is already built against the Anthropic SDK — request and response bodies match `api.anthropic.com/v1/messages` verbatim, with CollieAi's auth, rate limiting, content filtering, and audit logging layered on top.

For OpenAI-shape clients, use [`/v1/chat/completions`](chat-completions.md) instead — that route translates between OpenAI and Anthropic shapes automatically when the model is `claude-*`.

**URL:** `https://app.collieai.io/v1/messages`

**Auth:** API key `clai_xxx`, in the `x-api-key` header or as a Bearer token. If a request carries both, the Bearer token is used.

**Required:** an Anthropic provider token configured in the dashboard.

### Request Body

| Field            | Type             | Required | Description                                                                                                                                |
| ---------------- | ---------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `model`          | string           | Yes      | Must be a `claude-*` model. Non-Anthropic models return `400 wrong_endpoint`.                                                              |
| `messages`       | array            | Yes      | Conversation history. Each item has `role` (`user`/`assistant`) and `content` (string or **text** content blocks). See restrictions below. |
| `max_tokens`     | integer          | Yes      | Required by Anthropic. Maximum tokens to generate.                                                                                         |
| `system`         | string \| array  | No       | System prompt. String form recommended. If array, each block must be `type: "text"`.                                                       |
| `temperature`    | number           | No       | 0.0 - 1.0.                                                                                                                                 |
| `top_p`          | number           | No       | 0.0 - 1.0.                                                                                                                                 |
| `top_k`          | integer          | No       | Sample from top-K tokens.                                                                                                                  |
| `stop_sequences` | array of strings | No       | Up to 4 sequences where generation stops.                                                                                                  |
| `stream`         | boolean          | No       | Stream events via SSE. Default `false`.                                                                                                    |
| `metadata`       | object           | No       | Arbitrary metadata, forwarded to Anthropic.                                                                                                |

`service_tier` is accepted too. Any other top-level field is refused, because it could carry content past CollieAi's filter, prompt-size cap, and audit logging — see restrictions below.

### v1 restrictions

To guarantee that filtering, prompt-size caps, and audit logging apply to every request — the same promise that `/v1/chat/completions` makes — the native route currently accepts **text content only**. The following fields and content block types are rejected with `400 unsupported_for_provider`, except where the table says `422`:

| Rejected                                       | Why                                                                                                                   |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `tools`                                        | Tool schemas would bypass prompt-size caps (often thousands of tokens). Coming in a later release.                    |
| `tool_choice`                                  | Same.                                                                                                                 |
| `image` content blocks                         | Image data isn't visible to the text-based filter. Vision support deferred.                                           |
| `tool_use` content blocks (assistant messages) | Tool-call args aren't currently filterable.                                                                           |
| `tool_result` content blocks (user messages)   | Tool output text isn't currently walked by the filter; in agentic flows it often carries the most sensitive data.     |
| `document` content blocks                      | PDF data isn't filterable.                                                                                            |
| `thinking` content blocks                      | Extended-thinking content isn't currently filterable.                                                                 |
| Any other top-level field, such as `thinking` (extended thinking), `output_config`, `mcp_servers`, `container` or a top-level `cache_control` | CollieAi does not know what the field carries. Answered with `422 validation_error`; OpenAI's `reasoning_effort`, `store` and `modalities` with `400`. `cache_control` on a text block is accepted. |
| `extra_body`, `extra_headers`, `extra_query` in the request body | Anthropic-SDK escape hatches that would merge into the upstream request after CollieAi's inspection. Answered with `422 validation_error`. |

Other Anthropic endpoints, such as token counting (`/v1/messages/count_tokens`) and Message Batches (`/v1/messages/batches`), are not served and answer `404`. `/v1/files` does answer, but it is the CollieAi [file API](files.md): a file uploaded there with the Anthropic SDK is stored at CollieAi, not at Anthropic. Keep the calls CollieAi refuses or does not serve on a [client that goes to Anthropic directly](../proxy-integration/anthropic-sdk-integration.md#what-the-native-route-does-not-take); CollieAi does not check them.

Schema also enforces well-formedness on accepted shapes: `messages` cannot be empty, each message needs a `user`/`assistant` role and non-empty `content`, and `text` blocks must carry a non-empty string `text` field. Malformed shapes return `422 validation_error` before any side effects (no quota consumption, no upstream call).

If your application needs any of the deferred features above, please reach out — we're tracking demand to prioritize.

### Example: Non-streaming

```bash
curl -X POST https://app.collieai.io/v1/messages \
  -H "Authorization: Bearer clai_..." \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "messages": [
      {"role": "user", "content": "Hello, Claude!"}
    ]
  }'
```

Response:

```json
{
  "id": "msg_01ABC...",
  "type": "message",
  "role": "assistant",
  "model": "claude-sonnet-4-6",
  "content": [
    {"type": "text", "text": "Hello! How can I help?"}
  ],
  "stop_reason": "end_turn",
  "stop_sequence": null,
  "usage": {
    "input_tokens": 12,
    "output_tokens": 8,
    "cache_creation_input_tokens": 0,
    "cache_read_input_tokens": 0
  }
}
```

### Example: Streaming

Set `"stream": true`. Response uses Anthropic's typed-event SSE format (`message_start`, `content_block_delta`, `message_delta`, `message_stop`):

```
event: message_start
data: {"type": "message_start", "message": {...}}

event: content_block_start
data: {"type": "content_block_start", "index": 0, "content_block": {"type": "text", "text": ""}}

event: content_block_delta
data: {"type": "content_block_delta", "index": 0, "delta": {"type": "text_delta", "text": "Hi"}}

...
```

### Error Responses

| Status | Type | Code | Cause |
| ------ | ---- | ---- | ----- |
| 400 | `invalid_request_error` | `wrong_endpoint` | Model is not `claude-*`. Use `/v1/chat/completions` for OpenAI models. |
| 400 | `invalid_request_error` | `400` | No Anthropic provider token configured: `No Anthropic API key configured. Please add one in your dashboard.` Add one under [Provider Tokens](../projects-and-policies/provider-tokens.md). |
| 400 | `unsupported_for_provider` | same | Request uses a feature listed in [v1 restrictions](messages.md#v1-restrictions) — tools, vision, tool\_use/tool\_result/document/thinking blocks, etc. |
| 400 | `policy_violation` | `content_blocked` | An Input rule blocked the request. The model was not called. |
| 400 | `policy_violation` | `response_blocked` | An Output rule blocked the reply. While streaming, the block arrives as an `event: error` of type `policy_violation`, without a code. |
| 400 | `billing_limit` | `400` | Prompt exceeds the plan's `max_prompt_tokens` cap. |
| 400 | `pseudonymize_header_invalid` | same | The `X-CollieAi-Pseudonymize` header does not follow its format or limits ([declared values](../security-rules/detecting-pii/pseudonymization.md#declaring-values-for-a-request)). Nothing was sent. |
| 401 | `authentication_error` | `401` | Missing, invalid or expired API key. |
| 413 | `request_body_too_large` | same | The body is larger than 50 MiB; refused unprocessed. |
| 422 | `pseudonymization_egress_refused` | same | A value a [stand-in rule](../security-rules/detecting-pii/pseudonymization.md) recognises sits where it cannot be replaced: inside a longer word, split across two text blocks of a message, or in a field such as `metadata` or `stop_sequences`. The message names the field, never the value. |
| 422 | `validation_error` | `422` | Malformed request shape — empty `messages`, missing/invalid `role` or `content`, non-string `text` in a text block — or a field that is not accepted. Returned before any side effects (no quota, no upstream call). |
| 429 | `rate_limit_exceeded` | `429` | Project RPM limit hit. Anthropic's own rate limit answers 429 with the code `upstream_error` (below). |
| 429 | `billing_limit` | `429` | Monthly API call limit exceeded. |
| 503 | `service_unavailable` | `pseudonymization_disabled` / `pseudonymization_unavailable` | A stand-in rule enforces (or the request declares values) and the deployment has pseudonymization turned off, or the request could not be pseudonymized. Nothing was sent. |
| 4xx/5xx | the error's class, such as `RateLimitError` or `InternalServerError` | `upstream_error` | Anthropic refused or failed the call: the status is Anthropic's and the message CollieAi's — Anthropic's own text is not passed on. A stream ends with an `event: error` of type `upstream_error`. |

### Filtering and audit

Native `/v1/messages` accepts text content only (see [v1 restrictions](messages.md#v1-restrictions)) — both string-shaped and `[{"type": "text", "text": "..."}]`-list-shaped content. Input filtering runs on each message's text content; a message an input mask changes is sent as a single text block, and every other message keeps its blocks as you sent them. Output filtering runs on the assembled response text before it reaches the client. If a rule masks content, the masked text is emitted in a single synthetic text block; the original token counts from upstream are preserved in the response so client-side billing reconciliation matches Anthropic's invoice.

With a [stand-in rule](../security-rules/detecting-pii/pseudonymization.md) (preview; on at app.collieai.io, other deployments need enabling), values are replaced with stand-ins in the `system` prompt and in every message — each text block on its own, so the blocks keep their shape — and written back into the reply, streaming or not. The [`X-CollieAi-Pseudonymize`](../security-rules/detecting-pii/pseudonymization.md#declaring-values-for-a-request) request header works here as on `/v1/chat/completions`. The answer carries `X-Collie-Pseudonymized: <n>`, the number of distinct values replaced.

Every request is logged to `request_logs` with `endpoint="/v1/messages"` and `provider="anthropic"`. Anthropic-specific prompt-caching counters (`cache_creation_input_tokens`, `cache_read_input_tokens`) are stored in dedicated columns for cache-hit-rate analytics, and their values are also summed into `prompt_tokens` so subscription billing matches what Anthropic charges. On blocked or masked responses, the audit log records the masked text (or empty for blocked) rather than the original content.
