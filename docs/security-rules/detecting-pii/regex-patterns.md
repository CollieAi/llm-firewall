---
description: >-
  How CollieAi regex rules detect and mask PII — use Python regular expressions
  or 33 built-in presets to redact emails, phone numbers, secrets, cards, and
  custom patterns
  in LLM messages.
icon: asterisk
---

# Regex patterns

## What is the regex rule type?

The Regex rule type enables pattern matching using **Python regular expressions**. It's the most flexible rule type for detecting and masking custom patterns in messages.

**Ideal for:**

* Custom PII patterns (internal employee IDs, custom formats)
* Domain-specific sensitive data
* Keywords with variations (spelling, formatting)
* Simple pattern-based masking
* Detecting specific text formats

{% hint style="info" %}
**Key points**

* The regex rule type detects and masks custom patterns in LLM messages using Python regular expressions.
* CollieAi ships 33 built-in presets across personal data, secrets and keys, and network/infrastructure.
* Each match can be masked with a custom replacement or a repeated mask character, or used to block the request.
* Regex offers the most flexibility; structured IDs and dictionary matching trade flexibility for fewer false positives.
{% endhint %}

## How do regex rules work?

```mermaid
flowchart LR
    A["Input message"] --> B["Regex match (re.search)"]
    B --> D{"Match found?"}
    D -->|yes| C["Replace all (re.sub) — mask / block"]
    D -->|no| F["Pass through unchanged"]
```

{% stepper %}
{% step %}
### The pattern is compiled

The pattern is compiled with optional flags (case-insensitive, multiline, etc.).
{% endstep %}

{% step %}
### The pattern is searched

Pattern is searched against the input message using `re.search()`.
{% endstep %}

{% step %}
### Matches are replaced

If a match is found:

* All occurrences are replaced using `re.sub()`
* Replacement text is either custom or generated using mask character
{% endstep %}

{% step %}
### Metadata is included

Metadata includes: matched text, position, replacement used.
{% endstep %}
{% endstepper %}

## Rule Configuration

### Properties

| Property      | Type    | Required  | Default | Description                                                        |
| ------------- | ------- | --------- | ------- | ------------------------------------------------------------------ |
| `patterns`    | array   | **Yes**\* | -       | Array of pattern entries (see below)                               |
| `mask_char`   | string  | No        | `*`     | Character for auto-generated mask (single char)                    |
| `surrogate_style` | string | No     | -       | For a stand-in rule: `token` forces neutral tokens such as `[TERM_K7Q2]` |
| `pattern`     | string  | No        | -       | **Legacy** — single pattern (converted to `patterns[]` internally) |
| `replacement` | string  | No        | -       | **Legacy** — used with single `pattern`                            |
| `flags`       | integer | No        | `0`     | **Legacy** — used with single `pattern`                            |

\* Either `patterns` (new) or `pattern` (legacy) must be provided.

### Pattern Entry

Each entry in the `patterns` array:

| Property      | Type    | Required | Default            | Description                       |
| ------------- | ------- | -------- | ------------------ | --------------------------------- |
| `pattern`     | string  | **Yes**  | -                  | Python regular expression pattern |
| `replacement` | string  | No       | `*` × match length | Text to replace matches with      |
| `flags`       | integer | No       | `0`                | Python regex flags (see below)    |
| `surrogate`   | string  | No       | -                  | Preview, on at app.collieai.io (other deployments need enabling): the entity type of this pattern's values (`email`, `phone`, `ip`, `secret`, `url`, `term`, …). Matches are sent to the model as stand-ins that the reply restores, instead of `replacement`. See [Pseudonymization](pseudonymization.md). |

As soon as one pattern names a `surrogate` type, the rule is a stand-in rule: its patterns
without a type are `term`, and none of them may carry a `replacement`. In the dashboard,
**Replace With → Stand-in, restored in the reply** gives each system preset its type — for
example Email Addresses `email`, the phone presets `phone`, IPv4 and IPv6 `ip`, URLs `url`,
the secret presets `secret`.

In a stand-in rule, a pattern can mark the part of its match that the stand-in replaces with a
group named `value`, `(?P<value>…)`; the rest of the match stays in clear text. The presets
Bearer Tokens / API Keys, AWS Secret Access Key, Authorization Basic Header and Generic Secret
Assignments match a key name together with its secret and mark the secret, so `API_KEY=` stays and
only the key after it is replaced. A `replacement` still masks the whole match. A rule saved
before these presets marked their values keeps replacing the whole match until you save it again.

### Regex Flags

Use Python's `re` module flag values:

| Flag            | Value | Description                              |
| --------------- | ----- | ---------------------------------------- |
| `re.IGNORECASE` | 2     | Case-insensitive matching                |
| `re.MULTILINE`  | 8     | `^` and `$` match line boundaries        |
| `re.DOTALL`     | 16    | `.` matches newline characters           |
| `re.VERBOSE`    | 64    | Allow whitespace and comments in pattern |

Combine flags by adding values: `re.IGNORECASE + re.MULTILINE = 10`. `re.UNICODE` (32) and `re.ASCII` (256)
are accepted too; any other value (such as `re.DEBUG`) is refused.

## Supported syntax and limits

Regex rules run under limits that bound what a pattern can cost, so a pattern that backtracks without end cannot
hold up message processing.

**Syntax.** Patterns are Python `re` patterns, compiled and matched by Python's `re` module, so they match exactly
as `re` matches: its `\w`, `\d`, `\s` and `\b` for Unicode text, lookarounds, backreferences, named groups, lazy,
atomic and possessive quantifiers. Syntax of other regex engines that `re` rejects, such as `\p{L}` or a
variable-width look-behind, is refused.

**Limits.**

| Limit                      | Value                                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| Patterns per rule          | 64, none of them empty                                                                     |
| Characters per pattern     | 4,096                                                                                      |
| Characters per replacement | 1,024                                                                                      |
| Compiling                  | A rule's patterns must compile within a short CPU-time budget (the built-in presets take a small part of it). Patterns made of many wide case-insensitive ranges (`(?i)[\u0000-\uffff]` repeated) can exceed it |

**Time.** The patterns of a rule share a CPU-time budget for each text they check, and the budget grows with the
length of the text. Ordinary patterns, the built-in presets among them, finish well inside it; a pattern that
backtracks catastrophically (for example `(a|a)*$` on a long run of `a`) is stopped when the budget runs out.

**When a rule cannot check the whole text.** If a pattern is stopped by the budget, is refused, or fails while it
runs, the rule fails closed, according to its decision:

* `block` — the message is blocked; a stream is stopped;
* `mask` — the whole message is masked with `mask_char`; in a stream, the text being checked at that point;
* `allow` — the rule does not allow the message, so the rules after it still run.

A rule in monitor mode records the firing and enforces nothing. Logs show such a firing as "Check did not finish —
rule applied" and the Playground marks it "check did not finish". In the rule tester's `match_info` it carries
`"error": true` and a `failure_reason`: `time_budget_exhausted`, `pattern_refused` or `pattern_error`.

**Saving.** A rule outside these limits is refused with `422`. The message starts with a code and names the
pattern by its number, for example `regex_pattern_too_long: pattern 2: …`. The codes are `regex_pattern_invalid`
(empty, not a valid Python regex, or flags other than those above), `regex_pattern_too_long`, `regex_replacement_too_long`,
`regex_too_many_patterns`, `regex_pattern_too_complex` (the rule's patterns take too long to compile) and
`regex_replacement_invalid` (a replacement that refers to a group the pattern does not have, or uses an escape
Python does not accept).

**Rules saved before these limits.** A rule whose saved patterns the limits refuse keeps running, failing closed as
above, until its patterns are fixed and saved. The rule editor shows the reason, and the Rules API returns it in
the rule's `config_error`.

## System Presets

The UI provides **33 built-in system patterns** organized into three categories. When using system patterns, you select presets from a checklist — no manual regex writing required.

### Personal Data

| Preset                        | Replacement        |
| ----------------------------- | ------------------ |
| SSN (US)                      | `***-**-****`      |
| Email Addresses               | `[EMAIL]`          |
| Credit Card Numbers           | `[CARD_REDACTED]`  |
| Phone Numbers (US)            | `[PHONE_REDACTED]` |
| Phone Numbers (International) | `[PHONE_REDACTED]` |
| Phone Numbers (UK)            | `[PHONE_REDACTED]` |
| Phone Numbers (Germany)       | `[PHONE_REDACTED]` |
| Phone Numbers (Poland)        | `[PHONE_REDACTED]` |
| Phone Numbers (Russia)        | `[PHONE_REDACTED]` |
| US EIN                        | `**-*******`       |

### Secrets & Keys

| Preset                             | Replacement                       |
| ---------------------------------- | --------------------------------- |
| Bearer Tokens / API Keys           | `[REDACTED]`                      |
| Private Keys (PEM / OPENSSH / PGP) | `[PRIVATE_KEY_REDACTED]`          |
| AWS Access Keys                    | `[AWS_KEY_REDACTED]`              |
| AWS Secret Access Key              | `[AWS_SECRET_REDACTED]`           |
| JWT Tokens                         | `[JWT_REDACTED]`                  |
| GitHub Tokens                      | `[GITHUB_TOKEN_REDACTED]`         |
| Google API Keys                    | `[GOOGLE_API_KEY_REDACTED]`       |
| Stripe Keys                        | `[STRIPE_KEY_REDACTED]`           |
| OpenAI-style API Keys              | `[OPENAI_KEY_REDACTED]`           |
| GitLab PAT                         | `[GITLAB_TOKEN_REDACTED]`         |
| Slack Tokens                       | `[SLACK_TOKEN_REDACTED]`          |
| Generic Secret Assignments         | `[SECRET_REDACTED]`               |
| Authorization Basic Header         | `Authorization: Basic [REDACTED]` |
| Credentials in URL                 | `[URL_CREDENTIALS_REDACTED]`      |
| Database Connection Strings        | `[REDACTED]`                      |

### Network & Infrastructure

| Preset                       | Replacement                            |
| ---------------------------- | -------------------------------------- |
| UUIDs                        | `********-****-****-****-************` |
| Internal Parameter Injection | _(blocks — no replacement)_            |
| Internal URLs                | `[REDACTED_URL]`                       |
| URLs                         | `[URL_REDACTED]`                       |
| IP Addresses (IPv4)          | `[IP_REDACTED]`                        |
| IPv6 Addresses               | `[IP_REDACTED]`                        |
| Slack Webhooks               | `[SLACK_WEBHOOK_REDACTED]`             |
| Discord Webhooks             | `[DISCORD_WEBHOOK_REDACTED]`           |

The **URLs** preset takes the whole URL — `http(s)`, `ftp`, `ws(s)`, `data:` and other schemes, or `www.` — with its path, query and fragment. It starts only where a word starts and ends before trailing sentence punctuation. A parenthesis or a quote inside a URL ends the match, so the rest of that URL is left as it is (`…/wiki/Foo_(bar)?id=1` leaves `)?id=1`). Internal URLs, by contrast, stops before the query.

### Phone and IPv6 presets

For the formats listed below, each phone preset masks the number as a whole, with its country code, trunk prefix, parentheses and separators, rather than a fragment of it. Separators can be spaces (including no-break and thin spaces), hyphens and dashes, and a line break inside the number. The IPv6 preset masks the whole address in the forms listed. Digits can still be left visible in the cases under **Good to know** below, for example when another digit group stands right next to a number.

| Preset                        | What it matches                                                                                                                                                                | Examples                                                                                  |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| Phone Numbers (US)            | North American numbers: ten digits, with or without `+1` or `1`, the area code optionally in parentheses, separated by spaces, hyphens or dots. Area codes and exchanges start with 2–9. | `(212) 555-0123`, `212.555.0123`, `+1 212 555 0123`, `1-212-555-0123`                     |
| Phone Numbers (International) | Numbers written with a country code (`+44 …`, `(+48) …`, `+49 (0)…`, or a dot after the code), six digits or more in all                                                      | `+44 20 7946 0123`, `(+48) 601 234 567`, `+49 (0)30 12345678`, `+44.2079460123`           |
| Phone Numbers (UK)            | Ten digits after `0`, `+44`, `+44 (0)` or `0044`                                                                                                                              | `020 7946 0123`, `07700 900123`, `(020) 7946 0123`, `+44 20 7946 0123`                    |
| Phone Numbers (Germany)       | An area code of two to five digits after `0`, `+49`, `+49 (0)` or `0049`; spaces, a slash or a hyphen after the area code, the area code in parentheses, the number in pairs, an extension after a hyphen | `030 12345678`, `030/12345678`, `(030) 12345678`, `089 123456-0`, `+49 30 12345678`       |
| Phone Numbers (Poland)        | Nine digits, grouped 3-3-3, 2-3-2-2 or not at all, with or without `+48` or `0048`                                                                                            | `601 234 567`, `22 123 45 67`, `(22) 123 45 67`, `+48 601 234 567`                        |
| Phone Numbers (Russia)        | Ten digits after `+7` or `8`, the code optionally in parentheses                                                                                                               | `+7 (916) 123-45-67`, `8 (495) 123-45-67`, `8 800 123-45-67`, `+79161234567`              |
| IPv6 Addresses                | Compressed (`::`), full and IPv4-embedded addresses. Brackets, a port and a zone index (`%eth0`) are not part of the match.                                                     | `2001:db8:85a3::8a2e:370:7334`, `fe80::1`, `::ffff:192.0.2.1`                             |

**Good to know:**

* **Several presets in one rule** are stored and applied in a fixed order, each one masking the text the next one sees. The phone presets are ordered so that, in the formats above, one market's preset does not cut another market's number. If you write the patterns yourself through the API, keep the same order: UK, Russia, International, US, Poland, Germany. One case remains: a German number written with `0049` keeps `0049` visible when the Poland preset is in the same rule.
* **Digits next to a number.** A digit group right next to a phone number, such as a house number at the end of the line before or a second number separated only by a space, can be taken into the match, and the end of the phone number is then left visible.
* **Line breaks.** The International and Germany presets follow a number onto the next line only if that line does not start with `0`, so a number on the next line is not merged into the one before it.
* **Other formats are not matched**, for example a Russian number without `+7` or `8`, or a number glued to letters. Full-width digits and other look-alike characters are matched only after a [Normalization](../text-processing/normalization.md) rule has mapped them.
* **False matches.** Some digit groups that are not phone numbers can match: nine-digit amounts with the Poland preset, groups of an IBAN or card number with the Germany preset, signed coordinates such as `+48.856613` with the International preset. Select only the markets you need.
* **Rules saved earlier** keep the patterns they were saved with, and still show their presets as selected. Changing a rule's preset selection and saving stores the current patterns.

### Using System Presets via API

System presets are selected in the UI but stored as regular `patterns[]` entries. To use presets via API, include their patterns directly:

```json
{
  "name": "PII Protection",
  "rule_type": "regex",
  "decision": "block",
  "direction": "all",
  "config": {
    "mask_char": "*",
    "patterns": [
      {
        "pattern": "\\b\\d{3}-\\d{2}-\\d{4}\\b",
        "replacement": "***-**-****",
        "flags": 0
      },
      {
        "pattern": "\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b",
        "replacement": "[EMAIL]",
        "flags": 0
      }
    ]
  }
}
```

## Examples

### Email Masking

Detect and mask email addresses:

```json
{
  "name": "Email Masking",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "all",
  "config": {
    "pattern": "\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b",
    "replacement": "[EMAIL_REDACTED]"
  }
}
```

**Input:** `Contact me at john.doe@example.com for details`\
**Output:** `Contact me at [EMAIL_REDACTED] for details`

### Phone Number Masking

Detect North American phone numbers in various formats, with the pattern of the Phone Numbers (US) preset:

```json
{
  "name": "US Phone Masking",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "all",
  "config": {
    "pattern": "(?:(?:\\+|\\b)1[\\s.\\-\\u2010-\\u2013]{0,2}(?:\\(\\s?[2-9]\\d{2}\\s?\\)|[2-9]\\d{2})|\\(\\s?[2-9]\\d{2}\\s?\\)|\\b[2-9]\\d{2})[\\s.\\-\\u2010-\\u2013]{0,2}[2-9]\\d{2}[\\s.\\-\\u2010-\\u2013]{0,2}\\d{4}\\b",
    "replacement": "[PHONE_REDACTED]"
  }
}
```

**Matches:**

* `+1-212-555-0123`
* `(212) 555-0123`
* `212.555.0123`
* `2125550123`

### Partial Masking with Capture Groups

Mask credit cards but keep last 4 digits:

```json
{
  "name": "Credit Card Partial Mask",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "all",
  "config": {
    "pattern": "\\b(\\d{4})[- ]?(\\d{4})[- ]?(\\d{4})[- ]?(\\d{4})\\b",
    "replacement": "****-****-****-\\4"
  }
}
```

**Input:** `Card: 4111-2222-3333-4444`\
**Output:** `Card: ****-****-****-4444`

### Case-Insensitive Keyword Blocking

Block messages containing specific keywords (any case):

```json
{
  "name": "Block Confidential Keywords",
  "rule_type": "regex",
  "decision": "block",
  "direction": "inbound",
  "config": {
    "pattern": "\\b(confidential|secret|classified|top-secret)\\b",
    "flags": 2
  }
}
```

**Blocks:**

* "This is CONFIDENTIAL information"
* "The secret project..."
* "Classified documents"

### Auto-Generated Mask

When no `replacement` is specified, matched text is replaced with `mask_char` repeated:

```json
{
  "name": "SSN Masking",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "all",
  "config": {
    "pattern": "\\b\\d{3}-\\d{2}-\\d{4}\\b",
    "mask_char": "X"
  }
}
```

**Input:** `SSN: 123-45-6789`\
**Output:** `SSN: XXXXXXXXXXX`

### Internal Employee ID

Mask company-specific employee IDs:

```json
{
  "name": "Employee ID Masking",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "all",
  "config": {
    "pattern": "\\bEMP-[A-Z]{2}\\d{6}\\b",
    "replacement": "[EMPLOYEE_ID]"
  }
}
```

**Input:** `Contact EMP-US123456 for approval`\
**Output:** `Contact [EMPLOYEE_ID] for approval`

### API Key Detection

Detect and mask API keys with common prefixes:

```json
{
  "name": "API Key Masking",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "outbound",
  "config": {
    "pattern": "\\b(sk|pk|api|key)[-_]?[a-zA-Z0-9]{20,}\\b",
    "replacement": "[API_KEY_REDACTED]",
    "flags": 2
  }
}
```

**Matches:**

* `sk-abc123def456ghi789jkl012mno345`
* `API_key123456789012345678901234`
* `pk_live_abcdefghij1234567890`

### Multiline Pattern

Detect SQL injection attempts spanning multiple lines:

```json
{
  "name": "SQL Injection Pattern",
  "rule_type": "regex",
  "decision": "block",
  "direction": "inbound",
  "config": {
    "pattern": "(?:--\\s*$|;\\s*(?:DROP|DELETE|UPDATE|INSERT|ALTER|TRUNCATE))",
    "flags": 10
  }
}
```

Flags: `10 = re.IGNORECASE (2) + re.MULTILINE (8)`

### IP Address Masking

Mask IPv4 addresses:

```json
{
  "name": "IP Address Masking",
  "rule_type": "regex",
  "decision": "mask",
  "direction": "all",
  "config": {
    "pattern": "\\b(?:(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\.){3}(?:25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\\b",
    "replacement": "[IP_REDACTED]"
  }
}
```

**Input:** `Server IP is 192.168.1.100`\
**Output:** `Server IP is [IP_REDACTED]`

## API Usage

### Create Regex Rule

```bash
curl -X POST 'https://app.collieai.io/api/v1/projects/{project_id}/rules' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{
    "name": "Email Masking",
    "rule_type": "regex",
    "decision": "mask",
    "direction": "all",
    "order": 10,
    "is_enabled": true,
    "config": {
      "pattern": "\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b",
      "replacement": "[EMAIL_REDACTED]"
    }
  }'
```

### Test Regex Rule

```bash
curl -X POST 'https://app.collieai.io/api/v1/projects/{project_id}/rules/{rule_id}/test' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{
    "message": "Contact john@example.com for details",
    "direction": "inbound"
  }'
```

**Response:**

```json
{
  "matched": true,
  "decision": "mask",
  "modified_message": "Contact [EMAIL_REDACTED] for details",
  "match_info": {
    "pattern": "\\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,}\\b",
    "matched_text": "john@example.com",
    "start": 8,
    "end": 24,
    "replacement": "[EMAIL_REDACTED]"
  }
}
```

## Match Metadata

When a regex rule matches, the following metadata is returned:

| Field          | Type    | Description                           |
| -------------- | ------- | ------------------------------------- |
| `pattern`      | string  | The regex pattern used                |
| `matched_text` | string  | First matched text (from `re.search`) |
| `start`        | integer | Start position of first match         |
| `end`          | integer | End position of first match           |
| `replacement`  | string  | Replacement text used                 |

This is what the rule tester and an API response return. The log entry keeps only the positions — `start`, `end`
and each match's `start` and `end` — not the matched text, the pattern or the replacement (see
[Data retention](../../projects-and-policies/data-retention.md#what-a-log-entry-keeps-of-a-rule)).

## Common Patterns Reference

### Personal Information

| Pattern                                              | Use Case             |
| ---------------------------------------------------- | -------------------- |
| `\b[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b` | Email addresses      |
| `\b\d{3}-\d{2}-\d{4}\b`                              | US SSN (XXX-XX-XXXX) |
| `\b\d{3}[-.]?\d{3}[-.]?\d{4}\b`                      | US phone numbers     |
| `\b\d{5}(?:-\d{4})?\b`                               | US ZIP codes         |

### Financial

| Pattern                                      | Use Case            |
| -------------------------------------------- | ------------------- |
| `\b\d{4}[-\s]?\d{4}[-\s]?\d{4}[-\s]?\d{4}\b` | Credit card numbers |
| `\b[A-Z]{2}\d{2}[A-Z0-9]{4,}\b`              | IBAN (basic)        |
| `\$\d+(?:,\d{3})*(?:\.\d{2})?\b`             | Currency amounts    |

### Technical

| Pattern                                                                           | Use Case                      |
| --------------------------------------------------------------------------------- | ----------------------------- |
| `\b(?:sk\|pk\|api)[-_][a-zA-Z0-9]{20,}\b`                                         | API keys                      |
| `\b[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}\b` | UUIDs                         |
| `-----BEGIN (?:RSA )?PRIVATE KEY-----`                                            | Private keys                  |
| `ghp_[a-zA-Z0-9]{36}`                                                             | GitHub personal access tokens |

## Best Practices

### 1. Use Word Boundaries

Always use `\b` word boundaries to avoid partial matches:

```
# Good - matches "secret" as whole word
\bsecret\b

# Bad - matches "secretary", "secretion"
secret
```

### 2. Escape Special Characters

In JSON config, escape backslashes twice:

```json
{
  "pattern": "\\b\\d{3}-\\d{2}-\\d{4}\\b"
}
```

The pattern becomes `\b\d{3}-\d{2}-\d{4}\b` after JSON parsing.

### 3. Test Patterns First

Use the test endpoint before enabling rules in production:

```bash
curl -X POST '.../rules/{rule_id}/test' \
  -d '{"message": "Test message", "direction": "inbound"}'
```

### 4. Consider Performance

* Avoid catastrophic backtracking patterns (e.g., `(a+)+`, `(a|a)*`): such a pattern is stopped when its time budget
  runs out, and the rule then fails closed (see [Supported syntax and limits](#supported-syntax-and-limits))
* Use atomic groups or possessive quantifiers where possible
* Keep patterns specific rather than overly broad

### 5. Use Appropriate Decision

| Decision | When to Use                                      |
| -------- | ------------------------------------------------ |
| `mask`   | PII that should be hidden but message allowed    |
| `block`  | Dangerous patterns that should stop the message  |
| `allow`  | Patterns that explicitly allow (whitelist rules) |

### 6. Set Correct Direction

| Direction  | Apply To           |
| ---------- | ------------------ |
| **Input**  | User messages only |
| **Output** | LLM responses only |
| **All**    | Both directions    |

## Comparison: Regex vs Other Rules

| Feature                 | Regex            | Dictionary Match  | Structured ID       |
| ----------------------- | ---------------- | ----------------- | ------------------- |
| **Pattern flexibility** | High (any regex) | Low (exact words) | Low (fixed formats) |
| **Performance**         | Medium           | High              | High                |
| **False positives**     | Higher           | Lower             | Very low            |
| **Setup complexity**    | Medium           | Low               | Low                 |
| **Use case**            | Custom patterns  | Keyword lists     | PII with checksums  |

**When to use Regex:**

* Custom patterns not covered by other rules
* Complex matching requirements
* Patterns with variations or optional parts

**When to use Dictionary Match instead:**

* Large list of exact keywords
* Performance-critical applications
* Simple word matching

**When to use Structured ID instead:**

* Credit cards, IBAN, national IDs
* Need checksum validation
* Want to reduce false positives

## Troubleshooting

### Why isn't my regex pattern matching?

1. **Check escaping**: Ensure backslashes are properly escaped in JSON
2. **Test pattern**: Use Python to verify: `re.search(pattern, message)`
3. **Check flags**: Try adding `re.IGNORECASE` (flag: 2)
4. **Check boundaries**: Ensure `\b` is correct for your use case

### Why is my regex matching too much (false positives)?

1. **Add word boundaries**: `\bword\b` instead of `word`
2. **Be more specific**: Add required context around pattern
3. **Use negative lookahead**: `pattern(?!exception)`
4. **Consider Structured ID rule**: For validated formats like credit cards

### Why is my regex rule slow?

A rule whose patterns run out of their time budget fails closed: it blocks, or masks the whole message, and Logs say
"Check did not finish — rule applied". Look for nested or overlapping repeats such as `(a+)+` or `(a|a)*`.

1. **Avoid backtracking**: Use `(?:...)` non-capturing groups
2. **Be specific**: Narrow down character classes
3. **Limit quantifiers**: Use `{1,10}` instead of `+` where possible
4. **Consider Dictionary Match**: For simple keyword matching

## Configuration Schema

The regex config is validated by the `RegexConfig` Pydantic model. Patterns are compiled at validation time, within
the [limits](#supported-syntax-and-limits), to catch an invalid or oversized pattern early.

### New format (recommended)

| Property    | Type   | Required | Default | Constraints                                        |
| ----------- | ------ | -------- | ------- | -------------------------------------------------- |
| `patterns`  | array  | **Yes**  | -       | Array of `{pattern, replacement?, flags?, surrogate?}` entries, at most 64 |
| `mask_char` | string | No       | `*`     | Exactly 1 character                                |
| `surrogate_style` | string | No | -       | `token`; only on a rule whose patterns name a `surrogate` type |

Each pattern entry:

| Property      | Type    | Required | Default | Constraints                  |
| ------------- | ------- | -------- | ------- | ---------------------------- |
| `pattern`     | string  | **Yes**  | -       | A valid Python regex within the limits |
| `replacement` | string  | No       | -       | Text to replace matches with |
| `flags`       | integer | No       | `0`     | Python `re` module flags     |
| `surrogate`   | string  | No       | -       | An entity type; not together with `replacement` |

### Legacy format (backward-compatible)

| Property      | Type    | Required | Default | Constraints                  |
| ------------- | ------- | -------- | ------- | ---------------------------- |
| `pattern`     | string  | **Yes**  | -       | A valid Python regex within the limits |
| `replacement` | string  | No       | -       | Text to replace matches with |
| `mask_char`   | string  | No       | `*`     | Exactly 1 character          |
| `flags`       | integer | No       | `0`     | Python `re` module flags     |

Unknown keys are rejected (`extra="forbid"`).
