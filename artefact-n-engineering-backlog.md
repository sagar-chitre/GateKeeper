# Artefact N — Engineering Backlog

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:** Approved artefacts and decision records under `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/`, including artefact M.
**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts O–Q or implementation code.**

Identifiers: `GK-N-EP`, `GK-N-FEAT`, `GK-N-STY`.

**Counts:** 17 epics, 26 features, 52 stories in the approved backlog. Section 6 adds further epics and stories. Review of that addition was completed by the enterprise architect on 22 December 2026. Section 7 adds CLI stories. That addition was drafted for review on 24 December 2026 and is not approved.

---

## 1. Purpose and constraints

This backlog is specific enough to build from. It names inputs, outputs, decision values, labels, and the test that will prove each story. It does not contain implementation code.

- The GateKeeper core implementation language, framework, database, and cloud are unselected. GK-ADR-027 treats blueprint section 11 as a recommendation. Section 11 remains unselected.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. GK-ADR-010.
- No MCP method is invented. Proposed product tool names in artefact C are invoked through `tools/call`. They are not MCP methods and they are not locked. GK-ADR-031.
- Confirmed gateway enforcement scope is `tools/list` and `tools/call` for traffic that reaches the gateway. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
- A story that depends on an open decision is **blocked**. The open decision is not invented to make the story look ready.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. Blocked items: telemetry time limit, HMAC key, bridge credentials, disconnected revocation, retention, key ownership, residency, the exact storage product, and missing capacity inputs. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. The digest rules are approved. The credential rules are approved. The gateway method-scope rules are approved. The starter privileged-action catalogue is approved. Further action names are not invented.
- Contract version `0.1.0` is the build input. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`.

### Definition of Done

A story is done only when all of the following are true:

1. Acceptance criteria for that story pass, and the named test evidence exists.
2. Honest enforcement labels are recorded. A query, SDK, or telemetry path is labelled with `enforcementClaim` of `none`. Runtime enforcement is recorded only for a controlled path that received the traffic. GK-ADR-021.
3. Fail-closed negative tests for the story’s mandatory checks pass. Missing context or an incomplete mandatory check returns `INDETERMINATE` or denial. `INDETERMINATE` does not become `ALLOW`. GK-ADR-023, GK-REQ-0098.
4. Where the story touches a production governed path, evidence integrity tests pass. Tamper is detected. Required evidence that was not handed off is not reported as successful governed execution. GK-ADR-024.
5. Where the story touches MCP, protocol conformance passes for MCP 2026-07-28 and dual-era 2025-11-25. GK-ADR-030. The story uses only methods, headers, and session features that the named revision defines. No invented method, header, or session feature is used.
6. Cross-tenant denial holds for records the story stores or returns. GK-ADR-011.
7. Independent quality engineering reviews the evidence. The building team does not certify its own story. GK-REQ-0201.
8. A blocked story is not marked done. A partial build that invents a blocked decision is not done.

---

## 2. Backlog

Status values: **ready to build** means the required decision exists. **blocked** means an open decision or missing input still prevents completion. Ready to build does not mean the story is done. Input artefacts are approved. Approval of those artefacts does not close their open queries.

Stories name behaviour. They do not name a core language, a client framework, a model provider, a cloud, an agent architecture, or a deployment model.

### GK-N-EP-001 — Shared governance engine

Trace: GK-REQ-0022, GK-REQ-0066, GK-REQ-0098, GK-ADR-001, GK-ADR-023, GK-B-CMP-004, GK-E-SVC-007.
Proving tests: GK-L-TST-017, GK-L-NEG-001.

#### GK-N-FEAT-001 — One decision contract

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-001 | Implement one decision function used by the Governance MCP Server, the gateway, the bridge, and REST. Accept a GIC decision request for contract `0.1.0`: contract version, principal context, asset context, action context, and data context. Return exactly one of `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, or `INDETERMINATE`, with policy version, reason codes, obligations, expiry, correlation identifier, governance mode, and `enforcementClaim`. The same request and the same activated policy version produce the same decision value on each path. | Paired records for the same input show the same decision value and policy version. The response carries one decision value and the `GK-D-SCH-002` fields. A query or REST response uses `enforcementClaim` of `none`. | GK-REQ-0022, GK-REQ-0066, GK-REQ-0069, GK-D-SCH-002, GK-E-SVC-007 | GK-L-TST-017 | ready to build against contract `0.1.0`. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| GK-N-STY-002 | When required principal, asset, action, or data context is missing, return `INDETERMINATE` and record the missing-context reason. When identity, policy, or manifest validation cannot complete, return `INDETERMINATE` or `DENY`. A controlled path does not execute the call. | Fail-closed records show the decision is `INDETERMINATE` or `DENY`. A later mapping of either result to `ALLOW` fails the test. | GK-REQ-0098, GK-ADR-023, GK-D-NEG-001, GK-D-NEG-002 | GK-L-NEG-001, GK-L-TST-012 | ready to build |

#### GK-N-FEAT-002 — Engine selection boundary

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-003 | The decision interface accepts the GIC request and returns the decision contract in GK-N-STY-001. The selected engine is OPA/Rego. Cedar is not selected. GK-ADR-035 is approved. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. Engine-specific packaging, storage, and evaluation syntax are not named by that approval and are not invented here. An LLM recommendation may be recorded as advice. It is not the privileged result. | Design review shows the decision path is policy. GK-L-TST-014 passes for the interface: a model recommendation that disagrees with policy is not the final result. The selected engine is recorded as OPA/Rego. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This story does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. Determinism stays a GateKeeper rule. | GK-REQ-0082, GK-ADR-035, GK-ADR-005 | GK-L-TST-014 | GK-ADR-035 is approved. Engine-specific packaging, storage, and evaluation syntax are not named and are not invented here. The interface in GK-N-STY-001 stays usable. This choice does not name a client language or a hosting topology. Artefact F is not locked or approved by the GK-ADR-035 approval. |

### GK-N-EP-002 — Governance MCP Server

Trace: GK-REQ-0021, GK-REQ-0029, GK-ADR-003, GK-ADR-030, GK-ADR-031, GK-E-SVC-002, artefact C.
Proving tests: GK-L-TST-001, GK-L-TST-005, GK-L-NEG-010.

#### GK-N-FEAT-003 — Dual-era query server

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-004 | Serve MCP 2026-07-28. Accept the per-request protocol version. Implement `server/discover`. Return `UnsupportedProtocolVersionError` for an unsupported version. Do not require `initialize`. On Streamable HTTP, require `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` where the revision requires them. Treat the body as the source of truth. Reject a header and body mismatch with `HeaderMismatch`. Reject an invalid `Origin`. Closing a request-scoped stream cancels that request. Do not offer `Last-Event-ID` resumability. | Protocol transcripts name revision 2026-07-28. Unsupported version, missing or mismatched headers, and invalid `Origin` are rejected. No `initialize` exchange is required. | GK-REQ-0153, GK-REQ-0161, GK-REQ-0162, GK-ADR-030, artefact C section 6.1 | GK-L-TST-001, GK-L-TST-002, GK-L-TST-004 | ready to build |
| GK-N-STY-005 | Serve dual-era MCP 2025-11-25 with that revision’s `initialize` handshake and `notifications/initialized`. Where the server assigns a session, require `MCP-Session-Id` on later requests. An unsupported version header is HTTP `400`. Disconnection is not cancellation. Cancellation uses `notifications/cancelled`. Do not apply 2026-07-28 `_meta` or session assumptions to this era, and do not apply this era’s session rules to a 2026-07-28 request. | Two transcripts, one per era. Era-mismatch records show the other era’s rules were not applied. | GK-REQ-0153, GK-REQ-0161, GK-REQ-0162, GK-ADR-030, GK-C-FLOW-011, artefact C section 6.2 | GK-L-TST-005, GK-L-TST-006, GK-L-TST-007, GK-L-NEG-009 | ready to build |
| GK-N-STY-051 | Where the Governance MCP Server offers stdio, accept newline-delimited JSON-RPC and use `notifications/cancelled` for cancellation. Do not require HTTP headers on stdio. Do not copy HTTP bearer-token rules onto stdio. | stdio transcript shows newline-delimited JSON-RPC and cancellation by `notifications/cancelled`. | GK-REQ-0153, artefact C | GK-L-TST-009 | ready to build for the transport. Bridge credentials remain blocked under GK-N-STY-015. |

#### GK-N-FEAT-004 — Advisory product tools

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-006 | Expose governance queries as product tools invoked by `tools/call`. Draft names GK-C-TOOL-001 to GK-C-TOOL-010 remain proposed. Map tool arguments to principal, asset, action, and data. Return a protocol-valid tool result whose decision response sets `enforcementClaim` to `none` and mode to `advisory`. A successful query does not prove that a later tool call was intercepted. | A successful query result is labelled advisory with `enforcementClaim` of `none`. Certification fails if that path is labelled runtime-enforced. Tests do not cite the product names as MCP methods. | GK-REQ-0021, GK-REQ-0029, GK-ADR-031, GK-D-PAT-001, GK-C-TOOL-001 to GK-C-TOOL-010 | GK-L-NEG-010, GK-L-TST-010 | ready to build. Product names remain proposed. |
| GK-N-STY-007 | Reject a request whose contract version is not `0.1.0`. Do not evaluate that request as contract `0.1.0`. Reject a missing or invalid caller identity before the decision function runs. | An unsupported contract version is rejected and is not evaluated as `0.1.0`. An invalid identity does not produce `ALLOW`. | GK-REQ-0067, GK-D-NEG-004, GK-E-SVC-002, GK-F-CTL-001 | Contract negative GK-D-NEG-004, plus GK-L-TST-016 and GK-L-NEG-001 | ready to build against contract `0.1.0`. Artefact L has no separate identifier for the contract-version rejection. |

### GK-N-EP-003 — MCP Gateway

Trace: GK-REQ-0023, GK-REQ-0027, GK-REQ-0045, GK-ADR-003, GK-ADR-004, GK-ADR-008, GK-E-SVC-003, GK-B-CMP-003.
Proving tests: GK-L-TST-003, GK-L-TST-011, GK-L-NEG-002, GK-L-NEG-007.

#### GK-N-FEAT-005 — Controlled tool path

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-008 | For traffic that reaches the gateway, intercept `tools/list` and `tools/call`. Obtain the shared-engine decision before downstream execution. On `ALLOW`, forward the call with a separately managed downstream credential. On `DENY`, `QUARANTINE`, `REQUIRE_HITL`, or `INDETERMINATE`, do not call downstream. Record `gateway-enforced` and `enforcementClaim` of `controlled-path-only` only when this gateway received the call and the path is controlled. Support both MCP revisions on this path under the rules in GK-N-STY-048. | A matching allow produces downstream execution and the controlled-path label. A non-allow decision produces no downstream call. Methods outside `tools/list` and `tools/call` are not claimed as enforced. | GK-REQ-0023, GK-REQ-0045, GK-D-PAT-002, GK-D-NEG-008 | GK-L-TST-003, GK-L-TST-011, GK-L-TST-012 | ready to build for the confirmed method scope |
| GK-N-STY-009 | Do not forward the inbound bearer token to the downstream server. On an HTTP path that uses authorization, validate that the token audience is GateKeeper. The downstream call uses a separately managed credential. | Downstream observation shows the inbound bearer token is absent. A wrong audience is denied. | GK-REQ-0143, GK-REQ-0044, GK-ADR-004, GK-C-FLOW-013 | GK-L-NEG-002, GK-L-TST-026 | ready to build for the non-passthrough rule. Token exchange remains blocked under GK-N-STY-021. |
| GK-N-STY-048 | Make the gateway dual-era. Present one era to the client and one era to the downstream server only when both sides support a compatible revision. Do not translate a 2026-07-28 client onto a 2025-11-25 session. Do not require a 2025-11-25 client to send 2026-07-28 metadata. If the downstream server’s era cannot be determined safely, do not forward the call. Apply the Streamable HTTP and cancellation rules of the revision in use: 2026-07-28 stream close cancels the request and does not offer `Last-Event-ID` resumability; 2025-11-25 disconnection is not cancellation, and cancellation uses `notifications/cancelled`. | Era transcripts match the revision in use. An unknown downstream era produces no forwarded call. Cancellation records follow the revision under test. | GK-REQ-0153, GK-REQ-0161, GK-REQ-0162, GK-ADR-030, artefact C sections 6 and 8 | GK-L-TST-004, GK-L-TST-006, GK-L-TST-007, GK-L-NEG-009 | ready to build |

#### GK-N-FEAT-006 — Gateway limits

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-010 | If identity, audience, scope, policy, or manifest checks cannot complete, do not call downstream. Return `INDETERMINATE` or `DENY`. | Fail-closed gateway records show no downstream call and a decision other than `ALLOW`. | GK-REQ-0098, GK-C-FLOW-012, GK-ADR-023 | GK-L-NEG-001, GK-L-TST-033 | ready to build |
| GK-N-STY-011 | Record coverage for traffic the gateway does not receive. A direct call is denied by a downstream ACL, egress control, workload identity, or managed bridge, or it is reported as an uncovered path. The coverage report does not count that call as gateway-enforced. | Bypass test reports denial by an external control, or an uncovered path. The call is absent from the gateway-enforced count. | GK-REQ-0027, GK-ADR-008, GK-C-FLOW-018 | GK-L-NEG-007, GK-L-TST-030 | ready to build |
| GK-N-STY-012 | Keep resources, prompts, subscriptions, and multi round-trip handling outside the claimed enforcement scope. Artefact C has published that placement. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The gateway method-scope rules are approved. If the gateway offers those protocol features, record the offered behaviour for the named revision. Do not describe that behaviour as gateway-enforced. | Enforcement-scope statement limits the claim to `tools/list` and `tools/call`. Any wider claim fails certification rule GK-K-CERT-012. | GK-ADR-042, GK-K-CERT-012, GK-REQ-0153 | GK-L-TST-008 | ready to build |

### GK-N-EP-004 — Managed bridge

Trace: GK-REQ-0037, GK-ADR-022, GK-E-SVC-020, GK-B-CMP-009, GK-D-PAT-003.
Proving tests: GK-L-TST-022, GK-L-NEG-011.

#### GK-N-FEAT-007 — Mediated traffic

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-013 | Mediate configured stdio, private-network, or non-MCP traffic. Apply the shared-engine decision before the mediated call proceeds. Map the mediated request to the GIC. Add no MCP method. Label enforcement only for traffic this bridge actually mediated on a controlled path. Keep the bridge claim separate from the gateway claim. | Mediated stdio and non-MCP calls reach the same GIC decision values as the other paths. An unmediated call is not included in that mediated success record. Certification does not treat gateway routing and the bridge as one enforcement strength. | GK-REQ-0037, GK-D-PAT-003, GK-E-SVC-020, GK-K-CERT-006 | GK-L-TST-022 | ready to build for mediation behaviour. Credential establishment remains blocked. |
| GK-N-STY-049 | When the bridge mediates MCP stdio, use newline-delimited JSON-RPC and `notifications/cancelled`. Do not add an HTTP header layer. Do not treat HTTP authorization as the stdio credential model. | stdio transcript shows the transport rules of the named revision and no HTTP header requirement. | GK-REQ-0037, GK-REQ-0153, artefact C | GK-L-TST-009 | ready to build for the transport. GK-N-STY-015 remains blocked. |

#### GK-N-FEAT-008 — Unmediated calls and credentials

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-014 | Detect a local call that the bridge did not mediate. Deny it by a host or bypass control, or report it as uncovered. The bridge report does not describe that call as intercepted. | Bridge certification expects denial or an uncovered-path report for the unmediated call. | GK-REQ-0037, GK-A-AC-005, GK-C-FLOW-021, GK-K-CERT-004 | GK-L-NEG-011 | ready to build |
| GK-N-STY-015 | Establish bridge credentials for stdio and other non-HTTP paths after the credential model is designed. Until then, do not implement HTTP bearer-token rules as if stdio required them, and do not certify bridge security strength. GK-ADR-037 is approved and does not invent credentials. | Credential design exists before implementation is accepted. Adjacent secrets tests may still confirm that a retrieved secret is not logged. Those tests do not invent the bridge credential model. | GK-REQ-0037, GK-REQ-0167, GK-ADR-037, GK-E-SVC-020, GK-K-ADP-004 | Artefact K secrets certification tests, which do not invent credentials | blocked on undesigned bridge credential model |

### GK-N-EP-005 — REST and events

Trace: GK-REQ-0038, GK-REQ-0039, GK-REQ-0060, GK-ADR-033, GK-E-SVC-017, GK-E-SVC-018, GK-E-SVC-019.
Proving tests: GK-L-TST-018, GK-L-TST-019, GK-L-NEG-010.

#### GK-N-FEAT-009 — REST decision API

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-016 | Accept the GIC decision request over REST and return the decision response. Authenticate the caller. Reject an unsupported contract version. Label the path `sdk-integrated` with `enforcementClaim` of `none`, unless a separate controlled path is the path that executed the call. An SDK is not required to obtain the decision. | A client with no GateKeeper SDK obtains a decision. The inventory label is SDK-integrated. A runtime-enforced label fails the test. | GK-REQ-0038, GK-D-PAT-004, GK-ADR-033, GK-K-CERT-007 | GK-L-TST-018, GK-L-TST-019 | ready to build against contract `0.1.0` |
| GK-N-STY-050 | Publish an optional language SDK only as a convenience wrapper over REST and contract `0.1.0`. The SDK sends the same request objects and returns the same decision response. A client may skip the SDK. Do not mandate an SDK language. An interoperability claim cites the official SDK and the revision actually tested. Java remains Tier 2. A Java 2026-07-28 claim cites the tested SDK version and the limits in artefact K. | Governance succeeds with the SDK absent. Any published SDK compatibility row names the revision and SDK version that were tested. No client is required to adopt the SDK. | GK-REQ-0038, GK-ADR-033, GK-E-SVC-018, GK-K section 5.1 | GK-L-TST-018, GK-L-TST-020, GK-L-TST-021 | ready to build as an optional package. No SDK language is mandatory. |

#### GK-N-FEAT-010 — Event and webhook telemetry

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-017 | Publish lifecycle, decision, approval, policy, and incident events. Each event carries a correlation identifier and an event identifier. Label the path `observability-only` with `enforcementClaim` of `none`. Store a missing prior decision as a missing decision. Do not store it as `ALLOW`. | Event records are labelled observability-only. A missing decision is not stored as `ALLOW`. A runtime-prevention label fails the test. | GK-REQ-0039, GK-D-PAT-005, GK-A-AC-007 | GK-A-AC-007, GK-L-NEG-010 | ready to build |
| GK-N-STY-018 | Enforce the telemetry-only duration once the time limit is set. Until then, telemetry-only remains transitional and is not a steady production state, and no duration is written into acceptance. | Duration acceptance can run only after the limit exists. | GK-REQ-0039, GK-ADR-043, GK-A-AC-009 | GK-A-AC-009 | blocked on the unset telemetry time limit |

### GK-N-EP-006 — Identity

Trace: GK-REQ-0074, GK-REQ-0061, GK-ADR-004, GK-ADR-011, GK-E-SVC-004, GK-F-CTL-001.
Proving tests: GK-L-TST-016, GK-L-NEG-002, GK-L-NEG-008.

#### GK-N-FEAT-011 — Tenant-scoped identity

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-019 | Validate human, agent, client, server, and workload identity. Bind each identity to a tenant. Carry tenant, human subject where applicable, agent identity, client identity, workload identity, delegated authority, and authentication context in the principal. Reject a missing or invalid identity. Deny use of one tenant’s identity against another tenant’s records. | Identity failure produces `INDETERMINATE` or `DENY`. Cross-tenant identity use is denied. | GK-REQ-0074, GK-REQ-0061, GK-F-CTL-001, GK-ADR-011 | GK-L-TST-016, GK-L-NEG-001, GK-L-NEG-008 | ready to build |

#### GK-N-FEAT-012 — Downstream credentials

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-020 | On a controlled path, obtain the downstream credential from a separately managed secret reference. Do not place the secret value in the GIC, in default evidence, or in configuration files. A retrieval failure fails the dependent check closed. | Non-passthrough test passes. Secret value is absent from logs and default evidence. Retrieval failure does not produce `ALLOW`. | GK-ADR-004, GK-REQ-0196, GK-K-ADP-004 | GK-L-NEG-002, artefact K secrets certification tests | ready to build for the non-passthrough and secret-reference rules. Key ownership remains open and is not selected here. |
| GK-N-STY-021 | Implement the approved token exchange after GK-ADR-041 is approved. Proof-of-possession is not applicable to MCP Bearer or to Environment-retrieved stdio credential. The credential rules are approved. On 22 December 2026 the enterprise architect chose RFC 8693 for downstream exchange and MCP Bearer for the HTTP hop. The stdio or bridge credential type is Environment-retrieved stdio credential. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. Keep non-passthrough, validate audience when HTTP authorization is used, keep downstream credentials separate, scoped, and attributable. Artefact F is approved. Approval of artefact F does not close its open queries. | Exchange tests cite the approved mechanism. | GK-REQ-0144, GK-REQ-0044, GK-ADR-041, GK-K-ADP-001 | GK-ADR-041 is approved by the enterprise architect on 22 December 2026. Artefact F is approved. Approval of artefact F does not close its open queries. GK-L-NEG-002 still proves non-passthrough. | GK-ADR-041 approved. Artefact F is approved. Approval of artefact F does not close its open queries. |

### GK-N-EP-007 — Policy

Trace: GK-REQ-0082, GK-REQ-0099, GK-ADR-005, GK-ADR-018, GK-E-SVC-006, GK-E-SVC-007, GK-E-SVC-016, GK-F-CTL-002.
Proving tests: GK-L-TST-013, GK-L-TST-014, GK-L-TST-036.

#### GK-N-FEAT-013 — Deterministic policy

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-022 | Evaluate deterministic policy for the final allow, deny, HITL, quarantine, or indeterminate result. A mandatory rule overrides a risk score. An LLM recommendation that disagrees with policy does not change the privileged result. Record the policy version on the decision. | Policy-correctness records show the mandatory rule and the policy version. The LLM record is advice. | GK-REQ-0082, GK-REQ-0086, GK-ADR-005, GK-F-NEG-003, GK-F-NEG-004 | GK-L-TST-013, GK-L-TST-014 | ready to build. Engine-specific syntax is not named by the GK-ADR-035 approval and is not invented here. |

#### GK-N-FEAT-014 — Signed bundles

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-023 | Publish a signed, versioned policy and manifest bundle. An enforcement point activates the bundle only after signature and version checks pass. A failed check leaves the previous valid bundle in use only while that previous bundle’s own checks pass. A call does not proceed on an unverified bundle. After activation, decisions use the new policy version. | Activation record shows the failed bundle was not activated. A later decision cites the activated version. | GK-REQ-0099, GK-ADR-018, GK-E-SVC-016 | GK-L-TST-015, GK-L-TST-036 | ready to build |
| GK-N-STY-024 | Use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, fail closed. Degraded mode must not silently allow privileged actions. Do not invent the exact offline revocation channel. Do not state a disconnected duration beyond bundle expiry. | GK-ADR-040 is approved. A network-interruption test can show that an expired, unverifiable, or revoked bundle does not produce `ALLOW`. Full offline revocation acceptance waits for the undesigned channel. | GK-REQ-0197, GK-ADR-040, GK-ADR-023, artefact I section 4 | GK-L-TST-035 | ready to build for approved fail-closed behaviour. Offline revocation channel remains blocked until designed. |

### GK-N-EP-008 — Risk

Trace: GK-REQ-0084, GK-REQ-0086, GK-E-SVC-008, GK-F-CTL-003.
Proving tests: GK-L-TST-013, GK-L-TST-045.

#### GK-N-FEAT-015 — Contextual risk

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-025 | Assess contextual risk from the request context and attach the assessment to the decision. Configurable weights may route a higher-risk action to review. A mandatory rule wins over the score. The score is recorded and is not the only input. | Routing record shows the review path for the higher-risk case. A prohibited action is denied even when the score is lower. | GK-REQ-0084, GK-REQ-0086, GK-F-CTL-003 | GK-L-TST-013, GK-L-TST-045 | ready to build. Numeric risk thresholds are not invented. Classification of privileged actions uses the approved starter catalogue. Further action names are not invented. GK-ADR-036. |

### GK-N-EP-009 — Manifests

Trace: GK-REQ-0087, GK-REQ-0110, GK-REQ-0111, GK-REQ-0112, GK-ADR-007, GK-E-SVC-009, GK-F-CTL-004.
Proving tests: registry field review from GK-REQ-0087, GK-L-TST-029, GK-L-NEG-004.

#### GK-N-FEAT-016 — Registry and runtime comparison

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-026 | Store a versioned tool baseline for each registered server and tool: server identity, publisher or source provenance, tool name, description, input schema, output schema where present, annotations, declared behaviour, version, permissions, risk classification, and approval history. Store a digest reference with `algorithmStatus` set to `approved` because GK-ADR-038 is approved by the enterprise architect on 22 December 2026. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The digest rules are approved. The contract in approved artefact D records `canonicalisationRule` as `approved` because GK-ADR-038 is approved by the enterprise architect on 22 December 2026. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Treat annotations as untrusted unless they come from a trusted server. | Registry field review finds those fields. The stored digest is not described as a locked approved proof. | GK-REQ-0087, GK-F-CTL-004, artefact G | Registry field review named by GK-REQ-0087 | ready to build for stored fields. Digest computation remains blocked. |
| GK-N-STY-027 | On a controlled path, compare the tool definition used at invocation with the approved baseline. A mismatch does not execute the tool. Record a digest match, when one exists, as integrity against the baseline. A match does not certify that the tool is safe. | Mismatch produces denial or quarantine and no execution. Certification review rejects a hash match offered as safety proof. | GK-REQ-0111, GK-REQ-0112, GK-ADR-007, GK-C-FLOW-016 | GK-L-NEG-004, GK-L-TST-029 | ready to build for the mismatch rule. Named digest acceptance stays blocked. |
| GK-N-STY-028 | Compute the manifest digest from the published concrete canonical form. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The concrete canonical form is published. The HMAC key stays unnamed. The digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. The digest covers server identity, tool name, description, input schema, output schema where present, annotations, declared permissions, and manifest version. Include key-reorder stability. | Digest tests in GK-L-DIG may use the published concrete canonical form. The HMAC key stays unnamed. | GK-REQ-0110, GK-ADR-038, artefact D section 5 | GK-L-DIG-005, GK-L-DIG-007 | HMAC key unnamed |

### GK-N-EP-010 — HITL

Trace: GK-REQ-0105, GK-REQ-0106, GK-REQ-0107, GK-REQ-0108, GK-ADR-006, GK-E-SVC-010, GK-F-CTL-005.
Proving tests: GK-L-TST-046, GK-L-TST-047, GK-L-NEG-003.

#### GK-N-FEAT-017 — Transaction-bound approval

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-029 | Bind an approval to approval identifier, agent, user or delegation context, tool, target, operation, policy version, risk assessment, expiry, execution window, approver identity, authority, decision, rationale, replay protection, and transaction. On a controlled path, pause before downstream `tools/call` until a valid approval exists. Record maker-checker, escalation, delegation, and revocation on the approval. Product HITL is a GateKeeper approval record. It is not MCP elicitation. | Pause record shows no downstream call before the bound approval. An expired or revoked approval does not authorise execution. | GK-REQ-0105, GK-REQ-0106, GK-REQ-0108, GK-C-FLOW-014 | GK-L-TST-027, GK-L-TST-046, GK-L-TST-047 | ready to build for the binding fields that do not need a locked digest. Parameter-digest binding uses the published concrete canonical form. The HMAC key stays unnamed. |
| GK-N-STY-030 | Invalidate an approval when a bound parameter or bound context changes. Set approval status to `invalidated`. The changed call does not execute under the old approval. This story proves the invalidation rule. It does not approve a named hash. | Invalidation record shows the old approval was not reused. | GK-REQ-0107, GK-ADR-006, GK-C-FLOW-015, GK-D-NEG-003 | GK-L-NEG-003 | ready to build for the invalidation rule |
| GK-N-STY-031 | Bind approval to the approved parameter digest and reject a null digest. The parameter digest covers the fields named in artefact D. Approval binding and enforcement use the same canonical form. | Digest binding tests may use the published concrete canonical form. The HMAC key stays unnamed. A null digest is already rejected by the contract rule in approved artefact D, and that rejection does not lock the digest. | GK-REQ-0105, GK-D-NEG-009, GK-ADR-038 | GK-L-DIG-002, GK-L-DIG-003, GK-L-DIG-004 | HMAC key unnamed |

### GK-N-EP-011 — Data governance

Trace: GK-REQ-0097, GK-REQ-0064, GK-REQ-0196, GK-ADR-014, GK-E-SVC-011, GK-F-CTL-006.
Proving tests: GK-L-TST-012, GK-F-NEG-009, artefact K DLP certification tests.

#### GK-N-FEAT-018 — Classification and egress

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-032 | On a controlled path, evaluate data classification, sensitivity labels, data-flow direction, and egress before execution. Read those fields from the GIC data context. A missing required data context returns `INDETERMINATE` or `DENY`. A prohibited egress or restricted-data action is denied. Default evidence omits sensitive payloads. A DLP product is optional. DLP unavailability does not default a mandatory data check to `ALLOW`. | Data-context negative record shows the decision is not `ALLOW`. A prohibited egress case on a controlled path is denied. A DLP finding on a query or telemetry path is not labelled runtime prevention. | GK-REQ-0097, GK-REQ-0064, GK-F-CTL-006, GK-F-NEG-009, GK-K-ADP-006 | GK-L-TST-012, GK-F-NEG-009, artefact K DLP certification tests | ready to build for classification and egress checks. Residency region rules remain blocked. |
| GK-N-STY-033 | Apply residency rules to a named region set for control-plane metadata and evidence. Region selection is allowed by the baseline. No region is named in this backlog. | Residency acceptance cannot pass until regions are chosen. | GK-G-OPEN-003, GK-REQ-0196 | Residency review after regions are named. No region test is final while GK-G-OPEN-003 is open. | blocked on residency |

### GK-N-EP-012 — Assurance

Trace: GK-REQ-0129, GK-REQ-0130, GK-REQ-0113, GK-ADR-025, GK-E-SVC-012, GK-F-CTL-007.
Proving tests: GK-L-TST-049, GK-A-AC-026.

#### GK-N-FEAT-019 — Minimum behaviour assurance

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-034 | Keep an approved behaviour baseline for each agent: business purpose, model or provider metadata where available, tools, permissions, data categories, autonomy, and expected execution patterns. Detect an unapproved tool, a new server connection, a manifest change, or a permission change, and record a defined response. Advanced analytics are optional and do not remove this baseline. A detection on an uncontrolled path is reported. It is not described as stopped unless a controlled path or bypass control actually stopped it. | Drift test produces an assurance finding for the unapproved tool or the changed manifest or permission. The test passes when optional analytics are absent. | GK-REQ-0113, GK-REQ-0129, GK-REQ-0130, GK-A-AC-026, GK-ADR-025 | GK-L-TST-049, GK-A-AC-026 | ready to build |

### GK-N-EP-013 — Evidence

Trace: GK-REQ-0124, GK-REQ-0125, GK-REQ-0126, GK-REQ-0128, GK-ADR-014, GK-ADR-024, GK-E-SVC-013, GK-E-SVC-014, artefact G.
Proving tests: GK-L-TST-043, GK-L-TST-048, GK-L-NEG-005, GK-L-NEG-006.

#### GK-N-FEAT-020 — Capture and integrity

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-035 | Capture request, decision, approval, execution, and verification references, timestamps, outcome status, and integrity metadata for traffic the path handled. Default evidence omits full prompts and payloads. Store tenant scope on every evidence record. | Minimisation sample contains no complete prompt or sensitive payload. A governed call on a controlled path has request, decision, and execution references. | GK-REQ-0065, GK-REQ-0124, GK-ADR-014, artefact G section 5 | GK-L-TST-043, GK-L-TST-048 | ready to build |
| GK-N-STY-036 | Hash-chain events and sign checkpoints so an independent verifier can check the chain. Store chain fields. If a record is altered, set integrity state to `tamper-detected` and leave history unchanged. The chain uses the chosen GK-ADR-038 digest pieces. The HMAC key stays unnamed. Stored fields may exist. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. A pass that treats the digest as a locked approved proof fails. | Tamper test produces an independent verification failure. History is not rewritten. Algorithm-specific chain proof stays open. | GK-REQ-0124, GK-REQ-0125, GK-ADR-024, GK-G-FAIL-002, GK-G-FAIL-007, GK-G-OPEN-005 | GK-L-TST-039, GK-L-TST-040, GK-L-NEG-005 | ready to build for capture of chain fields and tamper reporting. Final digest proof still needs a named HMAC key. Do not invent a key. |
| GK-N-STY-037 | If required evidence handoff fails, set outcome status to `evidence-handoff-failed` and do not report successful governed execution. Retry with the same event identifier. | Handoff-failure record shows the failed outcome and no successful governed execution. | GK-REQ-0124, GK-C-FLOW-017, GK-D-NEG-005 | GK-L-TST-041, GK-L-NEG-006 | ready to build for the failure rule. Custody boundary approved. |

#### GK-N-FEAT-021 — Custody, retention, and keys

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-038 | Place custody behind a boundary the producing runtime cannot rewrite, and hand evidence off durably before acknowledging the governed outcome. An acknowledged event is not lost. GK-ADR-032 is approved. The exact storage product stays open. | Custody and durability tests follow the approved custody decision. GK-L-TST-042 records acknowledged-event durability. | GK-REQ-0128, GK-ADR-032, GK-E-SVC-014 | GK-L-TST-038, GK-L-TST-042 | ready to build for the approved custody boundary. Storage product, retention, key ownership, and residency remain open. |
| GK-N-STY-039 | Apply retention periods, key ownership, and residency to evidence stores. Encryption and a retention lock remain required. The period, the owner, and the region are not chosen in this backlog. A deployment that cannot retention-lock evidence is not described as meeting the evidence requirement. | Owner and region acceptance cannot pass while those inputs are open. Duration acceptance uses the 7-year default or the configured period. The retention-lock claim can still be reviewed. | GK-REQ-0126, GK-G-OPEN-001, GK-G-OPEN-002, GK-G-OPEN-003 | GK-L-TST-044 for the lock claim only | blocked on key ownership and residency |

### GK-N-EP-014 — Inventory

Trace: GK-REQ-0025, GK-REQ-0026, GK-ADR-021, GK-E-SVC-005, GK-B-CMP-013.
Proving tests: GK-L-TST-051, GK-A-AC-002.

#### GK-N-FEAT-022 — Mode and coverage register

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-040 | Record each onboarded path with exactly one of `advisory`, `sdk-integrated`, `gateway-enforced`, or `observability-only`, plus the integration pattern and uncovered paths. Observability-only remains its own mode. A path is `gateway-enforced` only when the execution path is controlled. | Inventory extract shows one mode per path. Observability-only is present and is not collapsed into advisory. | GK-REQ-0025, GK-A-AC-002, GK-ADR-021 | GK-L-TST-051, GK-A-AC-002 | ready to build |
| GK-N-STY-041 | Classify a production action, data class, or autonomy level as requiring or not requiring a controlled path, using the approved starter catalogue. Do not invent further action names. | Classification uses the five approved classes: change access or permissions; move or disclose protected data; spend money or create a payment obligation; change a system of record; run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. | GK-REQ-0169, GK-ADR-036, GK-A-AC-010 | GK-A-AC-010 | ready to build against the approved starter catalogue |

### GK-N-EP-015 — Enterprise adapters

Trace: GK-REQ-0115, GK-REQ-0116, GK-ADR-016, GK-E-SVC-021, artefact K.
Proving tests: GK-L-TST-024, artefact K adapter certification tests.

#### GK-N-FEAT-023 — Optional adapter contracts

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-042 | Provide optional adapters for identity, SIEM, ITSM, secrets, GRC, and DLP. Use least-privilege, tenant-scoped credentials. Map each adapter to the GIC. Do not require a named vendor product. Basic governance succeeds when a vendor adapter is absent. Adapter success is not runtime enforcement. | Governance works with the vendor adapter absent. Each adapter record carries `enforcementClaim` of `none`. | GK-REQ-0115, GK-REQ-0116, GK-ADR-016, GK-K-ADP-001 to GK-K-ADP-006, GK-K-CERT-008 | GK-L-TST-024 | ready to build |
| GK-N-STY-043 | Record adapter or webhook delivery failure. Leave the original decision unchanged. A SIEM alert, an ITSM approval state, or a GRC acceptance does not change a decision to `ALLOW` and does not certify an asset. Do not log secret values. | SIEM certification shows receipt or a recorded delivery failure, and the decision is unchanged. Secrets certification shows the secret value is absent from logs. | GK-REQ-0116, GK-E-NEG-015, GK-ADR-019, GK-K-ADP-002, GK-K-ADP-003, GK-K-ADP-004, GK-K-ADP-005 | Artefact K certification tests for SIEM delivery failure, ITSM unavailability, secrets non-logging, and GRC unavailability | ready to build |

### GK-N-EP-016 — Deployment patterns

Trace: GK-REQ-0008, GK-REQ-0049, GK-ADR-026, GK-ADR-029, GK-ADR-039, GK-E-DU-001 to GK-E-DU-003, artefact I.
Proving tests: GK-L-TST-023, GK-A-AC-021, GK-L-TST-035.

#### GK-N-FEAT-024 — Deployable packages

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-044 | Package the control plane, the gateway, and the bridge so they can be deployed independently. Support container, Kubernetes, and VM placement, and a desktop or on-premises host for the bridge. Kubernetes is a supported option. A client without Kubernetes uses the container or VM package. A starter deployment with no gateway is not runtime-enforced. Pod, node, and VM logs are not the evidence store. | Deployment review shows the placement options and no Kubernetes requirement. Starter profile GK-I-PRF-001 is not labelled gateway-enforced. | GK-REQ-0008, GK-ADR-026, GK-ADR-029, GK-I-PAT-005, GK-I-PAT-006, GK-I-PRF-001 | GK-L-TST-023, GK-A-AC-021 | ready to build |
| GK-N-STY-045 | For SaaS and public-cloud hosting, client-side components use outbound connectivity to the control plane. Inbound internet access into the client network is not required. A SaaS control plane with no customer-side enforcement point is not gateway enforcement of client tool traffic. | Hosting record labels a SaaS-only starter as not gateway-enforced. | GK-REQ-0008, GK-REQ-0193, GK-ADR-039, GK-I-HST-001, GK-I-PAT-001 | GK-L-TST-023, GK-A-AC-021 | ready to build |
| GK-N-STY-052 | Support private cloud, hybrid, on-premises, restricted-network, and multi-region placement as artefact I patterns GK-I-PAT-002, GK-I-PAT-003, GK-I-PAT-004, GK-I-PAT-007, and GK-I-PAT-008. Each pattern uses the same contracts. A site or region that cannot complete a mandatory check fails closed for its controlled path. Placement does not create an estate-wide enforcement claim. No region is named. Offline revocation duration stays unset. | Hosting review covers each named pattern. A failed site or region does not receive `ALLOW` because another site or region succeeded. Residency naming stays open. | GK-REQ-0008, GK-I-PAT-002, GK-I-PAT-003, GK-I-PAT-004, GK-I-PAT-007, GK-I-PAT-008 | GK-L-TST-023, GK-L-TST-035 | ready to build for placement and fail-closed behaviour. GK-N-STY-024 and GK-N-STY-033 remain blocked. |

#### GK-N-FEAT-025 — Capacity and disconnected operation

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-046 | Size and load-test gateway, policy, and evidence services against stated workload inputs and the unvalidated planning targets in artefact J. Do not invent throughput, concurrency, tenant count, payload size, evidence volume, instance capacity, HITL volume, or query volume. | Load tests remain blocked until GK-J-CAP-001 to GK-J-CAP-009 have the missing inputs. | GK-REQ-0157, GK-J-CAP-001 to GK-J-CAP-009, GK-J-SLO-001 to GK-J-SLO-006 | GK-L-LOAD-001 to GK-L-LOAD-006 | blocked on missing capacity inputs |

### GK-N-EP-017 — Certification

Trace: GK-REQ-0153, GK-REQ-0201, GK-ADR-019, GK-ADR-022, artefacts K and L.
Proving tests: GK-L-NEG-010, GK-L-NEG-011, GK-K-CERT-001 to GK-K-CERT-012.

#### GK-N-FEAT-026 — Certification execution

| Story | Build intent | Acceptance | Trace | Test | Status |
| --- | --- | --- | --- | --- | --- |
| GK-N-STY-047 | Run certification for each pattern by independent quality engineering. Record pattern, mode, contract version, uncovered paths, and, where MCP is used, the protocol revision and the SDK revision actually tested. Fail a claim of universal interception. Fail a runtime-enforced label on a query, SDK, or telemetry path. Include the unmediated bridge call. Do not certify gateway-routed MCP and a managed bridge as one enforcement strength. Do not claim a method outside `tools/list` and `tools/call` as enforced. A hash match is not tool-safety certification. No certification has been run. | Certification rules GK-K-CERT-001 to GK-K-CERT-012 pass for the pattern under test. Protocol conformance for the named MCP revision passes where the pattern uses MCP. | GK-REQ-0153, GK-REQ-0201, GK-ADR-019, GK-ADR-022, GK-K-CERT-001 to GK-K-CERT-012 | GK-L-TST-001, GK-L-TST-005, GK-L-NEG-010, GK-L-NEG-011, GK-L-TST-010 | ready to build as a test activity. Blocked stories stay outside a passed certification claim. |

---

## 3. Dependencies

| Dependency | Affects | Status |
| --- | --- | --- |
| Contract `0.1.0` | GK-N-STY-001, GK-N-STY-006, GK-N-STY-007, GK-N-STY-016, GK-N-STY-035, GK-N-STY-050 | Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| GK-N-STY-001 shared decision | Gateway, bridge, REST, HITL, and evidence stories | Required before those paths can return a decision. |
| GK-N-STY-004 and GK-N-STY-005 | GK-N-STY-006, GK-N-STY-048 | Dual-era server behaviour before query tools and gateway era handling. |
| GK-N-STY-019 | GK-N-STY-008, GK-N-STY-010, GK-N-STY-016 | Identity before a controlled or REST decision. |
| GK-N-STY-023 | GK-N-STY-008, GK-N-STY-013 | Activated bundle before local enforcement. |
| GK-N-STY-027 | GK-N-STY-008, GK-N-STY-013 | Manifest comparison on a controlled path. |
| GK-N-STY-029 and GK-N-STY-030 | GK-N-STY-008 when the decision is `REQUIRE_HITL` | Pause and invalidation before execution. |
| GK-N-STY-035 and GK-N-STY-037 | Controlled-path completion stories | Evidence capture and handoff-failure rule. Custody boundary approved. |
| GK-ADR-027 | All build stories | Core language and stack unselected. Stories do not name a core language. |
| GK-ADR-035 | GK-N-STY-003 | GK-ADR-035 is approved. OPA/Rego and the adopted draft roles are selected. Engine-specific packaging, storage, and evaluation syntax are not named and are not invented here. |
| GK-ADR-036 | GK-N-STY-041 | Approved. Story can use the starter catalogue. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | GK-N-STY-015 | Approved. Credential story stays blocked until the credential model is designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | GK-N-STY-028, GK-N-STY-031, and final digest proof for GK-N-STY-036 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. HMAC key unnamed. |
| GK-ADR-040 | GK-N-STY-024 | Approved. Fail-closed behaviour can proceed. Offline revocation channel stays undesigned. |
| GK-ADR-041 | GK-N-STY-021 | GK-ADR-041 approved. Artefact F is approved. Approval of artefact F does not close its open queries. Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | GK-N-STY-012, and any wider claim in GK-N-STY-047 | Unblocked for the approved list. Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-032 | GK-N-STY-038 | Approved. Storage product, retention, key ownership, and residency remain open. |
| Telemetry time limit | GK-N-STY-018 | Blocked. |
| Retention, key ownership, residency | GK-N-STY-033, GK-N-STY-039 | Blocked. |
| Capacity inputs | GK-N-STY-046 | Blocked. |
| Programme gates in artefact M | Release of completed stories | GK-M-GATE-001 to GK-M-GATE-010 have not passed. |

---

## 4. Open questions, risks, and approval gate

| ID | Question |
| --- | --- |
| GK-N-OQ-001 | Select the core stack, if a stack must be named before build. GK-ADR-027 leaves it unselected. |
| GK-N-OQ-002 | Approve the blocked decisions and missing inputs listed in section 3. |
| GK-N-OQ-003 | Approve product tool names before they are treated as locked interface names. |
| GK-N-OQ-004 | Approve artefacts B through M before this backlog is treated as an approved build baseline. Those artefacts were approved by the enterprise architect on 22 December 2026. This query remains open. Approval of those artefacts does not close this query. |
| GK-N-OQ-005 | Artefact L has no dedicated identifier for unsupported contract-version rejection. GK-N-STY-007 uses GK-D-NEG-004 until a test identifier is added to the test strategy. |

| Risk | Why it remains |
| --- | --- |
| A blocked story is built by inventing the missing decision | Blocked status is explicit. Definition of Done rejects that completion. |
| A query, SDK, or telemetry story is marked runtime-enforced | Definition of Done requires the honest label. |
| An MCP story invents a method or applies one era’s session rules to the other | Definition of Done requires protocol conformance for both revisions. |
| Core language is read as a client mandate | The core stack is unselected and is not a client requirement. |
| Gateway and bridge are certified as one enforcement strength | GK-N-STY-047 and GK-K-CERT-006 require separate claims. |
| Digest fields are treated as an approved algorithm | GK-N-STY-028, GK-N-STY-031, and final proof for GK-N-STY-036 stay blocked. |

**Gate:** Artefact N approval.
**Approver:** Engineering lead, with quality engineering and enterprise architect concurrence.
**Exit criteria:** Epics, features, stories, dependencies, acceptance criteria, and Definition of Done are present. Every required area is covered. Each epic and story traces to a requirement, an artefact identifier, and a test. Blocked items remain blocked. Definition of Done includes honest labels, fail-closed tests, evidence integrity, and MCP conformance where the story touches MCP. No code, no client mandate, and no invented MCP method.
**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.
**Next artefact after this gate:** O. Not produced in this task.

---

## 5. Decisions left unlocked

GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. Retention, key ownership, residency, the exact storage product, telemetry time limit, capacity inputs, and the core stack remain open. Earlier artefacts are approved. Approval of those artefacts does not close their open queries.

---

## 6. Backlog addition

**Status of this section:** Review completed by the enterprise architect on 22 December 2026. Sections 1 to 5 remain the approved backlog. This section does not close open queries. A story that needs an unset value is implementation-blocked.

The approved backlog had no portal, onboarding-product, compliance-mapping, rate-limit, action-budget, output-validation, policy-pack, or model-governance story. Frontend engineers are in the artefact M staffing table. These stories do not name a client language. Portal implementation uses React + TypeScript only as the blueprint section 11 design basis. `GK-ADR-027` still leaves the core stack unselected.

### GK-N-EP-018 — Portal and experience

Trace: `GK-REQ-0052`, `GK-REQ-0206`, `GK-M-WS-005`, `design-portal-and-dashboard.md`.

| Story | Build intent | Acceptance | Status |
| --- | --- | --- | --- |
| GK-N-STY-053 | Implement the ten portal modules in `GK-PORTAL-001` to `GK-PORTAL-010`. Each module shows the fields that design names and denies cross-tenant reads. | Each module is present. A cross-tenant read is denied. No module labels an uncontrolled path runtime-enforced. | implementation ready. Review completed by the enterprise architect on 22 December 2026. |
| GK-N-STY-054 | Show the twelve success measures and the ten programme gates. Display baseline and result as missing. Do not display a registered-agent count as success. | Each measure shows Missing for baseline and result. Each gate shows not passed. | implementation ready for the display rule. Measured values stay absent, so a measured result stays implementation-blocked. |
| GK-N-STY-055 | Provide the admin console commands in the portal design: tenant configuration, integration registration, and distribution of an already signed bundle. | An unsigned bundle is not activated from the console. | implementation ready |
| GK-N-STY-056 | Provide the developer portal: onboarding steps, blank sample shapes, and the conformance pack marked not run. | The developer portal does not issue a runtime-enforced label and does not require a client stack. | implementation ready |

### GK-N-EP-019 — Runtime limits and output validation

| Story | Build intent | Acceptance | Status |
| --- | --- | --- | --- |
| GK-N-STY-057 | Enforce a configured rate limit on a controlled path. | An exceeded configured rate is not `ALLOW`. | implementation-blocked until a rate value is configured. No rate is invented. The control rule itself is implementation ready. |
| GK-N-STY-058 | Enforce a configured action budget on a controlled path. | An exceeded configured budget is not `ALLOW`. | implementation-blocked until a budget value is configured. No budget is invented. The control rule itself is implementation ready. |
| GK-N-STY-059 | Validate a tool output against the approved output schema where that schema is available. | A failed schema check is not reported as successful governed execution. | implementation ready for the schema-available case. The no-schema rule stays implementation-blocked. |

### GK-N-EP-020 — Catalogue, packs, mapping, and model governance

| Story | Build intent | Acceptance | Status |
| --- | --- | --- | --- |
| GK-N-STY-060 | Store and apply policy packs `GK-PACK-001` to `GK-PACK-005` under the approved publication rules. | An unsigned pack bundle is not activated. A narrower pack does not override a mandatory enterprise control without a governed exception. | implementation ready for lifecycle rules. Numeric thresholds stay unset and implementation-blocked. |
| GK-N-STY-061 | Store Control Mapping records `GK-G-ENT-012` with the artefact O status values. | Missing evidence is stored as `gap`, not as compliance. | implementation ready. No framework assessment is claimed. |
| GK-N-STY-062 | Record model provider, model identifier, and change where those facts are observable. | An unobserved model identity is recorded as not observed. No model identifier is invented. | implementation ready |

### GK-N-EP-021 — Onboarding product and additional adapters

| Story | Build intent | Acceptance | Status |
| --- | --- | --- | --- |
| GK-N-STY-063 | Implement onboarding steps `GK-ONB-001` to `GK-ONB-011` and sample shapes `GK-SAMP-001` to `GK-SAMP-005`. | Samples contain no client credential or endpoint value. Telemetry-only duration stays unset. | implementation ready except the duration criterion, which stays implementation-blocked because the time limit is unset. |
| GK-N-STY-064 | Run conformance pack `GK-CONF-001` to `GK-CONF-010`. | Independent quality engineering records the result. | implementation-blocked for a passed result. No result exists. Digest and bridge-credential cases stay blocked on those open items. |
| GK-N-STY-065 | Provide optional adapters `GK-ADP-007` to `GK-ADP-011` for agent platforms, developer platforms, data platforms, SOAR, and vulnerability management. | Governance works with each adapter absent. No adapter is certified by this story. | implementation ready as optional adapters. Certification stays implementation-blocked. |

**Addition counts:** 4 epics, 13 stories. Review of this section was completed by the enterprise architect on 22 December 2026.

---

## 7. CLI backlog addition

**Status of this section:** Drafted for review on 24 December 2026. Not approved. Sections 1 to 5 remain the approved backlog. Section 6 remains the portal and related addition whose review was completed on 22 December 2026. This section does not close open queries. A story that needs an unset value, an unnamed command string, or an unnamed CLI credential stays implementation-blocked.

The approved backlog and section 6 had no command-line story. These stories do not name a client language. They do not lock typed command strings. CLI operations use the same control-plane decisions, identity checks, and fail-closed rules as the portal and the REST API. `GK-ADR-001`, `GK-ADR-011`, `GK-ADR-013`, `GK-ADR-023`. `GK-ADR-027` still leaves the core stack unselected. Proposed artefact C product tool names are not used as locked CLI command names. `GK-ADR-031`.

### GK-N-EP-022 — Command-line interface

Trace: `GK-REQ-0052`, `GK-E-SVC-001`, `GK-E-SVC-017`, `design-cli.md`.

| Story | Build intent | Acceptance | Status |
| --- | --- | --- | --- |
| GK-N-STY-066 | Provide CLI command groups `GK-CLI-001` to `GK-CLI-007` for inventory, policy, approvals, audit, incidents, reporting, and administration. Each group uses the portal fields and control-plane services named in `design-cli.md`. | Each group is present. A cross-tenant read is denied. No group labels an uncontrolled path runtime-enforced. | drafted for review on 24 December 2026. Not approved. Proposed command names: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, `administration`. Those names are not approved. Flags stay unnamed. |
| GK-N-STY-067 | Apply the same identity checks, fail-closed rules, and non-passthrough rule to CLI operations that the portal and REST API already use. | An unauthenticated or incomplete mandatory check does not produce `ALLOW` and does not apply a partial privileged change. A CLI result uses `enforcementClaim` of `none`. An inbound bearer token is not forwarded to a downstream resource server. | drafted for review on 24 December 2026. Not approved. CLI credential type stays unnamed. |
| GK-N-STY-068 | Show the twelve success measures and the ten programme gates from the reporting command group. Display baseline and result as missing. Do not display a registered-agent count as success. | Each measure shows Missing for baseline and result. Each gate shows not passed. The reconciled gate model shows not approved. | drafted for review on 24 December 2026. Not approved. Measured values stay absent, so a measured result stays implementation-blocked. |
| GK-N-STY-069 | Provide the administration commands already named for the admin console: tenant configuration, integration registration, and distribution of an already signed bundle. | An unsigned bundle is not activated from the CLI. | drafted for review on 24 December 2026. Not approved. |

**CLI addition counts:** 1 epic, 4 stories. Drafted for review on 24 December 2026. Not approved.
