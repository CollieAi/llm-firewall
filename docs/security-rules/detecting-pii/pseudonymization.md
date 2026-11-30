---
description: >-
  How CollieAi pseudonymization replaces personal data and secrets with
  stand-in values before a request reaches the model provider, and puts your
  values back into the reply. Preview, needs enabling.
icon: user-secret
---

# Pseudonymization (stand-ins)

{% hint style="info" %}
**Status: preview — needs enabling.** The deployment turns pseudonymization on. Until it
does, saving a rule with a stand-in replacement answers `422 pseudonymization_disabled`. The
behaviour on this page may still change while it is in preview.
{% endhint %}

## What is pseudonymization?

A mask rule normally replaces a value for good: the model sees `[IBAN_REDACTED]` or
`****0366` and cannot use the value, quote it back or put it in a letter. With a **stand-in**
replacement, CollieAi sends the model a different value of the same kind instead — a valid
IBAN that is not yours, an e-mail address under the reserved `.example` domain, or a token
such as `[TERM_K7Q2]` — and writes your original values back into the model's reply. The
model works with values of the right shape, and the person reading the reply sees their own.

Stand-ins are a mode of the `mask` decision, not a new decision: the rule's decision stays
`mask`, and Monitor, the policy order and the other rules work as before.

{% hint style="info" %}
**Key points**

* Three rule types offer stand-ins: [Structured IDs](structured-ids.md), [Regex patterns](regex-patterns.md) and [Dictionary matching](dictionary-matching.md). A fourth, [Names and addresses](names-and-addresses.md) (`pii_entity`), finds people's names and postal addresses with a local entity model, and every `mask` rule of that type makes stand-ins.
* Your application can also name the values to protect in one request — a user's name, an address — in the `X-CollieAi-Pseudonymize` header (see [Declaring values for a request](#declaring-values-for-a-request)).
* Values are replaced in every message the model reads — system, developer, user and assistant, the conversation history included, and the `system` prompt of `/v1/messages` — before the request leaves for the provider.
* The same value gets the same stand-in on every turn of a conversation, so the model can follow it and provider prompt caches keep working.
* Restoring is exact: a stand-in the model changed beyond case or digit grouping, or wrote into a link, is not restored.
* Supported on the proxy's `/v1/chat/completions` and `/v1/messages` routes, and on the [LiteLLM guardrail](../../integrations/litellm.md#stand-ins) in block mode. Requests with tools, images, audio or files are refused while a stand-in rule enforces.
* Logs store the request and the reply with the stand-ins, as the model receives and writes them.
{% endhint %}

## What it does and does not promise

On supported requests, CollieAi replaces every value that your enforced stand-in rules
recognise — in every part of the request it sends — before the request leaves for the model
provider, and refuses the request when it cannot. The provider receives stand-in values;
CollieAi puts your values back into the reply.

Recognition is not perfect. A value that no rule recognises — a type you did not enable, a
format a rule does not match, a value split or encoded so no rule sees it — is sent as it is.
The measured coverage per data type and language is published with the method (see
[Coverage](#coverage)).
A stand-in can change an answer that depends on the value itself (see
[When a stand-in changes the answer](#when-a-stand-in-changes-the-answer)).

What pseudonymization is **not**:

* It is not anonymization. Pseudonymized data is still personal data under the GDPR (Article
  4(5) and Recital 26): the provider can still learn about a person from the context around
  the values — a job title, a rare event, a place.
* It does not mean that no personal data reaches the provider. Only the values your rules
  recognise are replaced.
* It does not guarantee an unchanged answer.
* A rule in **Monitor** replaces nothing. It only counts what it would replace; the values go
  to the model as they are.

## Turning it on

Each rule type takes a stand-in through its own config key. The rule's decision must be
`mask` and its direction `inbound` or `all`: stand-ins are made on the way in.

| Rule type | Config | Entity type of the values |
| --- | --- | --- |
| `structured_id` | `"mask_style": "surrogate"` | From each detection: `iban`, `card`, `bic`, `national_id` |
| `regex` | `"surrogate": "<type>"` on each pattern, instead of `replacement` | The type each pattern names; a pattern without one is `term` |
| `aho_corasick` | `"surrogate": "<type>"` on the rule, instead of `replacement` | The type the rule names |
| all three | `"surrogate_style": "token"` (optional) | Forces neutral tokens for every value of the rule |

Entity types: `iban`, `card`, `bic`, `national_id`, `email`, `phone`, `ip`, `secret`, `url`,
`term`; a [`pii_entity` rule](names-and-addresses.md) gives its values `person` or `address`,
always as tokens (`[PERSON_K7Q2]`). A stand-in rule takes no `replacement` text — the API refuses both together. In the
dashboard, choose **Stand-in, restored in the reply** as the rule's Mask Style (structured IDs)
or under **Replace With** (regex and dictionary rules); system regex presets carry their entity
type for you.

### Example: IBANs, cards and BICs

```json
{
  "name": "Account numbers as stand-ins",
  "rule_type": "structured_id",
  "direction": "all",
  "decision": "mask",
  "config": {
    "detect_credit_cards": true,
    "detect_iban": true,
    "detect_bic": true,
    "mask_style": "surrogate"
  }
}
```

### Example: e-mail addresses and API keys

```json
{
  "name": "E-mail and keys as stand-ins",
  "rule_type": "regex",
  "direction": "all",
  "decision": "mask",
  "config": {
    "patterns": [
      {
        "pattern": "\\b[A-Za-z0-9._%+-]{1,64}@[A-Za-z0-9.-]{1,125}\\.[A-Za-z]{2,63}\\b",
        "flags": 0,
        "surrogate": "email"
      },
      {
        "pattern": "\\bsk-(?:proj-[A-Za-z0-9_-]{20,}|[A-Za-z0-9]{20,})\\b",
        "flags": 0,
        "surrogate": "secret"
      }
    ]
  }
}
```

## Declaring values for a request

The [Names and addresses](names-and-addresses.md) rule finds names and addresses with a
statistical model, which misses some. When your application knows the personal data in a
request — the signed-in user's name, their address, a customer number — it can name those
values in the `X-CollieAi-Pseudonymize` request header. CollieAi replaces them with tokens
before the request leaves for the model provider and restores them in the reply, like the
values a stand-in rule recognises.

The header protects on its own: it works with or without stand-in rules in the policy, and
Monitor does not apply to it — a declared value is always replaced, or the request is refused.

```
X-CollieAi-Pseudonymize: <base64url(JSON)>
```

The JSON object (base64url-encoded, padding optional):

```json
{
  "v": 1,
  "values": [
    {"value": "Anna Kowalska", "type": "person"},
    {"value": "ul. Długa 5, Kraków", "type": "address"},
    {"value": "ACME-4417"}
  ]
}
```

| Field | Meaning |
| --- | --- |
| `value` | The value to protect, as you would write it — a name in its base form (the nominative). 2–256 characters; spaces around it are ignored. |
| `type` | `person`, `address` or `term` (the default). It names the token the model sees: `[PERSON_K7Q2]`, `[ADDRESS_K7Q2]`, `[TERM_K7Q2]`. |

Limits, the same as the [PII allowlist](pii-allowlist.md) header's: one header per request, at
most 256 values, at most 16 KiB once decoded. A header that does not follow this format is
refused with `400 pseudonymize_header_invalid` before anything else happens; the message says
what is wrong, never which value.

**How values are found**

* Without regard to case, and only as whole words: `Jan` is replaced in "Jan wrote" and "jan's",
  not in "January".
* Inflected forms count as the value: Polish, Russian and German texts write names in other
  forms — `Anny Kowalskiej`, `Ивана Петрова`, `Anna Müllers` — and each is replaced by the token
  of the value you declared. The forms are derived from word endings; a form that is not derived
  is sent as it is. Words shorter than three letters get no forms.
* An inflected form can coincide with another word or name: for `Mark`, the English `marks`; for
  `Daniel`, the name `Daniela`. Such a word is replaced too, and restored as your declared value.
* The words of a value are found separated by one space, a non-breaking space, a tab or a line
  break; `ё` and `е` are the same letter, and `ß` is also found written `ss` (`WEISS`).
* If your policy has a [Normalization](../text-processing/normalization.md) rule, the value is
  also found as that rule writes it (`José` → `Jose` when diacritics are removed). With
  homoglyph mapping on, a letter and its look-alike in another script (Cyrillic `а`, Latin `a`)
  count as the same letter, in any case.
* Only the value you declared: declaring `Anna Kowalska` does not protect `Kowalska` written
  alone. Declare each form you need, such as the surname, as a value of its own.
* All forms of a value share one token, and restoring writes back the value as you declared it.
  A reply that names the person in another grammatical case shows your declared form.

Send the header on **every request of a conversation**: the history your client sends again is
protected only when the header is there. A declared value found in a field CollieAi does not
rewrite — `user`, `metadata`, `stop` — refuses the request with
`422 pseudonymization_egress_refused`.

```python
import base64, json
from openai import OpenAI

client = OpenAI(base_url="https://app.collieai.io/v1", api_key="clai_...")

declared = {"v": 1, "values": [{"value": "Anna Kowalska", "type": "person"}]}
header = base64.urlsafe_b64encode(json.dumps(declared).encode()).decode()

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Draft a reply to Anny Kowalskiej about her refund."}],
    extra_headers={"X-CollieAi-Pseudonymize": header},
)
# The model saw "[PERSON_K7Q2]"; the reply names "Anna Kowalska".
```

The header is read on `/v1/chat/completions` and `/v1/messages`; other routes do not read it.

## Stand-ins by entity type

There are two styles. Where the format carries the meaning a task needs — validating an IBAN,
extracting fields to a schema, code that reads a key — the stand-in is **realistic**: a value
of the same kind and shape. Elsewhere it is a neutral **token**, `[TYPE_XXXX]`.

| Type | Default style | The stand-in | Changes the answer when |
| --- | --- | --- | --- |
| `iban` | realistic | Same country and length, valid check digits, your grouping kept | the question is which bank it is |
| `card` | realistic | Same length and first digit, valid Luhn check digit, separators kept; all other digits change | the issuer or the "last four" digits matter |
| `bic` | realistic | Country and length kept; institution and location generated | the question is which bank it is |
| `national_id` | token | `[DE_TAX_ID_K7Q2]` and the like | something is derived from the id, such as a birth date |
| `email` | realistic | A generated local part at a domain under the reserved `.example` top-level domain; addresses at one domain share one stand-in domain | the mail provider or company domain matters |
| `phone` | realistic | Country code, digit count and formatting kept; UK and North American numbers use the ranges reserved for fiction | the area or operator matters |
| `ip` | realistic | An address from the documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`; `2001:db8::/32` for IPv6) | the subnet, private or public, or location matters |
| `secret` with a known prefix (OpenAI-style, GitHub, GitLab, Slack, Stripe, Google, AWS access key) | realistic | Prefix, length and alphabet kept; never a working credential | the model is asked to check or decode the key |
| `secret`, other (private keys, connection strings, assignments, JWTs) | token | `[SECRET_K7Q2]` over the whole match | the structure of the secret matters |
| `url` | token | `[URL_K7Q2]` over the whole URL, path and query included | the host, path or page content matters |
| `term` | token | `[TERM_K7Q2]` | the term's meaning matters |

Dates and amounts are never pseudonymized: shifting them would make weekdays, ages, deadlines
and arithmetic wrong.

A realistic stand-in is not derived from anyone's data. Values in reserved ranges — `.example`
domains, documentation IP addresses, fiction phone ranges — cannot belong to anyone. A
checksum-valid IBAN or card number, or a phone number outside the fiction ranges, can still
happen to match one that is issued. Choose `"surrogate_style": "token"` if that matters to you.

### When a stand-in changes the answer

Beyond the last column above, an answer refers to the stand-in, not to your value, when the
model computes on the value (sums its digits, sorts or counts it), quotes part of it ("the
account ending in …"), or uses what it knows about a real entity behind it.

## Coverage

Recognition is measured per entity type and language — English, German, Polish and Russian — on
a labelled set of invented values: a value counts as covered only when the whole of it is
replaced. The figures, with the method and the supported formats, are published on this page
before pseudonymization leaves preview; a type that does not meet its bar is not presented as
covered.

Known in preview: these formats are not recognised, so such values go to the model as they are.

* An IBAN whose length is a multiple of four (Polish or Austrian, for example) followed directly
  by a word in Latin letters.
* A BIC with no digit (`DEUTDEFF`) while the rule's `bic_require_digit` is on (the default).
* Card numbers in the Mastercard range 2221–2720.
* Some national ids written with separators: a German tax id with spaces, a Spanish DNI or NIE
  with a hyphen, a French NIR with spaces.
* Keys and secrets of kinds without a preset, written bare: Anthropic keys, GitHub fine-grained
  tokens, AWS temporary keys, Stripe restricted keys, `postgres://` and `mongodb+srv://`
  connection strings, passwords in prose.
* A URL with a parenthesis or a quote inside it: the match ends there, and the rest of the URL
  is sent as it is.
* Values encoded (base64), split, or written with look-alike or zero-width characters.

## The same value, the same stand-in

Stand-ins are derived from the value with a key of your project and of the conversation, so
a value gets the same stand-in on every turn while the conversation goes on. Nothing is stored
for this: each request carries its own conversation, and the stand-ins are worked out again
from it. A stand-in that comes back to CollieAi in the history of a later turn keeps meaning
its original. Different conversations get different stand-ins for the same value, so the
provider cannot link one person across them — except conversations that open with exactly the
same first user message, which share their stand-ins.

Two written forms of one value — an IBAN with and without spaces — get one stand-in. A value
that a [Normalization](../text-processing/normalization.md) rule rewrote first (full-width digits,
say) is replaced, and restored, in its normalized form.

## Restoring the reply

Restoring is the last step before the reply reaches you, after the output rules. Each stand-in
the reply contains is written back as your original, exactly as you first wrote it. It also
works when the model changed:

* the **case** of an e-mail address or a token (`[term_k7q2]`);
* the **digit grouping** of an IBAN, card, BIC or phone number (compact, groups of four, your
  own grouping; for phones also the `+44…` form).

Nothing else is guessed. These stay as they are in the reply:

* a stand-in the model changed in another way: abbreviated, translated, inflected, or quoted
  in part;
* a key-shaped secret whose case the model changed;
* a stand-in **inside a link the model wrote** — after `https://`, `//`, `mailto:` or any other
  scheme, in an HTML attribute or a Markdown link destination. Restoring there would hand your
  value to whoever opens the link. A `url` stand-in written as a whole link target
  (`[reset]([URL_K7Q2])`) is restored to your own URL.

Restoring works per choice (`n` greater than 1) — on `/v1/messages`, per text block — and while
streaming: CollieAi holds back text only while it could be the start of a stand-in, and releases
it as soon as it is complete or no longer matches. When the request asks for a JSON response
format, a restored value is written JSON-escaped. Without streaming, a choice that restoring
changed loses its `logprobs`. While streaming, only the chunks whose text restoring changed lose
theirs — a chunk that carries a restored value, part of a held-back stand-in or the text released
after it; the other chunks of the same choice keep their `logprobs`.

### Output rules and the reply

Output rules still check the reply, before it is restored, so new personal data or secrets the
model produces are caught. A match that is one of the request's own stand-ins is left for
restoring; any other match of a stand-in rule — a value the model made up — is masked with a
label that names its type. A reply never receives new stand-ins.

### The PII allowlist

The [PII allowlist](pii-allowlist.md) acts on output only. It never lets a value go to the
model as it is: an allowlisted value is replaced by a stand-in on the way in like any other.
With stand-ins, the model echoes the stand-in and restoring brings your user's value back, so
you do not need the allowlist for that.

## Supported requests

Pseudonymization works on the proxy's `/v1/chat/completions` and `/v1/messages` routes,
streaming or not, and on the [LiteLLM guardrail](../../integrations/litellm.md#stand-ins) in
block mode (guardrail 1.1.0 or later). On `/v1/messages` the `system` prompt and every message
are covered, and each text block is rewritten on its own, so your blocks keep their shape
(`cache_control` included); the model reads a message's text blocks as one text, so a value split
across two blocks of a message is refused (`422 pseudonymization_egress_refused`). The route itself
accepts text only, so tools and image, document or tool blocks are refused there whatever the
policy (`400 unsupported_for_provider`, see [Messages](../../api-reference/messages.md#v1-restrictions)).
On the LiteLLM guardrail, the values are replaced in the messages' text before LiteLLM calls the
model, and put back into the reply. The guardrail sees only the messages, so other request fields go to
the model as LiteLLM sends them; it checks non-streaming chat calls only, and refuses or lets
through the rest as its page says. The `X-CollieAi-Pseudonymize` header is not read there. You can try it in the Playground (see
[Trying it in the Playground](#trying-it-in-the-playground)).

While a stand-in rule is enforcing, or the request declares values in `X-CollieAi-Pseudonymize`,
the proxy refuses what it cannot cover yet, and sends nothing to the model:

| Response | Code | When |
| --- | --- | --- |
| `422` | `pseudonymization_unsupported_request` | The request carries `tools`, `tool_choice`, `functions`, tool or function messages, assistant `tool_calls`, images, audio or files, or asks for output other than text. (A stand-in rule with direction `all` also checks output, so a request with tools meets the output-tool check first: `422 tool_calls_unsupported_with_outbound_filtering`. `/v1/messages` refuses all of these for every request, with `400 unsupported_for_provider`.) |
| `422` | `pseudonymization_egress_refused` | A value a stand-in rule recognises sits where it cannot be replaced: inside a longer word, or in a field CollieAi does not rewrite, such as `user`, `metadata` or `stop_sequences`. The message names the field, never the value. |
| `400` | `pseudonymize_header_invalid` | The `X-CollieAi-Pseudonymize` header does not follow its format or limits (see [Declaring values for a request](#declaring-values-for-a-request)). |
| `503` | `pseudonymization_disabled` | The deployment turned pseudonymization off while this project still has an enforcing stand-in rule, or the request carries `X-CollieAi-Pseudonymize`. Requests are refused, never sent with your values. Change the rule's replacement or send the request without the header, or retry later. |
| `503` | `pseudonymization_unavailable` | The request could not be pseudonymized. Retry; if it keeps failing, contact support. |

The answer to a request an enforcing stand-in rule checked, or that declared values — a
completion, or a stream (its headers go out first) — carries the response header
`X-Collie-Pseudonymized: <n>`: the number of distinct values that were replaced, declared values
included, `0` when none was found. At most 512 distinct values per
request get a stand-in; any beyond that are masked with a label for good.

Where stand-ins do not apply yet, a stand-in rule behaves like an ordinary mask rule or is only
logged, and nothing is restored: the jobs API and the SDKs, the LiteLLM guardrail in Monitor,
the MCP gateway, attached files, and job context.

## Trying it in the Playground

When the policy you test in the Playground has an enforcing stand-in rule, the run is handled the
way a request through the proxy is, and the result shows three views: **What you sent** (your
prompt), **What the model saw** (the prompt with stand-ins) and **What you got back** (the reply
with your values written back), with the number of values replaced. The output pane and the
Developer preview's drop-in answer show the restored reply, as the proxy returns it.

* A run with output is not streamed: the reply is restored as a whole.
* With **Manual** output, the text you paste stands for the model's reply: a stand-in in it is
  restored, and a real value you type there is new data and is masked.
* The stand-ins are the ones the proxy would send for the same conversation in the project you
  selected.
* The refusals above apply to a run too. A refused run sends nothing to the model and is not
  logged.
* The Developer preview shows no jobs webhooks for such a run: the jobs API does not use
  stand-ins yet.
* `X-CollieAi-Pseudonymize` cannot be tried in the Playground yet.
* The run's log entry holds the prompt as the model received it.

## Logs

* Request and reply bodies are logged with the stand-ins, as the model receives and writes them. The
  restored reply is not logged.
* A stand-in rule's entry in the rule results holds the entity types it found, how many, and
  where the stand-ins sit in the logged request — never the matched value.
* The [Logs](../../monitoring/logs.md) page says how many values were replaced with stand-ins,
  so you do not take one for a real value, and marks each stand-in in the request where its
  rule results record where they sit — a completed or blocked request; an entry for an error
  keeps no rule results, so it gives the count without the marks. The
  [export API](../../monitoring/exporting-logs.md) returns the count as `pseudonymized` on every
  entry whose logged request holds stand-ins — also when an output rule blocked the reply, the
  provider answered with an error, or the request failed before it was sent.
* A refused request is logged without its body: its reason and metadata only.
* On the [LiteLLM guardrail](../../integrations/litellm.md#stand-ins), the pre-call entry gives
  the count and its status is Passed, as the rule acted; its rule results name the stand-in rule
  and the message it found values in. Its entries store no text of the call, so there is nothing
  to mark.
* Declared values are not a rule, so the rule results have no entry for them: they are counted
  in `X-Collie-Pseudonymized` and on the Logs page, which marks no stand-in for them, and their
  tokens are in the logged request. The
  `X-CollieAi-Pseudonymize` header itself is never stored, and a request that declared values is
  never logged with them: a row written before they were replaced has no body.

## Frequently asked questions

**Is pseudonymized data anonymous?** No. It is still personal data: the values your rules
recognise are replaced, but the rest of the text can still identify a person.

**Does the model provider ever see my values?** Not the values your enforcing stand-in rules
recognise in a supported request: those are replaced, or the request is refused. Values no rule
recognises are sent as they are.

**Why did a value come back as a stand-in in the reply?** The model changed it beyond case
and digit grouping, quoted part of it, or wrote it into a link. CollieAi restores exact matches
only, because a near match can be a different value.

**How do I protect my users' names?** No rule recognises names yet. If your application knows
them — the signed-in user, the customer a ticket is about — declare them in the
`X-CollieAi-Pseudonymize` header (see [Declaring values for a request](#declaring-values-for-a-request)).

**Can I keep tokens instead of realistic values?** Yes: set `"surrogate_style": "token"` on
the rule, or switch on **Neutral tokens only** in the dashboard.
