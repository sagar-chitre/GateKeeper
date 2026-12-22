# GateKeeper.AI — Architectural Decisions

**Document status:** Requirements baseline decisions recorded on 22 December 2026. Approved decisions were approved by the enterprise architect, Sagar Chitre. GK-ADR-032 was approved by Sagar Chitre on 22 December 2026. Decisions marked `proposed` are not locked. That approval does not approve artefacts B or G, or any other artefact. Retention period, key ownership, residency, and the exact storage product stay open. On 22 December 2026 Sagar Chitre approved GK-ADR-036, including the threshold principle and the starter privileged-action catalogue. A production action is privileged, and must use a controlled path, when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. Advisory, SDK-integrated, and observability-only paths still must not be labelled runtime-enforced. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. GK-ADR-035 is approved by Sagar Chitre on 22 December 2026. The selected engine is OPA/Rego. Cedar is not selected. Signing remains required for bundle activation. The selected policy ownership, testing, and approval model is the adopted draft roles: the platform operator authors, tests, and publishes after the risk owner approves. That approval does not approve artefact O or artefact F. Artefact F stays unapproved. On 22 December 2026 Sagar Chitre approved GK-ADR-037. stdio and private tools are brought under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls that prevent an unmediated launch or direct call. A remote HTTP gateway is not claimed to intercept stdio. HTTP bearer-token rules are not copied onto stdio as if the protocol required them. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved the digest rules. One deterministic, versioned canonical form is used on every integration path. A digest is computed over the canonical form, not over an arbitrary serialisation. Approval binding uses the same parameter canonicalisation that enforcement uses. A hash of raw JSON is not acceptable. Each SDK must not invent its own digest. A hash match is not a safety proof. On 22 December 2026 Sagar Chitre chose the digest pieces. Canonical form: RFC 8785 JSON Canonicalization Scheme, https://www.rfc-editor.org/rfc/rfc8785.html. Digest: SHA-256 from NIST FIPS 180-4, https://csrc.nist.gov/pubs/fips/180-4/upd1/final, computed over the RFC 8785 canonical form. Protection: HMAC from NIST FIPS 198-1, https://csrc.nist.gov/pubs/fips/198-1/final, using SHA-256. The HMAC key, key owner, and key store stay unnamed. Do not invent a key. No encoding beyond RFC 8785 is named. On 22 December 2026 Sagar Chitre published the concrete canonical form from the digest fields artefact D already names. Version `0.1.0`. The bytes hashed are the RFC 8785 serialisation of that object, then protected with HMAC-SHA-256. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved the credential rules. There is no token passthrough. Audience validation is required when HTTP authorization is used. Downstream credentials remain separate, scoped, and attributable. On 22 December 2026 Sagar Chitre chose these credential pieces. MCP HTTP hop: keep MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. DPoP and mutual TLS are not required. RFC 6750, https://www.rfc-editor.org/info/rfc6750/. Downstream exchange: RFC 8693 OAuth token exchange, https://www.rfc-editor.org/info/rfc8693/. stdio or bridge path: on 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. Credential types are specified separately for HTTP gateway paths and for stdio or bridge paths. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F. Artefact F stays unapproved. On 22 December 2026 Sagar Chitre approved GK-ADR-040. An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved the gateway method-scope rules. Gateway enforcement covers `tools/list` and `tools/call` for traffic routed through the gateway, including comparison of the tool definition with the approved baseline. Resource, prompt, subscription, and multi round-trip handling must be explicitly placed in scope or out of scope in artefact C. Artefact C has published that in-scope and out-of-scope operation list. Do not invent a method list that this text does not already require. Out-of-scope operations must not be described as enforced. The gateway must follow the selected revision's streaming and cancellation rules. It must not invent headers. On Streamable HTTP, mirrored headers may be used for routing, and the JSON-RPC body remains the source of truth. On 22 December 2026 Sagar Chitre approved GK-ADR-042. The published list meets the lock. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
**Approver:** Enterprise architect, Sagar Chitre. Approval date: 22 December 2026.
**Date:** 22 December 2026
**Companion matrix:** `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
**Protocol baseline:** MCP revision **2026-07-28**, and dual-era revision **2025-11-25**, looked up on 22 December 2026. Sources are cited in the matrix, section 3.
**Artefact A:** `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`
**This decision list does not produce artefacts B–Q, service designs, or implementation code.**

Decision identifiers are stable. Do not renumber. A withdrawn decision keeps its identifier.

---

## 1. How to read a decision

| Field | Meaning |
| --- | --- |
| Status | `approved` — locked on 22 December 2026 by the enterprise architect, including decisions previously marked `required` and the proposed decisions named in that approval. `proposed` — still open and not approved. |
| Context | The facts and constraints that force a decision. |
| Decision | The locked direction for an approved decision, or the recommended direction for a proposed decision. A proposed decision is not a locked choice. |
| Alternatives considered | Options rejected or deferred, including the weaker reading where sources conflict. |
| Consequences | What later artefacts must do if the decision is locked as written. |
| Requirements traced | `GK-REQ` identifiers from the companion matrix. |
| Lock condition | What must be true before the decision can be locked. |

Where the blueprint and the brief disagreed, the 22 December 2026 approval kept the stricter requirement. Unapproved decisions stay `proposed`.

Terminology matches the matrix. Governance modes are advisory, SDK-integrated, gateway-enforced and observability-only. Integration patterns are Native MCP client/server, MCP Gateway-routed execution, Managed bridge/sidecar, REST API and language SDK, and Event/webhook telemetry. Runtime-enforced is a claim, not a fifth mode. It is allowed only when the execution path is actually controlled.

---

## 2. Decision index

| ID | Title | Status | Blocks artefact A? |
| --- | --- | --- | --- |
| GK-ADR-001 | One shared governance intelligence engine | approved | No |
| GK-ADR-002 | Separate control plane and runtime data plane | approved | No |
| GK-ADR-003 | Governance MCP Server and MCP Gateway responsibilities | approved | No |
| GK-ADR-004 | Do not pass inbound bearer tokens downstream | approved | No |
| GK-ADR-005 | Deterministic policy; no LLM as final allow/deny authority | approved | No |
| GK-ADR-006 | Transaction-bound HITL and parameter-digest invalidation | approved | No |
| GK-ADR-007 | Manifest pin is not proof of tool safety | approved | No |
| GK-ADR-008 | Bypass controls outside the gateway | approved | No |
| GK-ADR-009 | Language-neutral Governance Integration Contract | approved | No |
| GK-ADR-010 | No mandated client language, framework, model, cloud, agent architecture or deployment model | approved | No |
| GK-ADR-011 | Multi-tenant isolation | approved | No |
| GK-ADR-012 | MCP-first, not MCP-only | approved | No |
| GK-ADR-013 | Separate identities and preserve attribution | approved | No |
| GK-ADR-014 | Data minimisation by default | approved | No |
| GK-ADR-015 | Mandatory enterprise controls outrank narrower policy | approved | No |
| GK-ADR-016 | GateKeeper complements IAM, SIEM, GRC, secrets and DLP | approved | No |
| GK-ADR-017 | Production-grade 18-month programme, not an MVP | approved | No |
| GK-ADR-018 | Central policy publication, local verified enforcement | approved | No |
| GK-ADR-019 | Approved and certified are different states | approved | No |
| GK-ADR-020 | Govern heterogeneous solutions without a rewrite | approved | No |
| GK-ADR-021 | Four governance modes and the runtime-enforced claim rule | approved | No |
| GK-ADR-022 | Five integration patterns and the honest limit of each | approved | No |
| GK-ADR-023 | Fail closed on mandatory checks | approved | No |
| GK-ADR-024 | Evidence integrity is mandatory for production governed paths | approved | No |
| GK-ADR-025 | Minimum behaviour assurance is mandatory; advanced analytics may be optional | approved | No |
| GK-ADR-026 | Logical service boundaries with a compact deployable core | approved | No |
| GK-ADR-027 | Section 11 technologies are core recommendations, not client mandates | approved | No |
| GK-ADR-028 | Section 15 and section 29 gates both apply | approved | No |
| GK-ADR-029 | A starter deployment without a gateway is not runtime-enforced | approved | No |
| GK-ADR-030 | MCP revision support: 2026-07-28 and dual-era 2025-11-25 | approved | No |
| GK-ADR-031 | Illustrative governance tool names are product extensions | approved | No |
| GK-ADR-032 | Runtime evidence capture versus control-plane evidence custody | approved | No |
| GK-ADR-033 | SDK language roadmap does not limit who can be governed | approved | No |
| GK-ADR-034 | Baseline document identity | approved | No |
| GK-ADR-035 | Policy engine selection | approved | No — approval does not approve artefact F |
| GK-ADR-036 | Threshold for mandatory controlled execution | approved | No — telemetry-only time limit remains a separate open item |
| GK-ADR-037 | How stdio and private tools are brought under enforcement | approved | No — credential model, process supervision and failure behaviour remain to be designed |
| GK-ADR-038 | Canonical manifest form and parameter digest | approved | No — approval does not approve artefact D or artefact F; HMAC key unnamed |
| GK-ADR-039 | SaaS default with supported alternative hosting models | approved | No |
| GK-ADR-040 | Disconnected-mode degraded behaviour | approved | No — offline revocation channel remains to be designed |
| GK-ADR-041 | Downstream token exchange and proof-of-possession | approved | No — approval does not approve artefact F |
| GK-ADR-042 | MCP operations in gateway scope | approved | No — unnamed 2025-11-25 unknown-method code remains open |
| GK-ADR-043 | Telemetry-only onboarding is transitional only; time limit unset | approved | No — duration remains an open item in artefact A |
| GK-ADR-044 | Gateway rejection of a protocol-valid out-of-scope method | approved | No — error code remains unnamed until a citation names one |

**Counts:** 44 decisions. 44 approved. 0 proposed.

GK-ADR-036 is approved. On 22 December 2026 Sagar Chitre approved the threshold principle and the starter privileged-action catalogue. Criteria that were blocked only on that catalogue can use the approved starter classes. Do not invent further action names. GK-ADR-035 is approved by Sagar Chitre on 22 December 2026. The selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. That approval does not approve artefact F. GK-ADR-043 is approved as a transitional rule; the telemetry-only time limit remains an open item and must not be invented. Criteria that still need that time limit stay blocked. GK-ADR-037 is approved. The managed-bridge enforcement model is locked. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. On 22 December 2026 Sagar Chitre approved GK-ADR-042. The published list meets the lock. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. On 22 December 2026 Sagar Chitre chose the digest pieces: RFC 8785, SHA-256 from NIST FIPS 180-4 over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. On 22 December 2026 Sagar Chitre published the concrete canonical form. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. GK-ADR-040 is approved by Sagar Chitre on 22 December 2026. The exact offline revocation channel stays undesigned. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved the credential rules. On 22 December 2026 Sagar Chitre chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F. Artefact F stays unapproved.

---

## 3. Decisions already settled by the brief or the blueprint

### GK-ADR-001 — One shared governance intelligence engine

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires the Governance MCP Server and the MCP Gateway to use one shared governance intelligence engine. The blueprint executive summary and section 5 require the same identity, policy, risk, manifest, approval and evidence services in both pull/query mode and intercept/enforce mode. Section 20 identifies inconsistent policy across paths as a programme risk.
- **Decision:** Every integration path obtains governance outcomes from one logical engine and one policy version lineage. REST, SDK, bridge and event paths map to the same Governance Integration Contract. A path must not implement a private allow/deny policy.
- **Alternatives considered:** A separate policy implementation for the gateway, for SDK checks, and for advisory queries. Rejected because the sources forbid it and because it would make coverage reports incomparable.
- **Consequences:** Artefacts B, D, E and F must show one decision authority. Local evaluation of a signed bundle is allowed only as execution of that same published policy. Conformance tests must compare decisions across paths.
- **Requirements traced:** GK-REQ-0022, GK-REQ-0046, GK-REQ-0047, GK-REQ-0060, GK-REQ-0069.
- **Lock condition:** Architecture approval confirms that “shared engine” means shared decision semantics and policy version, including when the data plane evaluates a distributed bundle.

### GK-ADR-002 — Separate control plane and runtime data plane

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint section 4 require control-plane and runtime data-plane separation. The control plane manages policy, inventory, trust, configuration and evidence. The data plane handles live requests with predictable latency. Section 23 adds independent deployment and scaling.
- **Decision:** Keep the planes separate. Control-plane administration must not be required as a synchronous dependency for every already-authorised runtime decision, except where a decision explicitly requires a remote approval or a fresh revocation check defined by policy. Evidence custody is not collapsed into an unaudited gateway log. The durability boundary is GK-ADR-032, approved on 22 December 2026 by the enterprise architect, Sagar Chitre. That approval does not approve artefacts B or G.
- **Alternatives considered:** A single plane in which every tool call calls the central policy service. Rejected by sections 12 and 23, which require local low-latency evaluation and independent scaling. A gateway that owns evidence with no independent custody. Rejected by the evidence-integrity requirements.
- **Consequences:** Artefact B must draw the plane boundary, trust boundaries and failure behaviour when the control plane is unavailable. Runtime unavailability of policy must follow approved GK-ADR-023.
- **Requirements traced:** GK-REQ-0024, GK-REQ-0048, GK-REQ-0099, GK-REQ-0157, GK-REQ-0159.
- **Lock condition:** Plane responsibilities are accepted. GK-ADR-032 is approved. That approval does not approve artefacts B or G. Artefacts B and G still require their own approval gates.

### GK-ADR-003 — Governance MCP Server and MCP Gateway responsibilities

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires a Governance MCP Server for pull/query governance and an MCP Gateway for runtime interception and enforcement. Blueprint sections 4.1 and 4.2 define those roles. Direct query does not prove that a later tool call was intercepted.
- **Decision:** The Governance MCP Server exposes governance capabilities for discovery, assessment, manifest verification and approval requests. The MCP Gateway authenticates the caller context, inspects MCP traffic that reaches it, compares tool definitions with approved baselines, obtains a deterministic decision, enforces obligations, pauses for transaction-bound approval when required, executes with separate downstream credentials, validates outputs and records evidence. Query success is not an enforcement result.
- **Alternatives considered:** One MCP endpoint that both advises and is described as enforcing. Rejected because an MCP connection is not proof that every action is governed. Putting enforcement only in the SDK. Rejected because SDK checks can be bypassed unless the execution path is controlled.
- **Consequences:** Artefact C must keep the two roles distinct in protocol flows, authorisation and reporting. Inventory must record which role an asset actually uses.
- **Requirements traced:** GK-REQ-0015, GK-REQ-0021, GK-REQ-0023, GK-REQ-0028, GK-REQ-0029, GK-REQ-0043, GK-REQ-0044.
- **Lock condition:** Role split is accepted. Final product tool names remain subject to GK-ADR-031. Gateway method scope is locked by approved GK-ADR-042.

### GK-ADR-004 — Do not pass inbound bearer tokens downstream

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint section 4.2 forbid passing an inbound access token through to a downstream resource server. Blueprint section 7 requires separate upstream and downstream credentials. MCP authorization specification revision 2026-07-28 states that an MCP server must not pass through the token received from the MCP client, and that an upstream call uses a separate token. That protocol rule applies when HTTP authorization is used. Authorization is optional in MCP. stdio implementations should not follow the HTTP authorization specification and should retrieve credentials from the environment.
- **Decision:** On every GateKeeper enforcement path that receives a bearer token, the inbound token is validated for GateKeeper and is not forwarded to the downstream resource server. Downstream calls use separately managed credentials. This product rule is stricter than the protocol’s optional authorization model, and it is retained.
- **Alternatives considered:** Transparent token passthrough for a “pure proxy” gateway. Rejected by the brief, the blueprint and the MCP authorization specification. Applying HTTP bearer rules unchanged to stdio. Rejected because the protocol does not define stdio that way. GK-ADR-037 is approved and does not copy HTTP bearer-token rules onto stdio. The bridge credential model stays to be designed.
- **Consequences:** Artefacts C, F and H must show credential separation, audience validation and a passthrough negative test. The credential rules are approved. On 22 December 2026 Sagar Chitre chose RFC 8693 for downstream exchange. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F.
- **Requirements traced:** GK-REQ-0044, GK-REQ-0142, GK-REQ-0143, GK-REQ-0144, GK-REQ-0145.
- **Lock condition:** Non-passthrough is accepted. The credential rules are approved. On 22 December 2026 Sagar Chitre chose RFC 8693 for downstream exchange and MCP Bearer for the HTTP hop. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F. Artefact F stays unapproved.

### GK-ADR-005 — Deterministic policy; no LLM as final allow/deny authority

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint sections 1.2 and 5.1 forbid using an LLM as the final authority for privileged allow/deny decisions. AI may assist discovery, classification recommendations or investigation. Risk scores must not be the only decision input.
- **Decision:** Final privileged allow, deny, require-approval and quarantine outcomes are produced by deterministic policy-as-code. Model output may inform a human or a recommendation. It must not be the enforcement authority. Mandatory rules override numeric risk thresholds for prohibited actions, restricted data and untrusted manifests.
- **Alternatives considered:** An LLM judge as the runtime authoriser. Rejected. A risk score alone as the decision. Rejected by blueprint section 5.2.
- **Consequences:** Artefact F must show the deterministic decision path, reason codes and the boundary around any AI assistance. Tests must include a case where a model recommendation disagrees with policy and policy wins.
- **Requirements traced:** GK-REQ-0018, GK-REQ-0082, GK-REQ-0086, GK-REQ-0094, GK-REQ-0131, GK-REQ-0132.
- **Lock condition:** The prohibition is accepted. Policy-engine product selection remains GK-ADR-035.

### GK-ADR-006 — Transaction-bound HITL and parameter-digest invalidation

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires approval bound to the exact agent, user or delegation context, tool, target, parameter digest, policy version, expiry and transaction. Changed parameters invalidate approval. Blueprint section 8 adds non-reuse, one specific action, canonical parameters or a protected parameter hash, risk assessment, approval identifier, execution window, approver identity and authority, rationale, replay protection, maker-checker, escalation, delegation and emergency revocation.
- **Decision:** An approval authorises one exact transaction. The binding set is the union of the brief and blueprint section 8. Any change to a bound parameter or context invalidates the approval. A blanket or reusable approval is not permitted. Product HITL is not the MCP elicitation feature. How a gateway pause interacts with MCP multi round-trip requests is a design task for artefact C and must not redefine this binding.
- **Alternatives considered:** Session-wide or tool-wide approval. Rejected. Binding only to tool name. Rejected because parameter change must invalidate approval. Treating MCP elicitation as the approval record. Rejected because elicitation is a protocol input mechanism, not the GateKeeper approval object.
- **Consequences:** Artefacts D and F must define the approval object, digest input and invalidation rules. Enforcement of the pause requires a controlled execution path. An advisory client that ignores `REQUIRE_HITL` is not gateway-enforced.
- **Requirements traced:** GK-REQ-0019, GK-REQ-0092, GK-REQ-0105, GK-REQ-0106, GK-REQ-0107, GK-REQ-0108.
- **Lock condition:** The binding union is accepted. The digest rules are approved. On 22 December 2026 Sagar Chitre chose RFC 8785, SHA-256 from NIST FIPS 180-4, and HMAC from NIST FIPS 198-1 using SHA-256. The concrete canonical form is published. The HMAC key stays unnamed. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact.

### GK-ADR-007 — Manifest pin is not proof of tool safety

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint section 6 state that a matching hash proves equality with a recorded baseline and does not prove that the tool is safe. Pinning, provenance, dependency scanning, permission analysis, behavioural monitoring and periodic review are all required. MCP revision 2026-07-28 defines tool fields such as name, description, input schema, optional output schema and annotations. It does not define a manifest registry or digest. The tools specification says clients must treat annotations as untrusted unless they come from a trusted server.
- **Decision:** Runtime enforcement compares the tool definition used for invocation with the approved baseline and blocks or quarantines a material mismatch before execution. A match is recorded as integrity against that baseline only. Certification also requires provenance, dependency, permission and behaviour evidence. Tool annotations are not accepted as a safety proof.
- **Alternatives considered:** Treat hash match as certification. Rejected. Rely on tool annotations for risk classification. Rejected by the protocol trust rule and by the blueprint review step.
- **Consequences:** Artefacts F and H must separate integrity, provenance and safety. The digest rules are approved. On 22 December 2026 Sagar Chitre chose SHA-256 from NIST FIPS 180-4, computed over the RFC 8785 canonical form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. A hash match is not a safety proof.
- **Requirements traced:** GK-REQ-0020, GK-REQ-0087, GK-REQ-0088, GK-REQ-0089, GK-REQ-0090, GK-REQ-0091, GK-REQ-0110, GK-REQ-0111, GK-REQ-0112, GK-REQ-0147.
- **Lock condition:** The safety limitation is accepted. The digest rules are approved. On 22 December 2026 Sagar Chitre chose RFC 8785, SHA-256 from NIST FIPS 180-4, and HMAC from NIST FIPS 198-1 using SHA-256. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. The concrete canonical form is published. The HMAC key stays unnamed. Pinning tests may use the published form. Approving GK-ADR-038 does not approve any artefact.

### GK-ADR-008 — Bypass controls outside the gateway

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires gateway bypass to be addressed through downstream ACLs, egress controls, workload identity and managed bridges. The blueprint states that the platform cannot transparently govern traffic that bypasses its enforcement points, and that a remote Streamable HTTP gateway cannot automatically intercept every local stdio server, embedded tool call or private execution.
- **Decision:** Gateway-enforced status requires a controlled path plus bypass controls: downstream ACLs, egress restriction, workload identity and, where the tool is local or private, a managed bridge. If a direct path remains open, the call is not gateway-enforced and the uncovered path must be reported. Workload identity is included because the brief names it.
- **Alternatives considered:** Claim enforcement because a gateway exists in the environment. Rejected. Treat network controls as optional documentation. Rejected by the brief and blueprint section 2.1.
- **Consequences:** Artefact H must include bypass analysis for direct MCP, stdio, embedded calls and private execution. Certification of an enforced path must include evidence that bypass controls are in place or that uncovered paths are declared.
- **Requirements traced:** GK-REQ-0027, GK-REQ-0030, GK-REQ-0033, GK-REQ-0040, GK-REQ-0148, GK-REQ-0151.
- **Lock condition:** The bypass-control set is accepted. The stdio and private-path mechanism is approved GK-ADR-037. Credential model, process supervision, and failure behaviour stay to be designed.

### GK-ADR-009 — Language-neutral Governance Integration Contract

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint section 2.2 require a versioned, language-neutral Governance Integration Contract. Every adapter, SDK and gateway connector maps to it. The contract covers principal, asset, action, data, decision, evidence and compatibility.
- **Decision:** The GIC is the common governance model. MCP, REST, SDK, bridge and event bindings translate to and from that contract. Decision values `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE` and `INDETERMINATE` are GIC values. They are not MCP protocol fields. Semantic versioning applies: additive changes are compatible; breaking changes need a major version and a migration period.
- **Alternatives considered:** Separate contracts per language or per integration path. Rejected. Publishing GIC fields as invented MCP headers or methods. Rejected by the quality bar.
- **Consequences:** Artefact D must publish schemas, compatibility and deprecation rules before service designs depend on them. Each integration pattern must show how its policy decisions map to the GIC.
- **Requirements traced:** GK-REQ-0013, GK-REQ-0060, GK-REQ-0061, GK-REQ-0062, GK-REQ-0063, GK-REQ-0064, GK-REQ-0065, GK-REQ-0066, GK-REQ-0067, GK-REQ-0068.
- **Lock condition:** Contract scope is accepted. The digest rules are approved, including that approval binding uses the same parameter canonicalisation that enforcement uses. On 22 December 2026 Sagar Chitre chose RFC 8785, SHA-256 from NIST FIPS 180-4, and HMAC from NIST FIPS 198-1 using SHA-256. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. The concrete canonical form is published. The HMAC key stays unnamed. Artefact D is not produced in this task. Approving GK-ADR-038 does not approve artefact D.

### GK-ADR-010 — No mandated client technology

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief forbids mandating Python, Java, C#, JavaScript, a framework, a model provider, a cloud provider, an agent architecture or a deployment model. Blueprint sections 1.2 and 3 require governance without dictating how agents are built. The most important principle to protect is governance of heterogeneous solutions without forcing those solutions to become homogeneous.
- **Decision:** Governed teams may keep their language, framework, model provider, cloud, agent architecture and deployment model. GateKeeper integrates through MCP, REST, SDKs, events and bridges. A core implementation stack for GateKeeper itself may be chosen later and must not become a client requirement.
- **Alternatives considered:** Require a GateKeeper SDK or a preferred agent framework. Rejected. Require one cloud or Kubernetes. Rejected by blueprint sections 11 and 28.
- **Consequences:** Artefact A acceptance criteria must include negative criteria: onboarding does not require a rewrite or a named client stack. Framework adapters remain optional.
- **Requirements traced:** GK-REQ-0001, GK-REQ-0003, GK-REQ-0004, GK-REQ-0005, GK-REQ-0007, GK-REQ-0008, GK-REQ-0010, GK-REQ-0011, GK-REQ-0014.
- **Lock condition:** The prohibition is accepted. GK-ADR-027 must confirm that blueprint section 11 does not override it.

### GK-ADR-011 — Multi-tenant isolation

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires multi-tenant operations. Blueprint section 7 names cross-tenant leakage and requires tenant-bound identity, data partitioning, authorisation and isolation tests. Section 24.2 requires logical isolation of tenant configuration, identities, policies, metadata and evidence for both multi-tenant SaaS and single-tenant dedicated deployment.
- **Decision:** Every identity, policy decision, inventory record, approval and evidence record is tenant-scoped. Cross-tenant access is denied. Isolation is tested. The choice between shared multi-tenant SaaS and dedicated deployment is a hosting choice, not a waiver of isolation.
- **Alternatives considered:** Isolation by convention or by portal filtering only. Rejected. Separate products per tenant as the only isolation model. Rejected because SaaS multi-tenancy is a required hosting model.
- **Consequences:** Artefacts B, H and L must include tenant boundaries and cross-tenant negative tests. The isolation test bar is still a gap in the matrix and must be specified before production claims.
- **Requirements traced:** GK-REQ-0134, GK-REQ-0135, GK-REQ-0136, GK-REQ-0137.
- **Lock condition:** Isolation principle is accepted. The test bar and default tenancy model must be written into artefacts H and I before those artefacts are approved.

### GK-ADR-012 — MCP-first, not MCP-only

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint require MCP as the primary interoperability interface, plus REST APIs, language SDKs, events or webhooks, and managed bridges for stdio, private-network, legacy and non-MCP integration.
- **Decision:** MCP is the primary interface. The other surfaces are required product capabilities, not optional extras that a universality claim can omit. Each surface maps to the GIC and carries an honest enforcement strength.
- **Alternatives considered:** MCP-only product. Rejected. Equal enforcement claims for every surface. Rejected because event telemetry and SDK checks cannot provide the same interception as a controlled gateway path.
- **Consequences:** Artefacts B, C, D and K must include every surface and must not describe REST or events as gateway enforcement.
- **Requirements traced:** GK-REQ-0006, GK-REQ-0016, GK-REQ-0038, GK-REQ-0039.
- **Lock condition:** Surface set is accepted. Pattern-level limits remain GK-ADR-022.

### GK-ADR-013 — Separate identities and preserve attribution

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 7.1 distinguishes human, agent, MCP client, MCP server, tool, workload and downstream identities, and forbids one powerful service account for all agents. Attribution must survive across the human initiator, agent, MCP client, gateway workload and downstream execution identity.
- **Decision:** GateKeeper preserves those identity classes and does not collapse them into one shared runtime account. Downstream execution uses a scoped downstream identity.
- **Alternatives considered:** One gateway service account for every agent and tool. Rejected by section 7.1.
- **Consequences:** Artefact F must define identity propagation and delegation. Evidence must be able to show the identity chain for a governed call.
- **Requirements traced:** GK-REQ-0074, GK-REQ-0075, GK-REQ-0076, GK-REQ-0077.
- **Lock condition:** Identity-class model is accepted. The credential rules are approved. Delegation and token-exchange details remain GK-ADR-041. On 22 December 2026 Sagar Chitre chose RFC 8693 for downstream exchange and MCP Bearer for the HTTP hop. Proof-of-possession is not applicable to that named bearer credential type. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F.

### GK-ADR-014 — Data minimisation by default

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint sections 9.1 and 23.1 say not to store complete prompts or sensitive payloads by default. Store governance metadata and evidence references unless payload capture is explicitly configured and justified.
- **Decision:** Default evidence is metadata and references. Prompt or payload retention is an explicit, classified, retention-bound configuration. Over-collection is a named programme risk.
- **Alternatives considered:** Capture full prompts and tool payloads by default for easier investigation. Rejected by the blueprint.
- **Consequences:** Artefact G must define evidence settings: metadata-only, redacted payload, and selected payload capture. Default configuration tests must show that payloads are not stored.
- **Requirements traced:** GK-REQ-0127, GK-REQ-0097.
- **Lock condition:** Default minimisation is accepted. Retention periods remain to be decided before artefact G is locked.

### GK-ADR-015 — Mandatory enterprise controls outrank narrower policy

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 26.1 allows more specific policy to add restrictions and forbids overriding mandatory enterprise controls unless an explicitly governed exception is approved.
- **Decision:** Policy precedence is enterprise baseline first. Business-unit, environment, agent, tool and action policy may tighten controls. A weaker local policy does not silently override a mandatory control. Exceptions are explicit, approved, versioned and reversible.
- **Alternatives considered:** Last-writer or most-specific policy always wins. Rejected because it would allow a local policy to disable a mandatory control.
- **Consequences:** Artefact F must specify precedence, exception records and tests where a narrower policy attempts to weaken a mandatory deny.
- **Requirements traced:** GK-REQ-0058, GK-REQ-0059.
- **Lock condition:** Precedence rule is accepted. The catalogue of mandatory baseline controls is an artefact A and F output and is not invented here.

### GK-ADR-016 — GateKeeper complements enterprise control systems

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 1.2 says GateKeeper is not a replacement for IAM, SIEM, GRC, secrets management or data-loss prevention. Section 13 requires adapter contracts and least-privilege credentials, and says product-specific adapters must not become mandatory dependencies for universal governance.
- **Decision:** Integrate with those systems. Do not rebuild them as the system of record. Named products in the blueprint are examples.
- **Alternatives considered:** Make one SIEM, ITSM or identity product mandatory. Rejected by universality and section 13.
- **Consequences:** Artefact K must define adapter contracts and certification without making a vendor adapter a condition of basic governance.
- **Requirements traced:** GK-REQ-0079, GK-REQ-0115, GK-REQ-0116.
- **Lock condition:** Boundary is accepted.

### GK-ADR-017 — Production-grade programme, not an MVP

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief and blueprint sections 15 and 21 require a production-grade programme and forbid describing the work as an MVP or proof of concept. The blueprint sets an 18-month programme with phase exit gates.
- **Decision:** Plan production engineering standards, release gates and acceptance from the start. Phase timing in section 15 is indicative. The 18-month production programme is the planning baseline.
- **Alternatives considered:** MVP-first delivery that defers enforcement, evidence or bypass controls. Rejected.
- **Consequences:** Artefact M must use production gates. This decision does not waive the lightweight packaging constraints in GK-ADR-026.
- **Requirements traced:** GK-REQ-0170, GK-REQ-0171, GK-REQ-0199, GK-REQ-0203.
- **Lock condition:** Programme character is accepted. Gate reconciliation remains GK-ADR-028.

### GK-ADR-018 — Central policy publication, local verified enforcement

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 23.1 requires signed, versioned policy and manifest bundles so runtime decisions do not need a central round trip for every call. Section 24.2 requires the gateway to verify signature and version before activation. Section 12 requires cache versioning and revocation.
- **Decision:** The control plane publishes signed bundles. Enforcement points activate a bundle only after signature and version checks. Revocation and expiry are part of the bundle lifecycle. Local evaluation uses the published policy; it does not invent a local policy.
- **Alternatives considered:** Synchronous central decision for every tool call. Rejected by the latency and local-enforcement requirements. Unsigned local policy files. Rejected.
- **Consequences:** Artefacts B, F and I must show bundle distribution, verification, revocation and behaviour when a bundle is expired or unverifiable. Unverifiable mandatory policy follows GK-ADR-023.
- **Requirements traced:** GK-REQ-0047, GK-REQ-0099, GK-REQ-0158.
- **Lock condition:** Bundle model is accepted. Disconnected expiry behaviour is approved GK-ADR-040. The exact offline revocation channel stays undesigned.

### GK-ADR-019 — Approved and certified are different states

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 16.1 defines Registered, Assessed, Approved, Certified, Monitored, Restricted, Suspended and Retired. It states that business or risk approval does not imply technical certification.
- **Decision:** Keep those states distinct. An asset is not reported as certified because a business owner approved it. Suspension prohibits execution on controlled paths and must be visible where a path is not controlled.
- **Alternatives considered:** Collapse approval and certification into one “ready” state. Rejected by section 16.1.
- **Consequences:** Artefacts A and O must use the lifecycle states. Certification evidence is technical and security verification, not a business signature alone.
- **Requirements traced:** GK-REQ-0056, GK-REQ-0109.
- **Lock condition:** State model is accepted.

### GK-ADR-020 — Govern heterogeneous solutions without a rewrite

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief mission and the blueprint architecture position require governance without rewrite, re-platform or a common development stack. Blueprint section 25 still expects configuration of endpoints, identity and routing. Those changes are integration, not a rewrite.
- **Decision:** The acceptable client change is registration, identity, configuration and, where enforcement is required, routing through a controlled path or bridge. Requiring a new language, framework or agent rewrite is out of bounds.
- **Alternatives considered:** Require agents to be rebuilt on a GateKeeper SDK. Rejected.
- **Consequences:** Onboarding acceptance criteria must distinguish configuration from rewrite. A solution that cannot route execution through a controlled path can still be onboarded, and must be labelled with the weaker governance mode.
- **Requirements traced:** GK-REQ-0004, GK-REQ-0040, GK-REQ-0054, GK-REQ-0055.
- **Lock condition:** Rewrite prohibition is accepted. Mode labelling remains GK-ADR-021.

### GK-ADR-039 — SaaS default with supported alternative hosting models

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint sections 24 and 30 require vendor-managed SaaS, client-managed cloud, private or on-premises, and hybrid hosting. SaaS is the default offer. The alternatives are supported, not optional in the sense of unsupported. The vendor must be able to operate the service where the client does not host it.
- **Decision:** Offer all four hosting models. Default the commercial and operational offer to vendor-managed SaaS, with a customer-side gateway or bridge only where interception or private connectivity requires it. Do not make client-hosted deployment the only architecture, and do not withdraw on-premises or disconnected support.
- **Alternatives considered:** SaaS-only. Rejected by sections 24 and 30. Client-hosted as the mandatory architecture. Rejected by section 24.1.
- **Consequences:** Artefact I must include all four topologies, trust boundaries, connectivity, residency and the provider-versus-client responsibility split. A SaaS control plane with no customer-side enforcement point cannot claim gateway enforcement for client tool traffic.
- **Requirements traced:** GK-REQ-0135, GK-REQ-0190, GK-REQ-0193, GK-REQ-0196, GK-REQ-0208.
- **Lock condition:** Hosting set and SaaS default are accepted. Residency regions and key ownership remain open under GK-REQ-0196.

---

## 4. Decisions approved on 22 December 2026, and decisions still proposed

GK-ADR-021 through GK-ADR-044 are approved. GK-ADR-035 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact O or artefact F. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026 and does not approve any artefact. GK-ADR-036 was approved by Sagar Chitre on 22 December 2026, including the threshold principle and the starter privileged-action catalogue. GK-ADR-037 was approved by Sagar Chitre on 22 December 2026. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-035 is approved by Sagar Chitre on 22 December 2026. The lock is met because the engine and the policy ownership, testing, and approval model are selected. That approval does not approve artefact F. Artefact F stays unapproved. On 22 December 2026 Sagar Chitre approved GK-ADR-042. The published list meets the lock. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. On 22 December 2026 Sagar Chitre approved the digest rules and chose RFC 8785, SHA-256 from NIST FIPS 180-4, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. On 22 December 2026 Sagar Chitre published the concrete canonical form. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved the credential rules. On 22 December 2026 Sagar Chitre chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F. Artefact F stays unapproved. GK-ADR-040 was approved by Sagar Chitre on 22 December 2026. The exact offline revocation channel stays undesigned. That approval does not approve any artefact.

These decisions are not locked. Where sources disagree, the recommended direction keeps the stricter requirement.

### GK-ADR-021 — Four governance modes and the runtime-enforced claim rule

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires advisory, SDK-integrated, gateway-enforced and observability-only governance, and forbids calling an asset runtime-enforced unless the execution path is controlled. Blueprint section 2.2 names advisory, SDK-integrated and gateway-enforced governance and omits observability-only in that sentence. Blueprint sections 2.1 and 3.2 do describe event and observability-only integration, and say retrospective events do not replace pre-execution enforcement. Blueprint section 26.1 uses observe, advise, block, require approval and quarantine as enforcement actions.
- **Decision:** Use the brief’s four modes as the inventory and reporting vocabulary. Allow the runtime-enforced claim only for gateway-enforced mode, and only when the execution path is controlled and uncovered paths are declared. Treat section 26.1 values as policy actions, not as governance modes. `Observe` must not be displayed as runtime enforcement.
- **Alternatives considered:** Use only the three modes named in blueprint section 2.2. Rejected because it drops the stricter brief requirement. Treat observability-only as a form of enforcement. Rejected by both sources.
- **Consequences:** Artefact A must define the four modes, the claim rule and the mapping from each integration pattern to a mode. Reports that label an uncontrolled path as enforced fail acceptance.
- **Requirements traced:** GK-REQ-0025, GK-REQ-0026, GK-REQ-0028, GK-REQ-0029, GK-REQ-0032, GK-REQ-0150.
- **Lock condition:** Enterprise architect approves the four-mode vocabulary and the claim rule. Until then, artefact A must not adopt the three-mode sentence as the complete model.
- **Source disagreement:** Yes. Brief is stricter. See matrix C-02.

### GK-ADR-022 — Five integration patterns and the honest limit of each

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires a specification for Native MCP, MCP Gateway-routed execution, Managed bridge/sidecar, REST API and language SDK, and Event/webhook telemetry. Blueprint section 3.2 uses four tiers and combines gateway and bridge in Tier 2. Blueprint section 2.1 also lists network and identity enforcement as a pattern. The brief treats those network controls as bypass controls.
- **Decision:** Specify the five brief patterns separately. Record blueprint tier numbers only as an onboarding label, and only together with pattern and governance mode. Do not give gateway-routed MCP and a managed bridge one undifferentiated enforcement strength. State, for each pattern, capabilities, limitations, security strength, prerequisites, failure modes, certification and GIC mapping. Native MCP query is advisory unless execution is also controlled. Gateway enforcement covers only traffic that reaches the gateway and cannot bypass it. A managed bridge can enforce only the traffic it mediates; stdio has no HTTP header layer, and a remote Streamable HTTP gateway does not see unmediated stdio traffic. REST and SDK integration is SDK-integrated and can be bypassed unless reinforced. Event and webhook telemetry is observability-only.
- **Alternatives considered:** Keep blueprint Tier 2 as one certified strength. Rejected because the brief separates the patterns and because stdio and remote HTTP interception are technically different. Treat network controls as a governance mode. Rejected because they are bypass controls that enforced modes depend on.
- **Consequences:** Artefacts C, D, H and K must use the five patterns. Certification must fail a claim of universal interception.
- **Requirements traced:** GK-REQ-0034, GK-REQ-0035, GK-REQ-0036, GK-REQ-0037, GK-REQ-0038, GK-REQ-0039, GK-REQ-0040, GK-REQ-0151.
- **Lock condition:** Enterprise architect approves the five-pattern model and the tier mapping. Artefact A must not certify Tier 2 as a single enforcement class before that approval.
- **Source disagreement:** Yes. See matrix C-03.

### GK-ADR-023 — Fail closed on mandatory checks

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief says do not silently fail open. Blueprint section 5.1 says `INDETERMINATE` must not silently allow and must apply an explicit fail-safe policy. Section 12 says mandatory identity, policy or manifest checks must not default to allow. Section 19 leaves fail-open versus fail-closed behaviour, by operation class, as a decision before build.
- **Decision:** Mandatory identity, audience, scope, policy, manifest and downstream-authorisation checks fail closed. `INDETERMINATE` does not become `ALLOW`. A missing or unverifiable mandatory bundle denies or quarantines the governed action; it does not allow it. `Observe` may continue only for an asset intentionally placed in advisory or observability-only mode, and that path is not runtime-enforced. Any later proposal to fail open must name the operation class, must exclude privileged actions, and must be an explicit approved decision. It must not be a silent default.
- **Alternatives considered:** Fail open for availability when the policy service is down. Rejected as a silent default because it contradicts the brief and sections 5.1 and 12. Leave the fail-safe unspecified until build. Rejected because artefact A needs denial and outage acceptance criteria.
- **Consequences:** Artefacts A, C, F and H must include outage, timeout and missing-context paths. User-visible error mapping is still for artefact C. The prohibition on silent allow is not deferred.
- **Requirements traced:** GK-REQ-0098, GK-REQ-0146, GK-REQ-0166, GK-REQ-0150, GK-REQ-0197.
- **Lock condition:** Security architect and enterprise architect approve fail-closed behaviour for mandatory checks. A fail-open exception, if anyone proposes one, remains unlocked until separately approved.
- **Source disagreement:** Yes. Section 19 leaves the class-by-class choice open; the brief and sections 5.1 and 12 constrain that choice. See matrix C-05.

### GK-ADR-024 — Evidence integrity is mandatory for production governed paths

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief requires append-only tamper-evident audit and independently protected, verifiable evidence. Blueprint section 9.1 requires append-only ingestion, hash chaining, signed checkpoints, retention-locked storage and independent verification. Section 12 requires that no acknowledged evidence event is lost. Sections 23.2 and 28.1 describe an evidence extension and immutable evidence as optional or premium, while the core includes “basic audit”.
- **Decision:** Every production governed path produces append-only, tamper-evident evidence that an independent party can verify. Core “basic audit” must meet that bar. An optional extension may add customer-managed keys, longer retention or extended export. It must not be the control that turns integrity on. A deployment that cannot protect evidence to this bar must not be described as meeting the evidence requirement.
- **Alternatives considered:** Make hash chaining and retention locking optional premium features. Rejected because it drops the stricter brief and section 9.1 requirements. Require every client to operate a separate evidence estate on day one, regardless of packaging. Deferred as a packaging question, provided the integrity bar is still met by the core.
- **Consequences:** Artefacts G, I and Q must keep the integrity bar inside the mandatory production baseline. Commercial editions cannot sell integrity as the feature that distinguishes a governed production path from an unaudited one.
- **Requirements traced:** GK-REQ-0073, GK-REQ-0120, GK-REQ-0121, GK-REQ-0122, GK-REQ-0124, GK-REQ-0125, GK-REQ-0128, GK-REQ-0149, GK-REQ-0192.
- **Lock condition:** Security architect approves the mandatory evidence bar. Until then, artefact A must list tamper-evident evidence as required, not as an optional edition feature.
- **Source disagreement:** Yes. See matrix C-04.

### GK-ADR-025 — Minimum behaviour assurance is mandatory

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The brief lists agent behaviour assurance and drift detection as required capabilities. Blueprint sections 1.1, 5 and 9.2 require baselines, drift detection and defined responses. Sections 23.2 and 28 make advanced assurance and heavy analytics optional.
- **Decision:** Keep a mandatory minimum assurance baseline: detection of unapproved tool use, new server connections, manifest or permission change, approval or policy bypass attempts, and repeated policy violations, with a defined response. Statistical or advanced analytics may be an optional extension. Optionality must not remove drift detection from the required capability set. AI detection is not the final authority for privileged allow or deny.
- **Alternatives considered:** Make all behaviour assurance optional. Rejected because it drops the brief and section 9.2. Make the full advanced analytics stack mandatory for every client. Rejected by sections 23 and 28, provided the minimum baseline remains.
- **Consequences:** Artefact A must list the minimum baseline as required. Artefact F must separate deterministic assurance from optional analytics.
- **Requirements traced:** GK-REQ-0113, GK-REQ-0129, GK-REQ-0130, GK-REQ-0131, GK-REQ-0132, GK-REQ-0192.
- **Lock condition:** Enterprise architect and security architect approve the minimum baseline. Until then, artefact A must not mark drift detection optional.
- **Source disagreement:** Yes. See matrix C-06.

### GK-ADR-026 — Logical service boundaries with a compact deployable core

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint sections 4 and 5 describe logical governance services. The brief asks for service decomposition. Sections 23, 28 and 30 require a compact modular core, independent plane deployment, and no mandatory large microservice estate.
- **Decision:** Keep sections 4 and 5 as logical capability boundaries. Package them into a small number of deployable units unless scale, security or lifecycle independence justifies a split. Preserve control-plane and data-plane separation. Artefact E must show both the logical boundary and the deployable unit.
- **Alternatives considered:** One microservice per section 5 capability as the mandatory deployment. Rejected by sections 23 and 30. A single undifferentiated process with no logical boundaries. Rejected because later service design and ownership need the boundaries.
- **Consequences:** Artefact E must not equate logical modules with mandatory separately operated services. Artefact B must still show plane separation.
- **Requirements traced:** GK-REQ-0046, GK-REQ-0048, GK-REQ-0049, GK-REQ-0159, GK-REQ-0176, GK-REQ-0190.
- **Lock condition:** Enterprise architect approves the logical-versus-deployable distinction before artefact A freezes capability packaging language.
- **Source disagreement:** Yes, between service breadth and lightweight packaging. See matrix C-07. Both constraints are retained.

### GK-ADR-027 — Section 11 technologies are recommendations, not client mandates

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 3.1 allows a selected core stack and requires external integration to be protocol- and contract-based. Section 11 recommends React, ASP.NET Core / .NET 10 or another enterprise stack, PostgreSQL, and other named products, and says the core must not depend on one cloud. The brief forbids mandating a client language, framework, model provider, cloud, agent architecture or deployment model.
- **Decision:** Section 11 remains a recommendation for GateKeeper’s own implementation until a later technology decision selects a stack. It does not constrain governed teams. Cloud-specific examples are alternatives, not a required cloud.
- **Alternatives considered:** Adopt .NET, React and the named cloud services as mandatory product requirements now. Not locked, because section 11 itself says selection must be validated and allows another enterprise stack. Mandate the recommended stack on clients. Rejected by the brief.
- **Consequences:** Artefact A must not list a client technology mandate. A later core-stack decision must still satisfy protocol compatibility, residency and the no-single-cloud rule.
- **Requirements traced:** GK-REQ-0003, GK-REQ-0041, GK-REQ-0155.
- **Lock condition:** Enterprise architect confirms that section 11 is non-binding on clients and still unselected for the core.
- **Source disagreement:** Yes, if section 11 is read as a mandate. See matrix C-08.

### GK-ADR-028 — Section 15 and section 29 gates both apply

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 15 defines six phase exit gates. Section 29 defines revised acceptance gates, including commercial adoption readiness. Section 30 makes sections 23–31 mandatory constraints.
- **Decision:** Both gate sets apply. Section 29 does not retire section 15. Artefact M must reconcile them into one gate model without dropping a proof required by either section.
- **Alternatives considered:** Use only section 29. Rejected because section 15 exit gates were not withdrawn. Use only section 15. Rejected because section 30 makes the later gates mandatory.
- **Consequences:** Artefact A may proceed after the requirements gate. Programme acceptance criteria must not omit either gate set.
- **Requirements traced:** GK-REQ-0171, GK-REQ-0194.
- **Lock condition:** Enterprise architect approves that both sets remain in force pending reconciliation in artefact M.
- **Source disagreement:** Internal to the blueprint. See matrix C-09.

### GK-ADR-029 — Starter deployment without a gateway is not runtime-enforced

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint sections 23.2 and 24.3 allow a starter profile with control plane, Governance MCP Server, registry, policy and basic audit, and no gateway. The brief forbids a runtime-enforced claim unless the execution path is controlled. Section 25 requires the exact enforcement level and uncovered paths to be shown.
- **Decision:** A starter deployment may omit the gateway. Assets on that deployment are labelled advisory, SDK-integrated or observability-only, according to the path actually used. They are not labelled gateway-enforced or runtime-enforced.
- **Alternatives considered:** Require every starter deployment to include a gateway. Not required by the packaging model. Label starter governance as enforced because policy exists. Rejected by the claim rule.
- **Consequences:** Artefacts A and I must state the enforcement label for each deployment profile.
- **Requirements traced:** GK-REQ-0026, GK-REQ-0050, GK-REQ-0191, GK-REQ-0208.
- **Lock condition:** Enterprise architect approves the starter-profile labelling rule.
- **Source disagreement:** Yes, if starter packaging is read as runtime governance. See matrix C-10.

### GK-ADR-030 — MCP revision support

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 11 requires protocol version negotiation and official SDKs, and does not name a revision. Brief artefact C requires session handling and version compatibility. On 22 December 2026 the current official revision is 2026-07-28. That revision has no `initialize` handshake and no protocol-level session or `Mcp-Session-Id`. Each request declares its protocol version. Servers must implement `server/discover`. Unsupported versions return `UnsupportedProtocolVersionError`. Streamable HTTP requires `MCP-Protocol-Version`, `Mcp-Method`, and `Mcp-Name` for `tools/call`, `resources/read` and `prompts/get`. Revisions 2025-11-25 and earlier use an `initialize` handshake. Dual-era support is optional in the specification. Standard transports are stdio and Streamable HTTP.
- **Decision:** GateKeeper supports MCP revision 2026-07-28 and dual-era support for revision 2025-11-25. Dual-era means the gateway and Governance MCP Server must not apply 2026-07-28 session assumptions to legacy clients, or legacy session assumptions to 2026-07-28 clients. No invented methods, headers, or session features. “Version negotiation” in the blueprint means the official mechanism of each supported revision: per-request version declaration, `server/discover` and `UnsupportedProtocolVersionError` for 2026-07-28; `initialize` handshake and, where used, `MCP-Session-Id` for 2025-11-25.
- **Alternatives considered:** Design to the older handshake and session model without naming a revision. Rejected because it would conflict with the current official specification. Support every historical revision without a declared compatibility matrix. Rejected because section 27.3 requires a tested matrix. Drop stdio. Rejected because the blueprint requires stdio bridges and stdio is a standard transport.
- **Consequences:** Artefact C cannot be approved until the revision set is locked. Conformance tests must name the revision. Java SDK support for 2026-07-28 must be checked against official SDK documentation before Java interoperability is claimed. The 28 July 2026 release note named TypeScript, Python, Go and C# SDK updates; it did not name Java.
- **Requirements traced:** GK-REQ-0153, GK-REQ-0161, GK-REQ-0162, GK-REQ-0163, GK-REQ-0164, GK-REQ-0165.
- **Lock condition:** Locked on 22 December 2026 by the enterprise architect. Official specifications for both revisions were looked up on 22 December 2026.
- **Source disagreement:** Yes, between blueprint wording and the current official lifecycle. See matrix C-11.

### GK-ADR-031 — Illustrative governance tool names are product extensions

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 4.1 lists illustrative Governance MCP tools, including `register_agent`, `evaluate_policy` and `request_hitl_approval`, and says the names and schemas must be finalised in MCP interface design. The brief forbids inventing MCP methods.
- **Decision:** Those names are candidate product tool names invoked through the protocol method `tools/call`, or exposed through protocol resources and prompts where the interface design chooses a read-only resource. They are not MCP protocol methods. Artefact C publishes the final names, schemas and authorisation. Read-only resources stay separate from privileged mutation tools.
- **Alternatives considered:** Freeze the illustrative names now as protocol methods. Rejected by section 4.1 and by the quality bar. Omit a Governance MCP Server tool surface. Rejected by the brief and section 4.1.
- **Consequences:** No later artefact may cite `evaluate_policy` as an MCP method. Protocol citations use methods defined by the supported revision, such as `tools/list` and `tools/call`.
- **Requirements traced:** GK-REQ-0042, GK-REQ-0043, GK-REQ-0161, GK-REQ-0164.
- **Lock condition:** Enterprise architect accepts the product-extension classification. Final names are locked in artefact C, not in this decision.
- **Source disagreement:** Yes, between illustrative names and the prohibition on invented methods. See matrix C-12.

### GK-ADR-032 — Runtime evidence capture versus control-plane evidence custody

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre. This approval does not approve artefacts B or G, or any other artefact.
- **Context:** Blueprint section 4 assigns evidence management to the control plane and live request handling to the data plane. Section 4.2 requires the gateway to capture execution evidence. Section 12 requires no acknowledged evidence event to be lost. The brief requires independent protection and verification.
- **Decision:** Runtime components capture evidence and hand it off durably before acknowledging the governed outcome where policy requires evidence for that outcome. Custody, integrity verification, retention and independent audit access sit behind access controls that the producing runtime cannot use to rewrite history. Acknowledged evidence is not lost. Failure to persist required evidence must not be reported as a successful governed execution. Retention period, key ownership, residency and the exact storage product stay open. This decision does not invent them.
- **Alternatives considered:** Gateway-local logs as the evidence store. Rejected because evidence must be independently protected. Control-plane-only capture with no data-plane handoff. Rejected because the gateway is the component that observes execution.
- **Consequences:** Artefacts B and G must define the handoff, acknowledgement, retry and failure behaviour against this approved boundary. Failure to persist required evidence must not be reported as a successful governed execution. Approving this decision does not approve artefacts B or G, or any other artefact. Retention period, key ownership, residency and the exact storage product stay open.
- **Requirements traced:** GK-REQ-0024, GK-REQ-0120, GK-REQ-0124, GK-REQ-0125, GK-REQ-0126, GK-REQ-0128.
- **Lock condition:** Locked on 22 December 2026 by the enterprise architect, Sagar Chitre. Approving this decision does not approve artefacts B or G.
- **Source disagreement:** Partial. Section 4 assigns evidence to the control plane, while the gateway must capture it. See matrix C-13.

### GK-ADR-033 — SDK language roadmap does not limit who can be governed

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** Blueprint section 2 names Python, Java, .NET, JavaScript/TypeScript, Go, Rust and future languages for SDKs. The brief forbids mandating those languages. Official MCP SDK documentation consulted on 22 December 2026 lists TypeScript, Python, C#, Go, Rust, Ruby and Swift as Tier 1; Java as Tier 2; PHP and Kotlin as Tier 3. SDKs adopt protocol revisions on their own schedules.
- **Decision:** Any language may be governed through MCP, REST or events. A GateKeeper SDK roadmap may start from the blueprint list, must publish official SDK tier and supported MCP revision per language, and must not claim equal maturity where the official tier differs. Absence of a GateKeeper SDK is not a reason to refuse governance.
- **Alternatives considered:** Support only the blueprint language list. Rejected by universality. Claim Java Tier 1 support because the blueprint names Java. Rejected while the official Java MCP SDK is Tier 2.
- **Consequences:** Artefact K must include the support matrix and the REST fallback. Interoperability claims must cite the SDK revision actually tested.
- **Requirements traced:** GK-REQ-0003, GK-REQ-0156, GK-REQ-0165.
- **Lock condition:** Enterprise architect approves that the SDK list is a roadmap, not a governance eligibility list.
- **Source disagreement:** Yes. See matrix C-14.

### GK-ADR-034 — Baseline document identity

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
- **Context:** The uploaded file is `GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx`. The cover says Version 1.0, 22 December 2026. The footer says Version 2.0, 22 December 2026. The body contains sections 1–31. The body was read in full.
- **Decision:** Use the uploaded file, sections 1–31, as the baseline content for this design. Cite it as blueprint v4 content dated 22 December 2026, and record the cover and footer version strings as document-control defects. Do not drop sections 23–31.
- **Alternatives considered:** Treat Version 1.0 as excluding later sections. Rejected because section 30 makes those sections mandatory and the uploaded file contains them. Treat the footer Version 2.0 as a different document. Rejected because no separate Version 2.0 body was supplied.
- **Consequences:** Later artefacts cite the same baseline. The document owner should correct the version mark before external approval.
- **Requirements traced:** GK-REQ-0168, GK-REQ-0190.
- **Lock condition:** Enterprise architect confirms the baseline identity.
- **Source disagreement:** Internal document-control conflict. See matrix C-01.

### GK-ADR-035 — Policy engine selection

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. The lock is met. The engine and the policy ownership, testing, and approval model are selected. This approval does not approve artefact O or artefact F. Artefact F stays unapproved.
- **Context:** Blueprint section 5.1 requires deterministic policy-as-code and gives OPA/Rego or Cedar as examples. Section 19 requires the engine, ownership, testing and approval model to be selected before build. The brief requires deterministic enforcement and no LLM as final authority. On 22 December 2026 Sagar Chitre selected OPA/Rego. Cedar is not selected. On 22 December 2026 Sagar Chitre adopted the draft roles as the policy ownership, testing, and approval model.
- **Decision:** The selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This decision does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule: the same inputs and policy version produce the same decision. Time and http.send can change a result across evaluations; that published OPA fact is recorded here and does not add a new requirement. This decision does not invent a list of forbidden Rego builtins. Do not select an engine that requires a client language or a model provider. This choice does not name a client language, a hosting topology, error codes, reason codes, or obligation mappings. The selected policy ownership, testing, and approval model is the adopted draft roles. Platform operator: authorship, testing, versioning, rollback preparation, and publication of a signed, versioned bundle only after approval. Risk owner: approval, separate from authorship. The author does not publish alone. Policy publication uses maker-checker. Security architect is consulted where the policy changes identity, bypass, fail-closed, HITL, or evidence behaviour. The client remains accountable for tenant policy.
- **Alternatives considered:** Cedar. Not selected. Use application code without a policy engine. Rejected unless a later decision shows equivalent deterministic, versioned, testable policy-as-code. That alternative is not accepted by this draft. Leave the draft roles unselected. Rejected; on 22 December 2026 Sagar Chitre adopted those roles.
- **Consequences:** Local drafts name OPA/Rego and the adopted draft roles. Approving this decision does not approve artefact O or artefact F. Artefact F stays unapproved.
- **Requirements traced:** GK-REQ-0080, GK-REQ-0081, GK-REQ-0082, GK-REQ-0094, GK-REQ-0202.
- **Lock condition:** Enterprise architect selects the engine and the policy ownership, testing and approval model before artefact F is locked. Met on 22 December 2026 by Sagar Chitre. The selected engine is OPA/Rego. The selected model is the adopted draft roles. Artefact F is not locked.

### GK-ADR-036 — Threshold for mandatory controlled execution

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. The approval includes the threshold principle and this starter privileged-action catalogue. This approval does not approve any artefact.
- **Context:** Blueprint section 19 requires a definition of mandatory gateway enforcement versus advisory or SDK governance before build. The brief forbids an enforcement claim where the path is not controlled. On 22 December 2026 Sagar Chitre approved that privileged production actions must use a controlled path, and approved the starter catalogue of what counts as privileged.
- **Decision:** Privileged production actions must use a controlled path. A production action is privileged, and must use a controlled path, when it can do any of the following: change access or permissions; move or disclose protected data; spend money or create a payment obligation; change a system of record; run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. Advisory, SDK-integrated and observability-only paths still must not be labelled runtime-enforced. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Do not invent further action names. Artefact A must state this starter catalogue explicitly. Acceptance criteria that were blocked only on the enforcement threshold can use this catalogue. Criteria that still need the telemetry-only time limit stay blocked.
- **Alternatives considered:** Require gateway enforcement for every production agent immediately. Not stated by the sources, and starter or telemetry onboarding is contemplated by the blueprint. Leave enforcement optional for every action, including privileged actions. Rejected because privileged production actions must use a controlled path. Close GK-ADR-036 without a privileged-action catalogue. Rejected; the starter catalogue is part of this approval. Invent further named production actions beyond the starter classes. Rejected; those names were not approved.
- **Consequences:** Artefact A use cases must separate “may onboard” from “may be claimed as enforced”. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Classification uses the approved starter classes. Advisory, SDK-integrated and observability-only paths still must not be labelled runtime-enforced. The telemetry-only time limit remains unset under GK-ADR-043.
- **Requirements traced:** GK-REQ-0026, GK-REQ-0096, GK-REQ-0169.
- **Lock condition:** Enterprise architect approves the threshold principle and the starter privileged-action catalogue. Met on 22 December 2026 by Sagar Chitre.

### GK-ADR-037 — Stdio and private-tool enforcement

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. This approval does not approve any artefact. It does not design the bridge credential model, process supervision, or failure behaviour, and it does not invent credentials.
- **Context:** The blueprint requires managed bridges for local stdio MCP servers, private networks and non-MCP tools, and says a remote Streamable HTTP gateway cannot automatically intercept stdio. MCP revision 2026-07-28 defines stdio as a client-launched subprocess transport with newline-delimited JSON-RPC, no header layer, and cancellation by `notifications/cancelled`. The authorization specification says stdio implementations should not follow the HTTP authorization specification and should retrieve credentials from the environment. On 22 December 2026 Sagar Chitre approved how stdio and private tools are brought under enforcement.
- **Decision:** Bring stdio and private tools under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls that prevent an unmediated launch or direct call. Do not claim that a remote HTTP gateway intercepts stdio. Do not copy HTTP bearer-token rules onto stdio as if the protocol required them. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Do not invent credentials.
- **Alternatives considered:** Declare stdio out of scope. Rejected by the blueprint. Treat a desktop MCP host configuration as enforcement without a controlled bridge. Rejected unless the host path is actually controlled and certified. Require every local tool to be rewritten as a remote HTTP server. Rejected as a forced re-platform. Claim that a remote HTTP gateway intercepts stdio. Rejected. Copy HTTP bearer-token rules onto stdio as if the protocol required them. Rejected. Treat a path as gateway-enforced when the bridge is absent or bypassed. Rejected. Invent a bridge credential model in this approval. Rejected; credentials, process supervision and failure behaviour stay to be designed.
- **Consequences:** Artefact C must include stdio bridge flows, including launch control, cancellation and failure, without claiming that a remote HTTP gateway intercepts stdio. Certification must test an unmediated stdio call and expect either denial by host control or an uncovered-path report. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour remain undesigned. Approving this decision does not approve artefact C or any other artefact. GK-ADR-042 is approved by Sagar Chitre on 22 December 2026. The published operation list is approved. That approval does not approve artefact C. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
- **Requirements traced:** GK-REQ-0037, GK-REQ-0151, GK-REQ-0167.
- **Lock condition:** Met on 22 December 2026 by Sagar Chitre for the bridge enforcement model. Credential model, process supervision, and failure behaviour stay to be designed. Approving this decision does not approve artefact C. GK-ADR-042 is approved by Sagar Chitre on 22 December 2026. The published list no longer blocks artefact C. Artefact C remains unapproved. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.

### GK-ADR-038 — Canonical manifest form and parameter digest

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. The lock is met. The published lists cover every named coverage. The HMAC key stays unnamed. That unnamed key does not block this approval. This approval does not approve any artefact. Artefact D stays unapproved. Artefact F stays unapproved.
- **Context:** Blueprint sections 2.2, 6 and 8 require canonical parameters or a protected parameter digest, and a canonical manifest digest. On 22 December 2026 Sagar Chitre approved the digest rules. On 22 December 2026 Sagar Chitre chose the canonical form, the digest, and the protection method, and left the HMAC key unnamed. On 22 December 2026 Sagar Chitre published the concrete canonical form from the digest fields artefact D already names. On 22 December 2026 Sagar Chitre chose that coverage `evidence-record` uses the artefact D evidence-reference fields. MCP 2026-07-28 defines tool schemas but does not define GateKeeper canonicalisation.
- **Decision:** The approved digest rules are these. One deterministic, versioned canonical form is used on every integration path. A digest is computed over the canonical form, not over an arbitrary serialisation. Approval binding uses the same parameter canonicalisation that enforcement uses. A hash of raw JSON is not acceptable. Each SDK must not invent its own digest. A hash match is not a safety proof. On 22 December 2026 Sagar Chitre chose these digest pieces. Canonical form: RFC 8785 JSON Canonicalization Scheme, https://www.rfc-editor.org/rfc/rfc8785.html. Digest: SHA-256 from NIST FIPS 180-4, https://csrc.nist.gov/pubs/fips/180-4/upd1/final, computed over the RFC 8785 canonical form. Protection: HMAC from NIST FIPS 198-1, https://csrc.nist.gov/pubs/fips/198-1/final, using SHA-256. The HMAC key, key owner, and key store stay unnamed. Do not invent a key. No encoding beyond RFC 8785 is named. On 22 December 2026 Sagar Chitre published the concrete canonical form. Version: `0.1.0`. Parameter-binding members, named as artefact D already names them: tenant; agent identity; user or delegation context; tool name; target resource; operation; parameters; requested scope; policy version; transaction identifier. Manifest-baseline members, named as artefact D already names them: server identity; tool name; description; input schema; output schema where present; annotations; declared permissions; manifest version. On 22 December 2026 Sagar Chitre chose that coverage `evidence-record` uses the artefact D evidence-reference fields. Evidence-record members, named as artefact D already names them: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. The bytes hashed are the RFC 8785 serialisation of that object, then protected with HMAC-SHA-256. Do not invent extra fields. Do not use the artefact G fields.
- **Alternatives considered:** Hash raw JSON without canonicalisation. Rejected because semantically equal payloads could evade or falsely invalidate a binding, and because a hash of raw JSON is not acceptable. Let each SDK invent its own digest. Rejected because the shared engine requires one binding rule. Treat a hash match as a safety proof. Rejected. Invent an HMAC key, key owner, or key store. Rejected; those stay unnamed. Publish extra digest fields beyond the list already required by artefact D. Rejected. Use the artefact G fields for `evidence-record`. Rejected. Invent a field list for `evidence-record`. Rejected. Leave the evidence-record field list unnamed. Superseded by Sagar Chitre's choice on 22 December 2026.
- **Consequences:** Artefacts D and F apply the approved digest rules, the chosen pieces, and the published concrete canonical form for the named parameter-binding, manifest-baseline, and evidence-record fields. The HMAC key, key owner, and key store stay unnamed. Tests must include key reordering and parameter change. A hash match remains integrity evidence only. Approving this decision does not approve artefact D, artefact F, or any other artefact.
- **Requirements traced:** GK-REQ-0063, GK-REQ-0088, GK-REQ-0105, GK-REQ-0107, GK-REQ-0110.
- **Lock condition:** Met on 22 December 2026 by Sagar Chitre. The digest rules are approved. RFC 8785, SHA-256 from NIST FIPS 180-4 over that form, and HMAC from NIST FIPS 198-1 using SHA-256 are chosen. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. The evidence-record field list is the artefact D evidence-reference fields. The published lists cover every named coverage. The HMAC key stays unnamed and does not block the lock. Do not invent a key. Approving this decision does not approve artefact D or artefact F.

### GK-ADR-040 — Disconnected-mode degraded behaviour

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. This approval does not approve any artefact. It does not design the exact offline revocation channel.
- **Context:** Blueprint section 24.2 requires controlled offline policy bundles with expiry, revocation and documented degraded-mode behaviour. Fail-closed requirements still apply. On 22 December 2026 Sagar Chitre approved the disconnected-mode degraded behaviour. The exact offline revocation channel stays undesigned.
- **Decision:** An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. Do not invent it.
- **Alternatives considered:** Continue on the last bundle indefinitely while disconnected. Rejected because expiry and revocation are required. Fail open while disconnected so tools keep working. Rejected by the fail-closed constraint. Invent the exact offline revocation channel in this approval. Rejected; the channel stays undesigned.
- **Consequences:** Artefact I must record this approved disconnected-mode behaviour, expiry, and the user-visible denial. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. Approving this decision does not approve artefact I or any other artefact.
- **Requirements traced:** GK-REQ-0146, GK-REQ-0197.
- **Lock condition:** Met on 22 December 2026 by Sagar Chitre for the disconnected-mode degraded behaviour. The exact offline revocation channel stays undesigned. Approving this decision does not approve artefact I.

### GK-ADR-041 — Downstream token exchange and proof-of-possession

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. The lock is met. Credential types are specified separately for HTTP gateway paths and for stdio or bridge paths. Proof-of-possession is recorded as not applicable to each named type. This approval does not approve any artefact. Artefact F stays unapproved.
- **Context:** Blueprint section 4.2 requires validation of issuer, audience, scope, expiry and applicable proof-of-possession, and separately managed downstream credentials. Section 7 requires approved token exchange. Section 19 requires the identity propagation, delegation, token exchange and downstream credential architecture. On 22 December 2026 Sagar Chitre approved the credential rules. On 22 December 2026 Sagar Chitre chose the credential pieces recorded in this decision. MCP 2026-07-28 and MCP 2025-11-25 require `Authorization: Bearer <access-token>` when HTTP authorization is used, require audience validation, and forbid passthrough. RFC 6750 says using a bearer token does not require a bearer to prove possession of cryptographic key material. RFC 8693 defines OAuth 2.0 token exchange. MCP authorization for both revisions says stdio implementations should not follow the HTTP authorization specification and should retrieve credentials from the environment. Those pages do not themselves name a stdio credential type. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice.
- **Decision:** The approved credential rules stay these. There is no token passthrough. Audience validation is required when HTTP authorization is used. Downstream credentials remain separate, scoped, and attributable. On 22 December 2026 Sagar Chitre chose these credential pieces. HTTP gateway path: the credential type is MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. DPoP and mutual TLS are not required. Cite RFC 6750, https://www.rfc-editor.org/info/rfc6750/. Downstream exchange: RFC 8693 OAuth token exchange, https://www.rfc-editor.org/info/rfc8693/. The inbound token is not passed through. The exchanged downstream credential stays separate, scoped, and attributable. The HTTP hop stays MCP Bearer. Downstream exchange stays RFC 8693. stdio or bridge path: on 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should not follow the HTTP authorization specification and should retrieve credentials from the environment, and MCP does not itself name this type. Proof-of-possession is not applicable to this named type. HTTP bearer rules are not copied onto stdio. The bridge credential model stays to be designed under GK-ADR-037.
- **Alternatives considered:** Require DPoP or mutual TLS for the MCP HTTP hop. Rejected by this choice; MCP Bearer is kept, and proof-of-possession is not applicable to that bearer credential type. Forward the inbound token because exchange is hard. Rejected by GK-ADR-004 and by the approved credential rules. Claim that MCP named the stdio or bridge credential type. Rejected; MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Leave the stdio or bridge credential type unnamed. Superseded by Sagar Chitre's choice on 22 December 2026. Record proof-of-possession as applicable to Environment-retrieved stdio credential. Rejected; proof-of-possession is not applicable to this named type. Copy HTTP bearer rules onto stdio. Rejected because the protocol does not define stdio that way.
- **Consequences:** Artefact F applies the approved credential rules and records the chosen pieces. HTTP gateway paths use MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream calls use RFC 8693 token exchange and a separate, scoped, and attributable credential. stdio or bridge paths use Environment-retrieved stdio credential. Proof-of-possession is not applicable to that named type. HTTP bearer and RFC 8693 exchange tests may cite the chosen pieces. Approving this decision does not approve artefact F. Artefact F stays unapproved.
- **Requirements traced:** GK-REQ-0142, GK-REQ-0143, GK-REQ-0144, GK-REQ-0202.
- **Lock condition:** Met on 22 December 2026 by Sagar Chitre. The credential rules were approved by Sagar Chitre on 22 December 2026. MCP Bearer is chosen for the HTTP hop, and proof-of-possession is not applicable to that named bearer credential type. RFC 8693 is chosen for downstream exchange. The stdio or bridge credential type is Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. Credential types are specified separately for HTTP gateway paths and for stdio or bridge paths. Approving this decision does not approve artefact F. Artefact F stays unapproved.

### GK-ADR-042 — MCP operations in gateway scope

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. The published list meets the lock. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. This approval does not approve any artefact. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
- **Context:** Blueprint section 4.2 requires inspection of tool discovery and invocation, and of relevant resource operations where in scope. MCP 2026-07-28 also defines prompts, subscriptions, multi round-trip requests, and Streamable HTTP streaming. The blueprint does not say whether prompts, resource reads, subscription streams and multi round-trip input are in enforcement scope. Product HITL is not MCP elicitation. On 22 December 2026 Sagar Chitre approved the gateway method-scope rules. On 22 December 2026 Sagar Chitre asked for the in-scope MCP operation list to be published in artefact C. Artefact C has published that list. On 22 December 2026 Sagar Chitre approved the published list. The published list matches the lock: in scope on both supported revisions are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as already published in artefact C.
- **Decision:** The approved gateway method-scope rules are these. Gateway enforcement covers `tools/list` and `tools/call` for traffic routed through the gateway, including comparison of the tool definition with the approved baseline. Resource, prompt, subscription, and multi round-trip handling must be explicitly placed in scope or out of scope in artefact C. They are not placed in scope or out of scope by this rules approval. Artefact C section 4 places `tools/list` and `tools/call` in enforcement scope, and places resource, prompt, subscription, multi round-trip, elicitation, and server-initiated request handling out of scope and not enforced, because the sources do not support putting those operations in enforcement scope. Do not invent a method list that this text does not already require. Out-of-scope operations must not be described as enforced. The gateway must follow the selected revision's streaming and cancellation rules. It must not invent headers. On Streamable HTTP, mirrored headers may be used for routing, and the JSON-RPC body remains the source of truth. The approved published list is this. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. GK-ADR-042 does not define the response when a protocol-valid out-of-scope method reaches the gateway. That response is recorded separately in approved GK-ADR-044: the gateway rejects the method and does not forward it. The error code stays unnamed until a citation names one. The unknown-method rule stays separate. The 2025-11-25 unknown-method code stays unnamed.
- **Alternatives considered:** Claim that every MCP operation is enforced without a scope list. Rejected because section 4.2 limits resource inspection to operations in scope, and because an unlisted claim would overstate interception. Ignore `tools/list` and enforce only `tools/call`. Rejected because discovery is part of tool governance and section 4.2 names discovery. Place resource, prompt, subscription, or multi round-trip handling in scope or out of scope in this rules approval. Rejected; artefact C places them. Invent a method list in this rules approval. Rejected. Treat the earlier request to publish the list as the later approval of the published list. Rejected. The list was approved separately by Sagar Chitre on 22 December 2026, after publication. Put resource operations in enforcement scope because section 4.2 mentions them. Rejected because that sentence inspects relevant resource operations only where they are in scope, and no source places them in scope.
- **Consequences:** Artefact C applies the approved gateway method-scope rules and has published the in-scope and out-of-scope operation list for both supported revisions. Out-of-scope operations must not be described as enforced. Error behaviour for out-of-scope or unsupported methods is stated only where an existing decision or cited specification already defines it. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The gateway must follow the selected revision's streaming and cancellation rules and must not invent headers. Approving this decision does not approve artefact C.
- **Requirements traced:** GK-REQ-0045, GK-REQ-0089, GK-REQ-0163.
- **Lock condition:** Met on 22 December 2026 by Sagar Chitre. The published list meets the lock. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. Approving this decision does not approve artefact C. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. Do not invent a method list.

### GK-ADR-043 — Telemetry-only onboarding is transitional only

- **Status:** approved
- **Approval:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre. The time limit was not set by that approval.
- **Context:** Blueprint section 25 allows telemetry-only initial onboarding and requires it to be labelled monitoring, not enforcement. The brief requires observability-only governance to be distinguished and forbids representing it as runtime prevention. Neither source states the time limit.
- **Decision:** Telemetry-only onboarding is transitional only. It is labelled monitoring, never enforcement. The time limit is still unset. Artefact A must not treat telemetry-only as a steady production state, and must record the unset duration as an open item.
- **Alternatives considered:** Forbid telemetry-only onboarding entirely. Not required by the blueprint, which allows it as initial onboarding. Treat telemetry-only as a steady production state. Rejected by the 22 December 2026 approval.
- **Consequences:** Artefact A labels telemetry-only paths as observability-only and monitoring. Any acceptance criterion that needs the time limit is blocked and records the unset duration as an open item.
- **Requirements traced:** GK-REQ-0032, GK-REQ-0039, GK-REQ-0040, GK-REQ-0138.
- **Lock condition:** The transitional rule is locked. The time limit remains unset and is not locked by this decision.

### GK-ADR-044 — Gateway rejection of a protocol-valid out-of-scope method

- **Status:** approved
- **Approval:** Approved by Sagar Chitre on 22 December 2026. This approval does not approve any artefact. The error code stays unnamed until a citation names one.
- **Context:** Approved GK-ADR-042 places `tools/list` and `tools/call` in gateway enforcement scope and places the published out-of-scope operations out of scope. Those out-of-scope operations are not described as enforced. The published list did not define the gateway response when a protocol-valid out-of-scope method reaches the gateway. The cited unknown-method rule is a separate case. On MCP 2026-07-28, an unknown method is HTTP `404` and JSON-RPC `-32601`. The local 2025-11-25 citation does not name the unknown-method code. On 22 December 2026 Sagar Chitre decided the out-of-scope response.
- **Decision:** The gateway rejects a protocol-valid out-of-scope MCP method. It does not forward that method. The error code stays unnamed until a citation names one. Do not invent an error code, header, or method. Do not apply the 2026-07-28 unknown-method response, HTTP `404` and `-32601`, to this out-of-scope case. Do not copy that response onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. Keep the unknown-method rule separate from this out-of-scope rejection. The exchange is not described as enforced. Out-of-scope operations remain out of scope.
- **Alternatives considered:** Leave the response undefined. Rejected by this approval. Forward a protocol-valid out-of-scope method. Rejected by this approval. Apply the 2026-07-28 unknown-method response of HTTP `404` and `-32601` to this out-of-scope case. Rejected. That response belongs to the unknown-method rule. Copy that unknown-method response onto 2025-11-25. Rejected. Invent an error code, header, or method for the rejection. Rejected. Describe the rejected exchange as enforced. Rejected. Treat this rejection as the unknown-method rule. Rejected; the two rules stay separate. Name the 2025-11-25 unknown-method code in this decision. Rejected; that code stays unnamed.
- **Consequences:** Artefact C records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. Artefact C does not invent the error code, a header, or a method for that rejection. Artefact C keeps the unknown-method rule separate. The exchange is not described as enforced. The 2025-11-25 unknown-method code stays unnamed. Approving this decision does not approve artefact C or any other artefact. GK-ADR-042 stays approved.
- **Requirements traced:** GK-REQ-0045, GK-REQ-0089, GK-REQ-0163.
- **Lock condition:** Met on 22 December 2026 by Sagar Chitre for the rejection. A protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code stays unnamed until a citation names one. The exchange is not described as enforced. Approving this decision does not approve artefact C.

---

## 5. Conflict resolution

| Conflict | Decision | Approval | Stricter requirement retained |
| --- | --- | --- | --- |
| C-01 Document version marks | GK-ADR-034 | Approved 22 December 2026, enterprise architect | Full uploaded baseline, sections 1–31 |
| C-02 Three-mode sentence versus four modes | GK-ADR-021 | Approved 22 December 2026, enterprise architect | Four modes, including observability-only |
| C-03 Tier 2 combines gateway and bridge | GK-ADR-022 | Approved 22 December 2026, enterprise architect | Five patterns with separate limits |
| C-04 Optional evidence extension versus mandatory integrity | GK-ADR-024 | Approved 22 December 2026, enterprise architect | Tamper-evident, independently verifiable evidence |
| C-05 Open fail-open choice versus no silent fail-open | GK-ADR-023 | Approved 22 December 2026, enterprise architect | Fail closed on mandatory checks. GK-ADR-040 is approved. The exact offline revocation channel stays undesigned. |
| C-06 Optional advanced assurance versus required drift detection | GK-ADR-025 | Approved 22 December 2026, enterprise architect | Minimum behaviour assurance remains required |
| C-07 Logical services versus compact packaging | GK-ADR-026 | Approved 22 December 2026, enterprise architect | Both logical boundaries and compact deployment |
| C-08 Recommended stack versus no client mandate | GK-ADR-027, GK-ADR-033 | Approved 22 December 2026, enterprise architect | No client technology mandate |
| C-09 Two gate sets | GK-ADR-028 | Approved 22 December 2026, enterprise architect | Both gate sets |
| C-10 Starter profile versus enforcement claims | GK-ADR-029 | Approved 22 December 2026, enterprise architect | No runtime-enforced claim without a controlled path |
| C-11 Version-negotiation wording versus MCP revisions | GK-ADR-030 | Approved 22 December 2026, enterprise architect | 2026-07-28 and dual-era 2025-11-25; no invented methods, headers, or session features |
| C-12 Illustrative tool names versus no invented methods | GK-ADR-031 | Approved 22 December 2026, enterprise architect | Product extensions, not protocol methods |
| C-13 Evidence plane boundary | GK-ADR-032 | Approved 22 December 2026, enterprise architect. Does not approve artefacts B or G. | Capture plus independent custody; acknowledged evidence not lost |
| C-14 SDK list versus official SDK set and universality | GK-ADR-033 | Approved 22 December 2026, enterprise architect | Any language may be governed |

---

## 6. What artefact A must carry

The requirements baseline was approved on 22 December 2026 by the enterprise architect. Artefact A must use the approved decisions and must not weaken them.

Artefact A must state explicitly that GK-ADR-036 is approved. The threshold principle is decided: privileged production actions must use a controlled path. The starter privileged-action catalogue is approved: a production action is privileged, and must use a controlled path, when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim. Advisory, SDK-integrated and observability-only paths must still not be labelled runtime-enforced. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Do not invent further action names.

Artefact A must not treat telemetry-only as a steady production state. The telemetry-only time limit remains unset and must be recorded as an open item.

GK-ADR-032 is approved. That approval does not approve artefacts B or G. Retention period, key ownership, residency and the exact storage product stay open.

GK-ADR-037 is approved by Sagar Chitre on 22 December 2026. stdio and private tools are brought under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls that prevent an unmediated launch or direct call. A remote HTTP gateway is not claimed to intercept stdio. HTTP bearer-token rules are not copied onto stdio as if the protocol required them. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. That approval does not approve artefact A or any other artefact.

GK-ADR-035 is approved by Sagar Chitre on 22 December 2026. The selected engine is OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is the adopted draft roles. That approval does not approve artefact A or artefact F. Artefact F stays unapproved. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026 and does not approve artefact A or artefact F. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026 and does not approve artefact A or artefact F. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. That approval does not approve artefact A. GK-ADR-036 is approved and does not approve artefact A. GK-ADR-040 is approved by Sagar Chitre on 22 December 2026 and does not approve artefact A. The exact offline revocation channel stays undesigned. GK-ADR-042 is approved by Sagar Chitre on 22 December 2026. The published list meets the lock. That approval does not approve artefact A or artefact C. On 22 December 2026 Sagar Chitre approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. On 22 December 2026 Sagar Chitre chose the digest pieces: RFC 8785, SHA-256 from NIST FIPS 180-4 over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. On 22 December 2026 Sagar Chitre published the concrete canonical form. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. That approval does not approve artefact A. The credential rules are approved. On 22 December 2026 Sagar Chitre chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F. That approval does not approve artefact A. Artefact F stays unapproved.

---

## 7. Approval

**Gate:** Requirements and decision baseline approval.
**Approver:** Enterprise architect, Sagar Chitre.
**Approval date:** 22 December 2026.
**Approved:** GK-ADR-001 through GK-ADR-044. GK-ADR-035 was approved by Sagar Chitre on 22 December 2026. The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is the adopted draft roles. That approval does not approve artefact O or artefact F. GK-ADR-038 was approved by Sagar Chitre on 22 December 2026. The published lists cover every named coverage. The HMAC key stays unnamed. That approval does not approve artefact D or artefact F. GK-ADR-032 was approved by Sagar Chitre on 22 December 2026. GK-ADR-036 was approved by Sagar Chitre on 22 December 2026, including the threshold principle and the starter privileged-action catalogue. GK-ADR-037 was approved by Sagar Chitre on 22 December 2026. GK-ADR-040 was approved by Sagar Chitre on 22 December 2026. GK-ADR-042 was approved by Sagar Chitre on 22 December 2026. The published list meets the lock. In scope on both MCP 2026-07-28 and legacy 2025-11-25: `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Out of scope and not enforced, as already published in artefact C. Those approvals do not approve artefacts B or G, or any other artefact. GK-ADR-037 does not design the bridge credential model, process supervision, or failure behaviour, and does not invent credentials. GK-ADR-040 does not design the exact offline revocation channel. GK-ADR-042 does not define the response when a protocol-valid out-of-scope method reaches the gateway, and does not name the 2025-11-25 unknown-method code. That response is recorded separately in approved GK-ADR-044. The gateway rejects a protocol-valid out-of-scope method and does not forward it. The error code stays unnamed until a citation names one. The exchange is not described as enforced.
**Still proposed:** none. GK-ADR-035 is approved by Sagar Chitre on 22 December 2026. Artefact F is not locked or approved by that approval. On 22 December 2026 Sagar Chitre chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. That approval does not approve any artefact. Version `0.1.0`. The bytes hashed are the RFC 8785 serialisation of that object, then protected with HMAC-SHA-256. Approving GK-ADR-038 does not approve any artefact. On 22 December 2026 Sagar Chitre approved the credential rules. On 22 December 2026 Sagar Chitre chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 Sagar Chitre named the stdio or bridge credential type Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. That approval does not approve artefact F. Artefact F stays unapproved.
**Still open with GK-ADR-038:** the HMAC key, key owner, and key store stay unnamed. They are not invented. The unnamed key does not block the lock. GK-ADR-038 is approved by Sagar Chitre on 22 December 2026. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. The evidence-record field list is the artefact D evidence-reference fields. Approving this decision does not approve artefact D or artefact F.
**Still open with GK-ADR-041:** none for the lock. GK-ADR-041 is approved by Sagar Chitre on 22 December 2026. MCP Bearer stays the HTTP hop, and proof-of-possession is not applicable to that named bearer credential type. RFC 8693 stays chosen for downstream exchange. The stdio or bridge credential type is Environment-retrieved stdio credential. This name is Sagar Chitre's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. Artefact F stays unapproved.
**Still open with GK-ADR-042:** the unnamed 2025-11-25 unknown-method code. It is not invented. The out-of-scope gateway response is recorded separately in approved GK-ADR-044. The error code for that rejection stays unnamed until a citation names one.
**Still open with GK-ADR-040:** the exact offline revocation channel. It is not invented.
**Still open with GK-ADR-032:** retention period, key ownership, residency, and the exact storage product.
**Open items carried into artefact A:** telemetry-only time limit unset. GK-ADR-036 starter catalogue is approved. Threshold principle decided: privileged production actions must use a controlled path.
**Next artefact:** A — requirements and capability catalogue. Artefact A has its own approval gate.
