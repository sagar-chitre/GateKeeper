# Artefact A — Requirements and Capability Catalogue

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:** `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md` and `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
**Baseline content:** Uploaded blueprint v4, sections 1–31, dated 22 December 2026. At the 22 December 2026 approval, cover “Version 1.0” and footer “Version 2.0” were document-control defects. See GK-ADR-034. On 24 December 2026 the saved cover reads Version 1.4. The footer still reads Version 2.0.
**This artefact does not produce artefacts B–Q, service designs, or implementation code.**

Identifiers in this artefact are stable: `GK-A-PER`, `GK-A-UC`, `GK-A-CAP`, `GK-A-FR`, `GK-A-AC`.

---

## 1. Purpose

This catalogue defines who uses GateKeeper.AI, the use cases, the capabilities, the functional requirements, and the acceptance criteria. It protects one principle: govern heterogeneous AI solutions without forcing those solutions to become homogeneous.

Every item traces to matrix requirements (`GK-REQ`) and architectural decisions (`GK-ADR`). Where an acceptance criterion still needs the telemetry-only time limit, the criterion is marked **blocked**. GK-ADR-036 is approved. The threshold principle is decided: privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. Do not invent further action names.

Approved decisions used here, and not weakened:

- Four governance modes. Runtime-enforced is claimed only when the execution path is controlled. GK-ADR-021.
- Five integration patterns, each with an honest limit. GK-ADR-022.
- Fail closed on mandatory checks. GK-ADR-023.
- Tamper-evident, independently verifiable evidence on production governed paths. GK-ADR-024.
- Minimum behaviour assurance is mandatory. GK-ADR-025.
- MCP revisions 2026-07-28 and dual-era 2025-11-25. GK-ADR-030.
- No mandated client language, framework, model provider, cloud, agent architecture, or deployment model. GK-ADR-010, GK-ADR-027, GK-ADR-033.
- Telemetry-only onboarding is transitional, labelled monitoring, never enforcement. The time limit is unset. GK-ADR-043.
- GK-ADR-036 is approved. Privileged production actions must use a controlled path. A production action is privileged, and must use a controlled path, when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim.

GK-ADR-032 is approved. That approval does not approve artefacts B or G. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. stdio and private tools are brought under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls that prevent an unmediated launch or direct call. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. On 22 December 2026 the enterprise architect chose RFC 8785, SHA-256 from NIST FIPS 180-4 computed over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.

---

## 2. Protocol baseline

Looked up on 22 December 2026. GateKeeper supports both revisions. GK-ADR-030.

| Topic | MCP 2026-07-28 | MCP 2025-11-25 | Classification |
| --- | --- | --- | --- |
| Current official status on the lookup date | Current revision | Legacy revision; dual-era support is a GateKeeper product decision, now approved | Product scope: GK-ADR-030 |
| Lifecycle | No `initialize` handshake. Each request declares protocol version. Servers must implement `server/discover`. Unsupported version returns `UnsupportedProtocolVersionError`. | `initialize` request, server result, then `notifications/initialized`. Version is negotiated in that handshake. | Protocol-confirmed. Sources: https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning and https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle |
| Sessions | No protocol-level session and no `Mcp-Session-Id`. | Streamable HTTP may use `MCP-Session-Id` after initialization. | Protocol-confirmed. 2026-07-28 changelog; 2025-11-25 transports: https://modelcontextprotocol.io/specification/2025-11-25/basic/transports |
| Dual-era rule | A 2026-07-28 client or server must not be treated as if it had a 2025-11-25 session. | A 2025-11-25 client must not be required to use 2026-07-28 per-request metadata as if the handshake did not exist. | Product rule GK-ADR-030. The specification allows dual-era implementations; GateKeeper requires them. |
| Transports | stdio and Streamable HTTP. Streamable HTTP is POST to one MCP endpoint. Required headers include `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` for `tools/call`, `resources/read` and `prompts/get`. Body remains the source of truth. | stdio and Streamable HTTP. Streamable HTTP uses POST and may use GET for an SSE stream. `MCP-Protocol-Version` is required on subsequent HTTP requests. | Protocol-confirmed |
| Tools | `tools/list` and `tools/call`. Tool definition includes name, optional description, `inputSchema`, optional `outputSchema`, optional annotations. Annotations are untrusted unless from a trusted server. | Same tool methods. Annotations are likewise untrusted unless from a trusted server. | Protocol-confirmed. Neither revision defines a manifest registry, digest, pin, or safety proof. |
| Resources and prompts | `resources/list`, `resources/read`, `prompts/list`, `prompts/get`. | Same methods, under the 2025-11-25 lifecycle. | Protocol-confirmed. The gateway method-scope rules are approved. Artefact C places resource and prompt handling out of enforcement scope and states that those operations are not enforced. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| Authorization | Optional in the protocol. When HTTP authorization is used, audience validation is required and the server must not pass through the client token. stdio should retrieve credentials from the environment and should not follow the HTTP authorization specification. | Same authorization rules on the 2025-11-25 authorization specification. | Protocol-confirmed when authorization is used. GateKeeper’s non-passthrough rule is also a product requirement. GK-ADR-004. |
| Governance tools named in the blueprint | Not protocol methods. | Not protocol methods. | Product extensions. Illustrative names only. GK-ADR-031. |
| Decision values, HITL approval objects, governance modes, GIC, evidence hash chains | Not defined by MCP. | Not defined by MCP. | Product extensions. |

No MCP method, header, or session feature is invented in this catalogue. Final Governance MCP tool names are not frozen here. GK-ADR-031.

---

## 3. Governance modes and integration patterns

### 3.1 Governance modes

| Mode | Meaning | Runtime-enforced claim |
| --- | --- | --- |
| Advisory | The solution can query the Governance MCP Server or otherwise obtain a pre-action governance result. The execution path is not controlled by GateKeeper. | Never |
| SDK-integrated | The application calls GateKeeper through REST or an SDK at defined points. The check can be bypassed unless the execution path is also controlled. | Never, unless a separate controlled path exists and is the path actually used |
| Gateway-enforced | MCP traffic, or bridge-mediated traffic, executes only through a controlled path, and bypass paths are closed or declared uncovered. | Only when that path control is true |
| Observability-only | Lifecycle or execution events are ingested. This is monitoring. | Never |

Policy actions `observe`, `advise`, `block`, `require approval` and `quarantine` are not governance modes. GK-REQ-0150, GK-ADR-021.

### 3.2 Five integration patterns and the honest limit of each

| Pattern | Capabilities | Limitation | Security strength | Mode if that is the only path |
| --- | --- | --- | --- | --- |
| Native MCP client/server | Query governance through the Governance MCP Server using MCP tools, resources or prompts of the supported revision. | A query does not prove that a later tool call was intercepted. | Advisory, unless execution is also routed through a controlled path | Advisory |
| MCP Gateway-routed execution | Intercept MCP discovery and invocation for traffic that reaches the gateway. Authenticate, compare the tool definition with the approved baseline, decide, pause for bound approval when required, execute with separate downstream credentials, and record evidence. | A remote Streamable HTTP gateway does not see unmediated stdio, embedded calls, or private execution. If the agent can call the tool directly, that call is not gateway-enforced. | Strong only for mandatorily routed traffic with bypass controls | Gateway-enforced only when the path is controlled |
| Managed bridge/sidecar | Mediate local stdio, private-network, or non-MCP tools that a remote gateway cannot see. | Enforces only traffic the bridge actually mediates. Unmediated local calls are uncovered. GK-ADR-037 is approved: a remote HTTP gateway is not claimed to intercept stdio. If the bridge is absent or bypassed, the path is not gateway-enforced. The bridge credential model, process supervision, and failure behaviour stay to be designed. HTTP bearer rules are not assumed for stdio. | Strong only for mediated traffic | Gateway-enforced only for mediated, controlled traffic |
| REST API and language SDK | Pre-action checks, identity propagation and telemetry for runtimes that do not use MCP, in any client language. | The application can skip the call. REST and SDK do not by themselves control downstream execution. | SDK-integrated, unless reinforced by a controlled execution path | SDK-integrated |
| Event/webhook telemetry | Lifecycle, execution, approval, policy and incident notification. | Retrospective events do not prevent execution. | Observability-only | Observability-only |

Prerequisites common to every pattern: registered asset, owner, tenant, and an honest mode label. Gateway-routed and bridge patterns additionally need identity, approved connection or bridge configuration, and bypass controls: downstream ACLs, egress controls, workload identity, and managed bridges where the remote gateway cannot see the tool. GK-REQ-0027, GK-ADR-008.

Failure modes that every pattern must surface: identity failure, policy unavailable, manifest mismatch, approval invalid, evidence not durably recorded, and bypass detected or uncovered. Mandatory-check failure does not become allow. GK-ADR-023.

Certification must record the pattern, the mode, and uncovered paths. A blueprint Tier 2 label must not certify gateway and bridge as one enforcement strength. GK-ADR-022.

Policy decisions on every pattern map to the same Governance Integration Contract outcomes: `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, `INDETERMINATE`. Those values are product contract values, not MCP fields. GK-ADR-009.

### 3.3 Threshold principle, starter privileged-action catalogue, and transitional telemetry

GK-ADR-036 is approved by the enterprise architect on 22 December 2026. The threshold principle is decided: privileged production actions must use a controlled path. A production action is privileged, and must use a controlled path, when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. Advisory, SDK-integrated, and observability-only paths still must not be labelled runtime-enforced. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Do not invent further action names. GK-ADR-036, GK-REQ-0169.

Telemetry-only onboarding is transitional only. It is labelled monitoring, never enforcement. It is not a steady production state. The time limit is unset. GK-ADR-043.

---

## 4. Personas

| ID | Persona | Goal | Trace |
| --- | --- | --- | --- |
| GK-A-PER-001 | AI solution developer | Onboard an agent in the team’s own language, framework, model and deployment, without a rewrite. | GK-REQ-0003, GK-REQ-0004, GK-REQ-0054, GK-ADR-010, GK-ADR-020 |
| GK-A-PER-002 | Agent business owner | Own purpose, risk acceptance and production approval, distinct from technical certification. | GK-REQ-0056, GK-ADR-019 |
| GK-A-PER-003 | Security architect | Confirm identity, non-passthrough, fail-closed checks, bypass controls and honest enforcement labels. | GK-REQ-0026, GK-REQ-0143, GK-REQ-0146, GK-ADR-004, GK-ADR-008, GK-ADR-023 |
| GK-A-PER-004 | Human approver | Approve or deny one exact transaction, and see the approval invalidated if bound parameters change. | GK-REQ-0105, GK-REQ-0107, GK-ADR-006 |
| GK-A-PER-005 | Compliance auditor | Verify evidence independently and see control mapping without treating a hash match as proof of safety. | GK-REQ-0112, GK-REQ-0125, GK-REQ-0133, GK-ADR-007, GK-ADR-024 |
| GK-A-PER-006 | Platform operator | Operate control plane and data plane, suspend an asset, and see coverage against discovered activity. | GK-REQ-0024, GK-REQ-0109, GK-REQ-0138, GK-ADR-002 |
| GK-A-PER-007 | MCP server or tool owner | Register a server and tools, publish an approved manifest baseline, and reapprove material changes. | GK-REQ-0087, GK-REQ-0089, GK-ADR-007 |
| GK-A-PER-008 | Risk owner | Apply the approved starter privileged-action catalogue. A production action that can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval must use a controlled path. Do not invent further action names. | GK-REQ-0169, GK-ADR-036 |
| GK-A-PER-009 | Enterprise architect | Keep one governance model across heterogeneous solutions and reject a client technology mandate. | GK-REQ-0001, GK-REQ-0022, GK-ADR-001, GK-ADR-010 |

---

## 5. Use cases

| ID | Use case | Primary persona | Mode and pattern | Trace |
| --- | --- | --- | --- | --- |
| GK-A-UC-001 | Register a heterogeneous AI solution and receive an agent identity and integration profile, without changing language, framework, model provider, cloud, agent architecture or deployment model. | GK-A-PER-001 | Any mode; any pattern | GK-REQ-0003, GK-REQ-0054, GK-REQ-0071, GK-ADR-010, GK-ADR-020 |
| GK-A-UC-002 | Query the Governance MCP Server for policy, risk, manifest or approval information before acting. | GK-A-PER-001 | Advisory; Native MCP | GK-REQ-0021, GK-REQ-0029, GK-ADR-003, GK-ADR-021 |
| GK-A-UC-003 | Route MCP tool discovery and invocation through the MCP Gateway, with bypass controls, and record the path as gateway-enforced only when that control is real. | GK-A-PER-003 | Gateway-enforced; Gateway-routed | GK-REQ-0023, GK-REQ-0030, GK-REQ-0040, GK-ADR-003, GK-ADR-008 |
| GK-A-UC-004 | Place a managed bridge in front of a local stdio or private tool, and label only mediated traffic as controlled. | GK-A-PER-001 | Gateway-enforced only for mediated traffic; Managed bridge | GK-REQ-0037, GK-REQ-0151, GK-ADR-022 |
| GK-A-UC-005 | Integrate a non-MCP application through REST or an SDK, and label the path SDK-integrated. | GK-A-PER-001 | SDK-integrated; REST/SDK | GK-REQ-0031, GK-REQ-0038, GK-ADR-012, GK-ADR-022 |
| GK-A-UC-006 | Send lifecycle and execution events for transitional telemetry-only onboarding, labelled monitoring. | GK-A-PER-006 | Observability-only; Event/webhook | GK-REQ-0032, GK-REQ-0039, GK-ADR-043 |
| GK-A-UC-007 | Obtain the same decision semantics from the shared governance engine on MCP, gateway, REST, SDK and bridge paths. | GK-A-PER-009 | All modes | GK-REQ-0022, GK-REQ-0069, GK-ADR-001, GK-ADR-009 |
| GK-A-UC-008 | Administer policy, inventory and trust on the control plane while live requests are handled on the data plane. | GK-A-PER-006 | All modes | GK-REQ-0024, GK-REQ-0048, GK-ADR-002 |
| GK-A-UC-009 | Approve or deny one transaction, bound to agent, user or delegation context, tool, target, parameter digest, policy version, expiry and transaction. | GK-A-PER-004 | Gateway-enforced when the pause is enforced; advisory query may request approval but cannot enforce the pause | GK-REQ-0092, GK-REQ-0105, GK-ADR-006 |
| GK-A-UC-010 | Change an approved parameter and have the previous approval rejected. | GK-A-PER-004 | Gateway-enforced | GK-REQ-0107, GK-ADR-006 |
| GK-A-UC-011 | Detect a tool-definition change before execution, quarantine a suspicious change, and refuse to treat a hash match as proof of safety. | GK-A-PER-007 | Gateway-enforced | GK-REQ-0089, GK-REQ-0112, GK-ADR-007 |
| GK-A-UC-012 | Deny a governed call when identity, audience, scope, policy or manifest checks cannot be completed. | GK-A-PER-003 | All modes for the check; gateway-enforced for execution denial | GK-REQ-0098, GK-REQ-0146, GK-ADR-023 |
| GK-A-UC-013 | Reject any attempt by the gateway to forward the inbound bearer token to the downstream resource server. | GK-A-PER-003 | Gateway-enforced | GK-REQ-0143, GK-REQ-0145, GK-ADR-004 |
| GK-A-UC-014 | Refuse to report a successful governed execution when required evidence cannot be durably recorded and later verified. | GK-A-PER-005 | All production governed paths | GK-REQ-0124, GK-REQ-0125, GK-REQ-0128, GK-ADR-024 |
| GK-A-UC-015 | Report an uncovered direct tool call as not gateway-enforced. | GK-A-PER-006 | Any path with a bypass | GK-REQ-0040, GK-REQ-0026, GK-ADR-008, GK-ADR-021 |
| GK-A-UC-016 | Suspend an asset and prevent execution on controlled paths, while reporting uncontrolled paths as still uncovered. | GK-A-PER-006 | Gateway-enforced for prevention | GK-REQ-0109, GK-ADR-019 |
| GK-A-UC-017 | Connect a 2026-07-28 MCP client and a 2025-11-25 MCP client without applying the other revision’s session assumptions. | GK-A-PER-001 | Advisory or gateway-enforced, depending on path | GK-REQ-0162, GK-ADR-030 |
| GK-A-UC-018 | Operate a starter deployment with no gateway, labelled advisory, SDK-integrated or observability-only. | GK-A-PER-009 | Not gateway-enforced | GK-REQ-0191, GK-ADR-029 |
| GK-A-UC-019 | Detect drift against the mandatory minimum assurance baseline and take a defined response. | GK-A-PER-006 | All modes, with prevention only on controlled paths | GK-REQ-0129, GK-REQ-0130, GK-ADR-025 |
| GK-A-UC-020 | Attempt to mark a telemetry-only or SDK path as runtime-enforced, and have the catalogue and inventory reject that label. | GK-A-PER-003 | Observability-only or SDK-integrated | GK-REQ-0025, GK-REQ-0026, GK-ADR-021, GK-ADR-043 |
| GK-A-UC-021 | Ask whether a production action must use a controlled path. Classify it with the approved starter catalogue: privileged if it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. Do not invent further action names. | GK-A-PER-008 | Any mode; claim only on a controlled path | GK-REQ-0169, GK-ADR-036 |
| GK-A-UC-022 | Ask how long telemetry-only onboarding may last. The duration is unset and the use case cannot close. | GK-A-PER-006 | Observability-only, transitional | GK-ADR-043 |

**Use-case count:** 22.

---

## 6. Capability catalogue

| ID | Capability | What the product must do | Honest limit | Trace |
| --- | --- | --- | --- | --- |
| GK-A-CAP-001 | Enterprise AI inventory | Register agents, models, MCP servers, tools, owners, versions, permissions, risk profile, governance mode and uncovered paths. | Registration is not enforcement. | GK-REQ-0017, GK-REQ-0025, GK-REQ-0071 |
| GK-A-CAP-002 | Governance MCP Server | Pull/query governance over MCP for supported revisions. | Query is advisory unless execution is also controlled. | GK-REQ-0021, GK-ADR-003 |
| GK-A-CAP-003 | MCP Gateway | Intercept and enforce MCP traffic that is actually routed through it. | Cannot claim interception of traffic it never receives. | GK-REQ-0023, GK-REQ-0151, GK-ADR-003 |
| GK-A-CAP-004 | Shared governance engine | One decision authority for every path. | A local bundle evaluation is the published policy, not a second policy. | GK-REQ-0022, GK-ADR-001, GK-ADR-018 |
| GK-A-CAP-005 | Control plane and data plane | Separate administration from live request handling, with independent deployment and scaling. | Evidence custody boundary is approved under GK-ADR-032. That approval does not approve artefacts B or G. | GK-REQ-0024, GK-REQ-0048, GK-ADR-002 |
| GK-A-CAP-006 | REST, SDK, events and bridges | Provide the non-MCP and local-tool surfaces, mapped to the GIC. | Each surface keeps the limit in section 3.2. | GK-REQ-0006, GK-ADR-012, GK-ADR-022 |
| GK-A-CAP-007 | Identity and trust | Separate human, agent, client, server, tool, workload and downstream identity. No single powerful service account for all agents. | stdio credential design is not locked. GK-ADR-037 is approved and does not invent credentials. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. | GK-REQ-0074, GK-REQ-0076, GK-ADR-013 |
| GK-A-CAP-008 | Deterministic policy | Policy-as-code decides privileged allow or deny. An LLM is not the final authority. | Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. | GK-REQ-0082, GK-REQ-0094, GK-ADR-005 |
| GK-A-CAP-009 | Contextual risk | Multi-dimensional risk with mandatory overrides. A score is not the only input. | Risk assessment does not by itself prove enforcement. | GK-REQ-0084, GK-REQ-0086 |
| GK-A-CAP-010 | Manifest registry and pinning | Versioned baselines, runtime comparison, reapproval and quarantine. | A hash match is not proof of safety. Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. | GK-REQ-0087, GK-REQ-0112, GK-ADR-007 |
| GK-A-CAP-011 | Provenance and supply chain | Provenance, dependency, permission and behaviour checks. | Integrity alone is insufficient. | GK-REQ-0091 |
| GK-A-CAP-012 | Transaction-bound HITL | One approval, one exact action, invalid if bound context changes. | An advisory client that ignores the approval result is not gateway-enforced. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The HMAC key stays unnamed and the concrete canonical form is published. | GK-REQ-0105, GK-REQ-0107, GK-ADR-006 |
| GK-A-CAP-013 | Runtime enforcement | Enforce decisions only on a controlled path. | Privileged production actions must use a controlled path. The starter catalogue is the five approved classes in GK-ADR-036. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. | GK-REQ-0096, GK-REQ-0026, GK-ADR-021, GK-ADR-036 |
| GK-A-CAP-014 | Data classification and egress | Classification, minimisation, residency and egress controls. | Default evidence does not store full prompts or payloads. | GK-REQ-0097, GK-REQ-0127, GK-ADR-014 |
| GK-A-CAP-015 | Behaviour assurance and drift | Mandatory minimum baseline: unapproved tool use, new server connection, manifest or permission change, approval or policy bypass, repeated violations. | Advanced analytics may be optional. Detection is not the final privileged allow/deny authority. | GK-REQ-0129, GK-ADR-025 |
| GK-A-CAP-016 | Incident response and suspension | Suspend execution on controlled paths and record the incident. | Suspension cannot stop an uncontrolled path; that path must be reported. | GK-REQ-0109 |
| GK-A-CAP-017 | Tamper-evident audit | Append-only, independently verifiable evidence for production governed paths. | Optional packaging must not switch integrity off. | GK-REQ-0124, GK-REQ-0125, GK-ADR-024 |
| GK-A-CAP-018 | Compliance mapping | Configurable mapping to client frameworks. | Legal applicability is not decided by this catalogue. | GK-REQ-0118, GK-REQ-0133 |
| GK-A-CAP-019 | Enterprise integrations | Adapters to IAM, SIEM, ITSM, secrets, GRC and related systems. | GateKeeper does not replace those systems. Named products are examples. | GK-REQ-0115, GK-REQ-0116, GK-ADR-016 |
| GK-A-CAP-020 | Multi-tenant operations | Tenant-scoped identity, policy, inventory, approval and evidence. | Isolation test bar is still to be specified before production claims. | GK-REQ-0136, GK-ADR-011 |
| GK-A-CAP-021 | Observability, resilience and recovery | Telemetry, independent scaling, and recovery objectives as planning targets. | NFR numbers remain unvalidated planning targets. | GK-REQ-0139, GK-REQ-0157 |
| GK-A-CAP-022 | Universality | Govern any client language, framework, model provider, cloud, agent architecture and deployment model through contracts. | A GateKeeper core stack may be chosen later and must not become a client mandate. | GK-REQ-0003, GK-ADR-010, GK-ADR-027 |

**Capability count:** 22.

---

## 7. Functional requirements

| ID | Requirement | Trace |
| --- | --- | --- |
| GK-A-FR-001 | The product shall govern AI solutions without requiring a rewrite or a common client language, framework, model provider, cloud, agent architecture or deployment model. | GK-REQ-0001, GK-REQ-0003, GK-REQ-0004, GK-ADR-010, GK-ADR-020 |
| GK-A-FR-002 | The product shall provide a Governance MCP Server for pull/query governance and an MCP Gateway for runtime interception of MCP traffic that reaches it. | GK-REQ-0021, GK-REQ-0023, GK-ADR-003 |
| GK-A-FR-003 | Both MCP roles, and every other integration path, shall use one shared governance intelligence engine and the same decision contract. | GK-REQ-0022, GK-REQ-0069, GK-ADR-001, GK-ADR-009 |
| GK-A-FR-004 | The product shall provide REST APIs, language SDKs, events or webhooks, and managed bridges, and shall not treat MCP as the only integration surface. | GK-REQ-0006, GK-ADR-012 |
| GK-A-FR-005 | The product shall separate the control plane from the runtime data plane. | GK-REQ-0024, GK-ADR-002 |
| GK-A-FR-006 | Inventory and reporting shall distinguish advisory, SDK-integrated, gateway-enforced and observability-only governance. | GK-REQ-0025, GK-ADR-021 |
| GK-A-FR-007 | The product shall not label an asset or call runtime-enforced unless the execution path is controlled. | GK-REQ-0026, GK-REQ-0040, GK-ADR-021 |
| GK-A-FR-008 | Each of the five integration patterns shall declare capabilities, limitations, security strength, prerequisites, failure modes, certification and GIC mapping. | GK-REQ-0034, GK-ADR-022 |
| GK-A-FR-009 | Native MCP query shall be classified as advisory unless the subsequent execution path is controlled. | GK-REQ-0029, GK-ADR-021 |
| GK-A-FR-010 | Gateway-routed execution shall be classified as gateway-enforced only for traffic that is mandatorily routed and protected by bypass controls. | GK-REQ-0030, GK-REQ-0027, GK-ADR-008 |
| GK-A-FR-011 | A managed bridge shall be classified as enforcing only the traffic it mediates. Unmediated stdio or private calls shall be reported as uncovered. | GK-REQ-0037, GK-REQ-0151, GK-ADR-022 |
| GK-A-FR-012 | REST and SDK integration shall be classified as SDK-integrated and shall state that the application can bypass the check. | GK-REQ-0031, GK-REQ-0038, GK-ADR-022 |
| GK-A-FR-013 | Event and webhook integration shall be classified as observability-only and shall not be represented as pre-execution prevention. | GK-REQ-0032, GK-REQ-0039, GK-ADR-021 |
| GK-A-FR-014 | Telemetry-only onboarding shall be transitional, labelled monitoring, and shall not be treated as a steady production state. The time limit shall be recorded as unset. | GK-ADR-043 |
| GK-A-FR-015 | The catalogue shall state the approved starter privileged-action classes. A production action that can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval shall use a controlled path. Read-only or advisory use may onboard without a runtime-enforcement claim. Further action names shall not be invented. | GK-REQ-0169, GK-ADR-036 |
| GK-A-FR-016 | Privileged allow, deny, require-approval and quarantine outcomes shall be produced by deterministic policy. An LLM shall not be the final authority. | GK-REQ-0094, GK-ADR-005 |
| GK-A-FR-017 | Mandatory identity, audience, scope, policy, manifest and downstream-authorisation checks shall fail closed. `INDETERMINATE` shall not become `ALLOW`. | GK-REQ-0098, GK-REQ-0146, GK-ADR-023 |
| GK-A-FR-018 | The gateway shall not pass an inbound bearer token to a downstream resource server. Downstream calls shall use separate credentials. | GK-REQ-0143, GK-REQ-0145, GK-ADR-004 |
| GK-A-FR-019 | An approval shall bind agent, user or delegation context, tool, target, parameter digest, policy version, expiry and transaction, plus the additional blueprint section 8 bindings. A changed bound parameter shall invalidate the approval. | GK-REQ-0105, GK-REQ-0107, GK-ADR-006 |
| GK-A-FR-020 | Runtime enforcement shall compare the tool definition used for invocation with the approved baseline before execution. A match shall not be treated as proof that the tool is safe. | GK-REQ-0089, GK-REQ-0112, GK-ADR-007 |
| GK-A-FR-021 | Production governed paths shall produce append-only, tamper-evident evidence that can be verified independently. Failure to record required evidence shall not be reported as successful governed execution. | GK-REQ-0124, GK-REQ-0125, GK-REQ-0128, GK-ADR-024 |
| GK-A-FR-022 | The product shall support MCP revision 2026-07-28 and dual-era revision 2025-11-25, without applying one revision’s session assumptions to the other, and without invented methods, headers or session features. | GK-REQ-0162, GK-ADR-030 |
| GK-A-FR-023 | Governance MCP tool names in the blueprint shall be treated as illustrative product extensions invoked through protocol methods, not as MCP methods. | GK-REQ-0042, GK-ADR-031 |
| GK-A-FR-024 | A starter deployment without a gateway shall not be labelled gateway-enforced or runtime-enforced. | GK-REQ-0191, GK-ADR-029 |
| GK-A-FR-025 | Bypass prevention shall include downstream ACLs, egress controls, workload identity and managed bridges. | GK-REQ-0027, GK-ADR-008 |
| GK-A-FR-026 | The minimum behaviour-assurance baseline shall remain mandatory. Advanced analytics may be optional and shall not remove drift detection. | GK-REQ-0129, GK-ADR-025 |
| GK-A-FR-027 | Section 11 technologies shall remain recommendations for the GateKeeper core and shall not be client mandates. Absence of a GateKeeper SDK shall not make a language ineligible for governance. | GK-REQ-0155, GK-REQ-0156, GK-ADR-027, GK-ADR-033 |
| GK-A-FR-028 | Approved and certified shall remain distinct lifecycle states. | GK-REQ-0056, GK-ADR-019 |
| GK-A-FR-029 | Tenant identity, policy, inventory, approval and evidence shall be isolated. Cross-tenant access shall be denied. | GK-REQ-0136, GK-ADR-011 |
| GK-A-FR-030 | The product shall not replace enterprise IAM, SIEM, GRC, secrets management or data-loss prevention. | GK-REQ-0115, GK-ADR-016 |
| GK-A-FR-031 | Default evidence shall minimise stored prompts and payloads. | GK-REQ-0127, GK-ADR-014 |
| GK-A-FR-032 | Emergency suspension shall prohibit execution on controlled paths and shall report uncontrolled paths as uncovered. | GK-REQ-0109, GK-REQ-0040 |
| GK-A-FR-033 | Read-only governance resources shall be separated from privileged mutation tools. | GK-REQ-0043, GK-ADR-003 |
| GK-A-FR-034 | Coverage reporting shall use discovered activity, not only registered assets, and shall identify uncovered paths. | GK-REQ-0138, GK-REQ-0040 |
| GK-A-FR-035 | Gateway enforcement of tool discovery and invocation shall use the protocol methods of the supported revision, including `tools/list` and `tools/call`. The gateway method-scope rules are approved. Further method scope is locked by approved GK-ADR-042 to the published list and is not expanded by invention. Artefact C has published the in-scope and out-of-scope operation list. The published list is approved by the enterprise architect on 22 December 2026. | GK-REQ-0045, GK-ADR-030 |

**Functional-requirement count:** 35.

---

## 8. Acceptance criteria

Criteria marked **blocked** cannot pass until the named decision exists. They are not waived.

| ID | Criterion | Result rule | Trace |
| --- | --- | --- | --- |
| GK-A-AC-001 | A solution written in a language other than the GateKeeper core language can be registered and governed through MCP, REST or events. | Pass only if onboarding does not require a rewrite or a mandated client stack. | GK-A-FR-001, GK-ADR-010 |
| GK-A-AC-002 | Inventory shows exactly one of the four governance modes for each onboarded path. | Pass only if observability-only is available as a mode and is not collapsed into advisory. | GK-A-FR-006, GK-ADR-021 |
| GK-A-AC-003 | A Native MCP query that is not followed by a controlled execution path is labelled advisory. | Fail if the inventory labels that path runtime-enforced. | GK-A-FR-009, GK-A-UC-002 |
| GK-A-AC-004 | A gateway path is labelled gateway-enforced only when traffic is routed through the gateway and bypass controls are evidenced or uncovered paths are declared. | Fail if the presence of a gateway alone produces the enforced label. | GK-A-FR-007, GK-A-FR-010, GK-ADR-008 |
| GK-A-AC-005 | An unmediated stdio call is not reported as intercepted by a remote HTTP gateway. | Pass only if the report says the call is uncovered or is stopped by a bridge or host control that actually mediates it. | GK-A-FR-011, GK-A-UC-004 |
| GK-A-AC-006 | An SDK or REST check that the application can skip is labelled SDK-integrated. | Fail if it is labelled gateway-enforced. | GK-A-FR-012 |
| GK-A-AC-007 | An event-only path is labelled observability-only and monitoring. | Fail if it is labelled enforcement or runtime prevention. | GK-A-FR-013, GK-ADR-043 |
| GK-A-AC-008 | Telemetry-only onboarding is recorded as transitional and not as a steady production state. | Fail if the catalogue or inventory treats it as steady-state governance. | GK-A-FR-014, GK-ADR-043 |
| GK-A-AC-009 | The telemetry-only time limit is stated. | **Blocked.** The time limit is unset. Do not invent a duration. | GK-ADR-043, GK-A-UC-022 |
| GK-A-AC-010 | A production action, data class or autonomy level is classified as requiring or not requiring a controlled path. | Pass only if classification uses the approved starter catalogue in GK-ADR-036. Fail if a privileged class is treated as not requiring a controlled path, or if read-only or advisory use is labelled runtime-enforced. Do not invent further action names. | GK-A-FR-015, GK-A-UC-021 |
| GK-A-AC-011 | The same policy input produces the same GIC decision outcome on the Governance MCP Server path and the gateway path, for a decision that does not depend on interception. | Fail if the paths use different policy versions or different decision vocabularies. | GK-A-FR-003, GK-ADR-001 |
| GK-A-AC-012 | Control-plane administration and data-plane request handling can be deployed and scaled separately. | Pass on architecture acceptance of the separation. The custody boundary is approved under GK-ADR-032. Artefacts B and G still require their own approval. | GK-A-FR-005, GK-ADR-002 |
| GK-A-AC-013 | When identity, audience, scope, policy or manifest validation cannot be completed, the governed action is not allowed. | Fail if the result is allow, or if `INDETERMINATE` is treated as allow. | GK-A-FR-017, GK-A-UC-012, GK-ADR-023 |
| GK-A-AC-014 | A gateway downstream call does not carry the inbound bearer token. | Fail if the inbound token is presented to the downstream resource server. | GK-A-FR-018, GK-A-UC-013, GK-ADR-004 |
| GK-A-AC-015 | After approval, a change to a bound parameter causes the previous approval to be rejected. | Fail if the changed call executes under the old approval. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. This criterion tests the invalidation rule. The HMAC key stays unnamed. The evidence-record field list is the artefact D evidence-reference fields. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. | GK-A-FR-019, GK-A-UC-010, GK-ADR-006 |
| GK-A-AC-016 | A reused, expired or blanket approval does not authorise a different transaction. | Fail if one approval authorises a second transaction or a different tool, target or agent. | GK-A-FR-019, GK-ADR-006 |
| GK-A-AC-017 | If required evidence cannot be durably recorded, the outcome is not reported as a successful governed execution, and a later independent verification can detect alteration of recorded evidence. | Fail if execution is reported successful without the required evidence record, or if a verifier with independent access cannot detect tampering. | GK-A-FR-021, GK-A-UC-014, GK-ADR-024 |
| GK-A-AC-018 | A matching manifest hash is not accepted as certification that the tool is safe. | Fail if certification cites only the hash match. | GK-A-FR-020, GK-ADR-007 |
| GK-A-AC-019 | A 2026-07-28 client is not required to send `initialize` or `Mcp-Session-Id`. A 2025-11-25 client is handled with that revision’s handshake and, where the legacy server uses it, `MCP-Session-Id`. | Fail if either client is forced onto the other revision’s session assumptions. | GK-A-FR-022, GK-A-UC-017, GK-ADR-030 |
| GK-A-AC-020 | Design and test documents do not cite `evaluate_policy`, `register_agent` or the other illustrative names as MCP methods. | Fail if those names are described as protocol methods. | GK-A-FR-023, GK-ADR-031 |
| GK-A-AC-021 | A starter deployment with no gateway is not labelled runtime-enforced. | Fail if the starter profile is reported as gateway-enforced. | GK-A-FR-024, GK-ADR-029 |
| GK-A-AC-022 | A direct tool call that bypasses the gateway is reported as not gateway-enforced. | Fail if coverage reporting counts that call as enforced. | GK-A-FR-007, GK-A-UC-015 |
| GK-A-AC-023 | Suspension blocks execution on a controlled path. | Fail if a suspended asset can complete a controlled tool call. Uncontrolled paths must be reported, not described as stopped. | GK-A-FR-032 |
| GK-A-AC-024 | Cross-tenant read or mutation is denied. | Fail if one tenant can read or change another tenant’s policy, inventory, approval or evidence. | GK-A-FR-029, GK-ADR-011 |
| GK-A-AC-025 | An LLM recommendation that disagrees with policy does not become the privileged allow or deny result. | Fail if the model output is the final authority. | GK-A-FR-016, GK-ADR-005 |
| GK-A-AC-026 | The mandatory assurance baseline detects an unapproved tool or a manifest or permission change and records a defined response. | Fail if drift detection is absent because advanced analytics was not purchased. | GK-A-FR-026, GK-ADR-025 |
| GK-A-AC-027 | Default configuration does not store complete prompts or sensitive payloads. | Fail if the default evidence record contains the full prompt or payload. | GK-A-FR-031, GK-ADR-014 |
| GK-A-AC-028 | A production action in an approved privileged class must use a controlled path, and prevention is claimed only where that path is controlled. | Pass only if the starter catalogue classes must use a controlled path, and a privileged action on an uncontrolled path is not described as prevented by GateKeeper. Fail if advisory, SDK-integrated, or observability-only paths are labelled runtime-enforced. Do not invent further action names. | GK-ADR-036 |

**Acceptance-criterion count:** 28. **Blocked:** GK-A-AC-009.

### 8.1 Negative and failure criteria

These are required failure behaviours, not optional tests.

| Failure | Expected result | Criterion |
| --- | --- | --- |
| Mandatory check cannot complete | Do not allow. Do not convert `INDETERMINATE` to `ALLOW`. | GK-A-AC-013 |
| Inbound token presented downstream | Reject the passthrough. Downstream call uses a separate credential. | GK-A-AC-014 |
| Approved parameter changes | Previous approval is invalid. The changed call does not execute under it. | GK-A-AC-015 |
| Required evidence cannot be recorded or is later altered | Do not report successful governed execution. Independent verification detects alteration. | GK-A-AC-017 |
| Client speaks the other supported MCP revision’s session model | Do not apply the wrong era’s session assumptions. | GK-A-AC-019 |
| Path is advisory, SDK-integrated or observability-only | Do not label it runtime-enforced. | GK-A-AC-003, GK-A-AC-006, GK-A-AC-007 |

---

## 9. Dependencies, open questions, risks and approval gate

### 9.1 Dependencies

| Dependency | Needed for | Status |
| --- | --- | --- |
| Approved requirements matrix and decision list | This catalogue | Approved 22 December 2026 by the enterprise architect, except the items below |
| Privileged-action catalogue | GK-A-AC-010, GK-A-AC-028 | Approved starter catalogue. GK-ADR-036. Further action names not invented. |
| Telemetry-only time limit | GK-A-AC-009 | Unset. GK-ADR-043 |
| Evidence custody boundary | Artefacts B and G; GK-A-AC-012 notes the dependency | GK-ADR-032 approved. Artefacts B and G are not approved by that decision. |
| Policy engine selection | Artefact F | OPA/Rego selected. GK-ADR-035 is approved because the policy ownership, testing, and approval model is selected: the platform operator authors, tests, and publishes after the risk owner approves. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| Bridge enforcement and stdio credentials | Artefact C | GK-ADR-037 approved. Credential model, process supervision, and failure behaviour stay to be designed. |
| Canonical manifest and parameter digest | Artefacts D and F | GK-ADR-038 approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. |
| Disconnected-mode degraded behaviour | Artefact I | GK-ADR-040 approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| Token exchange and proof-of-possession | Artefact F | GK-ADR-041 approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| Gateway method scope beyond the minimum tool discovery and invocation statement | Artefact C | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Official SDK revision support, including Java | Later interoperability claims | Not confirmed for Java in the 28 July 2026 release note |

### 9.2 Open questions

| ID | Question | Effect on artefact A |
| --- | --- | --- |
| GK-A-OQ-001 | Which production actions, data classes or autonomy levels require a controlled execution path? | Closed. Starter catalogue approved in GK-ADR-036 on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-A-OQ-002 | What time limit applies to transitional telemetry-only onboarding? | GK-A-AC-009 stays blocked. Telemetry-only still must not be treated as a steady production state. |
| GK-A-OQ-003 | What is the evidence handoff and custody boundary between data plane and control plane? | Closed. GK-ADR-032 approved on 22 December 2026 by the enterprise architect. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed. |
| GK-A-OQ-004 | Which policy engine is selected? | Closed for the engine choice. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-A-OQ-005 | How are stdio and private tools credentialed and supervised by a bridge? | Pattern limit is stated. Design is not locked. |
| GK-A-OQ-006 | What concrete canonical form and HMAC key protect manifests and approval parameters? | Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-A-OQ-007 | Which MCP operations beyond tool discovery and invocation are in gateway enforcement scope? | Closed. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. Not expanded by invented methods. |

### 9.3 Risks

| Risk | Catalogue response |
| --- | --- |
| Advisory, SDK or telemetry paths labelled as enforced | GK-A-FR-007 and GK-A-AC-003, GK-A-AC-006, GK-A-AC-007 |
| Inventing further production action names beyond the approved starter catalogue | Classification uses the five approved classes only. GK-A-AC-010 and GK-A-AC-028. |
| Treating telemetry-only as steady-state production governance | GK-A-FR-014 and GK-A-AC-008 |
| Applying one MCP era’s session rules to the other | GK-A-FR-022 and GK-A-AC-019 |
| Treating illustrative governance tool names as protocol methods | GK-A-FR-023 and GK-A-AC-020 |
| Fail-open, token passthrough, stale approval, or missing evidence reported as success | GK-A-AC-013 to GK-A-AC-017 |
| Hash match treated as tool safety | GK-A-AC-018 |
| Client technology mandate | GK-A-FR-001 and GK-A-FR-027 |

### 9.4 Approval gate for artefact A

**Gate:** Artefact A approval.
**Entry:** This catalogue exists, traces to the approved matrix and decision list, and does not produce artefacts B–Q.
**Approver:** Enterprise architect. Security architect concurrence is required for the fail-closed, non-passthrough, HITL, evidence and bypass criteria.
**Exit criteria:**

1. Personas, use cases, capabilities, functional requirements and acceptance criteria are present and traced to GK-REQ and GK-ADR identifiers.
2. The four modes and five patterns are present, with the honest limit of each pattern.
3. No criterion claims runtime enforcement without a controlled path.
4. No client language, framework, model provider, cloud, agent architecture or deployment model is mandated.
5. Protocol-confirmed behaviour for 2026-07-28 and 2025-11-25 is distinguished from product extensions. No MCP method is invented.
6. Blocked criterion GK-A-AC-009 remains blocked. The unset telemetry duration is stated explicitly. GK-ADR-036 is approved, including the starter privileged-action catalogue. This artefact is approved. Approval of this artefact does not close its open queries.
7. GK-ADR-032 is approved and is not treated as an approval of artefacts B or G. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-040 is approved and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** B — logical and physical architecture and trust boundaries. Not produced in this task.

---

## 10. Counts

| Item | Count |
| --- | --- |
| Personas | 9 |
| Use cases | 22 |
| Capabilities | 22 |
| Functional requirements | 35 |
| Acceptance criteria | 28 |
| Blocked acceptance criteria | 1 |

---

## 11. Evidence added on 22 December 2026

**Status of this section:** Review completed by the enterprise architect on 22 December 2026. Sections 1 to 10 remain the approved catalogue. This section does not close open queries.

The matrix marked several rows confirmed and named artefact A as the evidence. The approved catalogue did not contain that evidence. This section adds it. Fuller screen, onboarding, and catalogue design is in the design documents named below.

### 11.1 Non-goals

`GK-REQ-0005`, `GK-REQ-0014`. Blueprint section 1.2.

- Do not dictate how an organisation builds its agents or which model or framework it uses.
- Do not guarantee that prompt injection or model manipulation can be eliminated. Limit the actions a compromised or manipulated agent can perform.
- Do not claim transparent governance of traffic that bypasses integration or enforcement points.
- Do not replace enterprise IAM, SIEM, GRC, secrets management, or data-loss prevention.
- Do not depend on an LLM for final allow or deny decisions for privileged actions.

Review of this non-goals list was completed by the enterprise architect on 22 December 2026. The list is implementation ready.

### 11.2 Agent-pattern coverage

`GK-REQ-0007`. Blueprint section 3.1. No agent architecture is required.

| Pattern | Governance approach | Limit |
| --- | --- | --- |
| Single agent | Register and integrate by one of the five approved patterns | Registration is not enforcement |
| Multi-agent | Register each agent identity | One agent’s query does not enforce another agent’s tool call |
| Supervisor/worker | Register supervisor and worker identities | A supervisor query is advisory unless execution is controlled |
| Hierarchical | Same identity and path rules | Hierarchy is not an enforcement claim |
| Event-driven | Event or webhook telemetry may be used | Events do not prevent execution |
| Workflow | Govern a tool invocation only on the path that invocation uses | A workflow engine is not itself a controlled path |
| Embedded | Managed bridge where a remote gateway cannot see the call | Unmediated embedded calls are uncovered |
| Autonomous | High autonomy with no human approval must use a controlled path | Action-budget values are not invented here |

Review of this pattern table was completed by the enterprise architect on 22 December 2026. The table is implementation ready. Action-budget values stay unset.

### 11.3 Portal modules

`GK-REQ-0052`, `GK-REQ-0206`. The ten modules are specified in `design-portal-and-dashboard.md`: executive governance command centre, AI asset registry, policy centre, MCP registry, approval centre, risk centre, runtime operations, audit and evidence centre, incident centre, and administration. The admin console, dashboards, and developer portal are specified in that same document. Review was completed by the enterprise architect on 22 December 2026. The module design is implementation ready.

### 11.4 Onboarding

`GK-REQ-0054`, `GK-REQ-0055`. The step list, sample-configuration shapes, client onboarding guide, and conformance-test pack are in `design-onboarding.md`. Review was completed by the enterprise architect on 22 December 2026. The journey design is implementation ready. Client-specific values are not filled in. The telemetry-only time limit stays unset. `GK-A-AC-009` stays blocked. No conformance test has been run.

### 11.5 Governance domain catalogue

`GK-REQ-0057`. The twelve domains, with controls, policy inputs, enforcement points, evidence, and accountable owners, are in `design-governance-catalogue.md`. Review was completed by the enterprise architect on 22 December 2026. The domain catalogue is implementation ready. Model governance applies where model identity and change are observable. Numeric thresholds stay blocked.

### 11.6 Success-measure catalogue

`GK-REQ-0012`. The twelve measures are `GK-Q-OUT-001` to `GK-Q-OUT-012` in artefact Q. Coverage uses discovered activity. No measure has a recorded baseline or result. `GK-REQ-0138` stays a gap because the discovery method is unspecified. The dashboard tracking rule is in `design-portal-and-dashboard.md`. Review was completed by the enterprise architect on 22 December 2026. Displaying a missing baseline and a missing result is implementation ready. A measured result stays blocked.
