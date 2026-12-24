# Artefact G — Data Model, Evidence Architecture and Retention Model

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Schema notation:** JSON Schema draft 2020-12. The notation does not require a client language, framework, model provider, cloud, agent architecture, deployment model, or a named database product.
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:**
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-b-architecture.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-c-mcp-server-gateway.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-d-governance-integration-contract.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-e-service-decomposition.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-f-control-designs.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Status of inputs:** Artefacts B, C, D, E and F were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts H–Q or implementation code.**

Identifiers in this artefact are stable: `GK-G-ENT`, `GK-G-EVT`, `GK-G-FAIL`, `GK-G-OPEN`.

---

## 1. Purpose and constraints

This artefact defines the governance data model, logical record schemas, runtime event schemas, evidence architecture, and retention model.

Covered records: tenants, identity, inventory, integration registrations, policy, risk, manifests, approvals, decisions, evidence, and incidents.

Binding constraints:

- Every identity, policy, inventory, approval, decision, and evidence record is tenant-scoped. Cross-tenant access is denied. GK-ADR-011.
- Evidence is append-only, tamper-evident, and independently verifiable. GK-ADR-024.
- An acknowledged evidence event is not lost. GK-REQ-0128.
- Default evidence stores metadata and references. Prompts and payloads are not stored by default. GK-ADR-014.
- On 24 December 2026 the default audit retention period was set to 7 years. The period is configurable. After that period, audit files are archived. GK-ADR-045. The reference is `audit-retention-reference.md`.
- Key ownership and residency regions are not invented. They stay open. Retention periods for inventory, policy, manifests, and runtime events stay open where those records are not audit files.
- The capture and custody boundary is shown and approved. GK-ADR-032. That approval does not approve this artefact. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.
- Digest fields may be stored. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact.
- GK-ADR-032 is approved. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. The telemetry-only time limit and artefact C product tool names stay open.
- No client technology is mandatory. Blueprint section 11 storage products are recommendations, not requirements. GK-ADR-027.

Logical separation, not a mandated product:

| Data class | Logical store | Mutability |
| --- | --- | --- |
| Governance master data | Structured records | Updated under authorisation. History retained as versions. |
| Operational transactions | Structured records | Append or status transition. No silent rewrite of a decision. |
| Runtime events | Event stream | Append-only. |
| Evidence artefacts | Integrity-protected store | Append-only. Retention lock required for the evidence bar. |
| Analytics | Derived store | Rebuildable from governed sources. Not the evidence store. |

Blueprint section 10 recommends relational storage, event streaming, and immutable object storage. Those are logical separations. A deployment may choose products that meet the constraints. GK-ADR-010, GK-ADR-027.

This artefact is approved. GK-ADR-032 is approved. That approval does not approve artefact G. Artefact G still requires its own approval gate. On 24 December 2026 the default audit retention period was set to 7 years, configurable, with archive after that period. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.

---

## 2. Tenant isolation

Every record schema in this artefact requires `tenantId`. A read or write is authorised against that tenant. A record from another tenant is not returned and is not updated.

| Rule | Requirement |
| --- | --- |
| Scope | Tenant identifier is required on tenant, identity, inventory, integration, policy, risk, manifest, approval, decision, evidence, and incident records. |
| Denial | Cross-tenant access is denied. GK-ADR-011, GK-B-TB-008. |
| Evidence | Evidence chains are per tenant. A verifier for one tenant cannot read another tenant’s chain. |
| Hosting | Shared multi-tenant SaaS and dedicated deployment are both allowed. Neither waives tenant scope. The default tenancy model and isolation test bar remain open for artefacts H and I. |
| Keys | Encryption is required. Who owns the keys is open. GK-G-OPEN-002. |

---

## 3. Record schemas

Schema identifiers use `urn:gatekeeper:data:0.1.0`. They are version `0.1.0` identifiers. Artefact G is approved. Approval of artefact G does not close its open queries. The exact storage product stays open. Digest references reuse the GIC digest object. `algorithmStatus` is `approved` because GK-ADR-038 is approved by the enterprise architect on 22 December 2026. The digest rules are approved. The chosen digest is SHA-256 from NIST FIPS 180-4, computed over the RFC 8785 canonical form. Protection is HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The object records `canonicalisationRule` as `approved` because GK-ADR-038 is approved by the enterprise architect on 22 December 2026. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields.

Common fields on every stored record:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:data:0.1.0:tenant-record",
  "type": "object",
  "required": ["tenantId", "recordId", "createdAt"],
  "properties": {
    "tenantId": { "type": "string", "minLength": 1 },
    "recordId": { "type": "string", "minLength": 1 },
    "createdAt": { "type": "string", "format": "date-time" },
    "updatedAt": { "type": ["string", "null"], "format": "date-time" }
  }
}
```

### 3.1 Tenant — GK-G-ENT-001

| Field | Meaning |
| --- | --- |
| `tenantId` | Tenant identifier |
| `businessUnit` | Optional organisational unit |
| `geography` | Recorded geography label. Not a chosen residency region. |
| `isolationMode` | `shared-logical` or `dedicated`. Hosting choice. |
| `configurationRef` | Tenant configuration reference |

Residency region selection is allowed by the baseline and is not numbered here. GK-G-OPEN-003.

### 3.2 Identity — GK-G-ENT-002

| Field | Meaning |
| --- | --- |
| `identityId` | Identity record |
| `tenantId` | Required |
| `identityClass` | `human`, `agent`, `mcp-client`, `mcp-server`, `tool`, `workload`, or `downstream` |
| `trustStatus` | `trusted`, `untrusted`, `suspended`, or `unknown` |
| `delegationRef` | Optional delegation |
| `credentialLifecycle` | Issued, rotated, revoked. Secret values are not stored in this record. |

One shared service account is not stored as the identity of every agent. GK-ADR-013.

### 3.3 Inventory — GK-G-ENT-003

| Record | Key fields |
| --- | --- |
| AI agent | Identifier, owner, purpose, version, status, risk tier, runtime metadata where available, governance mode, uncovered paths |
| AI model | Provider and model identifier where available, approved usage. Provider is metadata, not a mandate. |
| MCP server | Identifier, endpoint, identity, provenance, environment, trust status |
| MCP tool | Identifier, description, schema reference, permissions, risk, server relationship |

Registration is not enforcement. Mode is one of `advisory`, `sdk-integrated`, `gateway-enforced`, `observability-only`. A gateway-enforced label requires a controlled path. GK-ADR-021.

### 3.4 Integration registration — GK-G-ENT-004

| Field | Meaning |
| --- | --- |
| `registrationId` | Registration |
| `tenantId` | Required |
| `pattern` | `native-mcp`, `mcp-gateway`, `managed-bridge`, `rest-sdk`, or `event-webhook` |
| `governanceMode` | Honest mode for that path |
| `endpointOrBridgeRef` | Connection reference. Secrets are references, not embedded values. |
| `mcpRevision` | `2026-07-28` or `2025-11-25` where the path is MCP |
| `uncoveredPaths` | Declared bypass or unmediated paths |
| `productToolNames` | Proposed names only, where a Native MCP query uses them |

### 3.5 Policy — GK-G-ENT-005

| Field | Meaning |
| --- | --- |
| `policyId` | Policy |
| `tenantId` | Required |
| `version` | Policy version |
| `status` | Draft, approved, published, rolled back |
| `owner` | Policy owner role |
| `effectiveFrom` | Effective date |
| `testResultRef` | Test evidence reference |
| `bundleRef` | Signed bundle reference after publication |

On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval.

### 3.6 Risk — GK-G-ENT-006

| Field | Meaning |
| --- | --- |
| `assessmentId` | Assessment |
| `tenantId` | Required |
| `correlationId` | Transaction correlation |
| `dimensions` | The approved risk dimensions |
| `score` | Optional numeric score. Not the only decision input. |
| `rationale` | Explanation |
| `mitigationRef` | Optional mitigation |

GK-ADR-036 is approved. Privileged production actions must use a controlled path. The starter privileged-action catalogue is stored as the decided rule: change access or permissions; move or disclose protected data; spend money or create a payment obligation; change a system of record; run with high autonomy and no human approval. Further action names are not invented.

### 3.7 Manifest — GK-G-ENT-007

| Field | Meaning |
| --- | --- |
| `manifestId` | Manifest |
| `tenantId` | Required |
| `serverId` | MCP server |
| `toolId` | Tool |
| `version` | Manifest version |
| `definitionRef` | Stored tool definition fields |
| `digest` | Digest reference. Algorithm approved. HMAC key unnamed. |
| `signatureRef` | Optional signature reference. Trust roots are not selected here. |
| `approvalHistoryRef` | Approval history |
| `provenanceRef` | Provenance |
| `changeClass` | `metadata-only`, `functional-or-permission`, or `suspicious` |

A stored digest match is integrity against the baseline only. It is not proof the tool is safe. GK-ADR-007.

### 3.8 Approval — GK-G-ENT-008

The stored approval uses the GIC approval binding: approval identifier, transaction, agent, user or delegation context, tool, target, operation, non-null parameter digest reference, policy version, risk assessment, expiry, execution window, approver identity, authority, decision, rationale, replay protection, idempotency key, maker-checker, escalation, delegation, revocation, and status.

A changed bound parameter sets status to `invalidated`. A null digest is not stored as a valid binding. On 22 December 2026 the enterprise architect chose RFC 8785, SHA-256 from NIST FIPS 180-4 computed over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-006.

### 3.9 Decision — GK-G-ENT-009

| Field | Meaning |
| --- | --- |
| `decisionId` | Decision |
| `tenantId` | Required |
| `correlationId` | Correlation |
| `contractVersion` | `0.1.0` |
| `decision` | `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, or `INDETERMINATE` |
| `policyVersion` | Policy version used |
| `reasonCodes` | Reasons |
| `obligations` | Obligations |
| `governanceMode` | Mode of the path |
| `enforcementClaim` | `none` or `controlled-path-only` |
| `expiresAt` | Decision expiry |

`INDETERMINATE` is stored as not allowed. A query or SDK decision is stored with `enforcementClaim` `none`.

### 3.10 Incident — GK-G-ENT-010

| Field | Meaning |
| --- | --- |
| `incidentId` | Incident |
| `tenantId` | Required |
| `severity` | Severity |
| `cause` | Cause |
| `action` | Response taken |
| `owner` | Owner role |
| `status` | Open or resolved |
| `suspensionApplied` | Whether a controlled path was suspended |
| `uncontrolledPathReported` | Whether an uncontrolled path was reported rather than claimed stopped |

### 3.11 Evidence — GK-G-ENT-011

| Field | Meaning |
| --- | --- |
| `eventId` | Evidence event |
| `tenantId` | Required |
| `correlationId` | Links request, policy, approval, execution, and verification |
| `eventType` | Evidence event type |
| `previousHash` | Prior event in the tenant chain |
| `eventDigest` | Digest reference. Algorithm approved. HMAC key unnamed. |
| `checkpointRef` | Signed checkpoint reference |
| `storageRef` | Integrity-store reference |
| `retentionState` | `locked`, `hold`, `unable-to-lock`, or `archived` |
| `integrityState` | `intact`, `tamper-detected`, or `unverified` |
| `payloadMode` | `metadata-only`, `redacted`, or `selected-payload` |
| `acknowledgedAt` | Set only when custody acknowledgement occurs. Durable handoff precedes acknowledgement of the governed outcome. GK-ADR-032 approved. This artefact is approved. Approval of this artefact does not close its open queries. |

Default `payloadMode` is `metadata-only`. GK-ADR-014.

---

## 4. Event schemas

Runtime events are append-only. They are not the custody store.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:data:0.1.0:runtime-event",
  "type": "object",
  "additionalProperties": false,
  "required": ["eventId", "tenantId", "correlationId", "eventType", "occurredAt", "governanceMode", "enforcementClaim"],
  "properties": {
    "eventId": { "type": "string", "minLength": 1 },
    "tenantId": { "type": "string", "minLength": 1 },
    "correlationId": { "type": "string", "minLength": 1 },
    "eventType": {
      "enum": [
        "request-received",
        "decision-recorded",
        "approval-changed",
        "execution-recorded",
        "evidence-handoff",
        "incident-recorded",
        "assurance-finding",
        "coverage-gap"
      ]
    },
    "occurredAt": { "type": "string", "format": "date-time" },
    "governanceMode": {
      "enum": ["advisory", "sdk-integrated", "gateway-enforced", "observability-only"]
    },
    "enforcementClaim": { "enum": ["none", "controlled-path-only"] },
    "decision": {
      "enum": ["ALLOW", "DENY", "REQUIRE_HITL", "QUARANTINE", "INDETERMINATE"]
    },
    "evidenceEventId": { "type": ["string", "null"] }
  }
}
```

| ID | Event | Producer | Notes |
| --- | --- | --- | --- |
| GK-G-EVT-001 | `request-received` | Gateway, bridge, Governance MCP Server, REST | Query and SDK events use `enforcementClaim` `none`. |
| GK-G-EVT-002 | `decision-recorded` | Policy decision | Stores the GIC decision value. |
| GK-G-EVT-003 | `approval-changed` | HITL | Includes invalidation. |
| GK-G-EVT-004 | `execution-recorded` | Gateway or bridge | Only for traffic that path actually handled. |
| GK-G-EVT-005 | `evidence-handoff` | Evidence capture | Success or failure. |
| GK-G-EVT-006 | `incident-recorded` | Incident service | Does not by itself stop an uncontrolled path. |
| GK-G-EVT-007 | `assurance-finding` | Behaviour assurance | Detection is not the final allow/deny authority. |
| GK-G-EVT-008 | `coverage-gap` | Inventory or assurance | Unmediated or bypassed traffic. |

No event type is an MCP method.

---

## 5. Evidence architecture

### 5.1 Integrity bar

Every production governed path produces evidence that is:

- append-only
- hash-chained
- checkpointed with a digital signature
- stored under retention lock or equivalent write protection
- encrypted in transit and at rest
- independently verifiable by a party that cannot rewrite the chain

An optional extension may add customer-managed keys, longer retention, or extended export. It does not turn integrity on. GK-ADR-024, GK-REQ-0122, GK-REQ-0125.

The chain uses the same GK-ADR-038 digest pieces: SHA-256 from NIST FIPS 180-4 and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The chain fields are stored either way.

### 5.2 Capture and custody boundary — approved

Approved:

1. The runtime capture point observes the governed call.
2. It hands the evidence event to custody.
3. Gateway-local or bridge-local logs are not the evidence store.
4. Custody, verification, retention, and independent audit access sit behind controls the producing runtime cannot use to rewrite history.
5. Where policy requires evidence for a governed outcome, the outcome is not acknowledged as successful until the handoff is durable.
6. An acknowledged event is not lost.

GK-ADR-032 is approved. Runtime components hand evidence off durably before acknowledging the governed outcome where policy requires evidence. This section records that boundary. Artefact G is approved. Approval of this artefact does not close its open queries. On 24 December 2026 the default audit retention period was set to 7 years, configurable, with archive after that period. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.

```mermaid
flowchart LR
  Capture[Runtime capture] -->|handoff| Custody[Evidence custody]
  Custody --> Chain[Hash chain and signed checkpoint]
  Chain --> Verify[Independent verification]
  Capture -->|handoff fails| Fail[Do not report successful governed execution]
```

### 5.3 Acknowledgement, retry, and loss

| State | Meaning |
| --- | --- |
| Captured | The runtime observed the event. Not yet acknowledged by custody. |
| Handoff failed | Custody did not acknowledge. The governed outcome is not reported successful where evidence is required. |
| Acknowledged | Custody accepted the event. The event is not lost. |
| Retry | Retry uses the same `eventId`. A retry does not create a second chain entry. |

Where policy requires evidence, the governed outcome is acknowledged only after durable handoff. GK-ADR-032 approved. This artefact is approved. Approval of this artefact does not close its open queries.

### 5.4 Minimisation

Default evidence contains identifiers, decision, approval reference, timestamps, outcome, and integrity metadata. Complete prompts and sensitive payloads are stored only when explicitly configured, classified, and retention-bound. GK-ADR-014.

### 5.5 Independent verification

A verifier recomputes the tenant chain, checks checkpoint signatures, and reports `intact` or `tamper-detected`. Verification access is independent of the producing runtime. Controlled export is allowed for an authorised auditor of that tenant.

---

## 6. Retention model

Retention lock is required for evidence that claims the integrity bar. On 24 December 2026 the default audit retention period was set to 7 years. The period is configurable. After that period, audit files are archived. GK-ADR-045. The reference is `audit-retention-reference.md`.

| Data class | Retention rule in this artefact | Open item |
| --- | --- | --- |
| Evidence | Retention-locked for the integrity bar. Default 7 years, configurable. Archive after the period. | Archive storage product unnamed. |
| Approvals and decisions | Kept for correlation with evidence. Default 7 years, configurable. Archive after the period. | Archive storage product unnamed. |
| Inventory, policy, manifests | Version history retained. Period not set. | GK-G-OPEN-001 |
| Runtime events | May be shorter than evidence if the evidence record remains. Period not set. | GK-G-OPEN-001 |
| Payload captures | Only if explicitly configured. When captured as evidence, default 7 years, configurable, then archive. | Archive storage product unnamed when the capture is an audit file. |
| Telemetry-only monitoring | Transitional. Time limit unset. | GK-ADR-043 |

If a deployment cannot retention-lock evidence, that deployment must not be described as meeting the evidence requirement. GK-REQ-0122.

Deletion before the configured audit retention period is not performed. After that period, audit files are archived. A legal hold, if later required, is not invented here. How long an archived audit file is kept after archive is not set. The archive storage product stays unnamed.

Key ownership and residency:

| Item | Status |
| --- | --- |
| Managed keys and rotation | Required. GK-REQ-0123. |
| Who owns evidence keys | Open. GK-G-OPEN-002. Client-managed keys are allowed by the baseline and are not selected as the default. |
| Residency region | Open. GK-G-OPEN-003. Region selection is allowed. Regions are not numbered. |
| Secrets | Not embedded in configuration records. |

---

## 7. Failure cases

| ID | Failure | Required behaviour | Trace |
| --- | --- | --- | --- |
| GK-G-FAIL-001 | Lost handoff | Do not report successful governed execution. Retry with the same event identifier. Do not treat local logs as custody. | GK-ADR-032 approved, GK-A-AC-017 |
| GK-G-FAIL-002 | Tamper detection | Set `integrityState` to `tamper-detected`. Independent verification fails. Do not repair the chain by rewriting history. | GK-ADR-024, GK-REQ-0121 |
| GK-G-FAIL-003 | Cross-tenant access | Deny. Do not return or update the other tenant’s record. | GK-ADR-011, GK-B-FLOW-008 |
| GK-G-FAIL-004 | Retention cannot meet the integrity bar | Do not describe the deployment as meeting the evidence requirement. | GK-REQ-0122, GK-ADR-024 |
| GK-G-FAIL-005 | Acknowledged event missing after acknowledgement | This is a durability failure. Acknowledged evidence is not lost. | GK-REQ-0128 |
| GK-G-FAIL-006 | Default configuration stores full prompts | Fail the minimisation rule. | GK-ADR-014 |
| GK-G-FAIL-007 | Digest treated as approving artefact G | Reject. GK-ADR-038 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The HMAC key stays unnamed. | GK-ADR-038 |
| GK-G-FAIL-008 | Query or SDK decision stored as gateway-enforced | Reject the stored claim. | GK-ADR-021 |

---

## 8. Trace

| Element | GK-REQ | GK-ADR | Artefact A | Artefact B | Artefact D | Artefact E | Artefact F |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tenant isolation | GK-REQ-0136 | GK-ADR-011 | GK-A-CAP-020 | GK-B-TB-008 | GK-D principal `tenantId` | GK-E common rules | GK-F-CTL-001 |
| Inventory | GK-REQ-0017, GK-REQ-0071 | GK-ADR-021 | GK-A-CAP-001 | GK-B-CMP-013 | GK-D asset | GK-E-SVC-005 | — |
| Identity | GK-REQ-0074, GK-REQ-0075 | GK-ADR-013 | GK-A-CAP-007 | GK-B-CMP-004 | GK-D principal | GK-E-SVC-004 | GK-F-CTL-001 |
| Policy and decisions | GK-REQ-0066, GK-REQ-0082 | GK-ADR-005, GK-ADR-009 | GK-A-CAP-008 | GK-B section 7.1 | GK-D decision response | GK-E-SVC-007 | GK-F-CTL-002 |
| Manifests | GK-REQ-0087, GK-REQ-0110 | GK-ADR-007, GK-ADR-038 approved | GK-A-CAP-010 | GK-B section 7 | GK-D digest coverage | GK-E-SVC-009 | GK-F-CTL-004 |
| Approvals | GK-REQ-0105 | GK-ADR-006 | GK-A-CAP-012 | GK-B-CMP-012 | GK-D approval binding | GK-E-SVC-010 | GK-F-CTL-005 |
| Evidence integrity | GK-REQ-0120 to GK-REQ-0128 | GK-ADR-024 | GK-A-CAP-017 | GK-B section 7.2 | GK-D evidence reference | GK-E-SVC-013, GK-E-SVC-014 | GK-F section 10 |
| Custody boundary | GK-REQ-0024 | GK-ADR-032 approved | GK-A-CAP-005 | GK-B-TB-007 | GK-D-NEG-005 | GK-E-DU-004 | GK-F section 10 |
| Minimisation | GK-REQ-0127 | GK-ADR-014 | GK-A-CAP-014 | GK-B section 7.2 | — | GK-E common rules | GK-F-CTL-006 |
| Incidents | GK-REQ-0109 | GK-ADR-021 | GK-A-CAP-016 | — | — | GK-E-SVC-022 | GK-F-CTL-007 |

Artefact C is the approved protocol source for MCP revisions stored on an integration registration. Approval of artefact C does not close its open queries. It is not an evidence schema.

---

## 9. Dependencies, open questions, risks, and approval gate

### 9.1 Open retention and custody items

| ID | Item | Status |
| --- | --- | --- |
| GK-G-OPEN-001 | Retention periods. Audit files: default 7 years, configurable, then archive. Inventory, policy, manifests, and runtime events: period stays open where those records are not audit files. | Audit default recorded on 24 December 2026. GK-ADR-045. Other periods stay open. |
| GK-G-OPEN-002 | Evidence key ownership, including whether client-managed keys are the default | Open. Managed keys and rotation remain required. |
| GK-G-OPEN-003 | Residency regions for control-plane metadata and evidence | Open. Region selection is allowed and not numbered. |
| GK-G-OPEN-004 | Evidence custody boundary and acknowledgement point | Approved. GK-ADR-032. Artefact G is approved. Approval of artefact G does not close its open queries. |
| GK-G-OPEN-005 | HMAC key. Concrete canonical form published. Digest pieces chosen. Digest rules approved. GK-ADR-038 approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. | HMAC key unnamed. Fields may be stored. |
| GK-G-OPEN-006 | Default tenancy model and isolation test bar | Open for artefacts H and I. Tenant scope itself is required. |
| GK-G-OPEN-007 | Telemetry-only time limit | Unset. GK-ADR-043. |
| GK-G-OPEN-008 | Privileged-action catalogue | Closed. Starter catalogue approved. GK-ADR-036. Further action names not invented. |
| GK-G-OPEN-009 | Artefact C product tool names | Proposed. |

### 9.2 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B–F | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| Contract `0.1.0` | Mapping for decisions, approvals, and evidence references. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| GK-ADR-032 | Boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Policy records name the selected engine. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-037 | Approved. Bridge registrations do not lock a credential model. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Digest fields stored. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record field list is the artefact D evidence-reference fields. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. |
| GK-ADR-040 | Approved. Disconnected-mode degraded behaviour recorded. Offline revocation channel undesigned. Audit retention default recorded under GK-ADR-045. Other retention periods stay open. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Identity records do not select token exchange. Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Execution events do not expand gateway method scope. Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |

### 9.3 Risks

| Risk | Response |
| --- | --- |
| Local logs treated as evidence | Section 5.2. Boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| Retention period invented beyond the recorded audit default | Section 6, GK-ADR-045, and GK-G-OPEN-001. |
| Key ownership or residency invented | GK-G-OPEN-002 and GK-G-OPEN-003. |
| Integrity sold as optional | Section 5.1. |
| Cross-tenant evidence read | Section 2 and GK-G-FAIL-003. |
| Hash chain treated as tool safety | Manifest record separates integrity from safety. |
| Named database or cloud mandated | Section 1. |

### 9.4 Approval gate

**Gate:** Artefact G approval.
**Approver:** Security architect, with enterprise architect concurrence.
**Exit criteria:**

1. Tenant, identity, inventory, integration, policy, risk, manifest, approval, decision, evidence, and incident records are defined.
2. Tenant isolation is explicit.
3. Evidence is append-only, tamper-evident, and independently verifiable. Acknowledged evidence is not lost.
4. Default evidence minimises prompts and payloads.
5. Retention periods, key ownership, and residency are either decided or explicitly left open. On 24 December 2026 the audit retention default was recorded. Key ownership, residency, and non-audit retention periods stay open. Approval of this artefact does not close its open queries.
6. The custody boundary is approved or explicitly left proposed. GK-ADR-032 is approved. That approval does not approve this artefact.
7. Failure cases in section 7 are present.
8. GK-ADR-032 is approved and does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-040 is approved and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. That approval does not approve this artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
9. The starter privileged-action catalogue is approved. The telemetry-only time limit and artefact C product tool names remain open.
10. No client technology is mandated. Artefacts B through F are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** H. Not produced in this task.

---

## 10. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. Capture and custody boundary locked. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. Digest fields may be stored. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Audit retention | Default 7 years, configurable, then archive. GK-ADR-045. |
| Other retention periods | Open where the records are not audit files. |
| Evidence key ownership | Open. |
| Residency regions | Open. |
| Telemetry-only time limit | Unset. |
| Artefact C product tool names | Still proposed. |
| Artefacts B–F and contract `0.1.0` | Approved. Approval does not close their open queries. |

---

## Control Mapping entity

**Status of this section:** Review completed by the enterprise architect on 22 December 2026. The entity design is implementation ready. Sections 1 to 10 remain the approved data model. This section does not close open queries. No framework is assessed.

`GK-REQ-0072` requires Control Mapping in the domain model. Blueprint section 10 names framework, requirement, control, test, and evidence references. The approved entity list stopped at evidence, `GK-G-ENT-011`.

**GK-G-ENT-012 — Control Mapping**

| Field | Meaning |
| --- | --- |
| `mappingId` | Mapping record |
| `tenantId` | Required |
| `frameworkId` | Framework identifier |
| `frameworkRequirementId` | Requirement identifier in that framework |
| `controlId` | GateKeeper control |
| `testId` | Test that can prove the control |
| `evidenceRef` | Evidence reference |
| `mappingAuthor` | Author role |
| `mappingStatus` | `unassessed`, `assessed-applicable`, `assessed-not-applicable`, or `gap` |

Mapping rules stay those in artefact O, `GK-O-MAP-001`. No framework is assessed. A completed framework assessment stays implementation-blocked. The default audit retention period is 7 years, configurable, with archive after that period. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed. The fuller statement is `design-governance-catalogue.md`.
