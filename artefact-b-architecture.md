# Artefact B — Logical and Physical Architecture

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:**
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/uploads/GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`

**Baseline check:** Artefact A was compared with the approved baseline. No contradiction was found. Artefact A was not revised.
**This artefact does not produce artefacts C–Q, service designs, or implementation code.**

Identifiers in this artefact are stable: `GK-B-CMP`, `GK-B-TB`, `GK-B-FLOW`, `GK-B-PATH`.

---

## 1. Purpose and constraints

This architecture shows how GateKeeper governs heterogeneous AI solutions without requiring those solutions to share a language, framework, model provider, cloud, agent architecture, or deployment model. GK-ADR-010, GK-ADR-020, GK-A-FR-001.

Binding constraints:

- One shared governance intelligence engine serves every path. GK-ADR-001, GK-A-FR-003.
- Control plane and runtime data plane stay separate. GK-ADR-002, GK-A-FR-005.
- Four governance modes. Runtime-enforced is claimed only when the execution path is controlled. GK-ADR-021, GK-A-FR-007.
- Five integration patterns, each with an honest interception limit. GK-ADR-022, GK-A-FR-008.
- Protocol baseline is MCP 2026-07-28 plus dual-era 2025-11-25. No invented methods, headers, or session features. GK-ADR-030.
- Mandatory checks fail closed. Inbound bearer tokens are not passed downstream. GK-ADR-023, GK-ADR-004.
- GK-ADR-036 is approved. Privileged production actions must use a controlled path. A production action is privileged when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. The telemetry-only time limit stays open. GK-ADR-036, GK-ADR-043.
- GK-ADR-032 is approved. That approval does not approve this artefact or artefact G. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. A remote HTTP gateway is not claimed to intercept stdio. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. This artefact does not treat approval of GK-ADR-035, GK-ADR-038, or GK-ADR-041 as approval of this artefact. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.

Logical modules may share a deployable unit. Independent deployment of control plane, runtime enforcement, and integration components is required. GK-ADR-026, GK-REQ-0048, GK-REQ-0049.

Section 11 technologies in the blueprint are recommendations for a later GateKeeper core selection. They are not client mandates and are not locked by this artefact. GK-ADR-027.

---

## 2. Protocol behaviour versus product extensions

| Concern | 2026-07-28 | 2025-11-25 | GateKeeper product behaviour |
| --- | --- | --- | --- |
| Lifecycle | No `initialize`. Each request carries protocol version. Servers implement `server/discover`. | `initialize`, then `notifications/initialized`. | Dual-era endpoints detect the era and do not apply the other era’s session assumptions. GK-ADR-030. |
| Session | No protocol session and no `Mcp-Session-Id`. | Streamable HTTP may use `MCP-Session-Id`. | A 2026-07-28 request is not given a legacy session. A 2025-11-25 client is not required to speak 2026-07-28 metadata. |
| HTTP transport | Streamable HTTP POST. Required `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` for `tools/call`, `resources/read` and `prompts/get`. Body is the source of truth. | Streamable HTTP POST, and GET may open an SSE stream. `MCP-Protocol-Version` on subsequent requests. | Gateway may route on protocol headers. It must still read the body. Headers are not an enforcement proof by themselves. |
| stdio | Client-launched subprocess. No HTTP header layer. Cancellation by `notifications/cancelled`. | Same stdio shape for that revision. | A remote HTTP gateway does not see unmediated stdio. A managed bridge is required to mediate it. GK-A-FR-011. |
| Tools | `tools/list`, `tools/call`. | Same methods under the legacy lifecycle. | Manifest pin, approval, and policy decision are product controls around those methods. |
| Authorization | Optional. When used on HTTP: audience validation; no token passthrough. stdio credentials come from the environment, not the HTTP authorization specification. | Same rules on the 2025-11-25 authorization specification. | GateKeeper requires non-passthrough on enforcement paths that receive a bearer token. GK-ADR-004. stdio credential design stays to be designed. GK-ADR-037 is approved and does not copy HTTP bearer-token rules onto stdio. Credentials are not invented. |
| Governance operations | Not MCP methods. | Not MCP methods. | Product tools, REST, GIC decisions, HITL objects, and evidence chains. Illustrative names are not frozen. GK-ADR-031. |

Gateway scope beyond tool discovery and invocation is not expanded here. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. GK-A-FR-035.

---

## 3. Logical architecture

### 3.1 Planes and layers

```mermaid
flowchart TB
  subgraph experience [Experience]
    Portal[Governance portal]
  end
  subgraph integration [Integration surfaces]
    MCPServer[Governance MCP Server]
    Gateway[MCP Gateway]
    REST[REST API]
    SDK[Language SDKs]
    Events[Events and webhooks]
    Bridge[Managed bridge or sidecar]
  end
  subgraph engine [Shared governance intelligence engine]
    Identity[Identity and trust]
    Policy[Policy administration and decision]
    Risk[Risk]
    Manifest[Manifest intelligence]
    HITL[HITL orchestration]
    DataGov[Data governance]
    Assurance[Behaviour assurance]
    Compliance[Compliance mapping]
  end
  subgraph evidence [Evidence and assurance custody]
    Ledger[Evidence custody - approved boundary]
  end
  subgraph enterprise [Enterprise systems]
    IdP[Enterprise IdP]
    SIEM[SIEM SOAR ITSM GRC]
    Secrets[Secrets manager]
  end
  Portal --> MCPServer
  MCPServer --> engine
  Gateway --> engine
  REST --> engine
  SDK --> REST
  Bridge --> engine
  Events --> Ledger
  Gateway --> Ledger
  Bridge --> Ledger
  Identity --> IdP
  Ledger --> SIEM
  Gateway --> Secrets
```

The diagram is a logical view. Boxes are capability boundaries, not a mandatory microservice per box. GK-ADR-026.

### 3.2 Component catalogue

| ID | Component | Plane | Responsibility | Trace |
| --- | --- | --- | --- | --- |
| GK-B-CMP-001 | Governance portal | Control | Inventory, policy, approvals, audit, incidents, reporting. | GK-REQ-0052, GK-A-CAP-001 |
| GK-B-CMP-002 | Governance MCP Server | Control, with a query listener | Pull/query governance for MCP clients of either supported revision. | GK-REQ-0021, GK-ADR-003, GK-A-CAP-002 |
| GK-B-CMP-003 | MCP Gateway | Data | Intercept MCP traffic that is routed to it. Authenticate, inspect, decide, enforce, and hand off evidence. | GK-REQ-0023, GK-ADR-003, GK-A-CAP-003 |
| GK-B-CMP-004 | Shared governance intelligence engine | Logical engine, used by both planes | Identity, policy, risk, manifest, HITL, data governance, assurance, compliance. One decision lineage. | GK-REQ-0022, GK-ADR-001, GK-A-CAP-004 |
| GK-B-CMP-005 | Policy bundle distributor | Control publishes; data plane activates | Signed, versioned policy and manifest bundles. Activation only after signature and version checks. | GK-REQ-0047, GK-ADR-018 |
| GK-B-CMP-006 | REST API | Integration | GIC operations for systems without MCP. | GK-REQ-0038, GK-A-CAP-006 |
| GK-B-CMP-007 | Language SDKs | Client-side optional | Convenience wrappers over REST or the GIC. Not required for governance eligibility. | GK-REQ-0156, GK-ADR-033 |
| GK-B-CMP-008 | Event and webhook publisher | Both, by event type | Lifecycle, decision, approval, policy and incident notification. | GK-REQ-0039, GK-A-FR-013 |
| GK-B-CMP-009 | Managed bridge or sidecar | Data, client side | Mediate stdio, private-network, legacy and non-MCP tool traffic. | GK-REQ-0037, GK-A-FR-011 |
| GK-B-CMP-010 | Evidence capture point | Data | Observe the governed call and hand evidence off. | GK-REQ-0124, GK-A-CAP-017 |
| GK-B-CMP-011 | Evidence custody | Approved custody boundary | Integrity, retention, independent verification. Producing runtime cannot rewrite history. | GK-ADR-032 approved, GK-ADR-024 |
| GK-B-CMP-012 | HITL approval centre | Control | Transaction-bound approval, expiry, revocation. | GK-REQ-0105, GK-ADR-006 |
| GK-B-CMP-013 | Inventory and mode register | Control | Asset record, governance mode, integration pattern, uncovered paths. | GK-REQ-0025, GK-A-FR-006 |
| GK-B-CMP-014 | Enterprise adapters | Integration | IdP, SIEM, ITSM, secrets, GRC. Optional vendor adapters. | GK-REQ-0116, GK-ADR-016 |
| GK-B-CMP-015 | Bypass-control plane outside GateKeeper | Client and target infrastructure | Downstream ACLs, egress controls, workload identity. | GK-REQ-0027, GK-ADR-008 |

### 3.3 Control plane versus data plane

| Plane | Owns | Does not own |
| --- | --- | --- |
| Control plane | Inventory, policy authoring and publication, trust, approvals, configuration, evidence custody behind the approved boundary | Live tool execution |
| Runtime data plane | Gateway, bridge, local evaluation of an activated signed bundle, live MCP handling | A private policy that differs from the published bundle |

A runtime decision uses the activated bundle. It does not call a second policy implementation. If the bundle is missing, unverifiable, or expired, mandatory checks fail closed. GK-ADR-018, GK-ADR-023. Disconnected-mode degraded behaviour is approved GK-ADR-040: an enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. This artefact is approved. Approval of this artefact does not close its open queries.

Control-plane unavailability must not turn a mandatory check into allow. Already activated bundles may continue only while signature, version, expiry and revocation checks still pass. GK-ADR-040 is approved. The exact offline revocation channel stays undesigned.

---

## 4. Trust boundaries

| ID | Boundary | Inside | Outside | What must be true to cross |
| --- | --- | --- | --- | --- |
| GK-B-TB-001 | Client solution boundary | Agent, host, optional SDK, local tools | GateKeeper | Client keeps its own stack. Integration is configuration, identity and routing, not a rewrite. GK-ADR-020. |
| GK-B-TB-002 | Governance query boundary | Governance MCP Server | MCP client | Authenticated query. Success is advisory. It does not prove later execution was intercepted. GK-A-FR-009. |
| GK-B-TB-003 | Gateway enforcement boundary | MCP Gateway | MCP client and downstream MCP server | Traffic actually arrives at the gateway, identity and audience checks pass, and bypass paths are closed or declared. GK-A-FR-010. |
| GK-B-TB-004 | Bridge boundary | Managed bridge | Local stdio or private tool | Only mediated traffic crosses the bridge. Unmediated calls stay outside. If the bridge is absent or bypassed, the path is not gateway-enforced. Credential model is not designed. GK-ADR-037 approved. |
| GK-B-TB-005 | Downstream credential boundary | Gateway or bridge workload | Downstream resource server | Separate downstream credential. Inbound bearer token is not forwarded. GK-ADR-004. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. |
| GK-B-TB-006 | Policy publication boundary | Control plane | Gateway or bridge | Bundle signature and version verified before activation. GK-ADR-018. |
| GK-B-TB-007 | Evidence custody boundary | Evidence custody | Runtime capture point | Durable handoff before a successful governed outcome is acknowledged. Approved. GK-ADR-032. |
| GK-B-TB-008 | Tenant boundary | One tenant’s identity, policy, inventory, approval and evidence | Another tenant | Cross-tenant access denied. GK-ADR-011. |
| GK-B-TB-009 | Enterprise system boundary | GateKeeper adapters | IAM, SIEM, GRC, secrets, DLP | Least-privilege adapter credentials. GateKeeper does not replace those systems. GK-ADR-016. |
| GK-B-TB-010 | Bypass boundary | Controlled path | Direct agent-to-tool path | Downstream ACL, egress control, workload identity, or bridge must close the direct path, or the path is reported uncovered. GK-ADR-008. |

```mermaid
flowchart LR
  Agent[Agent runtime] -->|query| MCPQ[Governance MCP Server]
  Agent -->|routed MCP| GW[MCP Gateway]
  Agent -->|stdio or private| BR[Managed bridge]
  Agent -.->|bypass direct call| Tool[Downstream tool]
  GW -->|separate credential| Tool
  BR -->|mediated call| Tool
  ACL[Downstream ACL egress workload identity] -.->|must block bypass| Tool
  GW --> Engine[Shared engine or activated bundle]
  BR --> Engine
  MCPQ --> Engine
  GW -->|durable evidence handoff| Custody[Evidence custody]
```

The dashed path is the bypass path. If it remains open, the call is not gateway-enforced. GK-B-TB-010, GK-A-UC-015.

---

## 5. Integration paths and honest limits

| ID | Pattern | Path | Interception limit | Mode if this is the only path | Trace |
| --- | --- | --- | --- | --- | --- |
| GK-B-PATH-001 | Native MCP | Client queries Governance MCP Server | Does not intercept the later tool call | Advisory | GK-A-FR-009, GK-ADR-022 |
| GK-B-PATH-002 | Gateway-routed | Client sends MCP to the gateway; gateway calls the downstream server | Only traffic that reaches the gateway. A direct call is not intercepted. | Gateway-enforced only with path control and bypass controls | GK-A-FR-010, GK-ADR-008 |
| GK-B-PATH-003 | Managed bridge | Bridge mediates stdio, private, legacy or non-MCP tool traffic | Only mediated traffic. Unmediated local calls are uncovered. | Gateway-enforced only for mediated traffic | GK-A-FR-011, GK-ADR-022 |
| GK-B-PATH-004 | REST or SDK | Application calls GateKeeper, then calls the tool itself | Application can skip the call. GateKeeper does not see the tool call unless another controlled path exists. | SDK-integrated | GK-A-FR-012 |
| GK-B-PATH-005 | Event or webhook | Platform emits events | No pre-execution interception | Observability-only | GK-A-FR-013 |

REST, SDK, events and bridges are required surfaces. They do not inherit the gateway’s enforcement claim. GK-ADR-012.

A starter deployment may omit the gateway. Its assets are advisory, SDK-integrated or observability-only. GK-ADR-029, GK-A-FR-024.

Telemetry-only onboarding is transitional and labelled monitoring. It is not a steady production state. The time limit is unset. GK-ADR-043.

This architecture uses the approved GK-ADR-036 starter catalogue. Privileged production actions must use a controlled path. A production action is privileged when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. Advisory, SDK-integrated, and observability-only paths still must not be labelled runtime-enforced. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Further action names are not invented.

---

## 6. Sequence views

### 6.1 Advisory query — not enforcement

```mermaid
sequenceDiagram
  participant Agent
  participant GovMCP as Governance MCP Server
  participant Engine as Shared engine
  participant Tool as Downstream tool
  Agent->>GovMCP: MCP query using the client revision
  GovMCP->>Engine: Map query to GIC decision context
  Engine-->>GovMCP: ALLOW DENY REQUIRE_HITL QUARANTINE or INDETERMINATE
  GovMCP-->>Agent: Query result
  Agent->>Tool: Direct tool call outside GateKeeper
  Note over Agent,Tool: This execution is not gateway-enforced
```

Trace: GK-B-PATH-001, GK-A-UC-002, GK-ADR-003, GK-ADR-021.

### 6.2 Gateway-routed call, 2026-07-28

```mermaid
sequenceDiagram
  participant Agent
  participant GW as MCP Gateway
  participant Engine as Activated bundle and shared engine
  participant Down as Downstream MCP server
  participant Ev as Evidence custody
  Agent->>GW: POST tools/call with 2026-07-28 metadata and required headers
  GW->>GW: Validate identity audience scope. Do not treat headers as the body.
  GW->>Engine: Compare tool definition, validate arguments, decide
  alt mandatory check cannot complete
    Engine-->>GW: INDETERMINATE or deny
    GW-->>Agent: Not allowed
  else REQUIRE_HITL
    GW-->>Agent: Pause. Approval bound to the exact transaction.
  else ALLOW
    GW->>Down: Call with separate downstream credential
    GW->>Ev: Durable evidence handoff. Approved boundary.
    GW-->>Agent: Correlated result only if required evidence handoff succeeded
  end
```

Trace: GK-B-PATH-002, GK-ADR-004, GK-ADR-006, GK-ADR-023, GK-ADR-030. Evidence is handed off durably before the governed outcome is acknowledged. GK-ADR-032 approved.

### 6.3 Legacy 2025-11-25 client

A 2025-11-25 client starts with `initialize` and `notifications/initialized`. If the legacy Streamable HTTP server uses sessions, `MCP-Session-Id` may appear. The gateway and Governance MCP Server handle that era as 2025-11-25. They do not require 2026-07-28 per-request metadata from that client, and they do not attach a legacy session to a 2026-07-28 client. GK-ADR-030, GK-A-AC-019.

### 6.4 Bridge-mediated stdio

```mermaid
sequenceDiagram
  participant Agent
  participant Bridge as Managed bridge
  participant Local as Local stdio MCP server
  participant Engine as Shared engine
  Agent->>Bridge: Tool call the bridge is configured to mediate
  Bridge->>Engine: Governed decision
  alt allowed
    Bridge->>Local: stdio JSON-RPC to the mediated server
    Local-->>Bridge: Result
    Bridge-->>Agent: Result
  else denied or check failed
    Bridge-->>Agent: Not allowed
  end
  Agent->>Local: Unmediated local call
  Note over Agent,Local: Uncovered. Not gateway-enforced.
```

The bridge credential mechanism is not specified here. GK-ADR-037 is approved and does not invent credentials. HTTP bearer-token rules are not assumed for stdio. If the bridge is absent or bypassed, the path is not gateway-enforced.

### 6.5 REST or SDK pre-check

The application may call REST or an SDK, receive a GIC decision, and then call the tool itself. If the application skips the call, GateKeeper does not intercept execution. The path stays SDK-integrated. GK-B-PATH-004, GK-A-FR-012.

### 6.6 Event telemetry

The platform emits an event after or beside execution. GateKeeper records monitoring evidence. It does not claim prevention. GK-B-PATH-005, GK-ADR-043.

---

## 7. Data flows

### 7.1 Decision flow

Every pattern maps principal, asset, action and data context to the GIC and receives one decision vocabulary: `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, `INDETERMINATE`. Those values are product contract values. GK-ADR-009, GK-A-CAP-004.

On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval.

The digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4 over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical manifest form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. Runtime comparison and approval invalidation are required.

### 7.2 Evidence flow — approved custody boundary

Approved: the runtime capture point hands evidence to custody and does not treat gateway-local logs as the evidence store. Custody, verification, retention and independent audit access sit behind controls the producing runtime cannot use to rewrite history. Acknowledged evidence is not lost. GK-ADR-032 approved. GK-ADR-024 approved for the integrity bar. This artefact is approved. Approval of this artefact does not close its open queries.

```mermaid
flowchart LR
  Call[Governed call] --> Capture[Runtime capture]
  Capture -->|durable handoff| Custody[Evidence custody]
  Custody --> Verify[Independent verification]
  Capture -->|handoff fails| Fail[Do not report successful governed execution]
```

If the handoff fails, the outcome is not reported as a successful governed execution. GK-A-FR-021, GK-A-AC-017. GK-ADR-032 is approved. Artefact G is approved. Approval of artefact G does not close its open queries by that decision. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.

Default evidence minimises prompts and payloads. GK-ADR-014.

### 7.3 Bundle flow

Control plane publishes a signed bundle. Gateway or bridge verifies signature and version, then activates it. A failed verification does not activate the bundle and does not allow a mandatory check to be skipped. GK-ADR-018, GK-ADR-023.

---

## 8. Physical and deployment architecture

### 8.1 Hosting models

Approved hosting set: vendor-managed SaaS as the default offer; client-managed cloud, private or on-premises, and hybrid as supported alternatives. GK-ADR-039.

| Model | Control plane | Gateway and bridge | Enforcement note |
| --- | --- | --- | --- |
| Vendor-managed SaaS | Provider-hosted | Optional, in the client network or cloud, only where interception or private connectivity is required | A SaaS control plane with no customer-side enforcement point is not gateway enforcement of client tool traffic. |
| Client-managed cloud | Client cloud account | Client cloud, near the workload | Same mode rules. |
| Private or on-premises | Client infrastructure | Client infrastructure | Restricted networks included. |
| Hybrid | Provider or client | Close to workloads and tools | Outbound connectivity, bundle distribution and evidence routing must be designed. Custody boundary approved. Residency stays open. |

No client is required to use Kubernetes. Gateway placement may be a container or a VM package. GK-REQ-0008, blueprint section 24.2.

Connectivity preference from the blueprint: client-side components use outbound TLS to the control plane. Inbound internet access into the client network is not required. GK-REQ-0196. Residency regions and key ownership remain open.

### 8.2 Deployment profiles

| Profile | Components | Honest label |
| --- | --- | --- |
| Starter governance | Control plane, Governance MCP Server, registry, policy, evidence bar | Not runtime-enforced. GK-ADR-029. |
| Runtime governance | Starter plus gateway and, where needed, bridges | Gateway-enforced only for controlled paths. |
| Enterprise governance | Control plane, distributed gateways, evidence custody, selected connectors | Same mode rules. |
| Sovereign or disconnected | Client-hosted control plane, local enforcement, offline bundles | Disconnected-mode degraded behaviour is approved. GK-ADR-040. Mandatory checks still fail closed. GK-ADR-023. The exact offline revocation channel stays undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |

Profiles are packaging, not separate products. GK-REQ-0191.

### 8.3 What is mandatory to deploy

| Component | Deploy rule |
| --- | --- |
| Core control plane, including Governance MCP Server, registry, policy and the mandatory evidence bar | Required |
| MCP Gateway | Only where interception is required or a private enforcement boundary is needed |
| Managed bridge | Where stdio, private, legacy or non-MCP tools must be mediated |
| REST, SDK, event connector | Only for the integrations the client uses |
| Advanced analytics | Optional, provided the minimum assurance baseline remains. GK-ADR-025. |

Absence of a gateway is not an enforcement claim. GK-ADR-029.

---

## 9. Negative paths

| ID | Failure | Architecture behaviour | Trace |
| --- | --- | --- | --- |
| GK-B-FLOW-001 | Agent calls a tool directly, bypassing gateway and bridge | Call is not gateway-enforced. Downstream ACL, egress, workload identity or bridge must deny it, or coverage reporting marks it uncovered. | GK-ADR-008, GK-A-UC-015, GK-B-TB-010 |
| GK-B-FLOW-002 | Identity, audience, scope, policy or manifest check cannot complete | Do not allow. Do not convert `INDETERMINATE` to `ALLOW`. | GK-ADR-023, GK-A-AC-013 |
| GK-B-FLOW-003 | Gateway would forward the inbound bearer token | Forbidden. Downstream call uses a separate credential. | GK-ADR-004, GK-B-TB-005, GK-A-AC-014 |
| GK-B-FLOW-004 | Evidence handoff fails | Do not report successful governed execution. Custody boundary is approved. | GK-ADR-032 approved, GK-A-AC-017 |
| GK-B-FLOW-005 | Approval parameter changes | Previous approval is invalid. | GK-ADR-006, GK-A-AC-015 |
| GK-B-FLOW-006 | Bundle signature or version check fails | Do not activate. Mandatory checks fail closed. | GK-ADR-018, GK-ADR-023 |
| GK-B-FLOW-007 | SDK or telemetry path is labelled runtime-enforced | Reject the label. | GK-ADR-021, GK-A-AC-006, GK-A-AC-007 |
| GK-B-FLOW-008 | Cross-tenant access | Deny. | GK-ADR-011, GK-B-TB-008 |
| GK-B-FLOW-009 | 2026-07-28 client presented with legacy session requirements, or the reverse | Reject the era mismatch. Do not invent a session feature. | GK-ADR-030, GK-A-AC-019 |

---

## 10. Trace summary

| Architecture element | Requirements | Decisions | Artefact A |
| --- | --- | --- | --- |
| Shared engine | GK-REQ-0022 | GK-ADR-001 | GK-A-CAP-004, GK-A-FR-003 |
| Control and data planes | GK-REQ-0024, GK-REQ-0048 | GK-ADR-002 | GK-A-CAP-005, GK-A-FR-005 |
| Governance MCP Server and Gateway | GK-REQ-0021, GK-REQ-0023 | GK-ADR-003 | GK-A-CAP-002, GK-A-CAP-003 |
| Five patterns and four modes | GK-REQ-0025, GK-REQ-0034 | GK-ADR-021, GK-ADR-022 | GK-A-FR-006 to GK-A-FR-013 |
| Bypass controls | GK-REQ-0027, GK-REQ-0040 | GK-ADR-008 | GK-A-FR-025, GK-A-UC-015 |
| Non-passthrough | GK-REQ-0143 | GK-ADR-004 | GK-A-FR-018 |
| Fail closed | GK-REQ-0146 | GK-ADR-023 | GK-A-FR-017 |
| Evidence integrity | GK-REQ-0124, GK-REQ-0125 | GK-ADR-024 | GK-A-FR-021 |
| Evidence custody | GK-REQ-0024 | GK-ADR-032 approved | GK-A-CAP-005 |
| Dual-era MCP | GK-REQ-0162 | GK-ADR-030 | GK-A-FR-022 |
| No client technology mandate | GK-REQ-0003 | GK-ADR-010, GK-ADR-027 | GK-A-FR-001 |
| Hosting | GK-REQ-0193 | GK-ADR-039 | GK-A-CAP-022 |
| Starter privileged-action catalogue | GK-REQ-0169 | GK-ADR-036 approved | GK-A-FR-015 |
| Telemetry duration | GK-REQ-0039 | GK-ADR-043 | GK-A-FR-014 |

---

## 11. Dependencies, open questions, risks and approval gate

### 11.1 Dependencies

| Dependency | Effect on this architecture |
| --- | --- |
| Approved requirements baseline | Used. |
| Artefact A | Used as input. Not revised. Artefact A is approved. Approval of artefact A does not close its open queries. |
| GK-ADR-032 | Custody boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Engine box is logical. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-037 | Approved. Bridge shown. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Pinning and HITL invalidation required. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. |
| GK-ADR-040 | Approved. Disconnected profile shown. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Separate downstream credential required. Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Tool discovery and invocation are in the gateway view. Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-043 time limit | Telemetry shown as transitional. Duration not drawn. |

### 11.2 Open questions

| ID | Question | Why it stays open |
| --- | --- | --- |
| GK-B-OQ-001 | Approve or replace the evidence capture and custody boundary. | Closed. GK-ADR-032 was approved on 22 December 2026 by the enterprise architect. That approval does not approve artefacts B or G. |
| GK-B-OQ-002 | Which actions require a controlled path? | Closed. GK-ADR-036 starter catalogue approved on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-B-OQ-003 | What is the telemetry-only time limit? | GK-ADR-043. |
| GK-B-OQ-004 | How does a bridge credential and supervise stdio and private tools, and what is the failure behaviour? | GK-ADR-037 is approved. Credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. |
| GK-B-OQ-005 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. | GK-ADR-041. |
| GK-B-OQ-006 | Which MCP operations beyond `tools/list` and `tools/call` are in gateway enforcement scope? | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-B-OQ-007 | What offline revocation behaviour applies when disconnected? | Closed for degraded behaviour. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |
| GK-B-OQ-008 | When is the HMAC key named? The concrete canonical form is published. The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. | GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. That approval does not approve this artefact. |

### 11.3 Risks

| Risk | Architecture response |
| --- | --- |
| Diagram read as universal interception | Each path states its limit. Bypass path is explicit. |
| SaaS control plane treated as enforcement of client tools | Hosting table denies that claim without a controlled customer-side path. |
| Evidence recommendation treated as artefact approval | GK-B-TB-007 and section 7.2 record the approved boundary. This artefact is approved. Approval of this artefact does not close its open queries. |
| Dual-era gateway applies one session model to both revisions | GK-B-FLOW-009. |
| Compact packaging erases plane or engine boundaries | Logical components remain distinct even if deployable units are few. GK-ADR-026. |
| Inventing further production action names beyond the approved starter catalogue | Classification uses the five approved classes only. GK-ADR-036. |

### 11.4 Approval gate for artefact B

**Gate:** Artefact B approval.
**Entry:** This document exists, traces to the approved baseline and artefact A, and does not produce artefacts C–Q.
**Approver:** Enterprise architect. Security architect concurrence on trust boundaries, bypass, fail-closed, non-passthrough, and the evidence boundary.
**Exit criteria:**

1. Logical architecture, physical and deployment architecture, plane views, and trust boundaries are present.
2. Governance MCP Server, MCP Gateway, shared engine, REST, SDKs, events, webhooks, and managed bridges are present.
3. Four modes and five patterns are present, with the honest interception limit of each.
4. Runtime enforcement is not claimed without a controlled path.
5. No client technology is mandated.
6. Protocol behaviour is distinguished from product extensions. No MCP method, header, or session feature is invented.
7. GK-ADR-032 is approved. That approval does not approve this artefact or artefact G.
8. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-040 is approved and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
9. The starter privileged-action catalogue is approved. The telemetry-only time limit remains open.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** C — MCP Server and MCP Gateway design. Not produced in this task.

---

## 12. Decisions left unlocked

| Decision | Status in this artefact |
| --- | --- |
| GK-ADR-032 Evidence custody boundary | Approved. Capture-and-handoff boundary locked. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 Policy engine selection | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 Mandatory enforcement threshold | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 Stdio and private-tool enforcement design | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 Canonical manifest and parameter digest | Approved by the enterprise architect on 22 December 2026. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. |
| GK-ADR-040 Disconnected-mode degraded behaviour | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 Downstream token exchange and proof-of-possession | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 Gateway MCP operation scope | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Telemetry-only time limit | Unset. GK-ADR-043 locks only the transitional rule. |
