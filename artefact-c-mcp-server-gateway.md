# Artefact C — MCP Server and MCP Gateway Design

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:**
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-b-architecture.md`

**Baseline check:** Artefacts A and B were compared with the approved baseline. No contradiction was found. Artefacts A and B were not revised.
**This artefact does not produce artefacts D–Q, service designs, or implementation code.**

Identifiers in this artefact are stable: `GK-C-FLOW`, `GK-C-ERR`, `GK-C-TOOL`.

---

## 1. Purpose

This design specifies the two MCP roles:

- Governance MCP Server: pull/query governance. A successful query is advisory. It does not prove that a later tool call was intercepted. GK-ADR-003, GK-A-FR-009, GK-B-PATH-001.
- MCP Gateway: runtime interception of MCP traffic that reaches it. It does not intercept traffic it does not receive. GK-ADR-003, GK-A-FR-010, GK-B-PATH-002.

Both roles use the shared governance intelligence engine. GK-ADR-001, GK-B-CMP-004.

Protocol revisions, designed separately:

- MCP **2026-07-28**, looked up on 22 December 2026.
- MCP **2025-11-25**, looked up on 22 December 2026, as the dual-era legacy revision. GK-ADR-030.

GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. A remote HTTP gateway is not claimed to intercept stdio. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve this artefact. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. The telemetry-only time limit stays open. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.

---

## 2. Official sources

Looked up on 22 December 2026.

| Revision | Source | Used for |
| --- | --- | --- |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28 | Protocol overview; tools, resources and prompts are server features. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/basic/index | JSON-RPC requests, results, `resultType`, error codes `-32020` `HeaderMismatch`, `-32021` `MissingRequiredClientCapability`, `-32022` `UnsupportedProtocolVersion`. Implementations must not emit a reserved code that this revision does not define. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning | Per-request version; `server/discover`; `UnsupportedProtocolVersionError`; dual-era compatibility with handshake revisions. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http | POST endpoint; required `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name`; `Mcp-Param-{Name}` when the tool schema marks `x-mcp-header`; header-body mismatch is `HeaderMismatch`; unknown method is HTTP `404` and `-32601`; invalid `Origin` is HTTP `403`; SSE response stream; closing the stream cancels the request; `Last-Event-ID` resumability is not supported. Legacy session header is referred to as `Mcp-Session-Id` on this page. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio | Subprocess transport; no header layer; cancellation by `notifications/cancelled`. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/basic/utilities/cancellation | Streamable HTTP cancellation is stream close. stdio cancellation is `notifications/cancelled`. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/server/tools | `tools/list`, `tools/call`; annotations untrusted unless from a trusted server. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/server/resources | `resources/list`, `resources/read`, `resources/templates/list`. Resource updates use `subscriptions/listen`. Missing resource uses `-32602`. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/server/prompts | `prompts/list`, `prompts/get`. Prompts are a protocol feature. GateKeeper governance prompt names are not protocol methods. |
| 2026-07-28 | https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization | HTTP authorization optional; audience validation; no token passthrough; stdio should use environment credentials. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25 | Stateful connections; capability negotiation. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle | `initialize`, `notifications/initialized`, version negotiation in the handshake. If the server does not support the requested version it responds with another version it supports. The client disconnects if it cannot use that version. An example unsupported-version error uses `-32602`. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/basic/transports | Streamable HTTP POST and optional GET SSE; optional `MCP-Session-Id`; `MCP-Protocol-Version` on subsequent requests; unsupported version header is HTTP `400`; invalid `Origin` is HTTP `403`; `Last-Event-ID` resumption may be offered; disconnection is not cancellation. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/server/tools | `tools/list`, `tools/call`; protocol errors versus tool results with `isError`. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/server/resources | `resources/list`, `resources/read`, `resources/templates/list`, `resources/subscribe`. Resource not found uses `-32002` on this revision. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/server/prompts | `prompts/list`, `prompts/get`. Invalid prompt name or missing required arguments: servers SHOULD return `-32602`. Internal errors: servers SHOULD return `-32603`. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/cancellation | `notifications/cancelled`; `initialize` must not be cancelled. |
| 2025-11-25 | https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization | Same HTTP audience and passthrough rules; stdio should not follow the HTTP authorization specification. |

No method, header, or session feature outside these sources is introduced.

---

## 3. Role split

| Role | Speaks MCP as | Decision use | Enforcement claim |
| --- | --- | --- | --- |
| Governance MCP Server | Server to the querying client | Shared engine returns a GIC decision or governance information | Advisory. GK-B-CMP-002. |
| MCP Gateway | Server to the calling client, and client to the downstream MCP server | Shared engine or activated signed bundle decides before downstream execution | Gateway-enforced only for traffic that reaches the gateway and cannot bypass it. GK-B-CMP-003, GK-B-TB-003. |

The gateway is dual-era. It presents one era to the client and one era to the downstream server only when both sides support a compatible revision. It does not translate a 2026-07-28 client onto a legacy session, and it does not require a 2025-11-25 client to send 2026-07-28 metadata. If the downstream server’s era cannot be determined safely, the gateway does not forward the call. GK-ADR-030.

stdio is not a remote gateway transport. The managed bridge is the only stdio enforcement point. Unmediated stdio is not intercepted. GK-ADR-037 is approved. A remote HTTP gateway is not claimed to intercept stdio. The bridge credential model stays to be designed. Credentials are not invented. GK-B-TB-004.

---

## 4. Scope of gateway inspection

This section publishes the in-scope and out-of-scope operation list for MCP **2026-07-28** and legacy **2025-11-25**. Blueprint section 4.2 limits gateway inspection to tool discovery and invocation, and to relevant resource operations where those operations are in scope. The approved gateway method-scope rules put `tools/list` and `tools/call` in enforcement scope for traffic routed through the gateway, including comparison of the tool definition with the approved baseline. GK-A-FR-035, GK-REQ-0045, GK-ADR-042.

An operation is in enforcement scope only where those sources support that placement. Where the sources do not support enforcement scope, the operation is out of scope and is not enforced. Out-of-scope operations are not described as enforced. No method, header, or error code outside the cited sources is introduced.

The list applies to traffic that reaches the gateway, and to stdio traffic that a managed bridge actually mediates. Traffic the gateway or bridge does not receive is not enforced. GK-ADR-008, GK-ADR-037.

### 4.1 In-scope operations

| Operation | 2026-07-28 | 2025-11-25 | Enforcement |
| --- | --- | --- | --- |
| `tools/list` | In scope | In scope | Gateway enforcement covers discovery for traffic routed through the gateway. Returned tool definitions are compared with the approved baseline. A match is not a safety proof. GK-ADR-007. |
| `tools/call` | In scope | In scope | Gateway enforcement covers invocation for traffic routed through the gateway. The tool definition used for invocation is compared with the approved baseline. Product tool names are invoked through this method. They are not MCP methods. GK-ADR-031. |

**In-scope count:** 2 operations, on both supported revisions.

### 4.2 Out-of-scope operations

These operations are out of enforcement scope. They are not enforced. Blueprint section 4.2 inspects relevant resource operations only where they are in scope. No approved source places the resource, prompt, subscription, or multi round-trip operations below in enforcement scope. Product HITL is not MCP elicitation and is not 2026-07-28 multi round-trip. GK-ADR-006.

| Operation or handling | 2026-07-28 | 2025-11-25 | Placement |
| --- | --- | --- | --- |
| `resources/list` | Out of scope. Not enforced. | Out of scope. Not enforced. | Resource discovery is not tool discovery. |
| `resources/read` | Out of scope. Not enforced. | Out of scope. Not enforced. | A resource read is not a `tools/call`. |
| `resources/templates/list` | Out of scope. Not enforced. | Out of scope. Not enforced. | Template listing is a resource operation. |
| `prompts/list` | Out of scope. Not enforced. | Out of scope. Not enforced. | Prompt discovery is not tool discovery. |
| `prompts/get` | Out of scope. Not enforced. | Out of scope. Not enforced. | Prompt retrieval is not tool invocation. |
| `subscriptions/listen` | Out of scope. Not enforced. Resource updates use this stream. | Not this revision’s subscription method. | Subscription streams are not in enforcement scope. |
| Resource updates on `subscriptions/listen` | Out of scope. Not enforced. | Not this revision’s subscription mechanism. | A resource update on that stream is not tool enforcement. |
| `resources/subscribe` | Not this revision’s subscription method. | Out of scope. Not enforced. | Legacy resource subscription is not enforced. |
| `notifications/resources/updated` | Not named as a separate 2026-07-28 method in the local resources citation. Updates on `subscriptions/listen` are out of scope. | Out of scope. Not enforced. Arrives after `resources/subscribe`. | A resource-update notification is not tool enforcement. |
| Multi round-trip `InputRequiredResult` | Out of scope. Not enforced. Not used as GateKeeper HITL. | Not this revision’s MRTR model. | Multi round-trip handling is not product HITL and is not enforced. |
| MCP elicitation | Out of scope. Not enforced. Not product HITL. | Out of scope. Not enforced. Not product HITL. | GK-ADR-006. No elicitation method name is added here. |
| Server-initiated requests on SSE | Not used on this revision. `InputRequiredResult` replaces them. Those replacements are out of scope and not enforced. | Out of scope. Not enforced. May occur on SSE in this revision. | Server-initiated requests are not tool invocation enforcement. |

**Out-of-scope count, 2026-07-28:** 9. `resources/list`, `resources/read`, `resources/templates/list`, `prompts/list`, `prompts/get`, `subscriptions/listen`, resource updates on that stream, multi round-trip `InputRequiredResult`, and MCP elicitation.

**Out-of-scope count, 2025-11-25:** 9. `resources/list`, `resources/read`, `resources/templates/list`, `prompts/list`, `prompts/get`, `resources/subscribe`, `notifications/resources/updated`, MCP elicitation, and server-initiated requests on SSE.

An operation that the cited sources do not name is not added to the in-scope list. It is not enforced.

### 4.3 Protocol handling that is not an enforcement claim

The gateway follows the selected revision’s lifecycle, streaming, and cancellation rules. That handling is required to speak the revision. It is not an enforcement claim for the operations in section 4.2, and it is not a substitute for `tools/list` and `tools/call` enforcement.

| Handling | 2026-07-28 | 2025-11-25 |
| --- | --- | --- |
| Version and discovery | No `initialize`. Each request carries protocol version. Servers implement `server/discover`. | `initialize`, then `notifications/initialized`. |
| Streamable HTTP | POST. Mirrored headers may route. The JSON-RPC body remains the source of truth. Closing the SSE response stream cancels that request. `Last-Event-ID` resumability is not supported. | POST, and GET may open SSE. `MCP-Session-Id` may be used. Disconnection is not cancellation. `Last-Event-ID` resumption only if that revision’s server offers it. |
| stdio cancellation | `notifications/cancelled`. | `notifications/cancelled`. `initialize` must not be cancelled. |
| Headers | Do not invent headers. `Mcp-Name` is required for `tools/call`. The cited Streamable HTTP sources also require `Mcp-Name` for `resources/read` and `prompts/get`. Following that header rule is not enforcement of those out-of-scope methods. | `MCP-Protocol-Version` on subsequent requests. This design does not copy 2026-07-28 mirrored-header rules onto this revision. |

### 4.4 Error behaviour for out-of-scope and unsupported methods

Error behaviour is stated only where an existing decision or a cited specification already defines it.

| Condition | 2026-07-28 | 2025-11-25 |
| --- | --- | --- |
| Unknown method | HTTP `404` and JSON-RPC `-32601`. Cited Streamable HTTP specification. | JSON-RPC method error of that revision. The local citation does not name the code. No code is invented here. |
| Unsupported protocol version | `UnsupportedProtocolVersionError` `-32022`. On HTTP, `400 Bad Request`. GK-C-ERR-001. | Handshake and `MCP-Protocol-Version` behaviour already recorded in GK-C-ERR-001. `-32022` is not a 2025-11-25 error. |
| Resource not found, if a resource exchange is handled | `-32602`. This revision must not emit `-32002`. Clients of earlier servers may still see `-32002`. | `-32002`. |
| Prompt error, if a prompt exchange is handled | The prompts specification says servers SHOULD return `-32602` for an invalid prompt name or missing required arguments, and `-32603` for internal errors. | Same SHOULD language on the 2025-11-25 prompts specification. |
| Protocol-valid out-of-scope method reaches the gateway | Rejected by the gateway. Not forwarded. Error code unnamed until a citation names one. The exchange is not described as enforced. This rejection is separate from the unknown-method rule. HTTP `404` and `-32601` are not applied to this case. GK-ADR-044. | Rejected by the gateway. Not forwarded. Error code unnamed until a citation names one. The exchange is not described as enforced. This rejection is separate from the unknown-method rule. The 2026-07-28 unknown-method response is not copied onto this revision. GK-ADR-044. |

GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve this artefact. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.

---

## 5. Governance MCP Server — product tools

Blueprint section 4.1 names are illustrative product tools. They are invoked through the protocol method `tools/call`. They are not MCP methods. GK-ADR-031, GK-A-FR-023.

The following product names are **proposed**. Approval of artefact C does not close GK-C-OQ-001. They are not locked.

| ID | Proposed product tool name | Purpose | Mutation |
| --- | --- | --- | --- |
| GK-C-TOOL-001 | `register_agent` | Register an agent | Privileged mutation |
| GK-C-TOOL-002 | `get_agent_governance_status` | Read governance status and mode | Read |
| GK-C-TOOL-003 | `evaluate_policy` | Request a deterministic policy decision | Read of a decision; not downstream execution |
| GK-C-TOOL-004 | `assess_action_risk` | Request contextual risk | Read |
| GK-C-TOOL-005 | `verify_tool_manifest` | Compare a tool definition with an approved baseline | Read |
| GK-C-TOOL-006 | `request_hitl_approval` | Request a transaction-bound approval | Mutation of approval state |
| GK-C-TOOL-007 | `check_approval_status` | Read approval status | Read |
| GK-C-TOOL-008 | `get_allowed_actions` | Read allowed actions | Read |
| GK-C-TOOL-009 | `report_security_incident` | Report an incident | Mutation |
| GK-C-TOOL-010 | `get_governance_evidence` | Retrieve evidence references | Read |

Read-only resources, if used, stay separate from privileged mutation tools. GK-REQ-0043. Proposed read-only resource subjects, still pending GK-C-OQ-001: approved policy catalogue, agent governance profile, tool trust record, risk definitions, approved capability catalogue. Resource URIs are not invented here.

A client that calls these product tools has queried GateKeeper. If that client then calls a downstream tool outside the gateway or bridge, the downstream call is not gateway-enforced. GK-A-UC-002.

Schemas, authorisation, and final names stay open under GK-C-OQ-001 and later interface artefacts. Approval of artefact C does not close GK-C-OQ-001. Product tool names stay proposed and are not frozen.

---

## 6. Version, session, and discovery

### 6.1 MCP 2026-07-28

There is no `initialize` handshake and no protocol session. Each request carries `io.modelcontextprotocol/protocolVersion` in `_meta`. On Streamable HTTP, `MCP-Protocol-Version` must match the body. `Mcp-Method` is required. `Mcp-Name` is required for `tools/call`. The cited Streamable HTTP sources also require `Mcp-Name` for `resources/read` and `prompts/get`. Those two methods are out of enforcement scope. Following the header rule is not an enforcement claim for them. If the approved tool schema marks a parameter with `x-mcp-header`, the matching `Mcp-Param-{Name}` header is required and must match the body. A mismatch is rejected with `400 Bad Request` and `HeaderMismatch` (`-32020`). The gateway reads the body. Mirrored headers are not an enforcement proof by themselves. An invalid `Origin` header is rejected with HTTP `403`.

Servers must implement `server/discover`. A client may call it, or may send another request and handle `UnsupportedProtocolVersionError` (`-32022`). The Governance MCP Server and the gateway, when speaking 2026-07-28, implement `server/discover` and reject an unsupported version with that error.

`tools/list` is discovery of tools. The gateway, for traffic it receives, compares returned tool definitions with the approved baseline before treating the list as acceptable for later invocation. A hash or schema match is not proof the tool is safe. GK-ADR-007. The digest rules are approved, including that a hash match is not a safety proof. The chosen canonical form is RFC 8785. The chosen digest is SHA-256 from NIST FIPS 180-4, computed over that form. Protection is HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact.

### 6.2 MCP 2025-11-25

The client sends `initialize` with its protocol version, capabilities, and client information. The server responds with its version and capabilities. The client then sends `notifications/initialized`. Requests other than the handshake rules of that revision are not treated as initialised traffic.

On Streamable HTTP, the server may assign `MCP-Session-Id` on the initialize response. If it does, later requests carry that header. A request that omits a required session header is rejected with HTTP `400`. A request for a terminated session is rejected with HTTP `404`, and the client starts a new session with `initialize`. `MCP-Protocol-Version` is sent on subsequent requests. An unsupported version header is rejected with HTTP `400`. An invalid `Origin` header is rejected with HTTP `403`.

The 2026-07-28 Streamable HTTP page refers to the legacy session header as `Mcp-Session-Id`. HTTP header names are case-insensitive on that revision. This design uses `MCP-Session-Id` when citing the 2025-11-25 transports page.

`tools/list` and `tools/call` are available after the handshake. The gateway does not apply 2026-07-28 `server/discover` or per-request `_meta` requirements to a 2025-11-25 client.

### 6.3 Era detection

The gateway and Governance MCP Server are dual-era. Era selection follows the 2026-07-28 versioning specification:

- A request carrying modern per-request `_meta` is served statelessly as 2026-07-28.
- An `initialize` request selects legacy semantics, scoped to the stdio process or, on HTTP, the legacy session.
- Both eras may be served concurrently on the same endpoint.
- A 2026-07-28 client is not answered with a legacy session requirement.
- A 2025-11-25 client is not rejected merely because it did not send 2026-07-28 `_meta` fields.

Because these endpoints are dual-era, they do not use the “modern only” rejection path for a legacy client. A dual-era client that probes a legacy downstream server follows the official fallback in the versioning specification. GateKeeper does not invent a compatibility header. An era the endpoint cannot serve is rejected. GK-C-ERR-002.

---

## 7. Protocol flows

### 7.1 Governance MCP Server query, 2026-07-28

```mermaid
sequenceDiagram
  participant Client
  participant Gov as Governance MCP Server
  participant Engine as Shared engine
  Client->>Gov: Optional server/discover
  Gov-->>Client: Supported versions and capabilities
  Client->>Gov: tools/list
  Gov-->>Client: Proposed product tools only
  Client->>Gov: tools/call for a proposed product tool
  Gov->>Engine: GIC context
  Engine-->>Gov: Decision or governance result
  Gov-->>Client: tools/call result
  Note over Client: Later downstream call outside the gateway is not enforced
```

Trace: GK-C-FLOW-001, GK-ADR-003, GK-ADR-031, GK-B-PATH-001.

### 7.2 Governance MCP Server query, 2025-11-25

The client completes `initialize` and `notifications/initialized`, then `tools/list` and `tools/call`. The same product tools may be offered. The handshake is required. GK-C-FLOW-002.

### 7.3 Gateway `tools/list`, both eras

1. Accept only traffic that arrives at the gateway.
2. Determine era. Reject unsupported version or era mismatch.
3. On HTTP, validate the inbound token for the gateway audience. Do not forward it. GK-ADR-004.
4. Forward `tools/list` to the approved downstream server using a separate downstream credential. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
5. Compare returned tool definitions with the approved baseline. On mismatch, do not present the changed tool as approved. GK-ADR-007.
6. Return a protocol-valid `tools/list` result for the client’s era.
7. Hand off evidence. If required evidence handoff fails, do not report success. GK-ADR-032 approved. GK-A-AC-017.

GK-C-FLOW-003.

### 7.4 Gateway `tools/call`, both eras

1. Accept only traffic that arrives at the gateway.
2. Determine era and validate version handling for that era.
3. Validate identity, audience, scope, and expiry independently. The credential rules are approved, including audience validation when HTTP authorization is used. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
4. Resolve the approved downstream server.
5. Compare the tool definition used for invocation with the approved baseline. Mismatch: do not execute. GK-ADR-007.
6. Validate arguments against the approved schema. Schema comparison uses the approved baseline. The digest rules are approved. The chosen digest is SHA-256 from NIST FIPS 180-4, computed over the RFC 8785 canonical form. Protection is HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact.
7. Obtain a deterministic decision from the shared engine or the activated bundle. An LLM is not the final authority. GK-ADR-005. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval.
8. If the decision is `DENY`, `QUARANTINE`, or `INDETERMINATE`, do not call downstream. `INDETERMINATE` is not allow. GK-ADR-023.
9. If the decision is `REQUIRE_HITL`, pause. Do not call downstream until a bound approval exists. GK-ADR-006.
10. If the decision is `ALLOW`, call downstream with a separate credential. Never forward the inbound bearer token.
11. Validate the output as a product control. Return a correlated protocol response for the client’s era.
12. Hand off evidence before reporting successful governed execution. Evidence is handed off durably before the governed outcome is acknowledged. GK-ADR-032 approved.

GK-C-FLOW-004. Trace: GK-REQ-0044, GK-B-CMP-003, GK-A-CAP-003.

### 7.5 HITL pause

Product HITL is not MCP elicitation and is not 2026-07-28 multi round-trip. GK-ADR-006. Multi round-trip handling and MCP elicitation are out of enforcement scope and are not enforced. Section 4.2. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve this artefact. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.

On a gateway path, `REQUIRE_HITL` stops downstream execution. The approval binds agent, user or delegation context, tool, target, parameter digest, policy version, expiry, and transaction, plus the blueprint section 8 bindings. A changed bound parameter invalidates the approval. On 22 December 2026 the enterprise architect chose RFC 8785, SHA-256 from NIST FIPS 180-4 computed over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact.

How the waiting client is informed must use a protocol-valid response for that client’s revision. This artefact does not invent a header or method for that wait. The approval record itself is a product object. GK-C-FLOW-005.

An advisory client that receives `REQUIRE_HITL` from the Governance MCP Server and then calls the tool directly is not gateway-enforced. GK-ADR-006.

### 7.6 Bridge and stdio

The remote HTTP gateway does not receive unmediated stdio. The managed bridge is the only stdio enforcement point. It applies the same shared-engine decision to traffic it mediates. Unmediated stdio is uncovered and is not gateway-enforced. GK-C-FLOW-006, GK-B-PATH-003.

stdio cancellation uses `notifications/cancelled` on both supported revisions. The bridge credential model is not designed here. GK-ADR-037 is approved and does not invent credentials. HTTP bearer rules are not applied to stdio as if the protocol required them.

---

## 8. Streaming, cancellation, and interruption

The gateway method-scope rules are approved. The gateway follows the selected revision's streaming and cancellation rules. It does not invent headers. On Streamable HTTP, mirrored headers may be used for routing, and the JSON-RPC body remains the source of truth.

### 8.1 2026-07-28 Streamable HTTP

Each request is a POST. The response is a JSON object or a request-scoped SSE stream. The gateway, when it streams, preserves that choice as a protocol intermediary and does not invent a stream. Closing the SSE response stream cancels that request. `notifications/cancelled` is not the Streamable HTTP cancellation signal in this revision. `Last-Event-ID` resumability is not supported. A broken stream loses the in-flight request; the client re-issues with a new request ID.

If the gateway has already sent a downstream `tools/call` and the client stream then closes, the gateway treats the client request as cancelled and does not report a successful governed result to that closed stream. Whether the downstream call can be stopped depends on the downstream server. The gateway records the interruption. It does not claim the downstream side effect was rolled back unless that fact is observed.

GK-C-FLOW-007.

### 8.2 2025-11-25 Streamable HTTP

The client may receive a JSON response or an SSE stream. The client may also open GET for SSE. The server may assign `MCP-Session-Id`. Streams may be resumable with `Last-Event-ID` if the server offers resumption. Disconnection is not cancellation. Cancellation is `notifications/cancelled`. `initialize` must not be cancelled.

The gateway, on a legacy session, preserves `MCP-Session-Id` behaviour for that era only. It does not add `MCP-Session-Id` to a 2026-07-28 exchange.

GK-C-FLOW-008.

### 8.3 stdio

Both revisions use `notifications/cancelled` on stdio. Only the bridge sees mediated stdio. GK-C-FLOW-009.

---

## 9. Error behaviour

Product denials are not given a newly invented MCP error code. 2026-07-28 reserves `-32020` to `-32099` for specification-defined codes. This design does not allocate a code in that range.

For a `tools/call` that GateKeeper refuses, the proposed product mapping, which stays open under GK-C-OQ-001, is a protocol-valid `tools/call` result with `isError` set, so the refusal is not reported as a successful tool execution. Protocol failures use the error behaviour of the client’s revision.

| ID | Condition | 2026-07-28 behaviour | 2025-11-25 behaviour | Trace |
| --- | --- | --- | --- | --- |
| GK-C-ERR-001 | Unsupported protocol version | `UnsupportedProtocolVersionError` `-32022`. On HTTP, `400 Bad Request`. The client retries with a mutually supported version or surfaces an error. | Handshake: if the requested version is unsupported, the server responds with another version it supports. The client disconnects if it cannot use that version. The lifecycle example uses `-32602`. On HTTP, an unsupported `MCP-Protocol-Version` is `400 Bad Request`. `-32022` is not a 2025-11-25 error. | GK-ADR-030 |
| GK-C-ERR-002 | Era mismatch the endpoint cannot serve | Do not apply legacy session rules. Reject. | Do not require 2026-07-28 metadata. Reject if the handshake cannot be completed. | GK-ADR-030, GK-A-AC-019 |
| GK-C-ERR-003 | Header and body mismatch | `HeaderMismatch` `-32020`, HTTP `400`, including missing `MCP-Protocol-Version`, `Mcp-Method` or required `Mcp-Name`, and `Mcp-Param-{Name}` mismatch. | Not a 2026 header rule. Use that revision’s `MCP-Protocol-Version` and `MCP-Session-Id` rules. | Specification |
| GK-C-ERR-004 | Invalid or expired HTTP token | HTTP `401` where HTTP authorization is used. | HTTP `401` where HTTP authorization is used. | Authorization specifications |
| GK-C-ERR-005 | Mandatory check cannot complete | Do not forward. Do not allow. Proposed `isError` result for `tools/call`. | Same product rule. | GK-ADR-023, GK-C-FLOW-004 |
| GK-C-ERR-006 | Manifest mismatch | Do not execute. Proposed `isError` result. | Same. | GK-ADR-007 |
| GK-C-ERR-007 | HITL required or approval invalid after parameter change | Do not execute. Proposed `isError` or held request. No invented method. | Same product rule. | GK-ADR-006 |
| GK-C-ERR-008 | Evidence handoff failure | Do not report successful governed execution. | Same. | GK-ADR-032 approved, GK-A-AC-017 |
| GK-C-ERR-009 | Unknown method | HTTP `404` and JSON-RPC `-32601`. | JSON-RPC method error of that revision. | Specification |
| GK-C-ERR-011 | Invalid Origin | HTTP `403`. | HTTP `403`. | Streamable HTTP specifications |
| GK-C-ERR-012 | Resource not found, if a resource exchange is handled. Resource methods are out of enforcement scope and are not enforced. | `-32602`. Clients of earlier servers may still see `-32002`. This revision must not emit `-32002`. | `-32002` is the resource-not-found code on this revision. | Resources specifications. Section 4.2. |
| GK-C-ERR-013 | Protocol-valid out-of-scope method reaches the gateway | Rejected by the gateway. Not forwarded. Error code unnamed until a citation names one. The exchange is not described as enforced. HTTP `404` and `-32601` are not applied to this case. | Rejected by the gateway. Not forwarded. Error code unnamed until a citation names one. The exchange is not described as enforced. The 2026-07-28 unknown-method response is not copied onto this revision. | Section 4.4. GK-ADR-044. Unknown-method behaviour remains GK-C-ERR-009. |
| GK-C-ERR-010 | Bypass: call never arrives | Gateway takes no enforcement action. Coverage marks the call uncovered or bypass controls deny it. | Same. | GK-ADR-008, GK-B-FLOW-001 |

---

## 10. Negative paths

| ID | Negative path | Required behaviour | Trace |
| --- | --- | --- | --- |
| GK-C-FLOW-010 | Unsupported version | Reject using the client revision’s official error behaviour. A dual-era server does not convert a modern request into a legacy session. A dual-era client may follow the official compatibility fallback when talking to a legacy peer. | GK-C-ERR-001 |
| GK-C-FLOW-011 | Era mismatch | Do not apply the other era’s session assumptions. | GK-C-ERR-002 |
| GK-C-FLOW-012 | Fail-closed mandatory check | Policy, identity, audience, scope, or manifest unavailable: do not allow. | GK-ADR-023 |
| GK-C-FLOW-013 | Token non-passthrough | Inbound bearer token is not sent downstream. Downstream uses a separate credential. | GK-ADR-004, GK-B-TB-005 |
| GK-C-FLOW-014 | HITL pause | No downstream `tools/call` until a valid bound approval exists. | GK-ADR-006 |
| GK-C-FLOW-015 | Parameter change after approval | Approval invalidated. Changed call does not execute under the old approval. | GK-A-AC-015 |
| GK-C-FLOW-016 | Manifest mismatch | Do not execute the changed tool. Hash match is not a safety proof. | GK-ADR-007 |
| GK-C-FLOW-017 | Evidence handoff failure | Do not report successful governed execution. Boundary is approved. | GK-ADR-032 |
| GK-C-FLOW-018 | Bypass | Traffic the gateway does not receive is not intercepted. | GK-ADR-008, GK-B-TB-010 |
| GK-C-FLOW-019 | Cancellation | Use the cancellation rule of the revision and transport. | Section 8 |
| GK-C-FLOW-020 | Streaming interruption | 2026-07-28: lost stream is not resumed with `Last-Event-ID`. 2025-11-25: disconnection is not cancellation; resumption only if that revision’s server offers it. | Section 8 |
| GK-C-FLOW-021 | Unmediated stdio | Not seen by the remote gateway. Not claimed as intercepted. | GK-ADR-037 approved, GK-B-PATH-003 |
| GK-C-FLOW-022 | Query-only success | Governance MCP Server result does not mark later execution enforced. | GK-ADR-021 |

---

## 11. Security controls on the MCP path

- Validate identity, audience, scope, parameters, tool definitions, and downstream authorisation independently. GK-REQ-0095.
- Do not pass inbound bearer tokens downstream. GK-ADR-004.
- Fail closed on mandatory checks. GK-ADR-023.
- Bind HITL to the exact transaction. GK-ADR-006.
- Treat tool annotations as untrusted unless they come from a trusted server. Neither MCP revision defines “trusted server” as a GateKeeper registry. Trust is a product control. GK-ADR-007.
- Do not claim runtime enforcement for query, SDK, or telemetry paths. GK-ADR-021.
- GK-ADR-036 is approved. Privileged production actions must use a controlled path. A production action is privileged when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper.

---

## 12. Trace

| Design element | GK-REQ | GK-ADR | Artefact A | Artefact B |
| --- | --- | --- | --- | --- |
| Two MCP roles | GK-REQ-0021, GK-REQ-0023 | GK-ADR-003 | GK-A-CAP-002, GK-A-CAP-003 | GK-B-CMP-002, GK-B-CMP-003 |
| Shared engine | GK-REQ-0022 | GK-ADR-001 | GK-A-FR-003 | GK-B-CMP-004 |
| Dual-era | GK-REQ-0162 | GK-ADR-030 | GK-A-FR-022 | GK-B section 2 |
| Product tool names | GK-REQ-0042 | GK-ADR-031 | GK-A-FR-023 | GK-B section 2 |
| Minimum tool scope | GK-REQ-0045 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve this artefact. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. | GK-A-FR-035 | GK-B-OQ-006 |
| Non-passthrough | GK-REQ-0143 | GK-ADR-004 | GK-A-FR-018 | GK-B-TB-005 |
| Fail closed | GK-REQ-0146 | GK-ADR-023 | GK-A-FR-017 | GK-B-FLOW-002 |
| HITL | GK-REQ-0105, GK-REQ-0107 | GK-ADR-006 | GK-A-FR-019 | GK-B-FLOW-005 |
| Manifest | GK-REQ-0089 | GK-ADR-007 | GK-A-FR-020 | GK-B section 7 |
| Evidence failure | GK-REQ-0128 | GK-ADR-032 approved | GK-A-AC-017 | GK-B-FLOW-004 |
| stdio bridge | GK-REQ-0037, GK-REQ-0151 | GK-ADR-037 approved | GK-A-FR-011 | GK-B-PATH-003 |
| No false enforcement | GK-REQ-0026 | GK-ADR-021 | GK-A-FR-007 | GK-B-PATH-002 |

---

## 13. Dependencies, open questions, risks, and approval gate

### 13.1 Dependencies

| Dependency | Status |
| --- | --- |
| Approved baseline and artefacts A and B | Used. A and B are approved. Approval of those artefacts does not close their open queries. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve this artefact. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-044 | Approved by the enterprise architect on 22 December 2026. A protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code stays unnamed until a citation names one. The exchange is not described as enforced. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Bridge named as the only stdio enforcement point. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-032 | Evidence failure behaviour stated. Custody boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Invalidation and pin required. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-035 | Deterministic decision required. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-040 | Approved. Disconnected-mode degraded behaviour recorded. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| Official SDK support for each language and revision | Must be checked before interoperability claims. Java support for 2026-07-28 was not confirmed in the earlier lookup. |

### 13.2 Open questions

| ID | Question |
| --- | --- |
| GK-C-OQ-001 | Approve or revise the proposed product tool names and the proposed `isError` denial mapping. |
| GK-C-OQ-002 | Closed for list approval. On 22 December 2026 the enterprise architect approved the published in-scope and out-of-scope operation list. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as published in artefact C. GK-ADR-042 is approved. That approval does not approve this artefact. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-C-OQ-003 | Design the bridge credential model, process supervision, and failure behaviour. Do not invent credentials. GK-ADR-037 is approved and does not design those items. |
| GK-C-OQ-004 | Approve evidence acknowledgement timing. GK-ADR-032. Closed. Approved on 22 December 2026 by the enterprise architect. |
| GK-C-OQ-005 | Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4 over that form, and HMAC from NIST FIPS 198-1 using SHA-256. Name the HMAC key. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-C-OQ-006 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. |
| GK-C-OQ-007 | Define the privileged-action catalogue. Closed. GK-ADR-036 starter catalogue approved on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-C-OQ-008 | Define the telemetry-only time limit. GK-ADR-043. |
| GK-C-OQ-009 | The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-C-OQ-010 | Define disconnected gateway behaviour. Closed for degraded behaviour. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |

### 13.3 Risks

| Risk | Design response |
| --- | --- |
| Product tool names cited as MCP methods | Section 5 marks them as proposed product names invoked through `tools/call`. |
| Gateway claimed to intercept stdio | Section 7.6 and GK-C-FLOW-021. |
| Resources or prompts described as enforced | Section 4.2 places them out of scope and states that they are not enforced. |
| HITL implemented as elicitation or MRTR | Section 7.5 refuses that equivalence. |
| Invented error code in the reserved range | Section 9. |
| Cross-era session handling | Section 6.3. |
| Evidence failure reported as success | GK-C-FLOW-017. |

### 13.4 Approval gate

**Gate:** Artefact C approval.
**Approver:** Enterprise architect, with MCP design authority and security architect concurrence.
**Exit criteria:**

1. Both MCP roles, both protocol revisions, discovery, invocation, streaming, session handling, version compatibility, and error behaviour are specified.
2. No invented MCP method, header, SDK capability, or session feature.
3. Blueprint section 4.1 names remain proposed product tools, invoked through `tools/call`. Approval of artefact C does not close GK-C-OQ-001.
4. Gateway enforcement is claimed only for traffic that reaches a controlled path, and only for the confirmed `tools/list` and `tools/call` scope. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve this artefact. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
5. Negative paths in section 10 are present.
6. GK-ADR-032 is approved and does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-040 is approved and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. That approval does not approve this artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve this artefact. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
7. The starter privileged-action catalogue is approved. The telemetry-only time limit remains open.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** D — Governance Integration Contract. Not produced in this task.

---

## 14. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. Evidence handoff failure behaviour stated. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Bridge is the only stdio enforcement point. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve this artefact. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-044 | Approved by the enterprise architect on 22 December 2026. A protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code stays unnamed until a citation names one. The exchange is not described as enforced. This artefact is approved. Approval of this artefact does not close its open queries. |
| Telemetry-only time limit | Unset. |
| Proposed product tool names | Still proposed. Approval of artefact C does not close GK-C-OQ-001. |

---

## Runtime-control evidence

**Status of this section:** Review completed by the enterprise architect on 22 December 2026. The approved gateway design above is unchanged. This section does not close open queries.

`GK-REQ-0053` requires authentication, authorisation, validation, rate limiting, approval interception, execution, and output controls. Artefact C already designs authentication, argument validation, approval interception, and execution. Rate limiting and output validation were named only. The design is `design-runtime-controls.md`.

- Rate limiting: `GK-RTC-001`. The control rule is implementation ready. Numeric rates are unset, so enforcing a numeric rate stays implementation-blocked. An exceeded configured rate is not `ALLOW`.
- Output validation: `GK-RTC-003`. Validation against an approved output schema is implementation ready. Behaviour when no output schema is available stays implementation-blocked.
- Action budgets are designed as `GK-RTC-002`. The control rule is implementation ready. Numeric budgets are unset, so enforcing a numeric budget stays implementation-blocked.
- No new MCP error code is allocated. The proposed `isError` mapping stays open under `GK-C-OQ-001`.
- Gateway enforcement scope stays `tools/list` and `tools/call`.
