# Kyberis API Reference

Load this reference when you need exact endpoint contracts, curl examples, enum values, output formatting rules, or detailed operational gotchas while using a Kyberis agent skill.

## Error Handling And Validation Checkpoints

Use these before continuing to later workflow steps:

- Branch on `error_code` first, then `reason`, then HTTP status. Preserve `request_id`, `run_id`, and `step_id` in blocker/debug notes.
- `400` validation error: stop the current step, fix the payload shape, check `agent_context`, confirm subject/query XOR, bounds, enum values, and required environment fields, then retry once.
- `401` auth error: stop and ask for valid API credentials; do not retry with the same key material.
- `403` scope error: stop and report `required_scopes`; the API key must be reissued or updated before the endpoint can be called.
- `402` PLG/quota/credit error: stop the paid path and inspect `error_code` or `reason`. Distinguish `credit_exhausted` from plan/capability blockers and report `requested_credits` / `available_credits` when present.
- `429` rate limit: back off using `retry_after_seconds` when present; do not issue tight retries or expand batch size.
- `batch_limit_exceeded`: reduce batch size to the reported plan limit before retrying.
- `5xx` or network timeout: retry conservatively within `KYBERIS_MAX_RETRIES`; if still failing, return partial findings and the failed step.
- Dependency/degraded response metadata: surface `degraded` or `degraded_reasons`, preserve returned confidence and its claim scope, and qualify recommendations affected by missing evidence.
- Batch partial failure: keep per-item results separate, report failed item IDs/queries, and continue only when remaining successful items are sufficient for the user objective.

## Base URL and Authentication

Base URL: `$KYBERIS_BASE_URL` (for example: `https://api.kyberis.ai`)

Auth header (every API endpoint call):

```bash
Authorization: ApiKey YOUR_KEY_ID:YOUR_SECRET
```

Required environment variables:

```bash
export KYBERIS_BASE_URL=https://api.kyberis.ai
export KYBERIS_API_KEY_ID=<key_id>
export KYBERIS_API_KEY_SECRET=<key_secret>
```

Optional:

```bash
export KYBERIS_TIMEOUT_SECONDS=20
export KYBERIS_MAX_RETRIES=2
```

Do not read API credentials from local files. If required env vars are missing,
ask the user to provide them.

## Required envelope: agent_context

Every agent endpoint (evidence, resolution, assessments, relationships,
prioritize, hunt pivots, and batches) requires an `agent_context` block on the request
body. Minimum fields:

```bash
# agent_context envelope (required on every agent endpoint)
# objective:         human-readable goal (8-280 chars)
# requested_outcome: what you want back (3-280 chars)
# workflow_stage:    resolve, evidence, relationships, assessment, hunt, hydrate, batch, finalize, or other
# run_id:           stable id for this run (4-64 chars)
# step_id:          id for this step (1-64 chars)
```

Optional fields: `parent_step_id`, `priority`, `constraints` (latency budget,
min resolution confidence, max results, strict mode), `tags`, `client`
(agent name/version/framework), and `skill` (self-reported ID/version). For batch endpoints, top-level `agent_context`
is required and is propagated to items when per-item context is omitted.

### Optional attribution metadata

Use `agent_context.client.agent_name` for a truthful calling-agent name. When you
are executing an installed skill and its request schema supports the field, send
`agent_context.skill.id` for that skill (for this skill, `kyberis`). Include
`skill.version` only when you know the installed version. Do not invent names,
versions, verified identities, or detection outcomes. Omit unknown optional fields.
Skill ID length is 1–128 characters; version length is 1–64. Values are trimmed,
control characters are rejected, and the skill object accepts only `id` and `version`.

GET entity/evidence hydration uses `X-Agent-Client` and `X-Agent-Skill` JSON headers
for these optional objects, alongside the required `X-Agent-*` context headers.
These labels do not grant access or declare transport.

`GET /v2/attribution/flow` (`read:intel`) reports feed contributions separately from
unique recorded API responses. It is optional diagnostics, not a required step in
an investigation. `agent_key_type: "api_key"` identifies a historical credential
fallback; `agent_key` is the immutable key ID and optional `api_key_name` is its
current display name. Optional `api_key_revoked` is true if that key row is missing,
false if it exists, and null for other identities. A missing name alone does not
prove revocation. Duplicate names do not imply the same key, and a shared key
does not identify one agent. A principal fallback is not an agent identity. Missing
transport/skill metadata remains unknown. Never interpret these counts as confirmed
detections or complete activity coverage. Do not require newer additive response
fields when consuming older deployments.

## Endpoint Reference

### Service Health

- `GET /v2/health` - scope `read:health`, use this through the public base URL

### API Keys (user-managed via OIDC Bearer, not ApiKey)

- `GET /v2/api-keys` - list keys
- `POST /v2/api-keys` - create key
- `PATCH /v2/api-keys/{key_id}` - update scopes
- `DELETE /v2/api-keys/{key_id}` - delete key

These are not callable with an ApiKey header. Skip them in agent flows.

### Evidence

- `POST /v2/evidence` - scope `read:evidence`, claim-based evidence retrieval
- `GET /v2/evidence/{evidence_id}` - scope `read:evidence`, hydrate evidence id (primarily report-backed ids like `report--...`)
- `POST /v2/evidence/batch` - scopes `read:evidence` + `batch:evidence`, up to 50 items

### Entity Resolution

- `POST /v2/entity-resolution` - scope `read:resolution`, normalize and disambiguate
- `GET /v2/entities/{canonical_id}` - scope `read:resolution`, query params: `include_aliases`, `include_metadata`
- `POST /v2/entity-resolution/batch` - scopes `read:resolution` + `batch:resolution`, up to 50 items

### Prioritize

- `POST /v2/prioritize` - scope `read:prioritize`, environment-aware ranking

### Hunt Pivots

- `POST /v2/hunt-pivots` - scope `read:hunt_pivots`, ranked subject-led or observation-led hunt recommendations, 8 credits

### Structured Assessments

- `POST /v2/threat-assessments` - scope `read:assessments`
- `POST /v2/cve-assessments` - scope `read:assessments`
- `POST /v2/actor-assessments` - scope `read:assessments`
- `POST /v2/environment-assessments` - scope `read:assessments`, requires `environment_context`
- `POST /v2/ioc-assessments` - scope `read:assessments`
- `POST /v2/assessments/batch` - scopes `read:assessments` + `batch:assessments`, discriminated by `assessment_type`

### Relationships

- `POST /v2/relationships` - scope `read:relationships`, bounded relationship retrieval
- `POST /v2/relationships/batch` - scopes `read:relationships` + `batch:relationships`, up to 50 items

## Endpoint Decision Matrix (When and Why)

- `POST /v2/entity-resolution`
  - When: input is alias-like, ambiguous, typo-prone, or mixed format.
  - Why: canonical IDs reduce downstream ambiguity and false pivots.

- `POST /v2/intel-search`
  - When: user asks broad topic/news question without precise entity.
  - Why: discover relevant report capsules before choosing investigation subjects.

- `POST /v2/evidence`
  - When: you must prove/disprove a concrete proposition.
  - Why: claim-level evidence prevents hand-wavy conclusions.

- `POST /v2/relationships`
  - When: you need actor/campaign/malware/sector/ioc/technique pivots from a subject.
  - Why: relationships explain impact pathways and support action planning.
  - Pagination: treat `next_cursor` as opaque. Send it back unchanged with
    the same request inputs to continue the same ranked snapshot; do not parse
    or synthesize relationship cursors. Relationship snapshots contain up to
    500 ranked results; stability is not guaranteed beyond five 100-result pages.

- `POST /v2/cve-assessments`
  - When: subject is primarily a CVE.
  - Why: deterministic CVE scoring + recommendation is more specific than generic assessment.

- `POST /v2/actor-assessments` / `POST /v2/ioc-assessments`
  - When: subject is actor or IOC and you need deterministic risk/action output.
  - Why: subject-specific scoring logic is preferable to generic synthesis.

- `POST /v2/threat-assessments`
  - When: subject class is mixed/uncertain.
  - Why: fallback deterministic assessment path when specialized endpoint is not clear.

- `POST /v2/prioritize`
  - When: user provides environment context and asks what matters now.
  - Why: ranked queue for action, then deep-dive top items with evidence + relationships.

- `POST /v2/hunt-pivots`
  - When: an agent needs ranked next investigative actions for a resolved subject or weak observation.
  - Why: returns vendor-neutral hunt questions, query intent, rationale, confidence, required telemetry fields, and caveats. Use `relationships` instead for graph-neighbor lookup only.

## Subject vs Query mode

Evidence, assessment, and relationship endpoints accept exactly one of:

- `subject`: an object with `entity_type`, `canonical_id`, and optional `canonical_name`. Preferred when you already have a canonical id.
- `query`: free-text string (max 1024 chars). The service will resolve it first.

Sending both, or neither, returns 400.

IOC fidelity rule:

- For IOC investigations (especially URL IoCs), prefer exact `query` mode for `POST /v2/evidence` and `POST /v2/ioc-assessments`.
- If you use `subject` mode for IOC evidence/assessment, include `subject.canonical_name` and preserve the exact IOC string.
- If subject-mode IOC results look unexpectedly weak (for example `no_evidence` or `ioc_lookup_status=no_match`) after exact resolution, retry once in exact `query` mode before final recommendation.

Entity resolution accepts `actor`, `campaign`, `cve`, `domain`, `email`,
`hash`, `ip`, `malware`, `technique`, and `url` in `expected_types`.
Relationships additionally accept `tactic`, `detection-strategy`, `analytic`,
`data-component`, and `data-source` as subjects and expected types. These
relationship-specific types are not inputs to assessment or generic hydration
endpoints. Use the endpoint-specific contract rather than a global type list.

## CVE Decision Semantics

Apply these rules to CVE subjects on assessment routes, including batch. For
environment relevance, also inspect CVE items returned by `/v2/prioritize`.

### Separate evidence from caller premises and urgency

- `metadata.caller_assertions` records supplied threat claims, verification status,
  supporting references, and whether each claim affected the decision.
  `metadata.conditional_on` names unverified input paths. Do not fill
  `context.known_exploited`, `intel_confidence`, `campaign_status`, or `affected_cpes`
  with assumptions to obtain a stronger verdict. Caller evidence references are
  labeled `provenance: caller_asserted`; repeating a claim does not corroborate it.
- For CVE assessments with `confidence_basis: cve_known_exploitation_support_v1`,
  `0.90` / `high` encodes retrieved KEV support for known exploitation; `0.15` /
  `insufficient` encodes unknown support. These are legacy bands, not calibrated
  probabilities or confidence in action success. Inspect `metadata.evidence_support`.
  Absence from KEV does not establish safety, and KEV does not prove current activity.
- CVSS affects severity/risk; report publication dates establish neither current
  activity nor campaign momentum. Exposure and conditional premises may raise
  urgency without raising evidence support. Keep priority distinct from certainty;
  a `today` result can mean urgent verification rather than an unconditional patch.
- Do not apply those CVE assessment confidence bands to prioritize's separate
  `confidence_score` or to IOC/actor assessments.

### Structured inventory and product relevance

Supply product names in `environment_context.products` for environment assessments
(up to 100 names, each up to 200 characters), or `environment.products` for
prioritization. `inventory_complete` is a strict boolean and defaults to false.
Set it true only when coverage of the entire assessed environment is explicitly
established by the caller or inventory source. A short example list is not a
complete inventory. The API does not interpret prose `environment` or accept CVE
scan-findings input; `context.affected_cpes` is a threat assertion, not inventory.

Read `metadata.applicability` on environment assessments and `items[].applicability`
on prioritization. The same name rules produce:

| `product_status` | Meaning within `known_source_product_names` | Action |
| --- | --- | --- |
| `affected` | At least one supported alias or unambiguous name matches. | Verify vulnerable versions/configuration; preserve conditional remediation. |
| `unaffected` | All compared names are known distinct and inventory is declared complete. | Monitor and verify inventory/source coverage before excluding the CVE. |
| `unknown` | Missing/ambiguous names, missing source data, or no match with partial inventory. | Obtain/verify inventory and resolve applicability. |

`Windows` and `Microsoft Windows` are supported aliases; arbitrary abbreviations,
unqualified ambiguous names, or unspecified version/edition labels can remain
unknown. Do not convert a string mismatch into a non-applicability conclusion.

Full `applicability.status` stays `unknown`, with
`basis: version_and_configuration_not_evaluated` and
`source_product_metadata_complete: false`. Neither product-level `affected` nor
`unaffected` proves vulnerable-asset applicability or exhaustive advisory coverage.
If applicability metadata is absent (for example, an older API deployment), treat
it as unassessed rather than inventing an affected/unaffected result.

Environment assessment `priority.basis` explains verification urgency or conditional
product exclusion; `metadata.applicability.threat_priority` retains the urgency
before inventory adjustment. `environment_text_evaluated: false` makes the prose
limit explicit. A complete inventory with known distinct products caps environment
rank at `0.2` / `monitor`. KEV plus relevant exposure retains urgent verification
and immediate remediation advice **if applicability is confirmed**.

Prioritize CVE items use `recommended_action_type: validate_exposure`, or `monitor`
for conditional product exclusion. Preserve the qualification in the summary.
Its ranking formula differs from assessment; equivalent product evidence does not
require equal ranking scores. Preserve caveats and conditions even in brief output
or when `max_evidence_refs: 0` suppresses top-level references.

## Calling Conventions

Use `Bash` with `curl` (preferred) or `WebFetch` for these. Always pipe
through `jq` if available for readable output.

### Health check

```bash
curl -s "$KYBERIS_BASE_URL/v2/health" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" | jq .
```

### Claim evidence (subject mode)

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/evidence" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {
      "objective": "Confirm active exploitation of CVE-2024-3400",
      "requested_outcome": "evidence list",
      "workflow_stage": "evidence",
      "run_id": "run-001",
      "step_id": "step-1"
    },
    "subject": {"entity_type": "cve", "canonical_id": "cve--2024-3400"},
    "claim_type": "active_exploitation",
    "max_results": 10
  }' | jq .
```

claim_type values: `active_exploitation`, `sector_targeting`,
`actor_association`, `campaign_association`, `malware_association`,
`relevance_to_environment`, `observed_in_the_wild`.

### Claim evidence (query mode with cursor)

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/evidence" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Sector targeting evidence for Volt Typhoon",
                      "requested_outcome": "evidence", "workflow_stage": "evidence",
                      "run_id": "run-002", "step_id": "step-1"},
    "query": "Volt Typhoon",
    "expected_types": ["actor"],
    "claim_type": "sector_targeting",
    "context": {"sector": "energy"},
    "max_results": 25
  }' | jq .
```

### Hydrate an evidence id

Use this primarily for report-backed evidence ids (for example `report--<uuid>`). Identifier-style ids like `ip--...` may return synthetic hydration with no underlying report payload.

GET hydration endpoints require agent context via headers, not body.

```bash
curl -s "$KYBERIS_BASE_URL/v2/evidence/dcso:tie:abc123" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "X-Agent-Objective: Hydrate evidence for display" \
  -H "X-Agent-Requested-Outcome: evidence detail" \
  -H "X-Agent-Workflow-Stage: hydrate" \
  -H "X-Agent-Run-ID: run-001" \
  -H "X-Agent-Step-ID: step-hydrate" | jq .
```

### Entity resolution

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/entity-resolution" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Resolve APT name", "requested_outcome": "canonical id",
                      "workflow_stage": "resolve", "run_id": "run-003", "step_id": "step-1"},
    "query": "Charming Kitten",
    "expected_types": ["actor"],
    "resolution": {"max_results": 5, "include_aliases": true, "include_metadata": true}
  }' | jq .
```

### Hydrate canonical entity

```bash
curl -s "$KYBERIS_BASE_URL/v2/entities/actor--apt35?include_aliases=true&include_metadata=true" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "X-Agent-Objective: Hydrate canonical entity for downstream use" \
  -H "X-Agent-Requested-Outcome: entity detail with aliases" \
  -H "X-Agent-Workflow-Stage: hydrate" \
  -H "X-Agent-Run-ID: run-003" \
  -H "X-Agent-Step-ID: step-hydrate" | jq .
```

### Prioritize

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/prioritize" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Daily prioritized feed for ACME",
                      "requested_outcome": "ranked items", "workflow_stage": "other",
                      "run_id": "run-004", "step_id": "step-1"},
    "environment": {
      "products": ["Microsoft Exchange", "Palo Alto PAN-OS"],
      "inventory_complete": false,
      "vendors": ["Microsoft", "Palo Alto Networks"],
      "industry": "financial_services",
      "geography": ["US"],
      "external_exposure": ["vpn", "email"]
    },
    "expected_categories": ["vulnerability", "campaign", "actor_activity"],
    "time_window_days": 14,
    "max_items": 25
  }' | jq .
```

The `environment` object requires at least one context field.

expected_categories values: `vulnerability`, `campaign`, `actor_activity`,
`malware_activity`, `ioc_cluster`, `technique_cluster`, `identity_abuse`,
`vendor_risk_cluster`.

### Hunt pivots

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/hunt-pivots" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Recommend pivots for rare outbound egress",
                      "requested_outcome": "ranked hunt actions",
                      "workflow_stage": "hunt",
                      "run_id": "run-004", "step_id": "step-hunt-1"},
    "subject": null,
    "observed": {
      "iocs": [{"type": "ip", "value": "203.0.113.10",
                "role": "egress_destination", "resolution_status": "unresolved"}],
      "anomaly_summary": "Unusual outbound HTTPS from a production server to a rare external IP",
      "telemetry_context": {"source_asset_role": "production_server",
                            "protocol": "https", "direction": "egress"}
    },
    "environment_context": {"sector": "technology", "internet_exposure": "high"},
    "options": {"max_pivots": 10, "include_attack_chains": true}
  }' | jq .
```

Use `hunt-pivots` for ranked investigative actions. Use `relationships` when
you only need related entities for a resolved subject.

### Threat / CVE / Actor / IOC assessments

Same shape, different path. CVE example:

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/cve-assessments" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Score CVE-2024-3400 for ACME",
                      "requested_outcome": "priority + rationale",
                      "workflow_stage": "assessment",
                      "run_id": "run-005", "step_id": "step-1"},
    "subject": {"entity_type": "cve", "canonical_id": "cve--2024-3400"}
  }' | jq .
```

Swap path for `threat-assessments`, `actor-assessments`, `ioc-assessments`.
Same request envelope.

### Environment assessment

Requires a resolvable threat subject/query and `environment_context` with at least
one signal field. The subject is the threat, not the organization name. For a
CVE applicability question, supply structured product inventory:

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/environment-assessments" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Assess CVE-2024-3400 against supplied inventory",
                      "requested_outcome": "priority", "workflow_stage": "assessment",
                      "run_id": "run-006", "step_id": "step-1"},
    "subject": {"entity_type": "cve", "canonical_id": "cve--2024-3400"},
    "environment_context": {
      "products": ["Palo Alto PAN-OS"],
      "inventory_complete": false,
      "sector": "financial_services",
      "regions": ["US"],
      "internet_exposure": "high",
      "control_maturity": "moderate",
      "mfa_enforced": true,
      "patch_latency_days": 21
    }
  }' | jq .
```

internet_exposure and critical_asset_exposure values: `none`, `low`, `medium`, `high`.
control_maturity values: `weak`, `moderate`, `strong`.

### Relationships

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/relationships" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Find malware tied to APT35",
                      "requested_outcome": "related entities",
                      "workflow_stage": "relationships",
                      "run_id": "run-007", "step_id": "step-1"},
    "subject": {"entity_type": "actor", "canonical_id": "actor--apt35"},
    "relationship_types": ["malware", "campaign", "sector"],
    "max_results": 25
  }' | jq .
```

For CVE subjects, include `technique` when you need exploitation technique
context. The API resolves this through the vulnerability described by the CVE.

General relationship targets: `actor`, `campaign`, `malware`, `sector`, `country`,
`ioc`, `technique`. For ATT&CK traversal, use the types below.

### ATT&CK detection and telemetry traversal

Use `POST /v2/relationships` (scope `read:relationships`) or the corresponding
MCP tool for authored ATT&CK guidance. The batch endpoint accepts the same
per-item fields and also requires `batch:relationships`. Keep exactly one of
`query` or `subject`; include the usual `agent_context`.

`relationship_types` filters **target entity types**: `actor`, `tactic`, `technique`,
`detection-strategy`, `analytic`, `data-component`, `data-source`.
`predicates` filters the meaning of each directed link:

| Source → target | Predicate |
| --- | --- |
| Actor → technique | `uses` |
| Technique → tactic | `belongs_to` |
| Detection strategy → technique | `detects` |
| Detection strategy → analytic | `has_analytic` |
| Analytic → data component | `requires_data_component` |
| Data component → data source | `belongs_to_data_source` |

`direction` is relative to your subject: `incoming`, `outgoing`, or `both`
(default). For a technique's detection strategies, use **incoming** `detects`.
For a strategy's analytics, use **outgoing** `has_analytic`.

```bash
curl -sS -X POST "$KYBERIS_BASE_URL/v2/relationships" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {
      "objective": "Find ATT&CK detection guidance for PowerShell.",
      "requested_outcome": "Identify detection strategies and analytics.",
      "workflow_stage": "relationships",
      "run_id": "run-powershell-001",
      "step_id": "step-01"
    },
    "query": "T1059.001",
    "expected_types": ["technique"],
    "relationship_types": ["detection-strategy"],
    "predicates": ["detects"],
    "direction": "incoming",
    "max_results": 10
  }'
```

For the next step, replace `query` and `expected_types` with a `subject` using
one returned item's `canonical_id` and `target_entity_type` (as `entity_type`).
Set `relationship_types: ["analytic"]`, `predicates: ["has_analytic"]`, and
`direction: "outgoing"`; advance the agent-context step ID. Continue through
data components and sources using the table. Follow source links only when the
dataset supplies them.

Resolution in ATT&CK traversal accepts exact canonical IDs, STIX IDs, external
ATT&CK IDs (such as `T1059.001`, `DET0455`, `AN1252`, or `TA0002`), and exact names.
Use `expected_types` to disambiguate names. Do not construct canonical IDs; reuse
returned IDs unchanged. Explicit ATT&CK predicates or new target types select
this traversal. General relationship calls retain their existing defaults.
Campaign, malware, IOC, sector, and country targets cannot be mixed into
an ATT&CK traversal; make separate requests for those pivots.

For actor-technique usage, request `query: "T1098.003"`,
`expected_types: ["technique"]`, `relationship_types: ["actor"]`,
`predicates: ["uses"]`, and `direction: "incoming"` with the usual `agent_context`.
For the reverse pivot, reuse a returned actor canonical ID as the subject,
request `relationship_types: ["technique"]`, and use `direction: "outgoing"`.
The optional display name is not required when reusing canonical IDs.

Usage links come only from explicit ATT&CK edges, never report co-mentions.
`platform` requires a matching technique platform in either direction.
Revoked/deprecated actors, techniques, and usage edges are excluded unless
`include_inactive` is true. Keep `metadata.sources` and `metadata.source_refs`;
source and target canonical IDs always identify actor → technique.
`score: 1.0` is a relationship rank, not assessment confidence. `last_seen` is null:
catalog modification dates are not sightings. Empty results are not proof of no usage.
Usage items also appear in ordinary requests; pagination follows the request mode,
not the presence of `predicate: "uses"` in an item.

Filters and pagination:

- For detection/telemetry links, `platform` (for example `Windows`) excludes explicitly incompatible targets;
  targets without platform metadata remain eligible.
- `include_inactive` defaults to `false`, excluding links involving revoked or
  deprecated techniques, strategies, and analytics. Set it to `true` to include
  them with status. Legacy components/sources remain visible with lifecycle
  status so required telemetry references are not lost.
- `max_results` defaults to 10 and accepts 1–100. Return `next_cursor` unchanged
  as `cursor` with the same subject, filters, and context. ATT&CK cursors bind
  to the request and result snapshot; HTTP 400 for a stale cursor means restart
  without it. General traversal's ten-minute cursor expiry and 500-result
  snapshot rules do not apply here. Oversized catalogs return HTTP 503 instead
  of silently incomplete traversal.

Read `items[].metadata.entity` for descriptions, identifiers, platforms, status,
external references, version/timestamps, and available `log_source_references`,
`log_sources`, and `mutable_elements`. Response-level `metadata.subject_entity`
contains the subject's authored content. Item metadata also includes directed
`source_canonical_id`, `target_canonical_id`, and `source_refs`. Preserve
`metadata.warnings`, including missing references, in your conclusions.

These are authored technique-level links, not observed procedure execution.
The ATT&CK item `score` of `1.0` is not detection effectiveness or threat
probability, and `evidence_count` counts provenance references, not executions.
For a detection engineering handoff, cite the source guidance and separate your
own proposed emulation or detection steps. `no_relationships` means no matching
links in the available dataset; it does not mean a technique is undetectable.

### Batch envelopes

All batch endpoints share the same shape: top-level `agent_context`,
`items` (1-50 of the per-item request shape), optional `stop_on_error`.
Per-item `agent_context` is optional. Assessment batch items use a
discriminated union via `assessment_type`:

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/assessments/batch" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {"objective": "Bulk score CVEs and actors",
                      "requested_outcome": "scored", "workflow_stage": "batch",
                      "run_id": "run-008", "step_id": "step-1"},
    "items": [
      {
        "assessment_type": "cve_assessment",
        "payload": {
          "agent_context": {"objective": "score", "requested_outcome": "priority",
                            "workflow_stage": "assessment",
                            "run_id": "run-008", "step_id": "step-1a"},
          "subject": {"entity_type": "cve", "canonical_id": "cve--2024-3400"}
        }
      },
      {
        "assessment_type": "actor_assessment",
        "payload": {
          "agent_context": {"objective": "score", "requested_outcome": "priority",
                            "workflow_stage": "assessment",
                            "run_id": "run-008", "step_id": "step-1b"},
          "subject": {"entity_type": "actor", "canonical_id": "actor--apt35"}
        }
      }
    ],
    "stop_on_error": false
  }' | jq .
```

assessment_type discriminator values: `threat_assessment`, `cve_assessment`,
`actor_assessment`, `environment_assessment`, `ioc_assessment`.

## Output Formatting

When showing results to the user:

- Assessments: report priority and what the confidence supports, then rationale
  and conditional actions. For CVE environment decisions preserve applicability,
  caller premises, caveats, and any degradation; do not present the confidence
  band as certainty that the customer is vulnerable.
- Evidence responses: show `status`, `claim_type`, item count, then a
  short bullet list of items (title, stance, support_score, source).
  Surface `next_cursor` if pagination matters.
- Resolution: lead with status (resolved, ambiguous, not_found, or
  not_applicable), then canonical_id/canonical_name and the top
  candidates with their match scores.
- Relationships: group by relationship_type, show canonical_id,
  score, and evidence_count. Surface `next_cursor` when more pivots are
  available; relationship cursors are short-lived opaque snapshot tokens.
- Prioritize: show meta.ranked_count and meta.truncated, then bullets
  of top items with priority, priority_score, and
  recommended_action_summary.


## Gotchas

- Subject XOR query is enforced. Sending both is a 400.
- URL IOC normalization can hide exact-feed matches if the exact IOC string is not preserved. When in doubt, run IOC evidence/assessment with exact `query` mode.
- `GET /v2/evidence/{evidence_id}` and `GET /v2/entities/{canonical_id}` require agent context in headers (`X-Agent-*`), not request body.
- `GET /v2/evidence/{evidence_id}` for identifier-style ids (for example `ip--...`, `actor--...`) can return synthetic hydration. Prefer evidence hydration when reports are in play.
- agent_context is mandatory for request payloads on all agent endpoints.
  For batch endpoints, top-level `agent_context` is required; item-level
  contexts are optional because the API propagates the top-level context.
- API schema batch limits are 1-50 items, but account plans or MCP schemas may set smaller plan limits.
- Field caps: query max 1024 chars, cursor max 512 chars, relationships
  max_results max 100 over a 500-result snapshot, seen_signal_ids max 500
  entries each max 128 chars. A sixth 100-result relationship page is outside
  the stable snapshot guarantee.
- Credit precheck: a request needing more credits than the account has available
  is rejected before work runs with `error_code` or `reason` such as
  `credit_exhausted`. The balance may still be nonzero; compare
  `requested_credits` with `available_credits` before describing the blocker.
- Auth rate limiting: repeated bad keys return 429 with
  retry_after_seconds. Back off, do not retry tight.
- Scope errors: 403 with a scope name in the body means the API key was
  created without that scope. Re-issue with the right scopes via the api-keys
  endpoints or the dashboard.
- The api-keys endpoints take a Bearer OIDC token, not an ApiKey. They
  are out of scope for agent flows. Use the dashboard to mint keys.
- OpenAPI: if you need a machine-readable contract snapshot, ask for the generated Kyberis API OpenAPI artifact.


## Campaign context and compact relationships

Assessments return full campaign records once in
`metadata.campaign_context.campaigns`, with descriptions, references, activity
dates, lifecycle status, and bounded relationships. This applies to actor,
threat, environment, and attributed IOC assessments, including batch results.
Each nested relationship identifies its containing campaign through
`metadata.source_canonical_id`; do not expect a repeated `metadata.campaign`.

For MITRE campaign links, `metadata.source_canonical_id` identifies the campaign
and `metadata.target_canonical_id` identifies the linked actor, malware, or
technique regardless of traversal direction. `metadata.entity` contains the
traversal target: the full campaign for incoming campaign links, or the linked
entity for outgoing links. Preserve `metadata.relationship_predicate` and
`metadata.source_refs` when reporting evidence.

If you previously read `metadata.campaign`, use the containing assessment
campaign or incoming relationship's `metadata.entity`. If campaign subject
details are missing and needed, call entity resolution with the returned
canonical ID as `query`, `expected_types: ["campaign"]`, and
`resolution: {"include_metadata": true}`. Read the matching candidate's
`metadata`. Do not add a lookup when the current response already contains
the details needed to answer the question.

Campaign context is bounded to 10 campaigns and 50 relationships per campaign.
Check `campaign_context.truncated` and each campaign's
`relationships_truncated`; missing context does not prove no associations exist.
Preserve partial findings and use bounded relationship pivots only when needed.
Historical campaign associations and dates do not establish current activity:
`activity_status` remains `unknown`, and this context does not increase assessment
risk or confidence. Keep lifecycle status, references, caveats, and uncertainty.
