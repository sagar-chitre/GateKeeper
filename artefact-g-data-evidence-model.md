# Artefact G — Data Model, Evidence Architecture and Retention Model

**Product:** GateKeeper.AI
**Document status:** Draft for artefact G approval. Not an approved data or evidence design.
**Date:** 22 December 2026
**Schema notation:** JSON Schema draft 2020-12. The notation does not require a client language, framework, model provider, cloud, agent architecture, deployment model, or a named database product.
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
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

**Draft status of inputs:** Artefacts B, C, D, E and F remain drafts. This artefact uses them and does not treat them as approved.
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
- Retention periods, key ownership, and residency regions are not invented. They are recorded as open decisions.
- The recommended capture and custody boundary is shown and marked proposed. GK-ADR-032.
- Digest fields may be stored. The algorithm stays proposed. GK-ADR-038.
- GK-ADR-032, GK-ADR-035, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041 and GK-ADR-042 remain proposed.
- The enforcement threshold, the telemetry-only time limit, and artefact C product tool names stay open.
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

This draft may be reviewed. Artefact G is not approved while GK-ADR-032 remains proposed, because the custody boundary must be approved before artefact G is locked.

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

Schema identifiers use `urn:gatekeeper:data:0.1.0`. They are draft identifiers, not an approved contract version. Digest references reuse the draft GIC digest object and keep `algorithmStatus` and `canonicalisationRule` as `proposed`.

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

The policy engine product is not selected. GK-ADR-035.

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

The enforcement threshold is not stored as a decided rule. GK-ADR-036.

### 3.7 Manifest — GK-G-ENT-007

| Field | Meaning |
| --- | --- |
| `manifestId` | Manifest |
| `tenantId` | Required |
| `serverId` | MCP server |
| `toolId` | Tool |
| `version` | Manifest version |
| `definitionRef` | Stored tool definition fields |
| `digest` | Digest reference. Algorithm proposed. |
| `signatureRef` | Optional signature reference. Trust roots are not selected here. |
| `approvalHistoryRef` | Approval history |
| `provenanceRef` | Provenance |
| `changeClass` | `metadata-only`, `functional-or-permission`, or `suspicious` |

A stored digest match is integrity against the baseline only. It is not proof the tool is safe. GK-ADR-007.

### 3.8 Approval — GK-G-ENT-008

The stored approval uses the draft GIC approval binding: approval identifier, transaction, agent, user or delegation context, tool, target, operation, non-null parameter digest reference, policy version, risk assessment, expiry, execution window, approver identity, authority, decision, rationale, replay protection, idempotency key, maker-checker, escalation, delegation, revocation, and status.

A changed bound parameter sets status to `invalidated`. A null digest is not stored as a valid binding. The digest algorithm stays proposed. GK-ADR-006, GK-ADR-038.

### 3.9 Decision — GK-G-ENT-009

| Field | Meaning |
| --- | --- |
| `decisionId` | Decision |
| `tenantId` | Required |
| `correlationId` | Correlation |
| `contractVersion` | Draft `0.1.0` |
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
| `eventDigest` | Digest reference. Algorithm proposed. |
| `checkpointRef` | Signed checkpoint reference |
| `storageRef` | Integrity-store reference |
| `retentionState` | `locked`, `hold`, or `unable-to-lock` |
| `integrityState` | `intact`, `tamper-detected`, or `unverified` |
| `payloadMode` | `metadata-only`, `redacted`, or `selected-payload` |
| `acknowledgedAt` | Set only when custody acknowledgement occurs. The acknowledgement point is proposed. |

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

The digest algorithm used for the chain is not selected. GK-ADR-038. The chain fields are stored either way.

### 5.2 Recommended capture and custody boundary — proposed

Recommended, and not approved:

1. The runtime capture point observes the governed call.
2. It hands the evidence event to custody.
3. Gateway-local or bridge-local logs are not the evidence store.
4. Custody, verification, retention, and independent audit access sit behind controls the producing runtime cannot use to rewrite history.
5. Where policy requires evidence for a governed outcome, the outcome is not acknowledged as successful until the handoff is durable.
6. An acknowledged event is not lost.

GK-ADR-032 remains proposed. The exact acknowledgement point is not locked. This section is the recommended boundary for review. It is not an approved schema lock.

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

The moment that counts as acknowledgement stays proposed under GK-ADR-032.

### 5.4 Minimisation

Default evidence contains identifiers, decision, approval reference, timestamps, outcome, and integrity metadata. Complete prompts and sensitive payloads are stored only when explicitly configured, classified, and retention-bound. GK-ADR-014.

### 5.5 Independent verification

A verifier recomputes the tenant chain, checks checkpoint signatures, and reports `intact` or `tamper-detected`. Verification access is independent of the producing runtime. Controlled export is allowed for an authorised auditor of that tenant.

---

## 6. Retention model

Retention lock is required for evidence that claims the integrity bar. The duration of retention is not decided.

| Data class | Retention rule in this draft | Open item |
| --- | --- | --- |
| Evidence | Retention-locked for the integrity bar. Period not set. | GK-G-OPEN-001 |
| Approvals and decisions | Kept for correlation with evidence. Period not set. | GK-G-OPEN-001 |
| Inventory, policy, manifests | Version history retained. Period not set. | GK-G-OPEN-001 |
| Runtime events | May be shorter than evidence if the evidence record remains. Period not set. | GK-G-OPEN-001 |
| Payload captures | Only if explicitly configured. Period not set. | GK-G-OPEN-001 |
| Telemetry-only monitoring | Transitional. Time limit unset. | GK-ADR-043 |

If a deployment cannot retention-lock evidence, that deployment must not be described as meeting the evidence requirement. GK-REQ-0122.

Deletion before the approved retention period is not designed, because the period is open. A legal hold, if later required, is not invented here.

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
| GK-G-FAIL-001 | Lost handoff | Do not report successful governed execution. Retry with the same event identifier. Do not treat local logs as custody. | GK-ADR-032 proposed, GK-A-AC-017 |
| GK-G-FAIL-002 | Tamper detection | Set `integrityState` to `tamper-detected`. Independent verification fails. Do not repair the chain by rewriting history. | GK-ADR-024, GK-REQ-0121 |
| GK-G-FAIL-003 | Cross-tenant access | Deny. Do not return or update the other tenant’s record. | GK-ADR-011, GK-B-FLOW-008 |
| GK-G-FAIL-004 | Retention cannot meet the integrity bar | Do not describe the deployment as meeting the evidence requirement. | GK-REQ-0122, GK-ADR-024 |
| GK-G-FAIL-005 | Acknowledged event missing after acknowledgement | This is a durability failure. Acknowledged evidence is not lost. | GK-REQ-0128 |
| GK-G-FAIL-006 | Default configuration stores full prompts | Fail the minimisation rule. | GK-ADR-014 |
| GK-G-FAIL-007 | Digest algorithm treated as approved | Reject. Stored digest fields remain proposed. | GK-ADR-038 |
| GK-G-FAIL-008 | Query or SDK decision stored as gateway-enforced | Reject the stored claim. | GK-ADR-021 |

---

## 8. Trace

| Element | GK-REQ | GK-ADR | Artefact A | Artefact B | Artefact D | Artefact E | Artefact F |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tenant isolation | GK-REQ-0136 | GK-ADR-011 | GK-A-CAP-020 | GK-B-TB-008 | GK-D principal `tenantId` | GK-E common rules | GK-F-CTL-001 |
| Inventory | GK-REQ-0017, GK-REQ-0071 | GK-ADR-021 | GK-A-CAP-001 | GK-B-CMP-013 | GK-D asset | GK-E-SVC-005 | — |
| Identity | GK-REQ-0074, GK-REQ-0075 | GK-ADR-013 | GK-A-CAP-007 | GK-B-CMP-004 | GK-D principal | GK-E-SVC-004 | GK-F-CTL-001 |
| Policy and decisions | GK-REQ-0066, GK-REQ-0082 | GK-ADR-005, GK-ADR-009 | GK-A-CAP-008 | GK-B section 7.1 | GK-D decision response | GK-E-SVC-007 | GK-F-CTL-002 |
| Manifests | GK-REQ-0087, GK-REQ-0110 | GK-ADR-007, GK-ADR-038 proposed | GK-A-CAP-010 | GK-B section 7 | GK-D digest coverage | GK-E-SVC-009 | GK-F-CTL-004 |
| Approvals | GK-REQ-0105 | GK-ADR-006 | GK-A-CAP-012 | GK-B-CMP-012 | GK-D approval binding | GK-E-SVC-010 | GK-F-CTL-005 |
| Evidence integrity | GK-REQ-0120 to GK-REQ-0128 | GK-ADR-024 | GK-A-CAP-017 | GK-B section 7.2 | GK-D evidence reference | GK-E-SVC-013, GK-E-SVC-014 | GK-F section 10 |
| Custody boundary | GK-REQ-0024 | GK-ADR-032 proposed | GK-A-CAP-005 | GK-B-TB-007 | GK-D-NEG-005 | GK-E-DU-004 | GK-F section 10 |
| Minimisation | GK-REQ-0127 | GK-ADR-014 | GK-A-CAP-014 | GK-B section 7.2 | — | GK-E common rules | GK-F-CTL-006 |
| Incidents | GK-REQ-0109 | GK-ADR-021 | GK-A-CAP-016 | — | — | GK-E-SVC-022 | GK-F-CTL-007 |

Artefact C remains the draft protocol source for MCP revisions stored on an integration registration. It is not an evidence schema.

---

## 9. Dependencies, open questions, risks, and approval gate

### 9.1 Open retention and custody items

| ID | Item | Status |
| --- | --- | --- |
| GK-G-OPEN-001 | Retention periods for evidence, decisions, approvals, inventory, events, and payload captures | Open. Not invented. |
| GK-G-OPEN-002 | Evidence key ownership, including whether client-managed keys are the default | Open. Managed keys and rotation remain required. |
| GK-G-OPEN-003 | Residency regions for control-plane metadata and evidence | Open. Region selection is allowed and not numbered. |
| GK-G-OPEN-004 | Evidence custody boundary and acknowledgement point | Proposed. GK-ADR-032. |
| GK-G-OPEN-005 | Digest algorithm, canonical form, and chain digest protection | Proposed. GK-ADR-038. Fields may be stored. |
| GK-G-OPEN-006 | Default tenancy model and isolation test bar | Open for artefacts H and I. Tenant scope itself is required. |
| GK-G-OPEN-007 | Telemetry-only time limit | Unset. GK-ADR-043. |
| GK-G-OPEN-008 | Enforcement threshold | Open. GK-ADR-036. |
| GK-G-OPEN-009 | Artefact C product tool names | Proposed. |

### 9.2 Dependencies

| Dependency | Status |
| --- | --- |
| Draft artefacts B–F | Used. Not approved. |
| Contract `0.1.0` | Draft mapping for decisions, approvals, and evidence references. |
| GK-ADR-032 | Recommended boundary shown. Not locked. |
| GK-ADR-035 | Policy records do not name an engine. |
| GK-ADR-037 | Bridge registrations do not lock a credential model. |
| GK-ADR-038 | Digest fields stored. Algorithm proposed. |
| GK-ADR-040 | Disconnected retention behaviour not designed. |
| GK-ADR-041 | Identity records do not select token exchange. |
| GK-ADR-042 | Execution events do not expand gateway method scope. |

### 9.3 Risks

| Risk | Response |
| --- | --- |
| Local logs treated as evidence | Section 5.2. Boundary remains proposed. |
| Retention period invented | Section 6 and GK-G-OPEN-001. |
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
5. Retention periods, key ownership, and residency are either decided or explicitly left open. This draft leaves them open.
6. The custody boundary is approved or explicitly left proposed. This draft leaves GK-ADR-032 proposed.
7. Failure cases in section 7 are present.
8. GK-ADR-032, GK-ADR-035, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041 and GK-ADR-042 remain unlocked unless separately approved.
9. Enforcement threshold, telemetry-only time limit, and artefact C product tool names remain open.
10. No client technology is mandated. B through F are not treated as approved.

**Current state:** Draft. Gate not passed.

**Next artefact after this gate:** H. Not produced in this task.

---

## 10. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Proposed. Recommended capture and custody boundary shown, not approved. |
| GK-ADR-035 | Proposed. |
| GK-ADR-036 | Proposed. Enforcement threshold open. |
| GK-ADR-037 | Proposed. |
| GK-ADR-038 | Proposed. Digest fields may be stored. Algorithm not locked. |
| GK-ADR-040 | Proposed. |
| GK-ADR-041 | Proposed. |
| GK-ADR-042 | Proposed. |
| Retention periods | Open. |
| Evidence key ownership | Open. |
| Residency regions | Open. |
| Telemetry-only time limit | Unset. |
| Artefact C product tool names | Still proposed. |
| Draft artefacts B–F and contract `0.1.0` | Not approved. |
