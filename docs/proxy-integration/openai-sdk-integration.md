---
description: >-
  Connect your app to CollieAi with the OpenAI SDK — Python, Node.js, cURL, and
  function calling. Point the OpenAI client at CollieAi by changing the
  base_url.
icon: openai
---

# OpenAI SDK Integration

This guide covers how to connect your application to CollieAi using the official OpenAI SDKs, cURL, or environment variables. Every example on this page works identically to a direct OpenAI call - the only difference is the base URL and API key.

## Install the OpenAI SDK

{% hint style="info" %}
This guide covers the OpenAI SDK. If you use Anthropic's Claude, see Anthropic SDK Integration — CollieAi supports the native Messages API too.
{% endhint %}

{% tabs %}
{% tab title="Python" %}
Install the OpenAI Python package if you have not already:

```bash
pip install openai
```
{% endtab %}

{% tab title="Node.js" %}
Install the OpenAI Node.js package:

```bash
npm install openai
```
{% endtab %}
{% endtabs %}

## Add an OpenAI provider token

CollieAi calls OpenAI with your own key. Without one, every request for an OpenAI model is refused with `400` and the message `No OpenAI API key configured. Please add one in your dashboard.`

1. Open **Provider Tokens** in the dashboard and click **Add Token**.
2. Select **OpenAI**, paste your `sk-...` key and give it a name.
3. Check **Set as default token for OpenAI**: with several OpenAI tokens, CollieAi uses the default one.

If you add your key in **Get Started**, it becomes the default for you. See [Provider Tokens](../projects-and-policies/provider-tokens.md#default-token).

## Which OpenAI endpoints does CollieAi serve?

| OpenAI API | Through CollieAi |
| --- | --- |
| Chat Completions, `/v1/chat/completions` | Served and checked. Some requests are refused: see [What this route refuses](../api-reference/chat-completions.md#what-this-route-refuses) |
| List models, `/v1/models` | Served: the models of your provider tokens |
| Responses, `/v1/responses` | Not served |
| Embeddings, `/v1/embeddings` | Not served |
| Images, `/v1/images/generations` | Not served |
| Audio, `/v1/audio/speech` and `/v1/audio/transcriptions` | Not served |
| Moderations, `/v1/moderations` | Not served |
| Batches, `/v1/batches` | Not served |
| Every other OpenAI endpoint, such as Assistants, fine-tuning and Realtime | Not served |

An endpoint that is not served answers `404`. `/v1/files` on CollieAi is its own [file API](../api-reference/files.md) for job attachments, not OpenAI's: it refuses an upload made for OpenAI.

### Keep the other calls on a direct client

If your app makes calls CollieAi does not serve or refuses, give them a client of their own that goes to OpenAI, with your OpenAI key:

{% tabs %}
{% tab title="Python" %}
```python
import os
from openai import OpenAI

# Chat completions: through CollieAi
client = OpenAI(
    base_url="https://app.collieai.io/v1",
    api_key=os.environ["COLLIEAI_API_KEY"],
)

# Embeddings, the Responses API: directly to OpenAI, not checked by CollieAi
direct = OpenAI(
    base_url="https://api.openai.com/v1",
    api_key=os.environ["OPENAI_API_KEY"],
)
```
{% endtab %}

{% tab title="Node.js" %}
```javascript
import OpenAI from "openai";

const apiKey = process.env.COLLIEAI_API_KEY;
if (!apiKey) throw new Error("COLLIEAI_API_KEY is not set");

// Chat completions: through CollieAi
const client = new OpenAI({
  baseURL: "https://app.collieai.io/v1",
  apiKey,
});

// Embeddings, the Responses API: directly to OpenAI, not checked by CollieAi
const direct = new OpenAI({
  baseURL: "https://api.openai.com/v1",
  apiKey: process.env.OPENAI_API_KEY,
});
```
{% endtab %}
{% endtabs %}

Choose the client by the kind of call, and never retry on the direct one a request CollieAi blocked: it would reach the model unchecked. CollieAi does not see what goes through the direct client. To check the text of those calls, use the [CollieAi SDK](../sdks/overview.md) or the [Async Jobs API](../async-jobs/overview.md).

{% hint style="warning" %}
**Stop when the CollieAi key is missing.** A client created without a key takes `OPENAI_API_KEY` from the environment, so your OpenAI key would be sent to CollieAi. `os.environ["COLLIEAI_API_KEY"]` stops a Python app by itself (`os.environ.get(...)` does not); in Node.js, check the variable as above.
{% endhint %}

## Python SDK

Create a client pointed at CollieAi:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://app.collieai.io/v1",
    api_key="clai_your_api_key_here"
)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Hello, how are you?"}
    ]
)

print(response.choices[0].message.content)
```

### Python with Error Handling

A production-ready example that handles all CollieAi-specific error cases:

```python
from openai import OpenAI, APIError, AuthenticationError, RateLimitError

client = OpenAI(
    base_url="https://app.collieai.io/v1",
    api_key="clai_your_api_key_here"
)

def send_message(user_input: str) -> str:
    try:
        response = client.chat.completions.create(
            model="gpt-4o-mini",
            messages=[
                {"role": "system", "content": "You are a helpful assistant."},
                {"role": "user", "content": user_input}
            ]
        )
        return response.choices[0].message.content

    except AuthenticationError:
        # 401: Invalid or expired API key
        return "Authentication failed. Please check your CollieAi API key."

    except RateLimitError:
        # 429: Too many requests
        return "Rate limit exceeded. Please wait and try again."

    except APIError as e:
        if e.code == "content_blocked":
            # Input rule blocked the user's message
            return "Your message was blocked by a security policy."

        if e.code == "response_blocked":
            # Output rule blocked the model's response
            return "The model's response was blocked by a security policy."

        if e.code == "project_inactive":
            return "This project is currently disabled."

        # Catch-all for other API errors (upstream_error, internal_error, etc.)
        return f"An error occurred: {e.message}"
```

### Python Async Streaming

```python
import asyncio
from openai import AsyncOpenAI

client = AsyncOpenAI(
    base_url="https://app.collieai.io/v1",
    api_key="clai_your_api_key_here"
)

async def stream_response():
    stream = await client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": "Tell me a short story about a brave dog."}
        ],
        stream=True
    )

    async for chunk in stream:
        content = chunk.choices[0].delta.content
        if content:
            print(content, end="", flush=True)

    print()

asyncio.run(stream_response())
```

## Node.js SDK

Create a client pointed at CollieAI:

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://app.collieai.io/v1",
  apiKey: "clai_your_api_key_here",
});

const response = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "Hello, how are you?" },
  ],
});

console.log(response.choices[0].message.content);
```

### Node.js with Error Handling

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://app.collieai.io/v1",
  apiKey: "clai_your_api_key_here",
});

async function sendMessage(userInput) {
  try {
    const response = await client.chat.completions.create({
      model: "gpt-4o-mini",
      messages: [
        { role: "system", content: "You are a helpful assistant." },
        { role: "user", content: userInput },
      ],
    });
    return response.choices[0].message.content;
  } catch (error) {
    if (error instanceof OpenAI.AuthenticationError) {
      return "Authentication failed. Please check your CollieAI API key.";
    }

    if (error instanceof OpenAI.RateLimitError) {
      return "Rate limit exceeded. Please wait and try again.";
    }

    if (error instanceof OpenAI.APIError) {
      if (error.code === "content_blocked") {
        return "Your message was blocked by a security policy.";
      }
      if (error.code === "response_blocked") {
        return "The model's response was blocked by a security policy.";
      }
      if (error.code === "project_inactive") {
        return "This project is currently disabled.";
      }
      return `An error occurred: ${error.message}`;
    }

    throw error; // Re-throw unexpected errors
  }
}
```

## cURL

```bash
curl -X POST "https://app.collieai.io/v1/chat/completions" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer clai_your_api_key_here" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Hello, how are you?"}
    ],
    "temperature": 0.7,
    "max_tokens": 256
  }'
```

## Function Calling (Tools)

CollieAI forwards tool definitions (schemas) as-is. Tool-call **content** is part of filtering: on projects with Output rules, model-generated `tool_calls[].function.arguments` are evaluated by your Output rules (non-streaming requests, on deployments with tool-call filtering enabled), and `tool`-role results plus historical `tool_calls` in the request are evaluated by your Input rules. Combinations filtering cannot cover — streaming tool-call requests, mask-type Output rules, or deployments without the feature — are refused with `422 tool_calls_unsupported_with_outbound_filtering` rather than silently bypassing your rules. Projects without Output rules never see the refusal — the guard exists for the Output-rule interaction — but Input rules still evaluate tool results and historical arguments on deployments with the feature. See [Chat Completions API](../api-reference/chat-completions.md#tool-calls-and-filtering). Under a [stand-in rule](../security-rules/detecting-pii/pseudonymization.md#tool-calls) (preview), a tool receives your original values only when the request names it in the `X-CollieAi-Restore-Tools` header; a reply calling another tool with a stand-in is refused with `422 pseudonymization_tool_call_refused`.

{% stepper %}
{% step %}
### Step 1: Send the user message with tool definitions

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://app.collieai.io/v1",
    api_key="clai_your_api_key_here"
)

tools = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get the current weather for a city",
            "parameters": {
                "type": "object",
                "properties": {
                    "city": {
                        "type": "string",
                        "description": "City name, e.g. San Francisco"
                    },
                    "unit": {
                        "type": "string",
                        "enum": ["celsius", "fahrenheit"],
                        "description": "Temperature unit"
                    }
                },
                "required": ["city"]
            }
        }
    }
]

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "What's the weather in Paris?"}],
    tools=tools,
    tool_choice="auto"
)

message = response.choices[0].message
```
{% endstep %}

{% step %}
### Step 2: If the model wants to call a tool, execute it and send the result back

```python
if message.tool_calls:
    tool_call = message.tool_calls[0]
    print(f"Tool: {tool_call.function.name}")
    print(f"Args: {tool_call.function.arguments}")

    # Execute the function (your implementation)
    result = '{"temperature": 18, "unit": "celsius", "condition": "partly cloudy"}'
```
{% endstep %}

{% step %}
### Step 3: Send the tool result back to the model

```python
    follow_up = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=[
            {"role": "user", "content": "What's the weather in Paris?"},
            message,
            {
                "role": "tool",
                "tool_call_id": tool_call.id,
                "content": result
            }
        ],
        tools=tools
    )
    print(follow_up.choices[0].message.content)
```
{% endstep %}
{% endstepper %}

## Migration from Direct OpenAI

{% columns %}
{% column %}
#### Before (direct OpenAI)

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-your-openai-key"
)
```
{% endcolumn %}

{% column %}
#### After (CollieAi proxy)

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://app.collieai.io/v1",  # Add this line
    api_key="clai_your_collieai_key"          # Replace your OpenAI key
)
```
{% endcolumn %}
{% endcolumns %}

For chat completions, everything else stays the same; calls to other endpoints [stay on a direct client](#keep-the-other-calls-on-a-direct-client). Your `chat.completions.create()` calls and streaming logic work without modification. Error handling is unchanged for the standard cases, with one addition: clients that switch on `error.code` should also handle the tool-call `422` codes (`tool_calls_unsupported_with_outbound_filtering`, `tool_call_arguments_mask_unsupported`, `tool_call_items_limit_exceeded`) — see [Function Calling (Tools)](#function-calling-tools); on projects with Output rules tool-call availability depends on the deployment's tool-call filtering support.

### Environment Variables

The OpenAI SDKs for both Python and Node.js read configuration from environment variables automatically. This suits an app that makes only chat completion calls.

{% hint style="warning" %}
`OPENAI_BASE_URL` moves **every** OpenAI client in the app that does not set its own `base_url`, including the ones that must stay direct: their embeddings or Responses API calls then go to CollieAi and fail with `404`. If your app has such calls, set `base_url` and `api_key` in the code of each client instead, as [above](#keep-the-other-calls-on-a-direct-client).
{% endhint %}

**Before:**

```bash
OPENAI_API_KEY=sk-your-openai-key
```

**After:**

```bash
OPENAI_BASE_URL=https://app.collieai.io/v1
OPENAI_API_KEY=clai_your_collieai_key
```

With these set, you do not need to pass `base_url` or `api_key` when creating the client:

```python
from openai import OpenAI

# Reads OPENAI_BASE_URL and OPENAI_API_KEY from the environment
client = OpenAI()

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

```javascript
import OpenAI from "openai";

// Reads OPENAI_BASE_URL and OPENAI_API_KEY from the environment
const client = new OpenAI();

const response = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{ role: "user", content: "Hello!" }],
});
```

This makes it easy to switch chat completions between direct OpenAI and CollieAi by changing environment variables -- no code changes at all. Change both variables together: with only `OPENAI_BASE_URL` changed, your OpenAI key is sent to CollieAi.
