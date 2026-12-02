---
description: >-
  CollieAi MCP gateway — check an MCP tool call's arguments and the server's
  answer against your policy with POST /v1/mcp/evaluate_pre and
  POST /v1/mcp/evaluate_post. Preview, Monitor only: on at app.collieai.io.
icon: toolbox
---

# MCP gateway

{% hint style="info" %}
**Status: preview, Monitor only — on at app.collieai.io.** Other deployments need to enable it; while it is
off there, both routes on this page answer `404`. The gateway evaluates every rule in Monitor: the response says
what a rule would block (`would_block`, and `would_decide` on each finding) and never blocks the call
(`coverage.forced_monitor: true`).
{% endhint %}

An adapter between an AI agent and its MCP servers asks CollieAi to check each tool call twice: the call's
arguments before they go to the server (`evaluate_pre`), and the server's answer before it goes back to the agent
(`evaluate_post`). A rule checks tool calls only when its `targeting` includes the `mcp` surface
([Targeting](rules.md#targeting)).

A pre and its post are one **operation**. The pre returns an `evaluation_handle`, which the post presents. When
the server asks for a confirmation or for more input, the post returns a `resume_handle`, which the pre of the
retried call presents to continue the same operation.

**Auth:** Bearer token (API key `clai_xxx`). The project's rate limit applies to both calls.

***

## POST /v1/mcp/evaluate_pre

Check a tool call's arguments before the call goes to the server.

**URL:** `https://app.collieai.io/v1/mcp/evaluate_pre`

### Request body

| Field                   | Type    | Required | Description |
| ----------------------- | ------- | -------- | ----------- |
| `tool`                  | object  | Yes      | `server_id` and `tool_name` (1–255 characters each), and `schema_fingerprint` (up to 128 characters) when the adapter knows it |
| `payload`               | string  | Yes      | The call's arguments as JSON text, up to 256 KiB of UTF-8 |
| `protocol_era`          | string  | Yes      | `era_b` for MCP 2026-07-28 and later, `era_a` for earlier revisions |
| `idempotency_key`       | string  | Yes      | Your key for this call, 1–200 characters. A retry with the same key and the same request gets the same response |
| `principal`             | object  | No       | The caller, for rule targeting: `user_id` and `company_id` (up to 255 characters each) and `roles` (up to 64, up to 128 characters each) |
| `claimed_metadata`      | object  | No       | What the server says about the tool, for example `readOnlyHint`. Compared with the tool registry and never used to decide: a disagreement is reported in `coverage.claimed_metadata_contradictions`. Up to 16 KiB as JSON, nested at most 8 levels |
| `client_correlation_id` | string  | No       | Your id for this call, up to 128 characters, kept with its log entry |
| `grant_present`         | boolean | No       | Whether the call carries a confirmation grant. Default: `false` |
| `deadline_budget_ms`    | integer | No       | How long CollieAi may spend on this call, 0–86,400,000. When it runs out, the response says so in `coverage.budget_exhausted` |
| `resume_handle`         | string  | No       | The `resume_handle` of the previous round, when this call continues an operation |
| `header_params`         | object  | No       | `era_b` only: the call's `Mcp-Param-*` header values by parameter name — up to 64, names and values together up to 16 KiB. Each must name a parameter of `payload` and agree with its value |

```bash
curl -X POST https://app.collieai.io/v1/mcp/evaluate_pre \
  -H "Authorization: Bearer clai_xxx" \
  -H "Content-Type: application/json" \
  -d '{
    "tool": {"server_id": "payments", "tool_name": "create_transfer"},
    "payload": "{\"iban\": \"DE89370400440532013000\", \"amount\": 120}",
    "protocol_era": "era_b",
    "idempotency_key": "call-7f3a-pre-1",
    "principal": {"user_id": "u-1842", "roles": ["support"]}
  }'
```

### Response — 200 OK

```json
{
  "contract_version": 1,
  "operation_id": "mcpop_5c1e8a2f9b3d4e6f8a0b2c4d6e8f0a1b",
  "evaluation_id": "mcpev_0d2f4b6a8c1e3a5c7e9b1d3f5a7c9e2b",
  "round": 1,
  "state": "pre_evaluated",
  "final_outcome": "allowed",
  "would_block": true,
  "findings": [
    {
      "rule_id": "3f6c2a1e-8b4d-4e7a-9c5f-1d2e3f4a5b6c",
      "rule_name": "Account numbers in tool arguments",
      "rule_type": "regex",
      "decision": "block",
      "monitoring": true,
      "would_decide": "block"
    }
  ],
  "replacement_payload": null,
  "decision": "allow",
  "coverage": {
    "detectors_evaluated": 1,
    "detectors_failed": 0,
    "detectors_timed_out": 0,
    "detectors_skipped": 0,
    "fail_opens": 0,
    "fail_closes": 0,
    "pin_miss": false,
    "tool_known": false,
    "tool_trusted": false,
    "tool_lifecycle": null,
    "registry_drift": false,
    "registry_degraded": false,
    "claimed_metadata_contradictions": [],
    "dictionary_drift": false,
    "budget_exhausted": false,
    "store_degraded": false,
    "policy_pin_degraded": false,
    "rules_selected": 1,
    "ineligible_rules": [],
    "misconfigured_gate_rules": [],
    "detector_status_available": true,
    "forced_monitor": true
  },
  "tool_access": null,
  "detector_observations": [],
  "evaluated_payload_digest": "mcpc1:346efba8f2a953a86141c0ebd49203ef2af919a10a01d79a1916647c4a828698",
  "client_message": null,
  "terminal_code": null,
  "evaluation_handle": "mh1.mcpop_5c1e8a2f9b3d4e6f8a0b2c4d6e8f0a1b.post.1.Qm9vZ2xlR2F0ZXdheU5vbmNl.6b1f0c9e2a7d4b3e8f5a1c0d9e2b7a4f",
  "resume_handle": null,
  "mrtr_resume_mode": null
}
```

| Field                      | Description |
| -------------------------- | ----------- |
| `final_outcome`            | `allowed` — in Monitor, always |
| `would_block`              | Whether a rule would have blocked the call |
| `findings`                 | The rules that fired, each with the decision it would have taken (`would_decide`) |
| `decision`                 | `allow`, `block` or `mask`, derived from `final_outcome` — in Monitor, `allow` |
| `coverage`                 | What the check covered: rules selected, detectors run and failed, the tool's registry state, `budget_exhausted`, `forced_monitor` |
| `tool_access`              | The verdict of a `tool_access` rule on this call, or `null` |
| `evaluated_payload_digest` | `mcpc1:` and the SHA-256 of the arguments' canonical JSON. Compare it with your own before forwarding the call |
| `evaluation_handle`        | Present it in this round's `evaluate_post` |
| `state`, `round`           | Where the operation is: `pre_evaluated`, `confirmation_required` or `completed`, and its round |

`replacement_payload`, `client_message` and `terminal_code` are `null` in Monitor.

***

## POST /v1/mcp/evaluate_post

Check the server's answer before it goes back to the agent.

**URL:** `https://app.collieai.io/v1/mcp/evaluate_post`

### Request body

`tool`, `protocol_era`, `idempotency_key`, `principal`, `claimed_metadata`, `client_correlation_id`,
`grant_present` and `deadline_budget_ms` as in `evaluate_pre`, with the same limits; `tool`, `principal` and
`protocol_era` must be those the operation started with. And:

| Field                    | Type    | Required | Description |
| ------------------------ | ------- | -------- | ----------- |
| `evaluation_handle`      | string  | Yes      | The `evaluation_handle` of this round's `evaluate_pre` |
| `response_class`         | string  | Yes      | What the server answered: `result`, `confirmation_demand`, `input_required`, `pre_dispatch_rejection`, `protocol_error`, `transport_failure` or `aborted` |
| `payload`                | string  | Depends  | The server's answer as JSON text, up to 256 KiB of UTF-8. Absent for `transport_failure` and `aborted`, and for a `result` too large for the adapter to hold |
| `payload_omitted_reason` | string  | Depends  | Why `payload` is absent: `transport_failure` or `aborted` (the same as `response_class`), or `post_buffer_oversize` |
| `upstream`               | object  | Yes      | `upstream_attempted` and `upstream_response_received` (booleans), and `side_effect_state`: `not_executed`, `executed`, `unknown` or `not_applicable` |
| `request_state_present`  | boolean | No       | `era_b`: whether the server's `input_required` carried `requestState` |

The response has the fields of the pre's. After `confirmation_demand` or `input_required` it carries a
`resume_handle` and `state: confirmation_required`, with one exception: on `era_b`, an `input_required` without
`requestState` ends the operation where the deployment cannot match the retried call to it (`mrtr_resume_mode:
unsupported`, the default, which the response names). After any other answer the operation is `completed`. A
handle the gateway could not store is left out of the response, and `coverage.store_degraded` is `true`.

***

## Limits

| What                                         | Limit |
| -------------------------------------------- | ----- |
| The request body                             | 2 MiB. A larger body is refused with `413` before it is read |
| `payload`                                    | 256 KiB of UTF-8 |
| Each field                                   | As in the request tables above |

The body is UTF-8 JSON. A deployment can change the payload limit; the body limit is then six times the payload
limit plus 512 KiB, so an allowed payload fits however your JSON encoder escapes it.

## Errors

Errors have the shape `{"error": {"message": "...", "type": "...", "code": ...}}`.

| Status | `code`                  | When |
| ------ | ----------------------- | ---- |
| `400`  | `mcp_handle_invalid`    | A handle CollieAi did not issue, or one issued for the other call |
| `401`  | —                       | Not authenticated |
| `403`  | `project_inactive`      | The key's project is turned off |
| `404`  | —                       | The gateway is off on this deployment |
| `409`  | `mcp_handle_conflict`   | The handle was already used |
| `409`  | `mcp_idempotency_conflict` | The same `idempotency_key` with a different request, or while the first request with it is still in progress |
| `409`  | `mcp_operation_identity_conflict` | `tool`, `principal` or `protocol_era` differ from the operation's |
| `409`  | `mcp_operation_state_conflict`, `mcp_round_cap_exceeded`, `mcp_record_version_unreadable` | The operation does not accept this call: not in a state for it, too many rounds, or a record this deployment cannot read |
| `413`  | `mcp_admission_refused` | The body or `payload` is over its limit. Nothing was checked or stored; send it smaller |
| `422`  | `422`                   | The body is not UTF-8 JSON, or a field is missing, has the wrong type or is over its limit (`type`: `validation_error`). The message names the field — up to 20 fields; past that, it gives their number |
| `422`  | `mcp_payload_rejected`  | `payload` has no canonical JSON form: not JSON, a duplicate key, nested deeper than 64 levels, or an `Mcp-Param-*` value whose parameter it lacks or whose value differs |
| `429`  | `429`                   | The project's rate limit (`type`: `rate_limit_exceeded`); retry after `Retry-After` |
