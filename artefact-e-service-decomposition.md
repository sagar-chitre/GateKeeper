# Artefact E — Service Decomposition and Interface Catalogue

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
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-c-mcp-server-gateway.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-d-governance-integration-contract.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Status of inputs:** Artefacts B, C and D were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries. The consistency report cleared the start of this artefact. It did not approve B, C or D.
**This artefact does not produce artefacts F–Q, detailed control designs, a backlog, or implementation code.**

Identifiers in this artefact are stable: `GK-E-SVC`, `GK-E-DU`, `GK-E-IF`, `GK-E-NEG`.

---

## 1. Purpose and constraints

This artefact decomposes GateKeeper into logical governance services and maps those services to a small number of deployable units. It also catalogues the REST, MCP, event, webhook and bridge interfaces.

Binding constraints:

- Logical boundaries are not mandatory separately operated microservices. GK-ADR-026, GK-REQ-0049.
- Control plane, runtime enforcement and integration components stay independently deployable and scalable. GK-ADR-002, GK-REQ-0048.
- Both MCP roles and every other integration path use the shared governance engine and contract `0.1.0`. GK-ADR-001, GK-ADR-009.
- Runtime enforcement is claimed only when the execution path is controlled. GK-ADR-021.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. GK-ADR-010.
- No MCP method is invented. Proposed product tool names stay proposed. GK-ADR-031.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed.
- Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. The telemetry-only time limit and artefact C product tool names stay open.

Blueprint section 12 latency and availability figures are unvalidated planning targets. This artefact does not lock numeric timeouts from those figures. GK-REQ-0157, matrix G-08.

**Logical service count:** 22.
**Deployable unit count:** 4 proposed units. The custody boundary is approved under GK-ADR-032. This artefact is approved and does not approve a storage product. Approval of this artefact does not close its open queries.

---

## 2. Deployable units

| ID | Deployable unit | Plane | Contains | Independently deployable | Enforcement role |
| --- | --- | --- | --- | --- | --- |
| GK-E-DU-001 | Control-plane core | Control | Portal, identity administration, inventory, policy administration, risk configuration, manifest registry, HITL centre, compliance mapping, bundle publication, Governance MCP Server, REST API, control-plane events | Yes | None by itself. A starter deployment of this unit is not runtime-enforced. GK-ADR-029. |
| GK-E-DU-002 | Runtime gateway | Data | MCP Gateway, local evaluation of an activated bundle, evidence capture for gateway traffic | Yes | Gateway-enforced only for traffic that reaches it on a controlled path. |
| GK-E-DU-003 | Managed bridge | Data, client side | Bridge mediation of stdio, private, legacy or non-MCP traffic, and evidence capture for mediated traffic | Yes, where that traffic must be mediated | Enforces only traffic it mediates. If the bridge is absent or bypassed, the path is not gateway-enforced. Credential model stays to be designed. GK-ADR-037 approved. |
| GK-E-DU-004 | Evidence custody | Approved custody boundary | Integrity, retention, independent verification | Boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. GK-ADR-032. | Does not enforce tool calls. |

Logical services inside one unit remain separate boundaries. A deployment may split a unit further when scale, security or lifecycle independence justifies it. A split is not required. GK-ADR-026.

Language SDKs are optional client packages. They are not a GateKeeper deployable unit and are not required for governance eligibility. GK-ADR-033.

Bypass controls — downstream ACLs, egress restriction and workload identity — sit outside GateKeeper. They are interface dependencies, not a GateKeeper service. GK-ADR-008.

---

## 3. Common service rules

These rules apply to every logical service.

| Concern | Rule |
| --- | --- |
| Contract | Inputs and outputs that carry a governance decision use GIC `0.1.0`. An unsupported contract version is rejected. GK-D-NEG-004. |
| Decision values | `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, `INDETERMINATE`. `INDETERMINATE` is not `ALLOW`. |
| Authentication | The caller is authenticated before a privileged operation. Workload identity is used for service-to-service calls. One shared runtime account is not used for every agent. GK-ADR-013. |
| Authorisation | Tenant, role and scope are checked. Cross-tenant access is denied. GK-ADR-011. |
| Fail closed | A mandatory check that cannot complete does not allow the governed action. GK-ADR-023. |
| Idempotency | A mutating request carries an idempotency key where the interface defines one. A repeated key returns the original outcome and does not create a second approval or a second execution. |
| Timeouts | Every remote call has a timeout. A timeout on a mandatory check is not treated as allow. Numeric values remain unvalidated. |
| Retries | Retries are allowed only for idempotent reads and for idempotent writes that carry the same key. A downstream `tools/call` is not retried blindly after an unknown outcome. |
| Observability | Each request records correlation identifier, tenant, service, outcome and latency. Default records minimise prompts and payloads. GK-ADR-014. |
| Token handling | An inbound bearer token is not forwarded to a downstream resource server. GK-ADR-004. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. |

---

## 4. Logical services

Each service states boundary, owner, inputs, outputs, errors, authentication, authorisation, idempotency, timeouts, retries and observability.

Owner names are roles, not named people.

### GK-E-SVC-001 — Governance portal

- **Boundary:** Experience layer for inventory, policy, approvals, audit, incidents and reporting. It does not execute downstream tools. GK-B-CMP-001.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Platform operator.
- **Inputs:** Authenticated operator actions.
- **Outputs:** Views and commands to control-plane services.
- **Errors:** Unauthenticated access, forbidden tenant, validation failure.
- **Authentication:** Human operator identity.
- **Authorisation:** Role and tenant. An approver cannot approve outside granted authority.
- **Idempotency:** Mutations use an idempotency key.
- **Timeouts:** Operator requests time out without applying a partial privileged change.
- **Retries:** Safe to retry a read. A mutation retry uses the same key.
- **Observability:** Operator action, tenant, outcome. No enforcement claim.

### GK-E-SVC-002 — Governance MCP Server

- **Boundary:** Pull/query MCP server for revisions 2026-07-28 and 2025-11-25. A successful query is advisory. GK-B-CMP-002, artefact C.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Platform operator. MCP design authority reviews protocol behaviour.
- **Inputs:** MCP requests of the client’s revision. Product tools are invoked through `tools/call`. Proposed names, not locked: `register_agent`, `get_agent_governance_status`, `evaluate_policy`, `assess_action_risk`, `verify_tool_manifest`, `request_hitl_approval`, `check_approval_status`, `get_allowed_actions`, `report_security_incident`, `get_governance_evidence`.
- **Outputs:** Protocol-valid MCP results. A decision result carries GIC `0.1.0` fields. `enforcementClaim` is `none`.
- **Errors:** Unsupported protocol version, era mismatch, authentication failure, missing GIC context, unsupported contract version. Protocol errors follow artefact C. Product denials use the proposed `isError` mapping, which is not locked.
- **Authentication:** MCP client authentication for the revision and transport. HTTP token rules are not copied onto stdio.
- **Authorisation:** The caller may query only the tenant and assets it is allowed to see. A query does not authorise downstream execution.
- **Idempotency:** Read queries may be repeated. A mutation product tool uses the contract idempotency key.
- **Timeouts:** A timed-out query returns a protocol-valid failure or an `INDETERMINATE` decision. It does not return `ALLOW`.
- **Retries:** The client may retry a query. The server does not treat a retry as proof of later enforcement.
- **Observability:** Correlation identifier, protocol revision, product tool name, decision, mode `advisory`.

### GK-E-SVC-003 — MCP Gateway

- **Boundary:** Intercepts MCP traffic that reaches it. Confirmed scope is `tools/list` and `tools/call`. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. GK-B-CMP-003.
- **Deployable unit:** GK-E-DU-002.
- **Owner:** Platform operator. Security architect concurs on enforcement.
- **Inputs:** MCP traffic of either supported revision that is routed to the gateway.
- **Outputs:** Downstream call only after `ALLOW` or a valid bound approval. Correlated protocol response. Evidence handoff.
- **Errors:** Identity, audience, scope, manifest, policy, HITL, bypass, cancellation, streaming interruption, evidence failure. See section 7.
- **Authentication:** Independent validation of client, agent, human or delegated subject, and workload. The credential rules are approved, including audience validation when HTTP authorization is used. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- **Authorisation:** Downstream execution uses a separate credential. Inbound bearer token is not forwarded.
- **Idempotency:** A repeated governed call with the same idempotency key does not execute twice.
- **Timeouts:** A timeout before downstream execution does not allow. A timeout after downstream send is recorded as unknown, not as success.
- **Retries:** No blind retry of an unknown downstream `tools/call`.
- **Observability:** Correlation identifier, decision, mode, enforcement claim `controlled-path-only` only when the path is controlled.

### GK-E-SVC-004 — Identity and trust

- **Boundary:** Human, agent, client, server, tool, workload and downstream identity. Trust status and delegation. GK-REQ-0046.
- **Deployable unit:** GK-E-DU-001 for administration. Runtime validation also runs in GK-E-DU-002 and GK-E-DU-003.
- **Owner:** Security architect.
- **Inputs:** Identity assertions, tenant, delegation context.
- **Outputs:** Validated principal context for GIC `0.1.0`.
- **Errors:** Invalid issuer, audience, scope, expiry, or tenant. Result is not allow.
- **Authentication:** Enterprise identity provider. The provider product is not mandated.
- **Authorisation:** Least privilege. Cross-tenant identity mapping is denied.
- **Idempotency:** Identity reads are repeatable. Credential rotation is recorded once per rotation request.
- **Timeouts:** Identity-service timeout fails a mandatory identity check closed.
- **Retries:** Retry a read. Do not retry a failed authentication as if it succeeded.
- **Observability:** Identity class, tenant, validation outcome. Secrets are not logged.

### GK-E-SVC-005 — Inventory and mode register

- **Boundary:** Asset record, owner, governance mode, integration pattern, uncovered paths. Registration is not enforcement. GK-B-CMP-013.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Platform operator. Business owner owns purpose and production approval. GK-ADR-019.
- **Inputs:** Registration and mode updates.
- **Outputs:** Inventory record. Mode is one of advisory, SDK-integrated, gateway-enforced, observability-only.
- **Errors:** Attempt to label an uncontrolled path runtime-enforced is rejected.
- **Authentication:** Authenticated registrar or operator.
- **Authorisation:** Tenant-scoped write. Mode label changes that claim enforcement require the controlled-path evidence or a declared uncovered path.
- **Idempotency:** Re-registration with the same key updates once.
- **Timeouts:** A timed-out write is not reported as registered.
- **Retries:** Retry with the same key.
- **Observability:** Asset identifier, mode, pattern, uncovered paths.

### GK-E-SVC-006 — Policy administration

- **Boundary:** Authoring, approval, versioning, testing, publication, rollback and effective dates. It does not decide a live call. GK-ADR-002.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Platform operator. Policy approval authority is separate from the author.
- **Inputs:** Policy drafts and approval actions.
- **Outputs:** Versioned policy ready for bundle publication.
- **Errors:** Unapproved publication, invalid policy, tenant mismatch.
- **Authentication:** Authenticated policy author or approver.
- **Authorisation:** Maker-checker for publication. An author does not publish alone where maker-checker applies.
- **Idempotency:** Publication of the same version is idempotent.
- **Timeouts:** A timed-out publication does not activate a new version.
- **Retries:** Retry publication with the same version identifier.
- **Observability:** Policy version, approver, publication outcome.

### GK-E-SVC-007 — Policy decision

- **Boundary:** Deterministic decision for a GIC `0.1.0` request. One decision lineage. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. An LLM is not the final authority. GK-ADR-005.
- **Deployable unit:** Control-plane evaluation in GK-E-DU-001 for queries. Data-plane evaluation of the activated bundle in GK-E-DU-002 and GK-E-DU-003.
- **Owner:** Platform operator. Security architect concurs that the decision is deterministic.
- **Inputs:** GIC decision request.
- **Outputs:** GIC decision response with policy version, reason codes, obligations, expiry and correlation identifier.
- **Errors:** Missing context or unavailable policy yields `INDETERMINATE` or `DENY`, never `ALLOW`.
- **Authentication:** Called by an authenticated GateKeeper service, not directly as an anonymous public decision oracle.
- **Authorisation:** Tenant and policy version of the caller’s context.
- **Idempotency:** The same request and policy version return the same decision.
- **Timeouts:** Decision timeout is `INDETERMINATE`.
- **Retries:** A caller may retry the decision. The retry does not change an unavailable policy into allow.
- **Observability:** Correlation identifier, policy version, decision, reason codes.

### GK-E-SVC-008 — Risk

- **Boundary:** Contextual risk assessment. A score is not the only decision input. Mandatory rules override numeric scores. GK-A-CAP-009.
- **Deployable unit:** GK-E-DU-001 for configuration. Evaluation is invoked by the shared engine.
- **Owner:** Risk owner for application of the approved starter privileged-action catalogue. Platform operator for the service. Further action names are not invented. GK-ADR-036.
- **Inputs:** Action, data and asset context.
- **Outputs:** Risk assessment reference used by policy and HITL.
- **Errors:** Missing risk context does not by itself become `ALLOW`.
- **Authentication:** Service identity.
- **Authorisation:** Tenant-scoped assessment.
- **Idempotency:** Same inputs and risk version return the same assessment reference.
- **Timeouts:** Timeout is treated as incomplete context.
- **Retries:** Retry the assessment read.
- **Observability:** Assessment reference, not a raw prompt.

### GK-E-SVC-009 — Manifest intelligence

- **Boundary:** Registry, baseline, runtime comparison, reapproval and quarantine. A match is not proof of safety. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. GK-ADR-038, GK-ADR-007.
- **Deployable unit:** Registry in GK-E-DU-001. Runtime comparison in GK-E-DU-002 and GK-E-DU-003.
- **Owner:** MCP server or tool owner for the baseline. Security architect for quarantine.
- **Inputs:** Tool definition, approved manifest version.
- **Outputs:** Match, mismatch, or quarantine recommendation to the decision service.
- **Errors:** Mismatch blocks execution on a controlled path. Unavailable baseline fails closed.
- **Authentication:** Service identity. Registration uses the tool owner’s identity.
- **Authorisation:** Only an authorised owner publishes a baseline.
- **Idempotency:** Publishing the same manifest version is idempotent.
- **Timeouts:** Comparison timeout fails closed on a controlled path.
- **Retries:** Retry a registry read. Do not execute on a timed-out comparison.
- **Observability:** Server identifier, tool identifier, manifest version, comparison result.

### GK-E-SVC-010 — HITL orchestration

- **Boundary:** Transaction-bound approval, expiry, revocation, maker-checker, escalation and delegation. Product HITL is not MCP elicitation. GK-B-CMP-012, GK-ADR-006.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Human approver for the decision. Platform operator for the service.
- **Inputs:** Approval request bound to the GIC approval fields.
- **Outputs:** Approval record with status `pending`, `approved`, `denied`, `expired`, `invalidated` or `revoked`.
- **Errors:** Changed bound parameter invalidates the approval. Expired or reused approval does not authorise a new transaction. Null digest is not a binding.
- **Authentication:** Authenticated requester and authenticated approver.
- **Authorisation:** Approver authority is checked. Maker-checker is supported.
- **Idempotency:** The same approval request key does not create a second approval.
- **Timeouts:** Approval expiry and execution window are enforced. A wait timeout does not become allow.
- **Retries:** Status reads may be retried. A second approval of the same transaction is rejected.
- **Observability:** Approval identifier, transaction identifier, status. Advisory receipt of `REQUIRE_HITL` is not enforcement.

### GK-E-SVC-011 — Data governance

- **Boundary:** Classification, residency, minimisation, egress rules and sensitive-field restrictions. GK-A-CAP-014.
- **Deployable unit:** Configuration in GK-E-DU-001. Enforcement checks on controlled paths in GK-E-DU-002 and GK-E-DU-003.
- **Owner:** Security architect.
- **Inputs:** GIC data context.
- **Outputs:** Data obligations for the decision response.
- **Errors:** Missing required data context is `INDETERMINATE`, not `ALLOW`.
- **Authentication:** Service identity.
- **Authorisation:** Tenant data rules.
- **Idempotency:** Evaluation is repeatable for the same context.
- **Timeouts:** Timeout fails a mandatory data check closed.
- **Retries:** Retry evaluation.
- **Observability:** Classification and obligation identifiers. Payloads are minimised.

### GK-E-SVC-012 — Behaviour assurance

- **Boundary:** Minimum baseline detection: unapproved tool use, new server connection, manifest or permission change, approval or policy bypass, repeated violations. Advanced analytics may be optional. Detection is not the final privileged authority. GK-ADR-025.
- **Deployable unit:** GK-E-DU-001. Signals may be produced by gateway and bridge units.
- **Owner:** Platform operator.
- **Inputs:** Decision, execution and coverage events.
- **Outputs:** Assurance findings and incident signals.
- **Errors:** Missing telemetry is recorded as a coverage gap. It is not treated as proof of enforcement.
- **Authentication:** Service identity.
- **Authorisation:** Tenant-scoped findings.
- **Idempotency:** The same finding key is stored once.
- **Timeouts:** A delayed finding does not reverse a completed denial.
- **Retries:** Event handling retries with the finding key.
- **Observability:** Finding type, asset, correlation identifier.

### GK-E-SVC-013 — Evidence capture

- **Boundary:** Runtime observation of a governed call and handoff. Gateway-local logs are not the evidence store. GK-B-CMP-010.
- **Deployable unit:** GK-E-DU-002 and GK-E-DU-003. Query evidence may be captured in GK-E-DU-001.
- **Owner:** Platform operator.
- **Inputs:** Request, decision, approval and execution references.
- **Outputs:** Evidence handoff to custody. GIC evidence reference.
- **Errors:** Handoff failure is not successful governed execution. GK-A-AC-017.
- **Authentication:** Workload identity of the capture point.
- **Authorisation:** The capture point can append. It cannot rewrite custody history.
- **Idempotency:** The same evidence event identifier is handed off once.
- **Timeouts:** Handoff timeout is failure, not success.
- **Retries:** Retry handoff with the same event identifier until custody acknowledges or the outcome is recorded as failed.
- **Observability:** Event identifier, correlation identifier, handoff outcome. Evidence is handed off durably before the governed outcome is acknowledged. GK-ADR-032 approved.

### GK-E-SVC-014 — Evidence custody

- **Boundary:** Approved integrity, retention and independent verification boundary. GK-B-CMP-011. GK-ADR-032.
- **Deployable unit:** GK-E-DU-004. This artefact is approved. Approval of this artefact does not close its open queries. The exact storage product stays open.
- **Owner:** Platform operator. Compliance auditor has independent verification access.
- **Inputs:** Evidence events from capture points.
- **Outputs:** Integrity metadata, retrieval for authorised audit.
- **Errors:** Custody unavailable means the governed outcome is not reported successful where evidence is required.
- **Authentication:** Workload identity for ingest. Auditor identity for verification.
- **Authorisation:** Producing runtime cannot alter retained history. Cross-tenant retrieval is denied.
- **Idempotency:** Duplicate event identifier does not create a second retained event.
- **Timeouts:** Acknowledgement timeout is not treated as durable acceptance.
- **Retries:** Capture retries with the same identifier.
- **Observability:** Custody receipt, verification result. Boundary remains proposed.

### GK-E-SVC-015 — Compliance mapping

- **Boundary:** Maps controls and evidence to client frameworks. It does not decide legal applicability. GK-A-CAP-018.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Compliance auditor for review. Platform operator for the service.
- **Inputs:** Control identifiers and evidence references.
- **Outputs:** Mapping records.
- **Errors:** Missing evidence is shown as a gap, not as compliance.
- **Authentication:** Authenticated auditor or operator.
- **Authorisation:** Tenant-scoped read.
- **Idempotency:** Mapping updates use a version key.
- **Timeouts:** A timed-out mapping read returns an error, not an empty success.
- **Retries:** Retry reads.
- **Observability:** Mapping version and tenant.

### GK-E-SVC-016 — Policy bundle distributor

- **Boundary:** Publishes signed policy and manifest bundles. Data-plane units activate a bundle only after signature and version checks. GK-B-CMP-005, GK-ADR-018.
- **Deployable unit:** Publication in GK-E-DU-001. Activation in GK-E-DU-002 and GK-E-DU-003.
- **Owner:** Platform operator.
- **Inputs:** Approved policy version and manifest baseline.
- **Outputs:** Signed bundle and activation confirmation.
- **Errors:** Failed signature, version or expiry check does not activate the bundle and does not skip a mandatory check.
- **Authentication:** Workload identity between planes.
- **Authorisation:** Only the control plane publishes. A data-plane unit cannot publish policy.
- **Idempotency:** The same bundle version activates once.
- **Timeouts:** Propagation target below 60 seconds is an unvalidated planning target. Until activation is confirmed, the previous valid bundle may be used only while its own checks still pass.
- **Retries:** Retry distribution. Do not activate an unverified bundle.
- **Observability:** Bundle version, signature result, activation result.
- **Disconnected note:** Disconnected-mode degraded behaviour is approved. GK-ADR-040. An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. This artefact is approved. Approval of this artefact does not close its open queries.

### GK-E-SVC-017 — REST API

- **Boundary:** GIC `0.1.0` operations for systems that do not use MCP. SDK-integrated unless a controlled path also exists. GK-B-CMP-006.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Platform operator.
- **Inputs:** REST request whose body is a GIC decision request or a related control request.
- **Outputs:** GIC decision response or control response.
- **Errors:** Unsupported contract version, missing context, authentication failure. The application can skip the call. A skipped call is not intercepted.
- **Authentication:** Caller credential for the REST API. Any client language may call it.
- **Authorisation:** Tenant and scope. REST success does not authorise downstream execution by itself.
- **Idempotency:** Mutating REST calls require `idempotencyKey`.
- **Timeouts:** Timeout returns an error. It does not return `ALLOW`.
- **Retries:** Retry only with the same idempotency key.
- **Observability:** Correlation identifier, contract version, decision, mode `sdk-integrated`, `enforcementClaim` `none`.

### GK-E-SVC-018 — Language SDK

- **Boundary:** Optional convenience wrapper over REST or GIC `0.1.0`. Not a governance service that clients must adopt. GK-B-CMP-007.
- **Deployable unit:** Client-side package. Not a GateKeeper runtime unit.
- **Owner:** Platform operator for published packages. The client team owns whether to use one.
- **Inputs:** The same contract objects as REST.
- **Outputs:** The same decision response.
- **Errors:** Same as REST. The application can skip the SDK call.
- **Authentication:** The caller’s REST credential.
- **Authorisation:** Same as REST.
- **Idempotency:** The SDK passes through the idempotency key. It does not invent a second key on retry.
- **Timeouts:** Caller-configured timeout. Timeout is not allow.
- **Retries:** Retry only idempotent calls with the same key.
- **Observability:** Correlation identifier. SDK use is not runtime enforcement.

### GK-E-SVC-019 — Event and webhook publisher

- **Boundary:** Lifecycle, decision, approval, policy and incident notification. Observability-only. Not pre-execution prevention. GK-B-CMP-008, GK-ADR-043.
- **Deployable unit:** Publisher in GK-E-DU-001. Gateway and bridge may emit events to it.
- **Owner:** Platform operator.
- **Inputs:** Recorded governance events.
- **Outputs:** Event records and webhook deliveries.
- **Errors:** Delivery failure is retried and recorded. It does not change a prior decision into allow, and it does not claim prevention.
- **Authentication:** Publisher workload identity. Webhook receiver authentication is configured per subscriber.
- **Authorisation:** Tenant-scoped subscription.
- **Idempotency:** Event identifier is delivered with the payload so a receiver can ignore duplicates.
- **Timeouts:** Delivery timeout is a failed attempt.
- **Retries:** Retry delivery with the same event identifier. Retry count and interval are not locked here.
- **Observability:** Event identifier, delivery outcome, mode `observability-only`. Telemetry time limit unset.

### GK-E-SVC-020 — Managed bridge

- **Boundary:** Mediates stdio, private, legacy or non-MCP tool traffic. Only mediated traffic is in scope. The remote gateway does not see unmediated stdio. GK-B-CMP-009.
- **Deployable unit:** GK-E-DU-003.
- **Owner:** Platform operator. Client platform owner for host placement.
- **Inputs:** Tool traffic the bridge is configured to mediate. stdio uses the MCP revision of that local server. No new MCP method is added.
- **Outputs:** Mediated call after the shared-engine decision. Unmediated calls remain outside.
- **Errors:** Bridge absent, bridge bypassed, decision not allow, evidence failure. If the bridge is absent or bypassed, the path is not gateway-enforced. Credential and failure behaviour stay to be designed. GK-ADR-037 approved.
- **Authentication:** The stdio or bridge credential type is Environment-retrieved stdio credential. HTTP bearer rules are not assumed for stdio. The bridge credential model, process supervision, and failure behaviour stay undesigned. Credentials are not invented. GK-ADR-037, GK-ADR-041.
- **Authorisation:** Mediated call uses the decision and a downstream credential model that is not locked.
- **Idempotency:** Same as the gateway for a mediated call.
- **Timeouts:** Timeout before the mediated call does not allow.
- **Retries:** No blind retry of an unknown mediated call.
- **Observability:** Correlation identifier, mediated or uncovered, enforcement claim only for mediated controlled traffic.

### GK-E-SVC-021 — Enterprise adapters

- **Boundary:** Optional adapters to identity, SIEM, ITSM, secrets and GRC systems. GateKeeper does not replace those systems. Named products are examples, not mandates. GK-ADR-016.
- **Deployable unit:** GK-E-DU-001.
- **Owner:** Platform operator.
- **Inputs:** Adapter configuration and outbound notifications.
- **Outputs:** Adapter delivery status.
- **Errors:** Adapter failure is recorded. It does not fail open a mandatory governance check.
- **Authentication:** Least-privilege adapter credential.
- **Authorisation:** Tenant-scoped adapter use.
- **Idempotency:** Outbound notification uses an event identifier.
- **Timeouts:** Adapter timeout is recorded as delivery failure.
- **Retries:** Retry with the same event identifier.
- **Observability:** Adapter type, outcome. Secrets are not logged.

### GK-E-SVC-022 — Incident and suspension

- **Boundary:** Records incidents and suspends execution on controlled paths. An uncontrolled path cannot be stopped by this service and must be reported. GK-REQ-0109.
- **Deployable unit:** GK-E-DU-001 for the record. Enforcement of suspension on GK-E-DU-002 and GK-E-DU-003.
- **Owner:** Platform operator. Security architect concurs on suspension.
- **Inputs:** Incident report, including the proposed product tool `report_security_incident`, and suspension commands.
- **Outputs:** Incident record and suspension state.
- **Errors:** Suspension of an uncontrolled path is reported as not enforced.
- **Authentication:** Authenticated reporter or operator.
- **Authorisation:** Tenant-scoped suspension authority.
- **Idempotency:** The same incident key creates one record.
- **Timeouts:** Suspension publication timeout is not treated as suspended.
- **Retries:** Retry with the same key.
- **Observability:** Incident identifier, suspension state, enforcement limit.

---

## 5. Interface catalogue

Interface names other than official MCP methods are product names. They are proposed and not locked.

### 5.1 REST — GK-E-IF-001

| Proposed operation | Method shape | Contract | Enforcement claim |
| --- | --- | --- | --- |
| Decide | Request body is GIC decision request `0.1.0` | Decision response | `none`, mode `sdk-integrated` |
| Read approval | Approval identifier and correlation identifier | Approval binding | `none` |
| Submit approval decision | Approval binding fields | Approval status | `none` unless a controlled path later enforces it |
| Read inventory mode | Asset identifier | Mode, pattern, uncovered paths | Not an enforcement action |
| Read evidence reference | Correlation identifier | Evidence reference | Not prevention |

Exact URL paths are not locked by this artefact.

### 5.2 MCP product tools — GK-E-IF-002

Invoked through `tools/call`. Not MCP methods. Names stay proposed. Approval of artefact C does not close GK-C-OQ-001.

| Proposed name | Service | Mutation | Query enforcement claim |
| --- | --- | --- | --- |
| `register_agent` | Inventory | Yes | Advisory |
| `get_agent_governance_status` | Inventory | No | Advisory |
| `evaluate_policy` | Policy decision | No | Advisory |
| `assess_action_risk` | Risk | No | Advisory |
| `verify_tool_manifest` | Manifest intelligence | No | Advisory |
| `request_hitl_approval` | HITL | Yes | Advisory |
| `check_approval_status` | HITL | No | Advisory |
| `get_allowed_actions` | Policy decision | No | Advisory |
| `report_security_incident` | Incident and suspension | Yes | Advisory |
| `get_governance_evidence` | Evidence custody | No | Advisory |

Gateway interfaces remain the protocol methods `tools/list` and `tools/call` for the confirmed scope. Artefact C is the approved protocol design. Approval of artefact C does not close its open queries.

### 5.3 Events and webhooks — GK-E-IF-003

| Event class | Emitted when | Not claimed |
| --- | --- | --- |
| Lifecycle | Asset or mode change | Enforcement |
| Decision | GIC decision recorded | Prevention of a skipped call |
| Approval | Approval status change | Enforcement on an advisory path |
| Policy | Bundle publication or activation | Activation without signature check |
| Incident | Incident or suspension | Stopping an uncontrolled path |

Webhook delivery carries the event identifier, tenant and correlation identifier. A failed webhook does not rewrite the decision.

### 5.4 Bridge — GK-E-IF-004

| Interface | Behaviour |
| --- | --- |
| Mediated stdio | Bridge speaks the local server’s MCP revision over stdio. Cancellation follows `notifications/cancelled`. |
| Mediated private or non-MCP tool | Bridge maps the mediated call to GIC `0.1.0` and applies the decision. |
| Unmediated call | No bridge interface receives it. Coverage reports it uncovered. |

Credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-037 approved.

### 5.5 Shared engine — GK-E-IF-005

Every integration path submits GIC `0.1.0` context to the policy decision service and receives the common decision vocabulary. A path must not keep a private allow/deny policy. GK-ADR-001.

---

## 6. Plane separation

| Call | Allowed synchronous dependency | Not allowed |
| --- | --- | --- |
| Gateway decision | Activated signed bundle and local shared-engine evaluation | A second policy implementation, or a mandatory synchronous control-plane call for every already-authorised decision, except remote approval or a fresh revocation check defined by policy. GK-ADR-002. |
| Governance MCP query | Control-plane shared engine | Treating the query as execution enforcement |
| REST or SDK | Control-plane decision | Claiming interception |
| Event | Recorded outcome | Pre-execution prevention |
| Bridge | Shared engine for mediated traffic | Claiming unmediated traffic |

Control-plane unavailability does not turn a mandatory check into allow. GK-ADR-023.

---

## 7. Negative paths and failure cases

| ID | Failure | Service behaviour | Trace |
| --- | --- | --- | --- |
| GK-E-NEG-001 | Missing GIC context | `INDETERMINATE`. Not `ALLOW`. | GK-D-NEG-001, GK-ADR-023 |
| GK-E-NEG-002 | Mandatory check timeout or outage | Do not allow. | GK-ADR-023 |
| GK-E-NEG-003 | Unsupported contract version | Reject. Do not evaluate as `0.1.0`. | GK-D-NEG-004 |
| GK-E-NEG-004 | Unsupported MCP version or era mismatch | Use the protocol behaviour in artefact C. Do not invent a session feature. | GK-ADR-030 |
| GK-E-NEG-005 | Inbound bearer token would be forwarded | Reject the passthrough. | GK-ADR-004 |
| GK-E-NEG-006 | Approval parameter change | Invalidate the approval. | GK-ADR-006 |
| GK-E-NEG-007 | Manifest mismatch | Do not execute on a controlled path. Hash match is not safety. | GK-ADR-007 |
| GK-E-NEG-008 | Evidence handoff failure | Do not report successful governed execution. | GK-ADR-032 approved, GK-A-AC-017 |
| GK-E-NEG-009 | Direct bypass of gateway and bridge | Not gateway-enforced. Report uncovered or rely on external bypass controls. | GK-ADR-008 |
| GK-E-NEG-010 | Unmediated stdio | Not intercepted by the remote gateway. | GK-ADR-037 approved |
| GK-E-NEG-011 | REST, SDK, query or event labelled runtime-enforced | Reject the label. | GK-ADR-021 |
| GK-E-NEG-012 | Bundle signature failure | Do not activate. Fail closed. | GK-ADR-018 |
| GK-E-NEG-013 | Unknown downstream outcome | Do not report success. Do not blindly retry the tool call. | GK-REQ-0102 |
| GK-E-NEG-014 | Cross-tenant request | Deny. | GK-ADR-011 |
| GK-E-NEG-015 | Webhook or adapter failure | Record delivery failure. Do not change the decision to allow. | GK-ADR-043 |

---

## 8. Trace

| Element | GK-REQ | GK-ADR | Artefact A | Artefact B | Artefact C | Artefact D |
| --- | --- | --- | --- | --- | --- | --- |
| Logical services | GK-REQ-0046, GK-REQ-0176 | GK-ADR-026 | GK-A-CAP-001 to GK-A-CAP-022 | GK-B-CMP-001 to GK-B-CMP-015 | — | — |
| Compact deployment | GK-REQ-0048, GK-REQ-0049 | GK-ADR-026 | GK-A-CAP-005 | GK-B section 3 | — | — |
| Shared engine and GIC | GK-REQ-0022, GK-REQ-0060 | GK-ADR-001, GK-ADR-009 | GK-A-CAP-004 | GK-B-CMP-004 | GK-C section 3 | GK-D contract `0.1.0` |
| MCP roles | GK-REQ-0021, GK-REQ-0023 | GK-ADR-003 | GK-A-CAP-002, GK-A-CAP-003 | GK-B-CMP-002, GK-B-CMP-003 | GK-C-FLOW-001, GK-C-FLOW-004 | GK-D-PAT-001, GK-D-PAT-002 |
| REST, SDK, events, bridge | GK-REQ-0037 to GK-REQ-0039 | GK-ADR-012, GK-ADR-022 | GK-A-CAP-006 | GK-B-PATH-003 to GK-B-PATH-005 | GK-C-FLOW-006 | GK-D-PAT-003 to GK-D-PAT-005 |
| Fail closed | GK-REQ-0146 | GK-ADR-023 | GK-A-FR-017 | GK-B-FLOW-002 | GK-C-FLOW-012 | GK-D-NEG-002 |
| Non-passthrough | GK-REQ-0143 | GK-ADR-004 | GK-A-FR-018 | GK-B-FLOW-003 | GK-C-FLOW-013 | GK-D-PAT-002 |
| No client mandate | GK-REQ-0003 | GK-ADR-010, GK-ADR-033 | GK-A-FR-001 | GK-B-CMP-007 | — | GK-D section 1 |
| Decision status | GK-REQ-0169 | GK-ADR-035 is approved. Selected engine is OPA/Rego. The selected model is the adopted draft roles. GK-ADR-032, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041, and GK-ADR-042 are approved. Those approvals do not approve this artefact. Offline revocation channel undesigned. | GK-A-OQ items | GK-B section 12 | GK-C section 14 | GK-D section 11 |

---

## 9. Dependencies, open questions, risks, and approval gate

### 9.1 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B, C and D | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| Consistency report | Cleared the start of E. Did not approve B, C or D. |
| Contract `0.1.0` | Contract used by every path. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| GK-ADR-032 | Custody boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Decision service uses the selected engine. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-037 | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Manifest comparison required. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. |
| GK-ADR-040 | Approved. Disconnected bundle behaviour recorded. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Non-passthrough required. Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Gateway catalogue limited to confirmed `tools/list` and `tools/call`. Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| Telemetry time limit | Unset. |
| Artefact C product tool names | Proposed. |

### 9.2 Open questions

| ID | Question |
| --- | --- |
| GK-E-OQ-001 | Approve evidence custody as a separate deployable boundary. GK-ADR-032. Closed for the custody boundary. Approved on 22 December 2026 by the enterprise architect. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-E-OQ-002 | The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-E-OQ-003 | Design bridge credentials, process supervision, and failure behaviour. Do not invent credentials. GK-ADR-037 is approved and does not design those items. |
| GK-E-OQ-004 | Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. Name the HMAC key. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-E-OQ-005 | Approve disconnected behaviour. Closed for degraded behaviour. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |
| GK-E-OQ-006 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. |
| GK-E-OQ-007 | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-E-OQ-008 | Define the privileged-action catalogue. Closed. GK-ADR-036 starter catalogue approved on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-E-OQ-009 | Define the telemetry-only time limit. GK-ADR-043. |
| GK-E-OQ-010 | Approve artefact C product tool names and REST path names. |
| GK-E-OQ-011 | Validate timeout, retry and availability numbers after workload modelling. |

### 9.3 Risks

| Risk | Response in this artefact |
| --- | --- |
| One microservice per logical service | Section 2 packages 22 logical services into 4 units. This artefact is approved. Approval of this artefact does not close its open queries. |
| Control and data planes collapsed | Section 6. |
| Query, REST, SDK or event treated as enforcement | Interface catalogue and GK-E-NEG-011. |
| Product tool names treated as MCP methods | Section 5.2. |
| Treating approval of artefact D as closing open contract queries | Status line and open queries. |
| Numeric NFR targets treated as validated timeouts | Section 1 and GK-E-OQ-011. |
| Client technology mandate | SDKs optional. REST is language-neutral. |

### 9.4 Approval gate

**Gate:** Artefact E approval.
**Approver:** Enterprise architect. Security architect concurrence on enforcement services, fail-closed behaviour and non-passthrough.
**Exit criteria:**

1. Every logical governance service states boundary, owner, inputs, outputs, errors, authentication, authorisation, idempotency, timeouts, retries and observability.
2. Logical boundaries and deployable units are both shown. Logical services are not mandatory separate microservices.
3. Control plane and data plane remain separate.
4. REST, proposed MCP product tools, events, webhooks and bridge interfaces are catalogued.
5. No MCP method is invented. Runtime enforcement is claimed only for a controlled path.
6. Negative paths in section 7 are present.
7. GK-ADR-032 is approved and does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-040 is approved and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. That approval does not approve this artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
8. The starter privileged-action catalogue is approved. The telemetry-only time limit and artefact C product tool names remain open.
9. Artefacts B, C and D are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** F. Not produced in this task.

---

## 10. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. Custody boundary locked. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Bridge credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. Gateway catalogue does not expand confirmed method scope. |
| Telemetry-only time limit | Unset. |
| Artefact C product tool names | Still proposed. |
| REST path names | Proposed. Not locked. |
| Artefacts B, C and D | Approved. Approval does not close their open queries. |
| Contract `0.1.0` | Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
