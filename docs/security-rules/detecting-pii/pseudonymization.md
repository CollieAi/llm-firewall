---
description: >-
  How CollieAi pseudonymization replaces personal data and secrets with
  stand-in values before a request reaches the model provider, and puts your
  values back into the reply. Preview, on at app.collieai.io except on the jobs
  API.
icon: user-secret
---

# Pseudonymization (stand-ins)

{% hint style="info" %}
**Status: preview — on at app.collieai.io, except on the jobs API.** Other deployments need to
turn pseudonymization on; until they do, saving a rule with a stand-in replacement answers
`422 pseudonymization_disabled`. Stand-ins on the [jobs API](#the-jobs-api) are turned on
separately; app.collieai.io does not use them there yet. The behaviour on this page may still
change while it is in preview.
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
* Values are replaced in every message the model reads — system, developer, user and assistant, the conversation history included, tool results and the arguments of earlier tool calls, and the `system` prompt of `/v1/messages` — before the request leaves for the provider.
* The same value gets the same stand-in on every turn of a conversation, so the model can follow it and provider prompt caches keep working.
* Restoring is exact: a stand-in the model changed beyond case, separators or a token's brackets is not restored, and inside a link a stand-in is restored only when the link is one your request carried, unchanged.
* Supported on the proxy's `/v1/chat/completions` and `/v1/messages` routes, and on the [LiteLLM guardrail](../../integrations/litellm.md#stand-ins) in block mode. On the [jobs API](#the-jobs-api), where the deployment uses stand-ins there (app.collieai.io: not yet), the input check returns the message and the earlier turns in stand-in form, and the reply you submit to the job, or stream to it in chunks, comes back restored. Tool calls work on `/v1/chat/completions`, streaming or not: a tool receives your original values only if you name it in `X-CollieAi-Restore-Tools`, and never a stand-in (see [Tool calls](#tool-calls)). Requests with images, audio or files are refused while a stand-in rule enforces.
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
* It does not guarantee an unchanged answer (see [Measured answer quality](#measured-answer-quality)
  for what was measured).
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
| `card` | realistic | Same length, first digit and last four digits, valid Luhn check, separators kept; the digits between change. The first digit and the last four are your card's real digits — within PCI DSS truncation, which allows showing at most the first six and the last four | the issuer matters |
| `bic` | realistic | Country and length kept; institution and location generated | the question is which bank it is |
| `national_id` | token | `[DE_TAX_ID_K7Q2]` and the like | something is derived from the id, such as a birth date |
| `email` | realistic | A generated local part at a domain under the reserved `.example` top-level domain; addresses at one domain share one stand-in domain | the mail provider or company domain matters |
| `phone` | realistic | Country code, digit count and formatting kept; UK and North American numbers use the ranges reserved for fiction | the area or operator matters |
| `ip` | realistic | An address from the documentation ranges (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`; `2001:db8::/32` for IPv6) | the subnet, private or public, or location matters |
| `secret` with a known prefix (OpenAI-style, GitHub, GitLab, Slack, Stripe, Google, AWS access key) | realistic | Prefix, length and alphabet kept; never a working credential | the model is asked to check or decode the key |
| `secret`, other (private keys, connection strings, assignments, JWTs) | token | `[SECRET_K7Q2]` over the secret; in an assignment (`API_KEY=…`, `password: …`, `Authorization: Basic …`) over the value only, so the key name stays in clear text | the structure of the secret matters |
| `url` | token | `[URL_K7Q2]` over the whole URL, path and query included | the host, path or page content matters |
| `term` | token | `[TERM_K7Q2]` | the term's meaning matters |
| `person` ([Names and addresses](names-and-addresses.md)) | token | `[PERSON_K7Q2]` | the spelling or origin of the name matters, or what the model knows about a public figure |
| `address` ([Names and addresses](names-and-addresses.md)) | token | `[ADDRESS_K7Q2]` | the street, town or postcode matters |

Dates and amounts are never pseudonymized: shifting them would make weekdays, ages, deadlines
and arithmetic wrong.

A realistic stand-in is not derived from anyone's data. Values in reserved ranges — `.example`
domains, documentation IP addresses, fiction phone ranges — cannot belong to anyone. A
checksum-valid IBAN or card number, or a phone number outside the fiction ranges, can still
happen to match one that is issued. Choose `"surrogate_style": "token"` if that matters to you.

### When a stand-in changes the answer

Beyond the last column above, an answer refers to the stand-in, not to your value, when the
model computes on the value (sums its digits, sorts or counts it), quotes part of it ("the
account ending in …" — except a card's last four, which are your card's), or uses what it knows
about a real entity behind it.

### Measured answer quality

Stand-ins were measured against the same requests sent unchanged, on invented data in English,
German, Polish and Russian, with `gpt-6-luna` and `claude-haiku-5-5` through the providers' APIs.
Each model answered 1,000 tasks per language whose answer can be checked exactly — extracting
IBANs, cards, e-mail addresses, phone numbers and URLs to JSON, drafting a reply that quotes an
account or a number, filling in a configuration that holds a key, sums and date arithmetic — and
five-turn conversations that refer back to earlier values. Every value in a task was replaced,
and a reply counted as correct only when, after restoring, it carried your original values.

* On the 1,000 tasks, in every language and with both models, stand-ins cost less than two
  points of accuracy at 95 % confidence: the measured differences were between −0.6 and +0.4
  points, and the largest loss the measurement allows is 1.1 points (Polish, `gpt-6-luna`).
* The conversations (25 per language) have no such bar. Over all four languages, turns were
  answered correctly 79.2 % of the time without stand-ins and 81.0 % with them for `gpt-6-luna`,
  92.0 % and 92.4 % for `claude-haiku-5-5`.
* Per data type the same holds, except BIC codes with `gpt-6-luna`: in two of 128 tasks the
  model copied the IBAN stand-in next to the BIC with a character changed or dropped, so that
  value did not come back. With `claude-haiku-5-5` BIC codes met the bar. Dictionary terms, and national ids
  with `gpt-6-luna`, had too few tasks to decide.
* Restoring never wrote one of your values where the model had not written its stand-in. Of the
  stand-ins the models wrote back, 0.22 % (`gpt-6-luna`) and 0.04 % (`claude-haiku-5-5`) stayed
  in the reply unrestored.
* A smaller check with `claude-opus-5-5` (200 tasks, no conversations) scored the same with and
  without stand-ins.

Not measured: other and larger models, names and addresses, and open-ended tasks — summaries,
translations, letters, questions over long texts — whose answers have no single correct form.
Results on your traffic and with other models can differ.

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
  own grouping; for phones also the `+44…` form);
* the **separators** of an IBAN, card or phone stand-in written another way — `+44 7700 900490`
  written `+44 77 00 90 04 90`, plain spaces for no-break spaces, hyphens, dots, slashes or
  parentheses — and a phone stand-in in its national form (`07700 900490` for `+44 7700 900490`):
  your value comes back as you first wrote it. This needs nine or more digits and letters, at most
  three separators in a row, and never reads part of a longer number;
* the **brackets** of a token, dropped or written as an autolink (`URL_K7Q2`, `<[URL_K7Q2]>`): your
  value comes back without them;
* a **case ending** glued onto a name's or an address's token, as a model writing Polish, Russian
  or German may do (`[PERSON_K7Q2]-owi`, `[PERSON_K7Q2]s`): the value comes back as you wrote it,
  without the ending, so the grammar of that sentence may be off while the value is right.

Nothing else is guessed. These stay as they are in the reply:

* a stand-in the model changed in another way: abbreviated, translated, given another ending,
  or quoted in part;
* a key-shaped secret whose case the model changed;
* a token without its brackets that is part of a longer name (`MY_URL_K7Q2`);
* a stand-in **inside a link your request did not carry** — see [Links in the reply](#links-in-the-reply).

Restoring works per choice (`n` greater than 1) — on `/v1/messages`, per text block — and while
streaming: CollieAi holds back text only while it could be the start of a stand-in, or is a
stand-in inside a link that has not ended yet (below), and releases it as soon as it is decided.
When the request asks for a JSON response format, a restored value is written JSON-escaped.
Without streaming, a choice that restoring changed loses its `logprobs`. While streaming, only the
chunks whose text restoring changed lose theirs — a chunk that carries a restored value, part of a
held-back stand-in or the text released after it; the other chunks of the same choice keep their
`logprobs`.

### Links in the reply

A stand-in inside a link — after `https://`, `//`, `mailto:` or any other scheme, in an HTML
attribute or a Markdown link destination — is restored only when the whole link, restored, is a
link your request itself carried, in any of its messages as you sent them: the same scheme,
host, port, path and query, with your value in the same place. A connection string or a callback URL from your request that the model echoes
back gets your value again. Every other link keeps the stand-in: restoring there would hand your
value to whoever opens the link — a host the model wrote, a host from a document you pasted with
your value placed beside it, or your own link with a port, path or parameter changed.

* Text around the link may change: the key that holds it, quotes, a Markdown link, the sentence.
  Closing punctuation right after the link (`",` or `).`) is fine.
* Anything changed inside the link keeps the stand-in, even on your own host: a parameter the
  model adds could make that host forward your value elsewhere.
* A link longer than 2,048 characters, or one that runs across spaces inside quotes, is not kept
  from your request, so its stand-ins stay.
* A link that starts right after a quote, an angle bracket or a backtick ends at the matching
  one: in compact JSON on one line (`{"url":"https://…","email":"…"}`), after an HTML attribute
  (`<a href="…">text</a>`) or after inline code, what follows the link is restored as usual. Any
  other link — a Markdown link destination among them — reaches to the next space. A client that
  turns links in plain text into clickable links and reads a link on across quotes can show such
  compact JSON as one long link, with the values restored after the closing quote inside it; show
  JSON replies as code, or end links at quotes.
* A `url` stand-in written as a whole link target (`[reset]([URL_K7Q2])`) is restored to your own
  URL. Another stand-in written right after it, in the same link, keeps its stand-in unless your
  request carried that whole link.
* CollieAi reads your request's text, not who wrote it. If a log line, a CSV row or JSON in your
  request puts someone else's address directly before your value, with no space between them,
  that link counts as one your request carried, and an unchanged echo of it gets your value back.

While streaming, a stand-in inside a link is held back until the link ends, as long as the link
so far could still be one your request carried.

### Output rules and the reply

Output rules still check the reply, before it is restored, so new personal data or secrets the
model produces are caught. A match that is one of the request's own stand-ins is left for
restoring — also a phone, card or IBAN stand-in written with other separators, and a secret
after its key name (`API_KEY=<stand-in>`); any other match of a stand-in rule — a value the model
made up — is masked with a label that names its type. A reply never receives new stand-ins.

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
| `422` | `pseudonymization_unsupported_request` | The request carries images, audio or files, or asks for output other than text. (Tool calls are supported on `/v1/chat/completions` — see [Tool calls](#tool-calls). `/v1/messages` refuses tools, images and documents for every request, with `400 unsupported_for_provider`.) |
| `422` | `pseudonymization_egress_refused` | A value a stand-in rule recognises sits where it cannot be replaced: inside a longer word, or in a field CollieAi does not rewrite, such as `user`, `metadata` or `stop_sequences`. The message names the field, never the value. |
| `400` | `pseudonymize_header_invalid` | The `X-CollieAi-Pseudonymize` header does not follow its format or limits (see [Declaring values for a request](#declaring-values-for-a-request)). |
| `400` | `restore_tools_header_invalid` | The `X-CollieAi-Restore-Tools` header does not follow its format, or names a tool that is not in the request's `tools` (see [Tool calls](#tool-calls)). Checked whatever the policy holds. |
| `503` | `pseudonymization_disabled` | The deployment turned pseudonymization off while this project still has an enforcing stand-in rule, or the request carries `X-CollieAi-Pseudonymize`. Requests are refused, never sent with your values. Change the rule's replacement or send the request without the header, or retry later. |
| `503` | `pseudonymization_unavailable` | The request could not be pseudonymized. Retry; if it keeps failing, contact support. |

The answer to a request an enforcing stand-in rule checked, or that declared values — a
completion, or a stream (its headers go out first) — carries the response header
`X-Collie-Pseudonymized: <n>`: the number of distinct values that were replaced, declared values
included, `0` when none was found. At most 512 distinct values per
request get a stand-in; any beyond that are masked with a label for good.

Where stand-ins do not apply yet, a stand-in rule behaves like an ordinary mask rule or is only
logged, and nothing is restored: the jobs API on a deployment that does not use stand-ins there
(see [The jobs API](#the-jobs-api)), the LiteLLM guardrail in
Monitor, the MCP gateway, attached files, and job context. On the MCP gateway, a stand-in rule that targets
`mcp` is only logged, like every MCP rule today: no stand-in reaches the tool or your agent, and
neither the gateway's response nor its log entry holds the value the rule matched. A stand-in is
never put into a tool's arguments there; stand-ins in the text of tool results may come once the
gateway can rewrite results.

## The jobs API

{% hint style="info" %}
**Preview — turned on separately.** The deployment turns stand-ins on for the jobs API on its own,
after the proxy; app.collieai.io does not use them there yet. Where it does, the reply you submit
to the job's `/response`, or stream to it in chunks (`/v1/jobs/{job_id}/chunks`), comes back
restored.
{% endhint %}

Where the deployment does not use stand-ins on the jobs API, a stand-in rule acts on a job as an
ordinary mask rule: the input check masks the values with a label, such as `[IBAN_REDACTED]` (in
Monitor it only reports them), and nothing is restored. `history` is checked for its shape but not
read, none of the refusals below applies but the one of `X-CollieAi-Pseudonymize`, and the input
result carries no `pseudonymized` field — the sign that your turns were not checked. The rest of this section applies where the deployment uses
stand-ins on the jobs API.

On the [jobs API](../../api-reference/jobs.md#stand-ins-preview) you call the model yourself, so
the input check returns what the model may see, and the output check restores what it wrote:

* Send the earlier turns of the conversation in `history`, as your user saw them. The input check
  returns them in stand-in form as `filtered_history`, the message as `filtered_content`, and the
  number of values replaced as `pseudonymized`. Send your model `filtered_history` and
  `filtered_content`, never your own text.
* Use one `conversation_id` per conversation. A value then keeps its stand-in on every turn, and
  a turn you send again comes back exactly as the model saw it — so provider prompt caches keep
  working. Without a `conversation_id`, the first `user` turn identifies the conversation.
* Text you send the model around the input check — your own transcript, a system prompt or
  retrieved data with personal data in it — is not protected: put every text the model reads into
  the message or `history`.
* Submit the model's reply, as it wrote it, to the job that ran the input check
  (`POST /v1/jobs/{job_id}/response`), or to a session that claimed that check with
  `input_job_id`. The output rules check the reply with its stand-ins, then they are written back:
  the job's output result and the output webhook's `filtered` hold the reply with your values, the
  webhook's `original` the reply as you submitted it. A blocked reply is not restored.
* A job restores only what its own input check replaced, in the message and in `history`: a
  stand-in from an earlier turn you did not send in `history` stays a stand-in. A job with only
  `message_output` restores nothing, and a session that runs its own input check instead of
  claiming one restores only what that check found — claim the check instead.
* Inside a link, a stand-in is restored only when the link is one your input carried (see
  [Links in the reply](#links-in-the-reply)). With Direction All, any other value of the rule's
  kind in the reply — one the model made up — is masked with a label.
* Stream the model's reply in [chunks](../../async-jobs/customer-owned-streaming.md#stand-ins-on-a-customer-owned-stream)
  to the job that ran the input check, or to a session that claimed it with `input_job_id`: the
  emits carry your original values where the model wrote their stand-ins. Every chunk of such a
  job waits for its own input check to finish. The policy needs an output rule the chunk route can
  stream: with stand-in rules of Direction Input and no output rule, chunks are refused with
  `400 chunk_streaming_unsupported`, and the reply goes to `/response` instead.
* Tools are not covered on the jobs API: a model given tools can call them with stand-ins, and
  only the text you submit is restored.
* While a stand-in rule is enforcing, a create with `message_output` beside its input, with
  `attachments` or with `context` is refused (`422 pseudonymization_unsupported_request`), and so
  is one carrying `X-CollieAi-Pseudonymize`, whatever the policy — also where the deployment does
  not use stand-ins on the jobs API.
* When the values cannot be replaced, the job ends `failed` with no stand-in text: do not call the
  model with that input. When a job's stand-ins cannot be read back at the output check, the job
  ends `failed` rather than return them. A job whose input check replaced values restores its
  reply also after the deployment turned stand-ins off.
* The job keeps your original message, the stand-in text and the values that were replaced until
  its content is cleared — once it is final and past both its `expires_at` and the project's body
  retention ([Job records](../../projects-and-policies/data-retention.md#job-records-async-jobs-api)) —
  and each webhook carries the text with stand-ins beside the text with your values. Your original
  turns stay on the job only until the input check ends. Database backups keep job records until
  they age out, 14 days by default.
* The SDKs follow these rules for you ([Python](../../sdks/python-sdk.md#stand-ins-preview),
  [Node](../../sdks/node-sdk.md#stand-ins-preview), [.NET](../../sdks/dotnet-sdk.md#stand-ins-preview)):
  the input check takes `history` and returns `filtered_history` and `pseudonymized`, and refuses
  a result without `pseudonymized` when it sent `history` (`history_unsupported`: the server did
  not read the turns, as on a deployment that does not use stand-ins on the jobs API). Given that input check's result, `protect_buffered` and `protect_stream`
  claim it and return the reply restored. The streaming wrappers that run their own input check
  refuse an input with stand-ins (`MaskedInputError`; `MaskedInputException` in .NET), as they
  refuse a masked one: their model call holds your original text.

## Tool calls

On `/v1/chat/completions`, a request with tools is pseudonymized, streaming or not:

* **Tool results** — `tool` and `function` messages — are replaced like any other message.
* **Earlier tool calls** in the history (assistant `tool_calls`, or `function_call`) are
  replaced value by value: each string value of the JSON arguments. Keys and numbers are not
  rewritten, and neither are the tool definitions in `tools`: a value a stand-in rule
  recognises there refuses the request (`422 pseudonymization_egress_refused`).
* **The model's tool calls** in the reply may carry stand-ins. A stand-in is never sent to a
  tool: your application would run the tool on a value that is not yours. So every tool is
  treated as one that must not receive your values, unless you name it in the
  `X-CollieAi-Restore-Tools` request header:

| The tool | A call that carries a stand-in |
| --- | --- |
| Not named (the default) | The reply is refused: `422 pseudonymization_tool_call_refused` |
| Named in `X-CollieAi-Restore-Tools` | The stand-ins in the call's string values are written back as your values, and the call is delivered — unless a stand-in is left (in a key, a number, a link in an argument, or arguments that are not JSON) or the restored arguments no longer match the tool's `parameters` schema: then the reply is refused, `422 pseudonymization_tool_call_refused` |

A tool call with no stand-in in it is delivered as the model wrote it, whatever the tool.

The schema check reads the tool's `parameters` as they are: a `$ref` to anything outside the
schema is not fetched, so it cannot be checked; neither can `patternProperties`, nor a part of the
schema whose `$schema` names another JSON Schema version than the schema's own; and the schema's
`pattern`s have a short time limit together. A call that cannot be checked is refused
like one that fails the check. Arguments that name the same member twice are read as plain text:
a stand-in anywhere in them refuses the call.

{% hint style="warning" %}
**Naming a tool is your explicit permission to send it your original values.** The model
chooses the tool and its arguments, and text the model reads — a tool result, a retrieved
page — can steer it. Name only tools that may receive the values your rules protect, such as
lookups in your own systems. Do not name a tool that sends messages, makes payments or calls
outside services.
{% endhint %}

The header holds the names of tools in the request's `tools`, separated by commas. Send it once
per request, with at most 128 names, on every request whose reply may call those tools. A header
that does not follow this, or names a tool the request does not define, is refused with
`400 restore_tools_header_invalid` before anything else happens.

```python
response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=messages,
    tools=[lookup_account, send_email],
    # lookup_account may receive the customer's IBAN; send_email may not.
    extra_headers={"X-CollieAi-Restore-Tools": "lookup_account"},
)
```

A refused reply was produced by the model and charged, but is not delivered. Its log entry is
an error entry with the reason, and the model's reply is not stored.

**While streaming**, CollieAi holds each tool call until the model has finished writing it, then
decides it as the table above says. The reply's text still streams as it comes; each tool call
reaches you whole, in one chunk, just before the chunk that carries its choice's finish reason.
If the model's upstream fails before that, the held call is dropped, never sent. A call that is
refused ends the stream: the text before it has already reached you, nothing of the call is
sent, and the stream ends with an error event carrying the code and message of the `422` above,
then `[DONE]`:

```
data: {"error": {"message": "The model called the tool `send_email` with a stand-in ...", "type": "pseudonymization_tool_call_refused", "code": "pseudonymization_tool_call_refused"}}

data: [DONE]
```

The OpenAI SDKs raise this event as an `APIError` whose `code` is
`pseudonymization_tool_call_refused` (see
[Error handling](../../proxy-integration/error-handling.md#streaming-error-handling-python)).

A stand-in rule with direction `all` also checks the reply's tool-call arguments: the request's
own stand-ins pass, and a value the model made up refuses the reply with
`422 tool_calls_unsupported_with_outbound_filtering`, because arguments are never masked. Such a
rule allows tools only on deployments with tool-call filtering enabled; elsewhere a request with
tools is refused with the same code before it is sent (see
[Chat completions](../../api-reference/chat-completions.md#tool-calls-and-filtering)). Output
rules check a reply's tool-call arguments only without streaming, so under such a rule a
streamed request with tools is refused with the same code. `/v1/messages` refuses tools for
every request.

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
* Where the deployment uses stand-ins on the jobs API, the Developer preview's Async tab shows the
  run as the jobs API answers it: the create without the reply, the input webhook with the
  stand-in text and the count and, for a run with an output, the reply submitted to the job's
  `/response` and the output webhook with the reply restored — or, when an output rule blocks the
  reply, the blocked event, which is not restored. Elsewhere the tab shows a note in place of the
  webhooks: there the rule masks the job's input with a label, and nothing is restored.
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
* On the jobs API, where the deployment uses stand-ins there, the input check's entry holds the
  message and the `history` turns as the model receives them, with the count; its rule results place a stand-in in a turn by the turn's index.
  An input check a rule blocked, or one that failed, is logged without the text, and the create's
  own entries log no message text. The output check's entry, and the entry of the `/response`
  call that submitted the reply, hold the reply as the model wrote it, with its stand-ins, and the
  count; the restored reply is not logged. A chunk session's entries hold the reply as the model
  wrote it, with its stand-ins, and the count.
* Tool results and the arguments of earlier tool calls are logged with their stand-ins. The
  Logs page marks the stand-ins in a tool result; those in a tool call's arguments are in the
  count only. A reply refused for its tool call is logged as an error entry with its reason,
  without the reply, streamed or not.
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

**Why did a value come back as a stand-in in the reply?** The model changed it beyond case,
digit grouping and a case ending on a name's token, quoted part of it, or wrote it into a link
your request did not carry (see [Links in the reply](#links-in-the-reply)). CollieAi restores
exact matches only, because a near match can be a different value.

**How do I protect my users' names?** The [Names and addresses](names-and-addresses.md) rule
finds names and addresses with a local entity model. If your application knows them — the
signed-in user, the customer a ticket is about — you can also declare them in the
`X-CollieAi-Pseudonymize` header (see [Declaring values for a request](#declaring-values-for-a-request)),
which protects them exactly, whatever the model finds.

**Why are names tokens and not realistic names?** A realistic name drawn from any pool can be a
living person's, and Polish and Russian replies decline names in ways that cannot always be
restored exactly. Realistic names were not part of the measured evaluation, so names stay
tokens.

**Can I keep tokens instead of realistic values?** Yes: set `"surrogate_style": "token"` on
the rule, or switch on **Neutral tokens only** in the dashboard.
