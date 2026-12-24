---
description: >-
  Connect Anthropic's Claude to CollieAi — use the native Messages API
  (/v1/messages) or the OpenAI-compatible endpoint with claude-* models, secured
  by the same guardrails.
icon: claude
---

# Anthropic SDK Integration

CollieAi proxies Anthropic's Claude models through two surfaces:

* **`/v1/chat/completions`** — OpenAI-compatible. Use this when your app uses the OpenAI SDK and you want to call Claude: send a `claude-*` model name. CollieAi translates between OpenAI and Anthropic shapes automatically.
* **`/v1/messages`** — Native Anthropic Messages API. Use this when your app already uses the Anthropic SDK directly.

Both surfaces apply the same authentication, rate limiting, content filtering, and audit logging.

{% hint style="info" %}
Using OpenAI models instead? See [OpenAI SDK Integration](openai-sdk-integration.md) — CollieAi applies the same security pipeline across every provider.
{% endhint %}

## Add an Anthropic provider token

1. Open the dashboard at [https://app.collieai.io](https://app.collieai.io).
2. Go to **Provider Tokens → Add token**.
3. Select **Anthropic (Claude)** as the provider, paste your `sk-ant-...` key, give it a name, and mark it as default: with several Anthropic tokens, CollieAi uses the default one. Without any, every request is refused.

CollieAi never logs your API key in plaintext — it's encrypted at rest with Fernet.

## Option A — Native Anthropic SDK (recommended)

Change two values in your Anthropic client: point `base_url` at CollieAi, and pass your CollieAi key as `api_key` in place of the Anthropic key. CollieAi mounts `/v1/messages` with the same shape Anthropic does and accepts the key in the header the SDK sends it in, so you add no headers yourself.

{% tabs %}
{% tab title="Python" %}
```bash
pip install anthropic
```

```python
from anthropic import Anthropic

client = Anthropic(
    base_url="https://app.collieai.io",
    api_key="clai_your_api_key_here",
)
client.auth_token = None  # some SDK versions also send ANTHROPIC_AUTH_TOKEN

message = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Hello, Claude!"}
    ],
)
print(message.content[0].text)
```
{% endtab %}

{% tab title="Node.js" %}
```bash
npm install @anthropic-ai/sdk
```

```javascript
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic({
  baseURL: "https://app.collieai.io",
  apiKey: "clai_your_api_key_here",
  authToken: null, // some SDK versions also send ANTHROPIC_AUTH_TOKEN
});

const message = await client.messages.create({
  model: "claude-sonnet-4-6",
  max_tokens: 1024,
  messages: [{ role: "user", content: "Hello, Claude!" }],
});
console.log(message.content[0].text);
```
{% endtab %}

{% tab title="cURL" %}
```bash
curl https://app.collieai.io/v1/messages \
  -H "Authorization: Bearer clai_your_api_key_here" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-6",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Hello, Claude!"}]
  }'
```
{% endtab %}
{% endtabs %}

### What the native route does not take

`/v1/messages` takes text only. Requests with tools, images, documents or extended thinking are refused: [v1 restrictions](../api-reference/messages.md#v1-restrictions) has the full list. Other Anthropic endpoints, such as token counting (`/v1/messages/count_tokens`) and Message Batches (`/v1/messages/batches`), are not served and answer `404`.

Two addresses do answer, because CollieAi has its own API there. `/v1/files` is the CollieAi [file API](../api-reference/files.md): a file the Anthropic SDK uploads with the CollieAi client is stored at CollieAi where file analysis is on, as at app.collieai.io, and Anthropic never gets it. `/v1/models` lists the models of your provider tokens, in OpenAI's shape.

Keep the calls CollieAi does not serve or refuses, file uploads included, on a separate client that goes to Anthropic directly, with your Anthropic key. Choose the client by the kind of call, and never retry there a request CollieAi blocked: it would reach the model unchecked. CollieAi does not check the direct client's calls; to check their text, use the [CollieAi SDK](../sdks/overview.md).

{% hint style="warning" %}
**Stop when the CollieAi key is missing.** A client created without a key takes `ANTHROPIC_API_KEY` from the environment, so your Anthropic key would be sent to CollieAi. In Python read the key with `os.environ["COLLIEAI_API_KEY"]`, which stops by itself; in Node.js check it: `if (!process.env.COLLIEAI_API_KEY) throw new Error("COLLIEAI_API_KEY is not set");`

**Keep `ANTHROPIC_AUTH_TOKEN` away from this client.** If that variable is set, some versions of the Anthropic SDK send its value to CollieAi along with the key you pass, and CollieAi answers `401`. In Node.js pass `authToken: null`, as above. In Python set `client.auth_token = None` right after you create the client, as above: passing `auth_token=None` to the constructor does not help. A copy made with `client.with_options(...)` reads the variable again, so set it on the copy too. If the app does not need the variable, do not set it at all.
{% endhint %}

## Option B — OpenAI SDK targeting Claude models

Already on the OpenAI SDK? Keep your client, just send a `claude-*` model name. CollieAi will route to Anthropic and translate the response back to OpenAI shape.

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://app.collieai.io/v1",
    api_key="clai_your_api_key_here",
)

response = client.chat.completions.create(
    model="claude-sonnet-4-6",  # <-- claude-* models route to Anthropic
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

## Streaming

Both routes support streaming. The native `/v1/messages` route forwards Anthropic's event-typed SSE format; the OpenAI-compatible route emits OpenAI-shape SSE chunks.

```python
# Native Anthropic streaming
with client.messages.stream(
    model="claude-sonnet-4-6",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Write a haiku."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

## Supported features (v1)

| Feature                        | `/v1/chat/completions` (claude-\* model) | `/v1/messages` (native)       |
| ------------------------------ | ---------------------------------------- | ----------------------------- |
| Text generation                | ✅                                        | ✅                             |
| Streaming                      | ✅                                        | ✅                             |
| System prompts                 | ✅ (auto-extracted from messages)         | ✅ (top-level `system` field)  |
| Stop sequences                 | ✅ (`stop` → `stop_sequences`)            | ✅                             |
| Temperature / top\_p           | ✅                                        | ✅                             |
| Prompt caching                 | ✅ (counts surface in usage metrics)      | ✅                             |
| Tool calling                   | ❌ — coming in a later release            | ❌ — coming in a later release |
| Vision (image input)           | ❌ — coming in a later release            | ❌ — coming in a later release |
| `n > 1` (multiple completions) | ❌ — Anthropic doesn't support            | n/a                           |
| `logprobs`                     | ❌ — Anthropic doesn't support            | n/a                           |
| `response_format` (JSON mode)  | ❌ — use prompt-based guidance instead    | n/a                           |

Unsupported fields are refused on both surfaces rather than silently dropped, but not always with the same error:

| Request                                                  | `/v1/chat/completions` (claude-\* model) | `/v1/messages` (native)        |
| -------------------------------------------------------- | ---------------------------------------- | ------------------------------ |
| `tools`, images, `store`, `reasoning_effort`             | `400 unsupported_for_provider`           | `400 unsupported_for_provider` |
| `n` above 1, `logprobs`, `seed`, `response_format` (JSON mode) | `400 unsupported_for_provider`     | `422 validation_error`         |
| A field the route does not know, such as `thinking`      | `422 validation_error`                   | `422 validation_error`         |

On the native route `400 unsupported_for_provider` also covers non-text content blocks (`image`, `tool_use`, `tool_result`, `document`, `thinking`) because CollieAi's filter and prompt-size cap operate on text. See [v1 restrictions on /v1/messages](../api-reference/messages.md#v1-restrictions) for the full list.

## Supported models

CollieAi recognizes any model name starting with `claude-` (or `claude.`) as Anthropic. The curated list returned by `GET /v1/models` includes:

* `claude-opus-4-7`
* `claude-opus-4-6`
* `claude-sonnet-4-6`
* `claude-haiku-4-5-20251001`
* `claude-3-5-sonnet-20241022`
* `claude-3-5-haiku-20241022`
* `claude-3-opus-20240229`

Other Claude variants (Bedrock, custom deployments) work too as long as the name starts with `claude-`.

### Frequently asked questions

**Can I use Claude with CollieAi?** Yes. CollieAi proxies Anthropic's Claude models through two surfaces — the native Messages API at `/v1/messages` and the OpenAI-compatible `/v1/chat/completions` endpoint with a `claude-*` model name — both secured by the same guardrails.

**Do I need to change my Anthropic SDK code to use CollieAi?** Only where the client is created: point `base_url` at CollieAi and replace the Anthropic key with your CollieAi key (`COLLIEAI_API_KEY`). If you change only `base_url`, your Anthropic key is sent to CollieAi. Calls CollieAi [does not take](#what-the-native-route-does-not-take) stay on a client that goes to Anthropic directly.

**Can I keep the OpenAI SDK while calling Claude through CollieAi?** Yes. Keep your OpenAI client and send a `claude-*` model name; CollieAi routes the request to Anthropic and translates the response back to OpenAI shape.
