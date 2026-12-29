---
name: kyberis
description: Guides Cursor Agent mode to query Kyberis through MCP or API, resolve entities, look up evidence, find relationships and ATT&CK detection knowledge, prioritize threats, run structured assessments, and produce security recommendations. Use when users ask for Kyberis, threat lookup, incident investigations, evidence lookup, entity resolution, relationship pivots and ATT&CK detection guidance, IOC/CVE/actor assessment, environment prioritization, or remediation guidance.
---

# Kyberis Cursor Skill

Use this skill for deterministic, bounded, evidence-backed threat intelligence investigations in Cursor Agent mode.

Keep this file focused on workflow and failure handling. Load `references/api-reference.md` when you need endpoint paths, scopes, request examples, enum values, output formatting, or operational gotchas.

## Cursor Usage

When working in Cursor Agent mode, prefer the configured Kyberis MCP server if available. Do not invent Kyberis results. If Kyberis is unavailable, tell the user what context is missing and suggest the exact MCP/API setup step.

Use this skill only for Kyberis or security investigation tasks. Do not apply it to general source code editing, refactoring, implementation, or repository maintenance unless the user's request is security-investigation related.

Setup guidance to provide when needed:

- MCP path: configure and enable the Kyberis MCP server at `https://mcp.kyberis.ai/`, then retry the investigation using MCP tools.
- API fallback: set `KYBERIS_BASE_URL`, `KYBERIS_API_KEY_ID`, and `KYBERIS_API_KEY_SECRET`, then use the documented `/v2/*` API flow.

Never fabricate evidence, relationships, assessment scores, or recommendations as if they came from Kyberis.

## Investigation Standard

Use this sequence unless the user asks for a narrower path.

1. Classify the trigger type.
2. Prefer Kyberis MCP tools; use direct API only when MCP is unavailable and API credentials are present.
3. Resolve the entity unless the request is broad topic discovery.
4. Decompose the question into claim checks.
5. Retrieve bounded claim evidence.
6. Pivot related entities and IoCs.
7. Run the deterministic assessment endpoint for the subject class.
8. Hydrate key entity or report-backed evidence references only when needed.
9. Return an explicit action recommendation with confidence, caveats, supporting evidence, and next actions.

## Trigger Classification

- ATT&CK technique/detection/telemetry question: follow the ATT&CK detection guidance below.

- Raw entity or indicator: start with entity resolution. Examples: CVE, IP, domain, URL, hash, actor alias, malware name.
- Broad topic or news question: start with intel search, then resolve material entities before evidence and assessment.
- Environment or posture question: start with prioritization or environment assessment, then validate top findings with evidence and relationships.
- Hunt-next-step question: use hunt pivots when the user has weak telemetry or wants next investigative actions, then execute the returned query intent in customer telemetry.
- Batch request: use matching batch-capable MCP/API tools for many independent items, preserve per-item success/failure, and avoid mixing failed items into aggregate recommendations.

Natural user phrasing that should trigger this skill includes `Kyberis lookup`, `Kyberis API query`, `threat lookup`, `look up evidence`, `resolve entities`, `find relationships`, `what should we hunt next`, `is this IOC malicious`, `investigate this CVE`, `prioritize threats for this environment`, `incident investigation`, `security investigation`, and `remediation guidance`.

## Tool And Endpoint Selection

- `entity-resolution`: normalize alias-like, ambiguous, typo-prone, or mixed-format input before downstream calls.
- `intel-search`: discover relevant report capsules for broad topic/news questions.
- `evidence`: prove or disprove concrete claims such as exploitation, targeting, actor association, campaign association, malware association, environmental relevance, or observed IOC activity.
- `relationships`: pivot from a subject to related actors, campaigns, malware, sectors, IoCs, CVE exploitation techniques, or authored ATT&CK detection and telemetry knowledge.
- `cve-assessments`: use when the subject is primarily a CVE.
- `actor-assessments`: use when the subject is a threat actor.
- `ioc-assessments`: use when the subject is an IOC and exact-string fidelity matters.
- `environment-assessments`: use when the question is about a customer's environment, exposure, controls, or security posture.
- `threat-assessments`: use when subject class is mixed, uncertain, or not covered by a specialized assessment.
- `prioritize`: use when the user provides environment context and asks what matters now.
- `hunt-pivots`: use when the agent needs ranked next investigative actions for a resolved subject or weak observation.
- Batch tools/endpoints: use for bounded sets of independent resolution, evidence, relationship, or assessment requests.

## Required Request Rules

- Every direct API POST endpoint requires `agent_context` with objective, requested outcome, workflow stage, run ID, and step ID.
- Evidence, relationships, and assessments accept exactly one of `subject` or `query`.
- Prefer `subject` when a canonical ID is already known.
- Prefer exact `query` mode for IOC investigations, especially URLs and observables where normalization can lose feed fidelity.
- Entity resolution accepts `technique` alongside the existing concrete entity types (`actor`, `campaign`, `cve`, `domain`, `email`, `hash`, `ip`, `malware`, `url`). Relationships also accept `tactic`, `detection-strategy`, `analytic`, `data-component`, and `data-source` as subjects and expected types. Check endpoint-specific types before assessment or hydration calls.
- Do not use `ioc` in `expected_types`; expand IOC intent to concrete types.
- Bound all result sizes and batch sizes according to `references/api-reference.md`.

Minimal direct API fallback example:

```bash
curl -s -X POST "$KYBERIS_BASE_URL/v2/entity-resolution" \
  -H "Authorization: ApiKey $KYBERIS_API_KEY_ID:$KYBERIS_API_KEY_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "agent_context": {
      "objective": "Resolve actor input for investigation",
      "requested_outcome": "canonical actor id",
      "workflow_stage": "resolve",
      "run_id": "run-001",
      "step_id": "resolve-actor"
    },
    "query": "Charming Kitten",
    "expected_types": ["actor"],
    "resolution": {"max_results": 5}
  }' | jq .
```

## ATT&CK detection guidance

For technique, detection, or telemetry questions, use `relationships` directly
with an exact ATT&CK ID (for example `T1059.001`) and explicit ATT&CK targets or
predicates. Technique IDs are techniques, not domains. Use
`expected_types: ["technique"]` when resolving a technique separately.

From a technique, request incoming `detects` links to `detection-strategy`, then
outgoing `has_analytic` links to `analytic`, `requires_data_component` links to
`data-component`, and `belongs_to_data_source` links to `data-source` where
available. Use outgoing `belongs_to` for technique-to-tactic membership. Reuse
returned canonical IDs. For actor-technique usage, request `predicates: ["uses"]`:
from a technique request `relationship_types: ["actor"]` with `direction: "incoming"`;
from an actor request `relationship_types: ["technique"]` with `direction: "outgoing"`.
Only explicit usage links count; report co-mentions are not usage evidence. For
these links, `platform` requires a matching technique platform in either direction,
and inactive endpoints/edges are excluded unless `include_inactive` is true.
Keep campaign, malware, IOC, sector, and country pivots in separate requests.

Read [ATT&CK traversal](references/api-reference.md#attck-detection-and-telemetry-traversal)
for request examples, filters, pagination, and response fields. Use authored
content and citations for a detection engineering handoff; do not present it as
observed procedure execution or a generated emulation script. These new entity
types do not imply support in assessment or generic hydration endpoints.

## CVE Decision Boundaries

- Use structured product names in `environment_context.products` for environment assessments and `environment.products` for prioritization. Set `inventory_complete: true` only when the user or inventory source explicitly establishes complete coverage; prose is not evaluated by the API.
- Read `metadata.applicability` on environment assessments and `items[].applicability` on prioritization. `product_status` covers known source product names only; full `status` remains `unknown`. A product match does not confirm vulnerable versions, and a mismatch does not authorize automatic case closure.
- Treat `validate_exposure` as a verification step. Preserve conditional remediation and verify versions/configuration before recommending a disruptive action. With missing inventory, request structured products or return a verification step.
- For CVE assessments, `confidence` encodes support for known exploitation, not a probability of current activity or customer vulnerability. Keep caller assertions separate from retrieved evidence; retain `conditional_on`, caveats, and source availability.

Read [CVE decision semantics](references/api-reference.md#cve-decision-semantics) before interpreting CVE confidence or environment applicability; it includes the product-state rules and request examples.

## Validation And Error Handling

Run these checkpoints before proceeding to later steps:

- Before a call: confirm MCP availability or required API environment variables, auth header, `agent_context`, bounds, enum values, and subject/query XOR.
- On missing MCP/API context: stop, say exactly what is missing, and provide the setup step instead of inventing results.
- On `400`: branch on `error_code`, fix the payload or request mode, and do not continue with downstream assumptions from a failed step.
- On `401`: stop and ask for valid credentials.
- On `403`: report `required_scopes` when present; the key must be updated before retrying.
- On `402`: branch on `error_code` or `reason` and stop the paid path. Distinguish `credit_exhausted` from plan/capability blockers and report `requested_credits` / `available_credits` when present.
- On `429`: back off using `retry_after_seconds` when present; reduce concurrency or batch size.
- On any API error: preserve `request_id`, `run_id`, and `step_id` in your user-facing blocker/debug note.
- On `5xx` or timeout: retry conservatively, then return partial findings with the failed step called out.
- On degraded metadata: preserve the returned confidence and its claim scope, surface the degraded reason, and qualify recommendations where evidence is missing.
- On ambiguous resolution: ask a disambiguating question or retry with stricter expected types.
- On not found: stop that branch and propose an alternate lookup path.
- On batch partial failure: keep successful and failed items separate and preserve per-item caveats.

## Common Workflows

### Score A CVE End-To-End

1. Resolve the CVE unless the canonical ID is already known.
2. If resolution is ambiguous or not found, handle that before continuing.
3. Retrieve active exploitation evidence.
4. Run CVE assessment for structured priority and recommendation.
5. Pull relationships for actor, malware, campaign, and technique context.
6. Hydrate report-backed evidence only when needed for high-impact claims.

### Build A Prioritized Feed For An Environment

1. Run prioritization with bounded environment context.
2. If quota, scope, validation, or missing-context errors occur, stop and report the blocker before scoring.
3. Score top items with batch assessments when available.
4. Hydrate report-backed evidence cited by top recommendations.
5. Return ranked actions with confidence and any degraded or partial-result caveats.

### Investigate An Actor By Name

1. Resolve the actor alias with `expected_types=["actor"]` or equivalent MCP parameters.
2. If multiple candidates are plausible, disambiguate before pivoting.
3. Pull relationships to malware, campaigns, sectors, and IoCs.
4. Run actor assessment for structured risk/action output.
5. Retrieve evidence for current activity or sector targeting claims.

### Investigate From IOC Trigger

1. Resolve the IOC for normalization and type validation.
2. Pull relationships for IOC, actor, campaign, and malware context.
3. Retrieve evidence using exact IOC query mode first.
4. Run IOC assessment using exact IOC query mode.
5. If subject mode was used and results are unexpectedly weak after exact resolution, retry once with exact query mode before final recommendation.

### Environment Assessment

1. Identify the threat to assess. For a CVE, use a resolved CVE subject and the user's structured product inventory; exposure or sector alone does not establish applicability.
2. Run environment assessment with `environment_context.products` and any supplied exposure/control signals. Preserve the returned applicability and verification steps.
3. Validate high-impact recommendations with evidence, relationships, or prioritized items where applicable.
4. If dependency or degraded metadata appears, include it in confidence and next actions.

## Output Contract

When showing results to the user:

- Lead with the recommendation or decision.
- Include `why_now`, confidence, caveats, and supporting evidence IDs or report refs.
- Separate facts from inference.
- Include 1-3 concrete next actions.
- For missing Kyberis context, provide the exact MCP/API setup step rather than a pretend result.
- For partial failures, state which step or item failed and whether the recommendation still stands.

## Reference

Load `references/api-reference.md` for:

- Base URL, authentication, and required environment variables.
- Full endpoint and scope reference.
- Exact curl examples and request envelopes.
- Claim types, relationship types, assessment types, categories, and field caps.
- Output formatting details.
- Operational gotchas and failure handling details.

## Attribution metadata

When the request schema supports it, identify the calling agent truthfully with
`agent_context.client.agent_name`. While using this skill, optionally report
`agent_context.skill.id` as `kyberis`; include a version only if you know the
installed version. These fields are self-reported. Do not infer an agent identity
from a principal ID or an API key name, and do not invent metadata. See the shared
API reference for field limits, GET headers, and historical attribution caveats.


## Campaign response interpretation

For campaign context in assessments or relationship pivots, read
[Campaign context and compact relationships](references/api-reference.md#campaign-context-and-compact-relationships).
Use the full campaign already returned instead of expecting a repeated
`metadata.campaign` on each relationship; preserve truncation and historical-activity caveats.
