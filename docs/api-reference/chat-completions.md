---
description: >-
  CollieAi chat completions API — the OpenAI-compatible POST
  /v1/chat/completions endpoint that   auto-routes gpt-* to OpenAI and claude-*
  to Anthropic, plus GET /v1/models.
icon: message
---

# Chat completions

## POST /v1/chat/completions

Create a chat completion through the CollieAi proxy. OpenAI-compatible request format. CollieAi auto-routes to the right upstream provider based on the `model` field:

* `claude-*`, `claude.*` → **Anthropic** (translated to and from the Messages API)
* `gpt-*`, `o1-*`, `o3-*`, `o4-*`, `chatgpt-*` and every other name → **OpenAI**, or the custom `base_url` of your OpenAI provider token

This route answers chat completions only. Embedding, image and audio models have endpoints of their own at OpenAI, and CollieAi [does not serve them](../proxy-integration/openai-sdk-integration.md#which-openai-endpoints-does-collieai-serve).

If your project has an Anthropic provider token configured, sending `model="claude-sonnet-4-6"` Just Works — same request shape, same response shape, no client changes. Some OpenAI-only features (`n > 1`, `logprobs`, `response_format`, tool calling, vision) are rejected with `400 unsupported_for_provider` against `claude-*` models so behavior never silently differs from what you requested. See [Anthropic SDK Integration](../proxy-integration/anthropic-sdk-integration.md) for the full compatibility matrix.

Prefer Anthropic's native request shape? Use [`/v1/messages`](messages.md) instead.

**URL:** `https://app.collieai.io/v1/chat/completions`

**Auth:** Bearer token (API key `clai_xxx`)

### Request Body

| Field               | Type             | Required | Description                                                |
| ------------------- | ---------------- | -------- | ---------------------------------------------------------- |
| `model`             | string           | Yes      | Model identifier (e.g. `gpt-4o`, `claude-3-opus-20240229`) |
| `messages`          | array            | Yes      | Array of message objects                                   |
| `temperature`       | number           | No       | Sampling temperature, 0-2. Default: 1                      |
| `max_tokens`        | integer          | No       | Maximum tokens to generate                                 |
| `stream`            | boolean          | No       | Stream partial responses via SSE. Default: `false`         |
| `top_p`             | number           | No       | Nucleus sampling threshold. Default: 1                     |
| `frequency_penalty` | number           | No       | Penalize repeated tokens, -2.0 to 2.0. Default: 0          |
| `presence_penalty`  | number           | No       | Penalize tokens already present, -2.0 to 2.0. Default: 0   |
| `stop`              | string or array  | No       | Up to 4 sequences where generation stops                   |
| `tools`             | array            | No       | List of tool/function definitions                          |
| `tool_choice`       | string or object | No       | Controls tool usage (`auto`, `none`, or specific tool)     |
| `response_format`   | object           | No       | `{"type": "text"}` or `{"type": "json_object"}`; `json_schema` is refused |
| `seed`              | integer          | No       | Seed for deterministic sampling                            |
| `user`              | string           | No       | End-user identifier for abuse tracking                     |

Besides these, `max_completion_tokens`, `n`, `logprobs`, `top_logprobs`, `logit_bias`, `stream_options`, `parallel_tool_calls`, `reasoning_effort`, `service_tier`, `store`, `modalities` and `metadata` are accepted. Any other field is refused.

### What this route refuses

| Request | Answer |
| --- | --- |
| Structured outputs: `response_format` of type `json_schema` | `422 validation_error` |
| A field this page does not name, such as `web_search_options`, `prediction`, `verbosity`, `audio`, or the legacy `functions` and `function_call` | `422 validation_error` |
| `tools`, unless `tool_choice` is `none`, on a project whose policy has Output rules, when the request streams or a rule masks. **Starter Monitor**, the policy Get Started creates, has such a rule | `422 tool_calls_unsupported_with_outbound_filtering`, see [Tool Calls and Filtering](#tool-calls-and-filtering) |
| Image, audio and file parts, where the policy rejects them | `422 binary_parts_rejected`, see [Image, audio and file parts](#image-audio-and-file-parts) |
| For `claude-*` models: `tools` whatever the `tool_choice`, images and OpenAI-only options | `400 unsupported_for_provider` |

These requests are refused before the model is called. A request with tools can also be refused after the model has answered, for example with `tool_call_items_limit_exceeded`: see [Tool Calls and Filtering](#tool-calls-and-filtering).

If your app depends on a kind of request listed here, send that kind through a [client that goes to OpenAI directly](../proxy-integration/openai-sdk-integration.md#keep-the-other-calls-on-a-direct-client) from the start. Do not use that client to retry a request CollieAi blocked: it would reach the model unchecked.

### Message Format

| Field          | Type            | Required | Description                                                |
| -------------- | --------------- | -------- | ---------------------------------------------------------- |
| `role`         | string          | Yes      | One of `system`, `developer`, `user`, `assistant`, `tool`  |
| `content`      | string or array | Yes      | Message content (string or content parts array)            |
| `name`         | string          | No       | Optional participant name                                  |
| `tool_calls`   | array           | No       | Tool calls made by the assistant                           |
| `tool_call_id` | string          | No       | ID of the tool call this message responds to (`tool` role) |

`developer` is the role OpenAI's o-series and gpt-5 models take for the
system message. CollieAi treats it as a `system` message: your Input rules
check it on every request, and for `claude-*` models it becomes part of the
system prompt.

### Example Request

```bash
curl -X POST https://app.collieai.io/v1/chat/completions \
  -H "Authorization: Bearer clai_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-4o",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "What is CollieAI?"}
    ],
    "temperature": 0.7,
    "max_tokens": 500
  }'
```

### Response -- `200 OK`

```json
{
  "id": "chatcmpl-abc123",
  "object": "chat.completion",
  "created": 1709000000,
  "model": "gpt-4o",
  "choices": [
    {
      "index": 0,
      "message": {
        "role": "assistant",
        "content": "CollieAI is an AI firewall and governance platform..."
      },
      "finish_reason": "stop"
    }
  ],
  "usage": {
    "prompt_tokens": 25,
    "completion_tokens": 42,
    "total_tokens": 67
  }
}
```

The response body is 100% OpenAI-compatible. CollieAI metadata is returned via response headers (see below).

### CollieAI Headers

Responses that reach the proxy pipeline (status 200, 400 policy violations, 429 rate limits, and upstream errors) include these headers. Early rejections (401 auth, 403 IP block, 422 validation) do not, since the request never entered the proxy.

| Header                 | Type    | Description                                                                                                                                                                                          |
| ---------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `X-Collie-Duration-Ms` | integer | Proxy processing time in milliseconds. For non-streaming this is the full round-trip; for streaming it reflects setup time (auth + input filtering) since headers are sent before the stream begins. |
| `X-Collie-Proxied-At`  | integer | Unix timestamp when the request was processed                                                                                                                                                        |
| `X-Collie-Api-Version` | string  | API version (currently `v1`)                                                                                                                                                                         |
| `X-Collie-Pseudonymized` | integer | On a completion or stream of a request an enforcing [stand-in](../security-rules/detecting-pii/pseudonymization.md) rule checked (preview): how many distinct values were replaced, `0` when none |

### Streaming

When `stream: true`, the response uses Server-Sent Events (SSE):

```
data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1709000000,"model":"gpt-4o","choices":[{"index":0,"delta":{"role":"assistant","content":"Collie"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1709000000,"model":"gpt-4o","choices":[{"index":0,"delta":{"content":"AI"},"finish_reason":null}]}

data: {"id":"chatcmpl-abc123","object":"chat.completion.chunk","created":1709000000,"model":"gpt-4o","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

### Tool Calls and Filtering

Model-generated tool-call arguments ride the model response, and tool
results re-enter the conversation as `tool`-role messages — both are
content, and both are covered by filtering where the deployment
supports it:

- **Projects without Output rules** never see the tool-call refusal
  (the `422` guard exists for the Output-rule interaction); tool
  schemas are forwarded as-is. Input-rule filtering of tool content
  (below) still applies on deployments with the feature — Output
  rules govern the guard, not whether Input rules run.
- **Projects with Output rules**: on deployments with tool-call
  filtering enabled, non-streaming requests run
  `tool_calls[].function.arguments` through your Output rules (every
  choice) — a match answers `400 response_blocked` instead of leaking
  past the filter. Tool-call arguments are never rewritten:
  mask-capable Output rules (a `mask` decision, or a per-category
  `mask` in a rule's configuration) are incompatible with tool calls,
  and requests on such projects are refused with `422
  tool_calls_unsupported_with_outbound_filtering`, as are streaming
  tool-call requests and deployments without the feature.
- **Tool results** (`tool`-role messages) and historical assistant
  `tool_calls` in the request are always evaluated by your Input rules
  on deployments with tool-call filtering enabled — block rules keep
  full coverage of tool content regardless of what other rules exist.
  A mask-type Input rule rewrites tool-result text exactly like
  message text; a mask decision that matches inside historical
  tool-call *arguments* cannot be honored (arguments are never
  rewritten) and the request is refused with `422
  tool_call_arguments_mask_unsupported`. One evaluation budget spans the whole
  exchange: tool-call items in the request (historical arguments and
  tool results) and the model-generated tool-call arguments in the
  response draw from the same per-completion limit — so the
  `422 tool_call_items_limit_exceeded` refusal can occur either before
  the model call (too many items in the request) or after it (the
  model's response exhausted what the request left). Over-budget
  exchanges are refused rather than partially covered.
- **Stand-in rules** ([pseudonymization](../security-rules/detecting-pii/pseudonymization.md#tool-calls),
  preview): tool results and earlier tool-call arguments go to the model with stand-ins, and
  a tool call in the reply that carries a stand-in is refused (`422
  pseudonymization_tool_call_refused`) unless the request names the tool in the
  `X-CollieAi-Restore-Tools` header, which permits writing your values back into its
  arguments. While streaming, each tool call is held until the model has finished it and
  decided the same way; a refusal ends the stream with an error event of that code. A stand-in
  rule with direction `all` does not count as a mask-capable Output rule here: without
  streaming, on the reply's arguments it lets the request's stand-ins through and refuses any
  other value it matches; a streamed request with tools is refused under it like under any
  other Output rule.

### Image, audio and file parts

CollieAi checks the text of a request. Image, audio and file content parts — any part of a
message's `content` other than `text` and `refusal`, in any message — are not checked on this
route. For `claude-*` models such parts are refused earlier, with `400 unsupported_for_provider`.

What happens to them depends on the project's policy and its
[`file_analysis`](files.md#file-analysis-in-a-policy) settings:

| Policy | Image, audio and file parts |
| --- | --- |
| File analysis off or not configured | Passed to the model unchecked, as before |
| File analysis on (`enabled: true`), `proxy_binary_parts: "reject"` | The request is refused with `422 binary_parts_rejected` |
| File analysis on, `proxy_binary_parts: "pass_uninspected"` | Passed to the model unchecked |
| File analysis on, `proxy_binary_parts` not set | Refused where the file analysis `decision` is `block`, passed where it is `monitor` |

A refused request is not charged and the model is not called. To have a file checked, upload it
with [`POST /v1/files`](files.md) and attach it to a job
([Attachments](jobs.md#attachments-preview)).

```json
{
  "error": {
    "message": "This project's policy rejects image, audio and file parts on /v1/chat/completions: they would reach the model unchecked. Send files as job attachments (POST /v1/files, then `attachments` on POST /v1/jobs), or send text only.",
    "type": "binary_parts_rejected",
    "code": "binary_parts_rejected"
  }
}
```

### Error Responses

| Status | Type                   | Code               | Description                              |
| ------ | ---------------------- | ------------------ | ---------------------------------------- |
| `400`  | `policy_violation`     | `content_blocked`  | Input content blocked by a policy rule (message text, or — on deployments with tool-call filtering — tool results / historical tool-call arguments) |
| `400`  | `policy_violation`     | `response_blocked` | Output response blocked by a policy rule (message content or tool-call arguments) |
| `401`  | `authentication_error` | `401`              | Missing, invalid, or expired API key     |
| `422`  | `tool_calls_unsupported_with_outbound_filtering` | same | The request enables tool calls (`tools` with non-`none` `tool_choice`) on a project with Output rules, and tool-call filtering does not cover this combination — see [Tool Calls and Filtering](#tool-calls-and-filtering) |
| `422`  | `tool_call_arguments_mask_unsupported` | same | A mask-decision Input rule matched inside the tool-call arguments carried by the request history; arguments are never rewritten, so the request is refused |
| `422`  | `tool_call_items_limit_exceeded` | same | The exchange exceeds the deployment's per-completion tool-call evaluation budget — request items (historical arguments + tool results) and model-generated response arguments share one limit, so the refusal can occur after the model call |
| `422`  | `binary_parts_rejected` | same | The policy rejects image, audio and file parts on this route — see [Image, audio and file parts](#image-audio-and-file-parts) |
| `429`  | `rate_limit_exceeded`  | --                 | Per-project rate limit exceeded          |
| `429`  | `billing_limit`        | --                 | Monthly plan quota exceeded              |
| `503`  | `service_unavailable`  | `policy_unavailable` | The request carries image, audio or file parts and the project's policy could not be read to decide on them. Retry shortly, or send text only |

Upstream provider errors are passed through with the provider's status code and a `type` derived from it.

```json
{
  "error": {
    "message": "Request blocked by rule: PII Detection",
    "type": "policy_violation",
    "code": "content_blocked"
  }
}
```

## GET /v1/models

List all models available through the CollieAI proxy for the authenticated project.

**URL:** `https://app.collieai.io/v1/models`

**Auth:** Bearer token (API key `clai_xxx`)

### Example Request

```bash
curl https://app.collieai.io/v1/models \
  -H "Authorization: Bearer clai_your_api_key"
```

### Response -- `200 OK`

```json
{
  "object": "list",
  "data": [
    {
      "id": "gpt-4o",
      "object": "model",
      "created": 1709000000,
      "owned_by": "openai"
    },
    {
      "id": "gpt-4o-mini",
      "object": "model",
      "created": 1709000000,
      "owned_by": "openai"
    },
    {
      "id": "claude-3-opus-20240229",
      "object": "model",
      "created": 1709000000,
      "owned_by": "anthropic"
    }
  ]
}
```

### Error Responses

| Status | Description                |
| ------ | -------------------------- |
| `401`  | Missing or invalid API key |
