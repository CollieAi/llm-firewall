---
description: >-
  The CollieAi guardrail for the LiteLLM proxy: checks the chat calls that pass
  through your proxy against your project's policy, before and after the model
  call, and observes or blocks.
icon: plug
---

# LiteLLM guardrail

{% hint style="info" %}
By default the guardrail observes: it never blocks or changes a call. Block
mode refuses the calls your policy blocks and applies [stand-ins](#stand-ins), see [Blocking](#blocking). Rule
support is decided by CollieAi's server execution profile, see
[Your project's policy](#your-projects-policy).
The route is on at app.collieai.io; a self-hosted CollieAi turns it on itself,
see [Self-hosted CollieAi](#self-hosted-collieai).
{% endhint %}

The guardrail is a Python package, `collieai-litellm-guardrail`, that you
install into your [LiteLLM proxy](https://docs.litellm.ai/docs/simple_proxy).
LiteLLM calls it before the model call (pre-call) and after it (post-call).
For each phase of an eligible call it sends the call's text to CollieAi. In
Monitor, the default, CollieAi runs your project's policy in Monitor and
answers what it found and what the policy, as it is set, would do: block or
mask while the policy is in Enforce, nothing while it is in Monitor. In block
mode it runs the policy's blocks, see [Blocking](#blocking). The answer goes
into LiteLLM's record of the call and CollieAi's Logs.

In Monitor, the default, the call itself goes on unchanged, whatever the
answer and whatever fails; block mode refuses it instead, see
[Blocking](#blocking).
Each phase waits at most its own deadline, 2.5 s by default, so a call waits
at most 5 s more.

## Before you start

* A LiteLLM proxy. The guardrail is tested with **LiteLLM 1.102.4, 1.106.4
  and 1.106.5**; other LiteLLM versions are untested. Don't use 1.102.0 or
  1.102.1: they carry the critical advisory
  [GHSA-7hp6-4w63-5g45](https://github.com/advisories/GHSA-7hp6-4w63-5g45).
* To see the guardrail's records in LiteLLM's spend logs and its UI, the
  proxy needs its database (`DATABASE_URL`), see LiteLLM's
  [proxy docs](https://docs.litellm.ai/docs/simple_proxy).
* Python 3.11 or later in the proxy's environment. The package needs only
  `httpx`, which LiteLLM already has.
* A CollieAi project for the guardrail, with an [API key](../getting-started/api-keys.md)
  (`clai_…`), and a policy whose rule configurations are admitted by the
  server profile, see below.

[Get Started](https://app.collieai.io/app/get-started?option=litellm) has a
LiteLLM panel with your project's values: the `.env` line with its key, an
instruction for a coding agent, and the install blocks below with your
CollieAi address filled in. A new account gets a project, its key and the
Starter policy there, see [Quick start](../getting-started/quick-start.md).

## Your project's policy

On `app.collieai.io`, the `stage1a-monitor-all-v2` server profile runs every
message rule selected for the phase: Input rules for pre-call and Output
rules for post-call. The adapter has no list of rule types. In Monitor a
finding is reported but never changes the model request or response; in block
mode a rule's block refuses the call, see [Blocking](#blocking).

The server admits the complete selected policy before the first detector. If
one configuration is unsafe for synchronous execution or needs input the
adapter does not send, the phase is refused as a whole. In Monitor the call
goes on unchanged, and the phase counts as a bypass with the reason
`capability`; in block mode the call is refused (`503`).
Examples include:

* an unbounded regex such as nested or variable repetition;
* more than 16 rules for one direction, or more than 8 dictionary rules;
* a dictionary rule on a dictionary group other than CollieAi's own
  `prompt-security`, the one the Starter policy uses (`aho_group_content`),
  or one that would match more than two of its languages
  (`aho_group_languages`);
* a dictionary over 256 KiB, or a match mode other than `substring` with
  `whole_word` on;
* a normalization rule with `trim_punctuation`;
* inbound LLM conversation checking, because this adapter does not send a
  complete CollieAi conversation context.

A rule that does not apply to a text, such as a URL check of a text without
URLs or a model rule on a text shorter than its minimum length, is not
counted as a rule that failed to run.

The previous profile, `stage1a-monitor-all-v1`, admits no dictionary group,
so it refuses the Starter policy's `prompt-security` rule. Self-hosted
servers still using `stage1a-narrow-v1` or `stage1a-wide-v1` accept only
[dictionary matching](../security-rules/detecting-pii/dictionary-matching.md)
and [normalization](../security-rules/text-processing/normalization.md). The
server's `profile` diagnostic tells you which profile answered.

The guardrail's WARNING names what was refused and the rule, for example
`detail=aho_group_content, rule_id=…` (guardrail 0.2.0 and later). CollieAi's
Logs show such a check with the error `capability:<what>`, for example
`capability:rule_type`.

**Set the policy up before you connect the proxy.** Confirm that every rule's
configuration is admitted by the server profile:

1. Keep the [policy](../projects-and-policies/policies.md) within the limits
   above. On a rollback server, use only `aho_corasick` and normalization
   without `trim_punctuation`.
2. After you install the guardrail, send a test request through the proxy.
   Both phases must show `completed`, see [Check that it works](#check-that-it-works).
   `bypass:capability` means a rule is still outside what the guardrail runs.

## Install and configure

Install the package into the proxy's Python environment:

```bash
pip install collieai-litellm-guardrail
```

The official LiteLLM Docker image (`ghcr.io/berriai/litellm`) has no `pip` in
its environment, so `RUN pip install …` fails with `pip: not found`. Bootstrap
it first in your image:

```dockerfile
FROM ghcr.io/berriai/litellm:v1.102.4
RUN python3 -m ensurepip \
 && python3 -m pip install --no-cache-dir collieai-litellm-guardrail==1.1.1
```

Pin the version, so that rebuilding the image does not change it.

Add the guardrail to the proxy's `config.yaml`:

```yaml
guardrails:
  - guardrail_name: collieai-monitor
    litellm_params:
      guardrail: collieai_guardrail.guardrail.CollieAIGuardrail
      mode: [pre_call, post_call]
      default_on: true
      api_base: https://app.collieai.io/v1/integrations/litellm
      api_key: os.environ/COLLIEAI_API_KEY
```

Set `COLLIEAI_API_KEY` to the project's key and restart the proxy.

Keep `mode: [pre_call, post_call]` and `default_on: true`. Otherwise one phase,
or the calls that don't name the guardrail, are not checked.

The main settings:

| Setting | Default | Meaning |
|---|---|---|
| `api_base` | — | CollieAi's LiteLLM integration base URL |
| `api_key` | — | The project's API key, `clai_…` |
| `deadline_ms` | 2500 | Each phase's whole deadline: connection, send, reply and parse |
| `max_body_bytes` | 458752 (448 KiB) | A larger request is not sent and counts as a bypass `limit` |
| `forward_conversation_id` | `false` | Forward the caller's `x-collieai-conversation-id` header, so CollieAi's Logs group the calls of one conversation |

The package's [README](https://github.com/CollieAi/collieai-litellm-guardrail#readme)
lists every setting, log line and count.

A setting the guardrail can't run with stops the proxy at start, and the
error names the setting, never its value. For example: an unset key, a key
that isn't `clai_…`, or an `api_base` on `http://` anywhere but the proxy's
own machine.

## Check that it works

1. **Within 3 s of start**, each proxy worker runs a synthetic check through
   the same key and deadline. If it fails, a WARNING names why:
   `bypass:auth` for a wrong key, `bypass:capability` with the code and the
   rule for a policy rule the guardrail doesn't run, `bypass:not_found` when
   the route is off. When CollieAi can't be reached, it is `bypass:transport`
   if its host can't be resolved or refuses the connection, and
   `bypass:timeout` with `detail=deadline` if it does not answer in time;
   then every call waits out the deadline, up to 5 s with the defaults. Each
   line ends with `(guardrail <name>)`, the `guardrail_name` from your
   `config.yaml`. In block mode a failed synthetic check also logs an ERROR,
   `synthetic check failed in enforcement_mode block`, see
   [Blocking](#blocking).
2. **Within a minute**, each worker writes a `collieai guardrail summary` line
   with its counts. No line means the guardrail is not loaded.
3. **Send a test request** through the proxy. The next summary must show
   `completed` for both phases, and the check appears in CollieAi's Logs.
   `bypass` with `capability` means the policy still has a rule the
   guardrail doesn't run.

## What you see

CollieAi names what each finding is:

* `detection`: a rule found what it looks for. This is a violation, whether
  the policy is in Monitor or Enforce;
* `allow`: a rule with the `allow` action matched;
* `operational_failure`: a detector failed. The finding records that; it is
  no violation.

**In LiteLLM's record of the call** — its spend logs, which the LiteLLM UI
shows under Logs, and the logging callbacks you set up — each phase adds a
guardrail record with `guardrail_provider: collieai`. With guardrail 0.2.0 and
later:

| `guardrail_status` | When |
|---|---|
| `guardrail_flagged` | The check found a `detection`, also when some rule did not run. The call still went through unchanged; in block mode, a detection that did not block — a mask, a rule left in Monitor |
| `guardrail_failed_to_respond` | No `detection`, and some rule did not run: no full answer. Or a bypass: no check, with its reason |
| `success` | No `detection`, and every rule that applies ran |
| `not_run` | The call is outside what the guardrail checks and went through unchanged: in Monitor any such call, in block mode embeddings, rerank and moderation |
| `guardrail_intervened` | Block mode: the call was refused — a rule blocked it, or it is outside what the guardrail checks or over its limits. Or, before the model, values were replaced with [stand-ins](#stand-ins) and the call went on |

Guardrail 0.1.0 flags only what Enforce would mask or block: a card number
found under a Monitor policy is `success` there.

Two fields of the record say what was found, and LiteLLM keeps them even
where its spend logs hide the guardrail's response
(`store_prompts_in_spend_logs: false`, LiteLLM's default):

| Field | A completed check | A bypass, or a call not checked |
|---|---|---|
| `guardrail_action` | `"NONE"` when the call went on; `"BLOCKED"` when block mode refused it | absent; `"BLOCKED"` when block mode refused the call |
| `violation_categories` | The rule types that found something, for example `["aho_corasick", "structured_id"]`; `null` when nothing was found | absent |

A category is a [rule type](../api-reference/rules.md): `aho_corasick`,
`base64_payload`, `language_detection`, `lightweight_model`, `llm_detection`, `normalization`,
`pii_entity`, `qwen3guard_stream`, `regex`, `structured_id`, `url_filter` or `url_reputation`,
or `other` (adapter 1.0.0 reports `pii_entity` as `other`). Rule names are never sent.

The guardrail's response in the record carries what the policy, as it is set,
would do, each finding's rule ID, type and kind, the rules that did not apply
to the text, and the evaluation ID. It never carries the call's text. LiteLLM's
spend logs show it only with `store_prompts_in_spend_logs: true`, which stores
the prompts too; by default they show `REDACTED_BY_LITELM` in its place.

**In CollieAi's [Logs](../monitoring/logs.md)**, each check is a row with
Source **LiteLLM** and the event type `litellm_guardrail_evaluated`. A check
that found a `detection` that only observed has the status **Monitoring**; one whose values were replaced with [stand-ins](#stand-ins) is **Passed**, as the rule acted. To find a call's rows,
open `https://app.collieai.io/app/logs?litellm_call_id=<id>` with the LiteLLM
call ID (`metadata.litellm_call_id` in LiteLLM's record). Where LiteLLM shows
the guardrail's response, a row's request ID is the evaluation ID in it. Open
the row to see each finding with its rule and kind, the rules that did not run,
and the LiteLLM call ID; **All rows of this call** shows both phases. The row
stores no text of the call.

Each phase is one request,
`POST /v1/integrations/litellm/beta/litellm_basic_guardrail_api`, authorized
by the project's key. The guardrail makes it for you; you don't call the
route yourself.

## What it checks

It checks foreground, non-streaming Chat Completions text with one choice.
Any other call is not sent and is counted by reason: other call types such as
Responses or embeddings, streaming, `n > 1`, tools, images or other non-text
parts, the model's reasoning, and calls without content. In Monitor it passes
through unchanged. In block mode it is refused before the model — and so is a
chat call that asks for audio or another output than text — except
embeddings, rerank and moderation, which pass unchecked.

A reply is checked by its text. A reply that also carries the model's
reasoning or its refusal (`refusal`, any value but null) makes post-call
outside what the guardrail checks (`reasoning`, `non_text_output`): in
Monitor it goes on unchanged, in block mode it is refused
(`unsupported_response`). LiteLLM delivers both to the client beside the
text, and the guardrail sends CollieAi only the text. Guardrail 1.1.0 and
earlier checked a reply with a refusal by its text alone; upgrade to 1.1.1.

## Blocking

With `enforcement_mode: block` (guardrail 1.0.0 or later) the guardrail
refuses a call instead of only observing it. Every check that can't be made
refuses its call too: read [Capacity](#capacity), and try the policy on a test
project before your users' calls go through it.

```yaml
litellm_settings:
  callbacks: ["collieai_guardrail.guardrail.require_guardrail"]

guardrails:
  - guardrail_name: collieai-block
    litellm_params:
      # ... the entry above, and:
      enforcement_mode: block
```

Block mode needs `mode: [pre_call, post_call]` and `default_on: true` — not
a mode by tags, and no LiteLLM `stream_scope` but `both`, since each runs a
phase only for some calls — and the readiness guard,
`collieai_guardrail.guardrail.require_guardrail`, in
`litellm_settings.callbacks`; without them the proxy does not start. The
guard refuses every call (`503`, `CollieAi guardrail not loaded
(guardrail_not_loaded)`) while a proxy worker has no CollieAi guardrail in
block mode, and logs an ERROR that says so. LiteLLM starts without a
guardrail whose entry it refuses — no `mode`, a value of the wrong type —
and a misspelled `enforcement_mode` leaves the guardrail observing; with the
guard, both refuse the calls instead of letting them through unchecked.

Your project's active policy must be in **Enforce**; with a
Monitor policy every check is refused, and so is every call (`503`). The proxy
then logs `bypass:capability` with `detail=policy_not_enforce` and the ERROR
`synthetic check failed in enforcement_mode block`: switch the policy to
Enforce, or go back to `enforcement_mode: monitor`.

With the [Starter policy](../getting-started/quick-start.md) in Enforce, its
rules block, except PII (Structured IDs), which masks and so only observes
here, and the rules the Quick start table says stay in Monitor. Its language
allowlist then refuses input in languages outside its list. To block on a
masking rule, open **Configure rules** and set the rule's decision to
**block**.

| What happens | The client gets | LiteLLM's record |
|---|---|---|
| A rule of the policy blocks the request | `400`, `Request blocked by the CollieAi policy (content_blocked)`; the model is not called | `guardrail_intervened`, `guardrail_action: "BLOCKED"`, the rule types in `violation_categories` |
| A rule blocks the model's reply | `400`, `Response blocked by the CollieAi policy (response_blocked)`; the model was called and its provider bills the tokens, but the model's text is not sent | the same; LiteLLM records the call as failed, with no tokens or spend (seen with LiteLLM 1.106.5), so its budgets don't count it |
| The check could not be made: CollieAi unreachable, the deadline, `busy`, any other error | `503`, `CollieAi guardrail unavailable (guardrail_unavailable)` | `guardrail_failed_to_respond`, `"BLOCKED"` |
| The request is over the limits CollieAi checks, or of a text shape it doesn't take (bypass `limit`, `shape`) | `400`, `… (unsupported_request)`, `(unsupported_response)` for the model's reply | `guardrail_intervened`, `"BLOCKED"` |
| A call outside what the guardrail checks: streaming, tools, more than one choice, non-text input, audio or other non-text output asked of the model, reasoning, Responses, `/v1/messages`, pass-through routes, any other call type | `400`, `… (unsupported_request)` before the model, `(unsupported_response)` after it, such as for a reply with reasoning or a refusal | `guardrail_intervened`, `"BLOCKED"` |
| Embeddings, rerank, moderation | passes unchecked | `not_run` |
| Nothing blocks | the call goes on unchanged | as in Monitor |

The text of a refusal is fixed: it never names a rule or carries your policy's
block message. A `400` means don't retry: the same call is refused again; a
`503` may be retried. CollieAi's Logs show the check as **Blocked**. A call
refused as outside what the guardrail checks has no categories; its code is in
`guardrail_response.refusal`, and it never reaches CollieAi's Logs.

LiteLLM logs each refusal as an ERROR line (`_handle_llm_api_exception`). The
guardrail's summary counts a rule's refusal under `blocked` and a call outside
what it checks under `refused`.

What does not block:

* **Masks.** A rule whose action is `mask` only observes in this mode; the
  text is not changed. CollieAi's Logs show its finding as
  `mask not applied on LiteLLM`; in the guardrail's response it is
  `no_enforce_reason: surface_mask_unsupported`. Give the rule `block` if it
  must stop the call.
  A stand-in rule is the exception, see [Stand-ins](#stand-ins).
* **A rule left in Monitor** inside the Enforce policy observes.
* **A detector that failed** follows the rule's own setting: a rule set to
  block on an error blocks, one set to allow lets the call through.

To go back to observing, set `enforcement_mode: monitor`, take the guard out
of `litellm_settings.callbacks` and reload the proxy: the guard refuses every
call while no guardrail is in block mode.

### Stand-ins

With guardrail 1.1.0 or later, block mode applies the policy's
[stand-in rules](../security-rules/detecting-pii/pseudonymization.md): the
values they recognise in the messages are replaced with stand-ins before the
model call, and put back into the model's reply. The model never sees them.

1. Before the model, CollieAi runs the policy's other rules first; a block
   still refuses the call. Then it replaces the values in every message
   text, the history included, and the guardrail hands LiteLLM the request
   with the stand-ins in place.
2. Between the two phases, the guardrail keeps CollieAi's sealed copy of
   the call's stand-ins in the request's LiteLLM metadata
   (`collieai_stand_in_state`). Only CollieAi can open it, for the same
   project and call, within an hour; it stores nothing itself.
3. After the model, Output rules check the reply as the model wrote it,
   ignoring the stand-ins themselves, and CollieAi puts your values back.
   A stand-in the model changed, or wrote into a link the messages did not
   carry, stays as it is, as on the proxy. In a JSON reply (`response_format` `json_object` or
   `json_schema`) your values go back JSON-escaped, and a reply that
   restoring changed loses its `logprobs`.

The texts sent are the ones your policy's rules produce: a
[normalization](../security-rules/text-processing/normalization.md) rule's
rewrite applies to them, so a value it reveals, such as an IBAN written in
full-width digits, is replaced too, and comes back in its normalized form.
Other masks still only observe.

| What happens | The client gets | LiteLLM's record |
|---|---|---|
| Values were replaced | the model's reply with your values back | pre-call `guardrail_intervened`, `guardrail_action: "NONE"` |
| A value a stand-in rule recognises sits inside a longer word, where it can't be replaced | `400`, `… (unsupported_request)`; the WARNING says `detail=pseudonymization_egress_refused` | `guardrail_intervened`, `"BLOCKED"` |
| The guardrail is older than 1.1.0, or LiteLLM's `run_in_parallel` or `scan_raw_request` is set on it (LiteLLM then drops the request a guardrail returns) | `503`, `CollieAi guardrail unavailable (guardrail_unavailable)`; `detail=stand_ins_unsupported` | `guardrail_failed_to_respond`, `"BLOCKED"` |
| The CollieAi deployment has pseudonymization turned off | `503` as above; `detail=pseudonymization_disabled` | the same |

Stand-in rules never send your values on: whenever the guardrail can't
apply them, the call is refused.

What stand-ins don't cover here:

* **Only the messages' text.** CollieAi sees nothing else of the request,
  so other fields, such as `user`, go to the model as LiteLLM sends them.
  Keep personal data out of them.
* **Calls outside what the guardrail checks** are refused in block mode, as
  above, except embeddings, rerank and moderation: they pass unchecked,
  values included.
* **Monitor.** In Monitor a stand-in rule only reports what it found;
  nothing is replaced.

CollieAi's Logs show the pre-call row as **Passed**, with how many values
were replaced and the stand-in rule's finding with the message it was found
in. The row stores no text of the call.

### Capacity

CollieAi's capacity for checks is shared and finite. A check that finds its
CollieAi worker busy waits for it briefly, within its budget; past that it is
refused — a `503` to the caller in block mode, a bypass `busy` or `deadline`
in Monitor. No call waits past the guardrail's deadline. Before your
production traffic goes through block mode, tell
[CollieAi support](../support/overview.md) the rate you expect.

## Limits

* **Only configurations admitted by the server profile**, see
  [Your project's policy](#your-projects-policy).
* **A phase holds at most 32 texts, 4,096 characters each and 16,384 in
  all.** Pre-call sends the text of every message, the history included, so a
  long conversation is a bypass `limit`; in block mode it is refused (`400`).
* **The model's reasoning and its refusal are not checked.** A reply that
  carries reasoning, or a refusal that is not null, makes post-call a call
  outside what the guardrail checks.
* **A burst beyond CollieAi's capacity is a bypass `busy`**, see
  [Capacity](#capacity). The call goes on unchanged; in block mode it is
  refused with `503`. If the summary shows a lasting `busy` share, tell
  [CollieAi support](../support/overview.md).
* **Counts are per proxy worker**, and they reset when the worker restarts.

## Self-hosted CollieAi

The route is off by default and answers `404`; the guardrail's synthetic
check then logs `bypass:not_found`. To turn it on, set
`LITELLM_GUARDRAIL_ENABLED=true` and point `api_base` at your deployment's
`/v1/integrations/litellm`.

The default is the narrow rollback profile above. Set
`LITELLM_GUARDRAIL_PROFILE=stage1a-monitor-all-v2`, the profile
app.collieai.io runs, to run every commonly admitted message rule with the
narrow text limits; `stage1a-monitor-all-v1` is its previous version. Both
require the target-host gate documented with CollieAi's deployment. The rollback profile
`stage1a-wide-v1` accepts the same two rule types as narrow but raises a phase
to 64 texts and 131,072 characters; set the guardrail's
`max_body_bytes: 3211264` to match.

Block mode needs `LITELLM_GUARDRAIL_ENFORCE_ENABLED=true` on the
deployment; without it a call in block mode is refused (`503`), and the
guardrail's WARNING says `detail=enforce_disabled`. Stand-ins need the
deployment's pseudonymization on (`PSEUDONYMIZATION_ENABLED=true` with a
`PSEUDONYM_SECRET`).

Each API worker checks one call at a time by default;
`LITELLM_GUARDRAIL_EVALUATIONS_PER_WORKER=2` lets it check two. A check that finds its worker busy waits up to
`LITELLM_GUARDRAIL_SLOT_WAIT_MS` (300 ms by default) before it is `busy`.

## Turning it off

Remove the guardrail entry from `config.yaml` and reload the proxy. Calls go
on as before. In block mode, take the readiness guard out of
`litellm_settings.callbacks` in the same reload, or every call is refused
(`503 guardrail_not_loaded`).
