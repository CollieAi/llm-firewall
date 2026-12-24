---
description: >-
  How CollieAi provider tokens work — store your OpenAI and Anthropic API
  keys, encrypted at rest, so your app only needs a
  CollieAi key to reach the upstream model.
icon: square-binary
---

# Provider tokens

Provider tokens are the API keys for your LLM provider — currently **OpenAI** and **Anthropic**. CollieAi stores these tokens and uses them when proxying requests to the upstream model, so your application only needs a CollieAi API key.

{% hint style="info" %}
**Key points**

* Provider tokens are your upstream LLM API keys (OpenAI, Anthropic) stored in CollieAi.
* They are user-scoped, so you configure a key once and all your projects use it via your default token.
* Tokens are encrypted at rest with Fernet (AES-128-CBC + HMAC-SHA256) when an encryption key is configured.
* Your application only needs a `clai_` CollieAi key — it never handles the raw provider key.
{% endhint %}

## How they work

When a request arrives at the CollieAi proxy:

1. CollieAi authenticates the request using the `clai_` API key.
2. Input security rules are applied.
3. The (possibly modified) message is forwarded to the LLM provider using your stored provider token.
4. Output security rules are applied to the response.
5. The filtered response is returned to your application.

Your application never needs direct access to the provider's API key -- it only needs the CollieAi API key.

## User-scoped, not per-project

Provider tokens are **user-scoped**. They belong to your account and are available across all of your projects. When CollieAi proxies a request, it uses your **default token** for the relevant provider, regardless of which project the request belongs to.

This means:

* You configure your OpenAI key once, and all projects use it.
* You do not need to duplicate provider keys across projects.
* If you rotate your OpenAI key, you update it in one place.

## Default token

You can have multiple provider tokens (for example, separate keys for different billing accounts or providers). Mark one per provider as **default**: CollieAi uses it for every proxy request to that provider. If none is marked, CollieAi uses the oldest active token of that provider. With no token for the provider at all, the request is refused with `400`: `No OpenAI API key configured. Please add one in your dashboard.`

A key you add in **Get Started** becomes the default. In **Provider Tokens**, check **Set as default token** when you add one; in the API, send `set_as_default`:

```bash
curl -X POST https://app.collieai.io/api/v1/tokens \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "openai-production",
    "provider": "openai",
    "api_key": "sk-...",
    "set_as_default": true
  }'
```

Marking a new token as default automatically un-defaults the previous one for that provider.

## Encryption at rest

CollieAi encrypts stored provider tokens with the `PROVIDER_TOKEN_ENCRYPTION_KEY` environment variable, a **Fernet** key (AES-128-CBC + HMAC-SHA256): tokens are encrypted at rest in the database and can only be decrypted by the running application with the same key.

| Configuration                                                    | Behavior                                                                                                   |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `PROVIDER_TOKEN_ENCRYPTION_KEY` is set                           | Tokens are encrypted before storage and decrypted on use.                                                  |
| `PROVIDER_TOKEN_ENCRYPTION_KEY` is not set, `ENVIRONMENT=production` | The application refuses to start, and the deployment stops before changing anything.                       |
| `PROVIDER_TOKEN_ENCRYPTION_KEY` is not set, any other environment | Tokens are stored in plaintext. Suitable for local development only.                                       |
| `PROVIDER_TOKEN_ENCRYPTION_KEY` is not a Fernet key              | The application refuses to start, in every environment.                                                    |

Upgrading encrypts every token still stored in plaintext with the configured key, and stops — changing nothing — when such tokens exist and no key is set. At each start the application logs how many credentials are still stored in plaintext (counts only, never a value).

{% hint style="info" %}
**Keep the key with the database.** Tokens encrypted with a key decrypt only with that key: a restored backup needs the key it was written with. See [Self-Hosting](../self-hosting/overview.md) for configuration details.
{% endhint %}

## Supported providers

| Provider      | Value       | Notes                                   |
| ------------- | ----------- | --------------------------------------- |
| OpenAI        | `openai`    | Standard OpenAI API keys (`sk-...`)     |
| Anthropic     | `anthropic` | Claude Messages API keys (`sk-ant-...`) |

## API reference

### List all tokens

Returns all tokens for the authenticated user. Token values are **masked** in list responses -- only the first 8 and the last 4 characters are shown.

```bash
curl https://app.collieai.io/api/v1/tokens \
  -H "Authorization: Bearer <token>"
```

**Response:**

```json
{
  "tokens": [
    {
      "id": "t1a2b3c4-...",
      "name": "openai-production",
      "provider": "openai",
      "masked_api_key": "sk-proj-...Ab1C",
      "base_url": null,
      "is_active": true,
      "is_default": true,
      "created_at": "2026-02-23T10:00:00Z",
      "updated_at": "2026-02-23T10:00:00Z",
      "last_used_at": null
    }
  ],
  "total": 1
}
```

### Create a token

```bash
curl -X POST https://app.collieai.io/api/v1/tokens \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "openai-staging",
    "provider": "openai",
    "api_key": "sk-...",
    "set_as_default": false
  }'
```

### Update a token

Changes a token's name or marks it as the default. The key itself cannot be changed: add a new token instead.

```bash
curl -X PATCH https://app.collieai.io/api/v1/tokens/{token_id} \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "openai-production-2",
    "is_default": true
  }'
```

### Delete a token

```bash
curl -X DELETE https://app.collieai.io/api/v1/tokens/{token_id} \
  -H "Authorization: Bearer <token>"
```

{% hint style="warning" %}
**Warning:** When you delete the default token, no other token becomes the default. Proxy requests then use the oldest active token of that provider, and are refused if there is none. Mark the token you want as default first.
{% endhint %}

## Best practices

| Practice                               | Why                                                                                                                                                                         |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Set the encryption key**             | Set `PROVIDER_TOKEN_ENCRYPTION_KEY` to protect tokens at rest; production refuses to start without it. Plaintext storage is acceptable only for local development.          |
| **Rotate tokens regularly**            | Update your provider keys periodically. A stored key cannot be edited: add the new key as the default, then delete the old token.                                          |
| **Use descriptive names**              | Name tokens by purpose and environment (e.g., `openai-production`, `azure-staging`) so you can identify them at a glance.                                                   |
| **Use separate keys for dev and prod** | Create distinct provider tokens for development and production environments. This isolates billing and makes it easier to rotate keys without affecting production traffic. |
| **Avoid sharing provider keys**        | Each CollieAi user should have their own provider tokens. Do not share raw provider API keys between users.                                                                 |
| **Monitor usage**                      | Check your provider's billing dashboard to ensure tokens are only used through CollieAi as expected.                                                                        |

## Next steps

* [Projects](projects.md) -- the environments that use provider tokens for proxying.
* [Proxy Integration](../proxy-integration/overview.md) -- how requests flow through CollieAi to the LLM.
* [Self-Hosting](../self-hosting/overview.md) -- configure encryption and other production settings.

### Frequently asked questions

**Which LLM providers can I connect to CollieAi?** You can store provider tokens for OpenAI and Anthropic (Claude) today; native Azure OpenAI and Google Gemini support is on the roadmap. CollieAi uses your default token for each provider when proxying requests, so your application only needs a CollieAi API key.

**Are my provider API keys stored securely in CollieAi?** Yes. When an encryption key is configured, CollieAi encrypts provider tokens at rest with Fernet (AES-128-CBC + HMAC-SHA256), masks them in API responses (only the first 8 and the last 4 characters show), and never exposes them to your application.
