---
description: >-
  How the CollieAi Names & Addresses rule finds people's names and postal
  addresses with a local entity model and replaces them with stand-ins before
  a request reaches the model provider. Preview, on at app.collieai.io.
icon: user
---

# Names and addresses

{% hint style="info" %}
**Status: preview — on at app.collieai.io.** Other deployments need to turn the entity model on;
until they do, creating or enabling a `pii_entity` rule answers `422 pii_entity_disabled`, and
saving one also needs [pseudonymization](pseudonymization.md) enabled
(`422 pseudonymization_disabled`), whatever its decision. The behaviour on this page may still
change while it is in preview.
{% endhint %}

## What does the rule do?

People's names and postal addresses have no fixed format, so no pattern or checksum finds them.
The **Names & Addresses** rule (`pii_entity`) runs a multilingual entity model on CollieAi's own
servers — no text leaves the deployment to detect them — and acts on what it finds:

* With the decision **`mask`** on Input, every name and address the model finds is replaced with
  a stand-in token such as `[PERSON_K7Q2]` or `[ADDRESS_K7Q2]` before the request leaves for
  the model provider, and your values are written back into the reply — the rule is a
  [stand-in rule](pseudonymization.md), with everything that page says about restoring,
  supported requests and Logs.
* On **Output**, a name or address the model writes is masked for good with a label:
  `[PERSON_REDACTED]`, `[ADDRESS_REDACTED]`. That includes public figures the model mentions;
  set the rule's direction to `inbound` to leave replies as they are written.
* With **`block`**, a message that holds a name or an address is blocked.

{% hint style="info" %}
**Key points**

* Languages: English, German, Polish and Russian, inflected forms included (`Annie Kowalskiej`,
  `Ивану Петрову`, `Annas`).
* A person is a name as written — given name, surname, initials with a surname, a patronymic —
  never a title (`Mr`, `Herr`, `pan`, `господин`).
* An address is street-level: the street and house, with the flat, postcode and city when they
  stand next to it. A city or a region alone is not an address.
* The model is statistical: it finds most names and addresses, not all of them. What it misses
  goes to the model provider as it is. Coverage is measured per language and published below.
* A detected name and the same name declared in the `X-CollieAi-Pseudonymize` header get one
  stand-in.
{% endhint %}

## Configuration

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `entity_types` | array | `["person", "address"]` | What the rule acts on: `person`, `address`, or both. At least one. |

The model and how it reads are the deployment's: a rule does not choose them.

### Example: names and addresses as stand-ins

```json
{
  "name": "Names and addresses as stand-ins",
  "rule_type": "pii_entity",
  "direction": "inbound",
  "decision": "mask",
  "config": {
    "entity_types": ["person", "address"]
  }
}
```

In the dashboard, choose **Names & Addresses** as the rule type and switch **Person** and
**Address** on or off.

## Coverage

Measured on a labelled set of invented texts in the four languages — chats, e-mails, notes,
forms and JSON fragments, with names from other cultures, diminutives, lower-case text and
addresses written as a block of lines — that the team that chose the model did not write. A
name or an address counts as found only when all of it is replaced.

| | English | German | Polish | Russian |
| --- | --- | --- | --- | --- |
| Person | 98.0 % — below the bar | 99.8 % — covered | 99.1 % — below the bar | 100 % — covered |
| Address | 99.4 % — below the bar | 98.0 % — below the bar | 100 % — covered | 100 % — covered |

Each figure is the share of about 1,000 names or addresses per language that were replaced
whole. A language and type is **covered** when the lower end of its 95 % confidence interval is
at least 99 % — at most three misses in 1,000 — and when each of its formats (full names, short
forms, lower-case text, names from other cultures; one-line, prose and multi-line addresses)
misses at most one in 200. Below the bar, the rule still replaces what it finds; it is just not
presented as covered. Where it misses most:

* English: a surname written alone (`Blackwood called again`), and text written all in lower
  case.
* German: a street without a street word (`Auf der Höhe 64`, `Rathausplatz 34`), mostly in
  lower case.
* Polish: a first name alone, and text written all in lower case.

These are figures on invented texts, not on your traffic: real messages carry typos, nicknames
and mixed languages the set does not.

## Restoring names and addresses

Restoring works as for every [stand-in](pseudonymization.md#restoring-the-reply): each token in
the reply is written back as the name or address your request carried, exactly as it was
written there. Two things are particular to names:

* A model writing Polish, Russian or German sometimes glues a case ending onto a token
  (`[PERSON_K7Q2]-owi`, `[PERSON_K7Q2]у`, `[PERSON_K7Q2]s`). That is restored too: the name
  comes back as your request wrote it, without the ending. The grammar of that sentence may be
  off; the person is right. An English possessive (`[PERSON_K7Q2]'s`) keeps its `'s`.
* The token stands for the name as written. A request that writes the same person in two forms
  — `Anna Kowalska` and, later, `Anny Kowalskiej` — sends two tokens, and each comes back in its
  own form. To protect every form of a known name with one token, declare it in the
  [`X-CollieAi-Pseudonymize`](pseudonymization.md#declaring-values-for-a-request) header.

Stand-ins for names are always tokens, never realistic names: a name drawn from any list can
be a living person's, and declined names cannot always be restored exactly.

## Limits

* Requests and the limits of a stand-in rule are those of
  [pseudonymization](pseudonymization.md#supported-requests): requests with tools, images, audio
  or files are refused while the rule enforces.
* The model reads every message of the conversation on every turn. A request whose text is longer
  than the deployment's limit, or that arrives while the model is at its capacity, is refused
  with `503 pseudonymization_unavailable` while the rule enforces — never forwarded unread.
* With direction `inbound` or `all`, the input check of the
  [jobs API](pseudonymization.md#the-jobs-api) returns the names and addresses it found in stand-in
  form, the earlier turns sent in `history` included, and restores them in the reply submitted to
  the job. The model reads the turns and the message in one check, so a conversation longer than
  the deployment's limit ends the job `failed`. While such a rule enforces, a job with `context`,
  attachments or a model reply beside its input is refused.
* Where a stand-in cannot be restored — the LiteLLM guardrail in Monitor, the MCP gateway — the
  rule masks with labels like any mask rule, or only logs its match. On the MCP gateway it can
  target read-only tools only: a rule that may not get an answer from the model must not decide
  for tools that write.
* It does not read job `context`, and it reads an attached file only when the policy's
  file-analysis `rule_scope` names it.
* A word that is also a name can be replaced (`Grace`, `Will`, `Frank`), which costs some answer
  quality, not privacy.

## Logs

A request the rule rewrote is logged as the model received it, with the stand-ins in place and
marked. The rule's entry names the types and counts it found — `Person 2, Address 1` — never the
values.
