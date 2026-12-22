# Artefact D — Governance Integration Contract

**Product:** GateKeeper.AI
**Document status:** Draft for artefact D approval. Not an approved contract.
**Date:** 22 December 2026
**Contract version:** `0.1.0`
**Schema notation:** JSON Schema draft 2020-12. The notation is a contract choice. It does not require a client language, framework, model provider, cloud, agent architecture, or deployment model.
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
**Inputs:**
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-b-architecture.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-c-mcp-server-gateway.md`

**Baseline check:** Artefacts A, B and C were compared with the approved baseline. No contradiction was found. Artefacts A, B and C were not revised.
**This artefact does not produce artefacts E–Q, service designs, or implementation code.**

Identifiers in this artefact are stable: `GK-D-SCH`, `GK-D-PAT`, `GK-D-NEG`, `GK-D-OBL`.

---

## 1. Purpose

The Governance Integration Contract is the common governance model. MCP, REST, SDK, bridge and event bindings translate to and from this contract. A path must not implement a private allow/deny vocabulary. GK-ADR-001, GK-ADR-009, GK-REQ-0060.

Decision values `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE` and `INDETERMINATE` are contract values. They are not MCP protocol fields and not MCP methods. GK-ADR-009, GK-REQ-0066.

The contract does not mandate a client language, framework, model provider, cloud, agent architecture, or deployment model. GK-ADR-010, GK-ADR-020, GK-REQ-0013.

Still proposed and not locked: GK-ADR-032, GK-ADR-035, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041, GK-ADR-042. The digest algorithm and canonicalisation rule are not locked. The enforcement threshold and the telemetry-only time limit stay open. Product tool names from artefact C stay proposed.

This draft may be reviewed. Artefact D is not approved while GK-ADR-038 remains proposed, because the approved lock condition requires the canonicalisation and digest rules before artefacts D and F are locked. This draft defines the fields a later digest must cover and marks that rule proposed.

---

## 2. Contract objects

| ID | Object | Role |
| --- | --- | --- |
| GK-D-SCH-001 | Decision request | Principal, asset, action, data, pattern, and correlation. |
| GK-D-SCH-002 | Decision response | One decision value, policy version, reasons, obligations, expiry, correlation, and honest enforcement claim. |
| GK-D-SCH-003 | Approval binding | Transaction-bound HITL record. |
| GK-D-SCH-004 | Evidence reference | Request, decision, approval, execution and verification references. |
| GK-D-SCH-005 | Compatibility | Contract version, capabilities, deprecation and negotiation. |
| GK-D-SCH-006 | Digest coverage | Fields a later parameter or manifest digest must cover. Canonicalisation proposed. |

Absence is represented explicitly. A field that is unavailable is `null` or omitted only where the schema allows it. A required field that is missing is a missing-context failure. GK-REQ-0062.

---

## 3. Identity and context model

Principal context includes tenant, human subject when applicable, agent identity, client identity, workload identity, delegated authority and authentication context. Identities stay distinct. A single shared runtime account does not replace this set. GK-REQ-0061, GK-ADR-013.

Asset context includes agent identifier and version, model or provider metadata where available, framework or runtime metadata where available, MCP server identifier, tool identifier and manifest version. GK-REQ-0062.

Action context includes intended operation, target resource, tool name, parameters or a protected parameter digest, business purpose and requested scope. The canonical form of those parameters is proposed. GK-REQ-0063, GK-ADR-038.

Data context includes data classification, residency, sensitivity labels, data subject or record scope where permitted, and data-flow direction. GK-REQ-0064.

The caller may supply context. The enforcement point independently validates identity, audience, scope, parameters, tool definitions and downstream authorisation. A caller-supplied value is not accepted as proof. GK-REQ-0095.

---

## 4. Schemas

Schema identifiers use the `urn:gatekeeper:gic:0.1.0` namespace. They are contract identifiers, not network locations.

### 4.1 Decision request — GK-D-SCH-001

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:decision-request",
  "type": "object",
  "additionalProperties": false,
  "required": ["contractVersion", "correlationId", "pattern", "principal", "asset", "action", "data"],
  "properties": {
    "contractVersion": { "type": "string", "pattern": "^[0-9]+\\.[0-9]+\\.[0-9]+$" },
    "correlationId": { "type": "string", "minLength": 1 },
    "requestId": { "type": "string", "minLength": 1 },
    "idempotencyKey": { "type": "string", "minLength": 1 },
    "pattern": {
      "enum": [
        "native-mcp",
        "mcp-gateway",
        "managed-bridge",
        "rest-sdk",
        "event-webhook"
      ]
    },
    "principal": { "$ref": "urn:gatekeeper:gic:0.1.0:principal" },
    "asset": { "$ref": "urn:gatekeeper:gic:0.1.0:asset" },
    "action": { "$ref": "urn:gatekeeper:gic:0.1.0:action" },
    "data": { "$ref": "urn:gatekeeper:gic:0.1.0:data" }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:principal",
  "type": "object",
  "additionalProperties": false,
  "required": ["tenantId", "agentIdentity", "clientIdentity", "authenticationContext"],
  "properties": {
    "tenantId": { "type": "string", "minLength": 1 },
    "humanSubject": { "type": ["string", "null"] },
    "agentIdentity": { "type": "string", "minLength": 1 },
    "clientIdentity": { "type": "string", "minLength": 1 },
    "workloadIdentity": { "type": ["string", "null"] },
    "delegatedAuthority": { "type": ["string", "null"] },
    "authenticationContext": {
      "type": "object",
      "additionalProperties": false,
      "required": ["method", "issuer", "audience", "expiresAt"],
      "properties": {
        "method": { "type": "string", "minLength": 1 },
        "issuer": { "type": "string", "minLength": 1 },
        "audience": { "type": "string", "minLength": 1 },
        "expiresAt": { "type": "string", "format": "date-time" },
        "scopes": { "type": "array", "items": { "type": "string" } }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:asset",
  "type": "object",
  "additionalProperties": false,
  "required": ["agentId", "agentVersion"],
  "properties": {
    "agentId": { "type": "string", "minLength": 1 },
    "agentVersion": { "type": "string", "minLength": 1 },
    "modelProvider": { "type": ["string", "null"] },
    "modelName": { "type": ["string", "null"] },
    "framework": { "type": ["string", "null"] },
    "runtime": { "type": ["string", "null"] },
    "mcpServerId": { "type": ["string", "null"] },
    "toolId": { "type": ["string", "null"] },
    "manifestVersion": { "type": ["string", "null"] }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:action",
  "type": "object",
  "additionalProperties": false,
  "required": ["operation", "targetResource", "businessPurpose", "requestedScope"],
  "properties": {
    "operation": { "type": "string", "minLength": 1 },
    "targetResource": { "type": "string", "minLength": 1 },
    "toolName": { "type": ["string", "null"] },
    "parameters": { "type": ["object", "null"] },
    "parameterDigest": {
      "oneOf": [
        { "$ref": "urn:gatekeeper:gic:0.1.0:digest-ref" },
        { "type": "null" }
      ]
    },
    "businessPurpose": { "type": "string", "minLength": 1 },
    "requestedScope": { "type": "array", "items": { "type": "string" } }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:data",
  "type": "object",
  "additionalProperties": false,
  "required": ["classification", "residency", "sensitivityLabels", "flowDirection"],
  "properties": {
    "classification": { "type": "string", "minLength": 1 },
    "residency": { "type": "string", "minLength": 1 },
    "sensitivityLabels": { "type": "array", "items": { "type": "string" } },
    "recordScope": { "type": ["string", "null"] },
    "flowDirection": { "enum": ["inbound", "outbound", "internal", "unknown"] }
  }
}
```

A tool action requires `toolName` and either `parameters` or `parameterDigest`. The schema cannot express that conditional requirement with `required` alone. The compatibility rule is: a tool action missing both is missing context and yields `INDETERMINATE`, which is not `ALLOW`.

### 4.2 Decision response — GK-D-SCH-002

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:decision-response",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "contractVersion",
    "correlationId",
    "decision",
    "policyVersion",
    "reasonCodes",
    "obligations",
    "expiresAt",
    "enforcementClaim",
    "governanceMode"
  ],
  "properties": {
    "contractVersion": { "type": "string" },
    "correlationId": { "type": "string", "minLength": 1 },
    "decision": {
      "enum": ["ALLOW", "DENY", "REQUIRE_HITL", "QUARANTINE", "INDETERMINATE"]
    },
    "policyVersion": { "type": "string", "minLength": 1 },
    "reasonCodes": {
      "type": "array",
      "minItems": 1,
      "items": { "type": "string", "minLength": 1 }
    },
    "obligations": {
      "type": "array",
      "items": { "$ref": "urn:gatekeeper:gic:0.1.0:obligation" }
    },
    "expiresAt": { "type": "string", "format": "date-time" },
    "approvalId": { "type": ["string", "null"] },
    "governanceMode": {
      "enum": ["advisory", "sdk-integrated", "gateway-enforced", "observability-only"]
    },
    "enforcementClaim": {
      "enum": ["none", "controlled-path-only"]
    },
    "evidence": { "$ref": "urn:gatekeeper:gic:0.1.0:evidence-reference" }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:obligation",
  "type": "object",
  "additionalProperties": false,
  "required": ["obligationId", "kind", "mustSatisfyBeforeExecution"],
  "properties": {
    "obligationId": { "type": "string", "minLength": 1 },
    "kind": {
      "enum": [
        "limit-scope",
        "minimise-data",
        "record-evidence",
        "await-approval",
        "restrict-execution",
        "notify"
      ]
    },
    "mustSatisfyBeforeExecution": { "type": "boolean" },
    "detail": { "type": "string" }
  }
}
```

Decision handling:

| Decision | Meaning | Required handling | Trace |
| --- | --- | --- | --- |
| `ALLOW` | Mandatory controls passed | Execute only within returned obligations and scope, and only if this path is allowed to execute | Blueprint §5.1 |
| `DENY` | Policy prohibits the action or identity is unauthorised | Do not execute | Blueprint §5.1 |
| `REQUIRE_HITL` | A human decision is mandatory | Pause. Bind approval to the exact transaction. Do not execute on a controlled path until the bound approval exists | GK-ADR-006 |
| `QUARANTINE` | Asset or execution is untrusted or suspicious | Isolate, restrict, and create an incident | Blueprint §5.1 |
| `INDETERMINATE` | Required context or policy is unavailable or ambiguous | Do not allow | GK-ADR-023, GK-REQ-0146 |

`enforcementClaim` is `controlled-path-only` only when the decision was made on a gateway or bridge path that actually received the traffic and the path is controlled. A query, SDK call, or event uses `none`. GK-ADR-021.

A response is invalid if `governanceMode` is `gateway-enforced` and `enforcementClaim` is not `controlled-path-only`. A response is also invalid if `governanceMode` is `advisory`, `sdk-integrated`, or `observability-only` and `enforcementClaim` is not `none`. The schema records both fields. This rule is the contract check that the schema alone does not express.

### 4.3 Approval binding — GK-D-SCH-003

The binding set is the union of the approved brief and blueprint section 8. GK-ADR-006, GK-REQ-0105, GK-REQ-0106, GK-REQ-0108.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:approval-binding",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "approvalId",
    "transactionId",
    "agentIdentity",
    "userOrDelegationContext",
    "toolName",
    "targetResource",
    "operation",
    "parameterDigest",
    "policyVersion",
    "riskAssessmentRef",
    "expiresAt",
    "executionWindowStart",
    "executionWindowEnd",
    "approverIdentity",
    "approverAuthority",
    "approverDecision",
    "rationale",
    "replayProtection",
    "idempotencyKey",
    "makerChecker",
    "status"
  ],
  "properties": {
    "approvalId": { "type": "string", "minLength": 1 },
    "transactionId": { "type": "string", "minLength": 1 },
    "agentIdentity": { "type": "string", "minLength": 1 },
    "userOrDelegationContext": { "type": "string", "minLength": 1 },
    "toolName": { "type": "string", "minLength": 1 },
    "targetResource": { "type": "string", "minLength": 1 },
    "operation": { "type": "string", "minLength": 1 },
    "parameterDigest": { "$ref": "urn:gatekeeper:gic:0.1.0:digest-ref" },
    "policyVersion": { "type": "string", "minLength": 1 },
    "riskAssessmentRef": { "type": "string", "minLength": 1 },
    "expiresAt": { "type": "string", "format": "date-time" },
    "executionWindowStart": { "type": "string", "format": "date-time" },
    "executionWindowEnd": { "type": "string", "format": "date-time" },
    "approverIdentity": { "type": "string", "minLength": 1 },
    "approverAuthority": { "type": "string", "minLength": 1 },
    "approverDecision": { "enum": ["approved", "denied"] },
    "rationale": { "type": "string", "minLength": 1 },
    "replayProtection": { "type": "string", "minLength": 1 },
    "idempotencyKey": { "type": "string", "minLength": 1 },
    "makerChecker": { "type": "boolean" },
    "escalationRef": { "type": ["string", "null"] },
    "delegatedFrom": { "type": ["string", "null"] },
    "revokedAt": { "type": ["string", "null"] },
    "status": { "enum": ["pending", "approved", "denied", "expired", "invalidated", "revoked"] }
  }
}
```

One approval authorises one transaction. A reused, expired, revoked, or blanket approval does not authorise a different transaction. A change to any bound parameter or context sets `status` to `invalidated`. An approval binding requires a non-null `parameterDigest` reference. A null digest is not a binding. While GK-ADR-038 remains proposed, a digest value must not be treated as an approved binding proof, and artefact D must not be approved on that basis. The algorithm that produces the digest is not locked.

Product HITL is not MCP elicitation and is not a 2026-07-28 multi round-trip result. GK-ADR-006, artefact C section 7.5.

### 4.4 Evidence reference — GK-D-SCH-004

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:evidence-reference",
  "type": "object",
  "additionalProperties": false,
  "required": ["requestRef", "decisionRef", "timestamps", "outcomeStatus", "integrity"],
  "properties": {
    "requestRef": { "type": "string", "minLength": 1 },
    "decisionRef": { "type": "string", "minLength": 1 },
    "approvalRef": { "type": ["string", "null"] },
    "executionRef": { "type": ["string", "null"] },
    "verificationRef": { "type": ["string", "null"] },
    "timestamps": {
      "type": "object",
      "additionalProperties": false,
      "required": ["requestedAt", "decidedAt"],
      "properties": {
        "requestedAt": { "type": "string", "format": "date-time" },
        "decidedAt": { "type": "string", "format": "date-time" },
        "approvedAt": { "type": ["string", "null"], "format": "date-time" },
        "executedAt": { "type": ["string", "null"], "format": "date-time" }
      }
    },
    "outcomeStatus": {
      "enum": [
        "decided",
        "blocked",
        "awaiting-approval",
        "quarantined",
        "executed",
        "evidence-handoff-failed",
        "not-executed"
      ]
    },
    "integrity": {
      "type": "object",
      "additionalProperties": false,
      "required": ["recordDigest", "chainRef"],
      "properties": {
        "recordDigest": { "$ref": "urn:gatekeeper:gic:0.1.0:digest-ref" },
        "chainRef": { "type": "string", "minLength": 1 },
        "custodyAcknowledged": { "type": "boolean" }
      }
    }
  }
}
```

Default evidence minimises prompts and payloads. GK-ADR-014. If required evidence handoff fails, `outcomeStatus` is `evidence-handoff-failed` and the outcome is not reported as successful governed execution. The custody acknowledgement point remains proposed. GK-ADR-032, GK-A-AC-017.

### 4.5 Compatibility — GK-D-SCH-005

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:compatibility",
  "type": "object",
  "additionalProperties": false,
  "required": ["contractVersion", "supportedCapabilities", "deprecated", "negotiation"],
  "properties": {
    "contractVersion": { "type": "string" },
    "supportedCapabilities": {
      "type": "array",
      "items": { "type": "string" }
    },
    "deprecated": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "deprecatedIn", "removedIn"],
        "properties": {
          "name": { "type": "string" },
          "deprecatedIn": { "type": "string" },
          "removedIn": { "type": "string" }
        }
      }
    },
    "negotiation": {
      "type": "object",
      "required": ["clientVersion", "selectedVersion"],
      "properties": {
        "clientVersion": { "type": "string" },
        "selectedVersion": { "type": "string" }
      }
    }
  }
}
```

### 4.6 Digest reference — GK-D-SCH-006

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:gatekeeper:gic:0.1.0:digest-ref",
  "type": "object",
  "additionalProperties": false,
  "required": ["algorithmStatus", "coverageId"],
  "properties": {
    "algorithmStatus": { "const": "proposed" },
    "coverageId": { "enum": ["parameter-binding", "manifest-baseline", "evidence-record"] },
    "value": { "type": ["string", "null"] },
    "canonicalisationRule": { "const": "proposed" }
  }
}
```

`algorithmStatus` and `canonicalisationRule` stay `proposed` until GK-ADR-038 is approved. A populated `value` is not a locked algorithm.

---

## 5. Digest coverage — proposed canonicalisation

GK-ADR-038 remains proposed. This section names the fields a later digest must cover. It does not choose an algorithm, encoding, key, or canonical serialisation.

A parameter digest must cover, after the future canonical form is applied:

- tenant
- agent identity
- user or delegation context
- tool name
- target resource
- operation
- parameters
- requested scope
- policy version
- transaction identifier

A manifest digest must cover the approved tool definition fields used for runtime comparison: server identity, tool name, description, input schema, output schema where present, annotations, declared permissions, and manifest version. A match is integrity against that baseline only. It is not proof the tool is safe. GK-ADR-007.

Approval binding and enforcement must use the same future parameter canonicalisation. Until that rule is approved, tests may check that a changed bound field invalidates approval. They must not treat a named hash as approved.

---

## 6. Obligations, correlation, versioning

### 6.1 Obligations

An `ALLOW` or `REQUIRE_HITL` response may carry obligations. An obligation marked `mustSatisfyBeforeExecution` blocks execution until it is satisfied. On a query, SDK, or event path, GateKeeper returns the obligation. It does not claim that the caller satisfied it. On a controlled gateway or bridge path, the enforcement point checks the obligation before downstream execution.

| ID | Obligation | Meaning |
| --- | --- | --- |
| GK-D-OBL-001 | `limit-scope` | Execute only within the returned scope. |
| GK-D-OBL-002 | `minimise-data` | Do not retain prompts or payloads beyond the decision need. |
| GK-D-OBL-003 | `record-evidence` | Required evidence must be handed off. Failure is not success. |
| GK-D-OBL-004 | `await-approval` | Do not execute until the bound approval is valid. |
| GK-D-OBL-005 | `restrict-execution` | Quarantine or isolate. |
| GK-D-OBL-006 | `notify` | Notify the named governance role. Notification is not enforcement. |

### 6.2 Correlation

`correlationId` is required on the request and is returned on the decision, approval and evidence reference. The same identifier links the GIC exchange to the MCP, REST, bridge, or event binding. Correlation is a product field. It is not an MCP header and not an MCP method.

### 6.3 Versioning and compatibility

- The contract uses semantic versioning. This draft is `0.1.0`.
- Additive changes within a major version are compatible. GK-ADR-009, GK-REQ-0068. A new minor version may add a field. A receiver accepts that field only after it negotiates the minor version that defines it. A request that claims contract `0.1.0` and includes a field outside the `0.1.0` schemas is rejected. Unknown fields are not ignored, because ignoring them could drop a security field.
- A breaking change requires a new major version and a migration period. GK-REQ-0068.
- Schema negotiation selects one contract version. The response states `contractVersion`.
- An unsupported contract version is rejected. It is not interpreted as the current version. GK-D-NEG-004.
- Deprecation names the field or capability, the version that deprecated it, and the version that removes it. Removal does not occur inside the same major version without a migration period.
- MCP protocol versioning is separate. GIC `0.1.0` is not an MCP revision. Dual-era MCP handling stays in artefact C. GK-ADR-030.

---

## 7. Integration patterns

Blueprint Tier 2 is an onboarding label only. Gateway-routed execution and a managed bridge are separate patterns with separate enforcement claims. GK-ADR-022.

A query, an SDK call, or an event is not runtime enforcement. GK-ADR-021.

### 7.1 Native MCP client/server — GK-D-PAT-001

**Capabilities.** A client queries the Governance MCP Server. The query is carried by protocol methods of the supported revision, including `tools/call` of a product tool. Artefact C product tool names remain proposed and are not MCP methods. The server maps the query to a GIC request and returns the GIC decision inside the protocol-valid tool result.

**Limitations.** The query does not prove that a later tool call was intercepted. Resources and prompts are not required by this contract.

**Security strength.** Advisory, unless execution is also on a controlled path.

**Prerequisites.** Registered asset, owner, tenant, honest mode label, and a supported MCP revision.

**Failure modes.** Missing context, unsupported MCP version, unsupported contract version, policy unavailable, identity failure, and evidence failure on a recorded query. The query result is not converted to allow.

**Certification.** Show that a successful query is labelled advisory when later execution is uncontrolled.

**GIC mapping.** The product tool arguments map to principal, asset, action and data. The tool result carries the decision response fields. `enforcementClaim` is `none`. Mode is `advisory`.

**Honest enforcement claim.** Not runtime-enforced.

### 7.2 MCP Gateway-routed execution — GK-D-PAT-002

**Capabilities.** For MCP traffic that reaches the gateway, map `tools/list` and `tools/call` to the GIC, decide, pause for bound approval, execute with a separate downstream credential, and return a correlated response. Wider MCP methods remain proposed. GK-ADR-042.

**Limitations.** The gateway does not intercept traffic it does not receive, including unmediated stdio, embedded calls, and private execution. If a direct path remains open, the call is not gateway-enforced.

**Security strength.** Strong only for mandatorily routed traffic with bypass controls: downstream ACLs, egress restriction, and workload identity. GK-ADR-008.

**Prerequisites.** Approved connection, independent identity validation, approved manifest baseline, bypass-control evidence or a declared uncovered path, and non-passthrough of the inbound bearer token. Token exchange and proof-of-possession remain proposed. GK-ADR-041.

**Failure modes.** Identity, audience, scope, policy, manifest, downstream authorisation, HITL invalidation, bypass, cancellation, streaming interruption, and evidence handoff failure. Mandatory-check failure does not become `ALLOW`.

**Certification.** Gateway-enforced only when traffic is routed, bypass controls are evidenced or uncovered paths are declared, and the confirmed method scope is stated.

**GIC mapping.** The gateway builds the decision request from the received MCP call and validated identity. The GIC decision controls whether downstream `tools/call` occurs. The client receives a protocol-valid MCP response. The GIC decision value is not sent as an MCP method.

**Honest enforcement claim.** Gateway-enforced only for controlled traffic that reached the gateway. `enforcementClaim` is `controlled-path-only` only then.

### 7.3 Managed bridge/sidecar — GK-D-PAT-003

**Capabilities.** Mediate local stdio, private-network, or non-MCP tool traffic that a remote gateway cannot see, and map that mediated call to the GIC.

**Limitations.** Only mediated traffic is covered. Unmediated local calls are uncovered. The remote HTTP gateway does not see unmediated stdio. The bridge is the only stdio enforcement point. HTTP bearer rules are not assumed for stdio. GK-ADR-037 proposed.

**Security strength.** Strong only for mediated traffic. This is not the same strength as gateway-routed HTTP merely because both may appear under blueprint Tier 2.

**Prerequisites.** Bridge present on the actual path, host controls that prevent an unmediated launch where enforcement is claimed, and an honest uncovered-path record. The credential model remains proposed. GK-ADR-037.

**Failure modes.** Bridge absent, bridge bypassed, policy unavailable, manifest mismatch, approval invalid, and evidence failure. An unmediated call is reported as uncovered. It is not reported as intercepted.

**Certification.** Test an unmediated stdio call and expect either denial by a host control or an uncovered-path report. Do not certify the bridge as gateway-routed HTTP.

**GIC mapping.** The bridge maps the mediated tool call to the same decision request and applies the same decision values.

**Honest enforcement claim.** Gateway-enforced only for mediated, controlled traffic. Otherwise not runtime-enforced.

### 7.4 REST API and language SDK — GK-D-PAT-004

**Capabilities.** A non-MCP application requests a GIC decision over REST. An SDK is an optional wrapper over that contract. Any client language may call REST directly. An SDK is not required for governance eligibility. GK-ADR-033.

**Limitations.** The application can skip the call. REST and SDK do not by themselves control downstream execution.

**Security strength.** SDK-integrated, unless a separate controlled execution path is the path actually used.

**Prerequisites.** Registered asset, authenticated caller, and contract version. No client language is required.

**Failure modes.** Skipped check, missing context, unsupported contract version, policy unavailable, and the application executing after `DENY`, `REQUIRE_HITL`, `QUARANTINE`, or `INDETERMINATE`. Those executions are not prevented by this pattern.

**Certification.** The path is labelled SDK-integrated. A label of gateway-enforced fails certification.

**GIC mapping.** The REST body is the decision request. The REST response is the decision response.

**Honest enforcement claim.** Not runtime-enforced.

### 7.5 Event/webhook telemetry — GK-D-PAT-005

**Capabilities.** Lifecycle, execution, approval, policy and incident events may carry GIC decision and evidence references for monitoring.

**Limitations.** An event arrives after or beside execution. It does not prevent the action.

**Security strength.** Observability-only. Telemetry-only onboarding is transitional and labelled monitoring. The time limit is unset. GK-ADR-043.

**Prerequisites.** Registered asset, tenant, and an honest monitoring label.

**Failure modes.** Missing event, delayed event, and any attempt to treat the event as pre-execution prevention.

**Certification.** The path is labelled observability-only. A label of enforcement or runtime prevention fails certification.

**GIC mapping.** The event may include the decision response and evidence reference that were recorded. Absence of a prior decision is recorded as uncovered or ungoverned, not as `ALLOW`.

**Honest enforcement claim.** Not runtime-enforced.

---

## 8. Negative paths

| ID | Negative path | Required contract behaviour | Trace |
| --- | --- | --- | --- |
| GK-D-NEG-001 | Missing required context | Decision is `INDETERMINATE`. It is not `ALLOW`. Reason code identifies the missing context. | GK-ADR-023, GK-REQ-0061 |
| GK-D-NEG-002 | Mandatory check cannot complete | Decision is not `ALLOW`. On a controlled path, execution does not proceed. | GK-ADR-023, GK-A-AC-013 |
| GK-D-NEG-003 | Changed bound parameter | Approval `status` becomes `invalidated`. The old approval does not authorise the changed call. | GK-ADR-006, GK-A-AC-015 |
| GK-D-NEG-004 | Unsupported contract version | Reject the request. Do not evaluate it as contract `0.1.0`. | GK-REQ-0067, GK-REQ-0068 |
| GK-D-NEG-005 | Evidence handoff failure | `outcomeStatus` is `evidence-handoff-failed`. Do not report successful governed execution. Custody timing stays proposed. | GK-ADR-032 proposed, GK-A-AC-017 |
| GK-D-NEG-006 | `INDETERMINATE` received by a caller | The caller and every adapter treat it as not allowed. | Blueprint §5.1 |
| GK-D-NEG-007 | Query, SDK result, or event presented as enforcement | Reject the enforcement claim. | GK-ADR-021 |
| GK-D-NEG-008 | `gateway-enforced` mode with `enforcementClaim` other than `controlled-path-only`, or a non-enforced mode with a claim other than `none` | Reject the response as an invalid enforcement claim. | GK-ADR-021, GK-A-FR-007 |
| GK-D-NEG-009 | Approval binding with a null parameter digest | Reject the approval. Do not treat it as bound. | GK-ADR-006 |

---

## 9. Trace

| Contract element | GK-REQ | GK-ADR | Artefact A | Artefact B | Artefact C |
| --- | --- | --- | --- | --- | --- |
| Language-neutral contract | GK-REQ-0060, GK-REQ-0013 | GK-ADR-009, GK-ADR-010 | GK-A-FR-001 | GK-B section 7.1 | GK-C section 3 |
| Context objects | GK-REQ-0061 to GK-REQ-0065 | GK-ADR-009, GK-ADR-013 | GK-A-CAP-004 | GK-B-CMP-004 | GK-C-FLOW-004 |
| Decision values | GK-REQ-0066 | GK-ADR-009, GK-ADR-023 | GK-A-FR-017 | GK-B-FLOW-002 | GK-C section 7.4 |
| HITL binding | GK-REQ-0105 to GK-REQ-0108 | GK-ADR-006 | GK-A-FR-019 | GK-B-FLOW-005 | GK-C-FLOW-005 |
| Five patterns | GK-REQ-0034 to GK-REQ-0039 | GK-ADR-022 | GK-A-FR-008 | GK-B-PATH-001 to GK-B-PATH-005 | GK-C-FLOW-001, GK-C-FLOW-004, GK-C-FLOW-006 |
| Digest coverage | GK-REQ-0063, GK-REQ-0107, GK-REQ-0110 | GK-ADR-038 proposed | GK-A-OQ-006 | GK-B-OQ-008 | GK-C-OQ-005 |
| Evidence failure | GK-REQ-0128 | GK-ADR-032 proposed | GK-A-AC-017 | GK-B-FLOW-004 | GK-C-FLOW-017 |
| No client technology mandate | GK-REQ-0003, GK-REQ-0156 | GK-ADR-010, GK-ADR-033 | GK-A-UC-001 | GK-B-CMP-007 | Not an MCP requirement |

---

## 10. Dependencies, open questions, risks, and approval gate

### 10.1 Dependencies

| Dependency | Status |
| --- | --- |
| Approved baseline and artefacts A–C | Used. Those artefacts remain drafts for their own gates. |
| GK-ADR-038 | Fields named. Algorithm and canonicalisation not locked. Required before this artefact can be approved. |
| GK-ADR-032 | Evidence failure stated. Acknowledgement point proposed. |
| GK-ADR-037 | Bridge limit stated. Credential model proposed. |
| GK-ADR-041 | Non-passthrough required on paths that receive a bearer token. Exchange proposed. |
| GK-ADR-042 | Gateway mapping limited to confirmed `tools/list` and `tools/call`. |
| GK-ADR-035 | Deterministic decision required. Engine not selected. |
| GK-ADR-036 | No enforcement threshold stated. |
| GK-ADR-040 | Disconnected behaviour not defined by this contract. |
| Artefact C product tool names | Remain proposed. |

### 10.2 Open questions

| ID | Question |
| --- | --- |
| GK-D-OQ-001 | Approve the canonicalisation rule, digest algorithm, and protection method. GK-ADR-038. |
| GK-D-OQ-002 | Approve evidence acknowledgement timing. GK-ADR-032. |
| GK-D-OQ-003 | Approve the bridge credential model. GK-ADR-037. |
| GK-D-OQ-004 | Approve downstream token exchange and proof-of-possession. GK-ADR-041. |
| GK-D-OQ-005 | Approve gateway method scope beyond `tools/list` and `tools/call`. GK-ADR-042. |
| GK-D-OQ-006 | Select the policy engine. GK-ADR-035. |
| GK-D-OQ-007 | Define the enforcement threshold. GK-ADR-036. |
| GK-D-OQ-008 | Define the telemetry-only time limit. GK-ADR-043. |
| GK-D-OQ-009 | Define disconnected decision behaviour. GK-ADR-040. |
| GK-D-OQ-010 | Approve artefact C product tool names, which this contract does not freeze. |

### 10.3 Risks

| Risk | Contract response |
| --- | --- |
| GIC values treated as MCP methods | Section 1 and pattern mappings. |
| Query, SDK, or event labelled runtime-enforced | Sections 7.1, 7.4, 7.5 and GK-D-NEG-007. |
| Gateway and bridge given one strength | Sections 7.2 and 7.3. |
| Digest algorithm treated as approved | Section 5 and GK-D-SCH-006. |
| Missing context treated as allow | GK-D-NEG-001. |
| Evidence failure reported as success | GK-D-NEG-005. |
| Client technology made mandatory | Section 1 and section 7.4. |

### 10.4 Approval gate

**Gate:** Artefact D approval.
**Approver:** Enterprise architect, with security architect concurrence for HITL binding, fail-closed behaviour, and digest rules.
**Exit criteria:**

1. Contract `0.1.0` schemas cover principal, asset, action, data, decision, obligations, approval, evidence and compatibility.
2. Decision values are the approved product vocabulary. `INDETERMINATE` does not become `ALLOW`.
3. HITL binding includes the approved union.
4. Each of the five patterns states capabilities, limitations, security strength, prerequisites, failure modes, certification, GIC mapping, and the honest enforcement claim.
5. Negative paths in section 8 are present.
6. Canonicalisation and digest algorithm are approved, or this artefact remains unapproved. This draft leaves them proposed.
7. GK-ADR-032, GK-ADR-035, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041 and GK-ADR-042 remain unlocked unless separately approved.
8. Enforcement threshold and telemetry-only time limit remain open.
9. No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory.

**Current state:** Draft. Gate not passed.

**Next artefact after this gate:** E. Not produced in this task.

---

## 11. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Proposed. Evidence failure behaviour stated; custody acknowledgement not locked. |
| GK-ADR-035 | Proposed. Policy engine not selected. |
| GK-ADR-036 | Proposed. Enforcement threshold open. |
| GK-ADR-037 | Proposed. Bridge credential model not locked. |
| GK-ADR-038 | Proposed. Digest fields named; algorithm and canonicalisation not locked. |
| GK-ADR-040 | Proposed. Disconnected behaviour not locked. |
| GK-ADR-041 | Proposed. Token exchange and proof-of-possession not locked. |
| GK-ADR-042 | Proposed. Gateway mapping does not expand confirmed method scope. |
| Telemetry-only time limit | Unset. |
| Artefact C product tool names | Still proposed. |
| Contract version `0.1.0` | Draft. Not an approved contract. |
