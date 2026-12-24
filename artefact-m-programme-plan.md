# Artefact M — 18-Month Programme Plan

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
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-e-service-decomposition.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-f-control-designs.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-g-data-evidence-model.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-h-threat-model.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-i-deployment-patterns.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-j-nfr-slo-operations.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-k-integration-certification.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-l-test-strategy.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/uploads/GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx`

**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts N–Q or implementation code.**

Identifiers in this artefact are stable: `GK-M-WS`, `GK-M-PH`, `GK-M-GATE`, `GK-M-MS`, `GK-M-DEP`, `GK-M-OQ`.

---

## 1. Purpose and constraints

This is the production-grade 18-month programme plan. It covers workstreams, dependencies, staffing, milestones, release gates, and production acceptance. GK-REQ-0185, GK-REQ-0170, GK-ADR-017.

This is not an MVP or proof-of-concept plan. Each release uses production engineering standards and a defined exit gate.

Binding constraints:

- Blueprint section 15 and section 29 gates both apply. Section 29 does not retire section 15. GK-ADR-028, GK-REQ-0171, GK-REQ-0194.
- The reconciled gate model keeps every proof required by either section.
- The 18-month duration is the planning baseline. Phase months in section 15 are indicative. GK-REQ-0170, assumption A-03.
- Staffing figures in section 15.2 are indicative planning assumptions. They are not validated capacity. GK-REQ-0200.
- Budget is not stated in the sources. It is not invented.
- Calendar dates are not stated. They are not invented.
- Release gates require honest enforcement labels, fail-closed behaviour, evidence integrity, and protocol conformance for MCP 2026-07-28 and dual-era 2025-11-25.
- A release gate does not depend on an invented privileged-action catalogue, telemetry time limit, or capacity number. The starter privileged-action catalogue is approved. Further action names are not invented. Remaining open items stay open and block only the acceptance criteria that need them.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Final bridge credential certification still waits for the undesigned credential model. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory.
- Artefacts A–Q remain mandatory. Section 30 deliverables are additions, not substitutes. GK-REQ-0189.
- Compact packaging still applies. Production-grade control does not require a large mandatory service estate. GK-ADR-026.

**Workstream count:** 7.
**Section 15 phase count:** 6.
**Section 29 gate count:** 7.
**Reconciled gate count:** 10.

Current programme position: the requirements baseline is approved. Artefacts A through L are approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries. No section 15 exit gate and no section 29 gate has been passed.

---

## 2. Workstreams

Workstreams run in parallel. GK-REQ-0199.

| ID | Workstream | Scope from blueprint section 15.1 | Primary inputs |
| --- | --- | --- | --- |
| GK-M-WS-001 | MCP and connectivity | Governance MCP Server, gateway, protocol adapters, bridges, and SDK integration | Artefacts C, D, and K |
| GK-M-WS-002 | Governance intelligence | Identity, policy, risk, manifest, HITL, and compliance services | Artefacts E and F |
| GK-M-WS-003 | Security engineering | Threat defence, secrets, supply chain, access, hardening, and adversarial testing | Artefact H |
| GK-M-WS-004 | Evidence and assurance | Audit, cryptographic integrity, behaviour analytics, drift, and incident response | Artefacts F and G |
| GK-M-WS-005 | Portal and experience | Inventory, dashboards, approvals, policy administration, and reporting | Artefacts A and B |
| GK-M-WS-006 | Integration and operations | Enterprise adapters, DevSecOps, SRE, deployment, disaster recovery, and support | Artefacts I, J, and K |
| GK-M-WS-007 | Independent QE and certification | Cross-platform conformance, policy, security, resilience, and governance-effectiveness testing | Artefact L. Independent of the teams that build the controls. GK-REQ-0201. |

---

## 3. Indicative phases and milestones

Section 15 states indicative timing. The month ranges below are those indicative ranges. They are not committed calendar dates. No programme start date is stated, so no calendar milestone date is set.

| ID | Phase | Indicative timing | Scope | Section 15 exit gate |
| --- | --- | --- | --- | --- |
| GK-M-PH-001 | Architecture and foundations | Months 1–2, indicative | Requirements, threat model, reference architecture, GIC, data model, tenancy, identity, and security design | Architecture and security design approval |
| GK-M-PH-002 | Core governance platform | Months 3–5, indicative | Identity, inventory, policy administration and decision, risk, manifest registry, HITL, Governance MCP Server, and portal foundation | Integrated core services |
| GK-M-PH-003 | Gateway and runtime enforcement | Months 6–9, indicative | Protocol-aware gateway, downstream connections, manifest pinning, authorisation, policy enforcement, HITL interception, execution controls, and telemetry | Both MCP modes integrated |
| GK-M-PH-004 | Evidence and assurance | Months 10–12, indicative | Immutable evidence, drift analytics, incident management, supply-chain controls, compliance mapping, and adversarial testing | Security and assurance certification |
| GK-M-PH-005 | Enterprise integration and readiness | Months 13–15, indicative | Identity provider, SIEM, ITSM, secrets, connectors, disaster recovery, load testing, penetration testing, runbooks, and operational model | Production readiness approval |
| GK-M-PH-006 | Production rollout and scale | Months 16–18, indicative | Production deployment, gateway locations, agent and server onboarding, monitoring, operational handover, and adoption | Enterprise acceptance |

| ID | Milestone | Indicative placement | Proof required |
| --- | --- | --- | --- |
| GK-M-MS-001 | Requirements baseline approved | Completed 22 December 2026 | Approval record. This milestone does not approve artefacts A–L. |
| GK-M-MS-002 | Architecture and security design approval | End of indicative months 1–2 | GK-M-GATE-001 and GK-M-GATE-002 |
| GK-M-MS-003 | Integrated core services | End of indicative months 3–5 | GK-M-GATE-003 |
| GK-M-MS-004 | Both MCP modes integrated, with enforcement readiness | End of indicative months 6–9 | GK-M-GATE-004 and GK-M-GATE-005 |
| GK-M-MS-005 | Security and assurance certification | End of indicative months 10–12 | GK-M-GATE-006 |
| GK-M-MS-006 | Production readiness approval | End of indicative months 13–15 | GK-M-GATE-007 and GK-M-GATE-008 |
| GK-M-MS-007 | Enterprise acceptance | End of indicative months 16–18 | GK-M-GATE-009 and GK-M-GATE-010 |

Section 29 does not assign months. Its gates are placed beside the section 15 exit whose proof they complete. That placement does not drop a section 29 proof and does not create a new date.

---

## 4. Reconciled gate model

One gate model. A later gate does not waive an earlier proof. Each gate lists the source proof it retains.

Common release conditions, required at every release gate from GK-M-GATE-003 onward:

- Honest enforcement labels. Runtime-enforced is claimed only for a controlled path. Query, SDK, and telemetry paths are not runtime prevention. GK-ADR-021, GK-ADR-029.
- Fail-closed behaviour for mandatory checks. `INDETERMINATE` does not become `ALLOW`. GK-ADR-023.
- Evidence integrity for production governed paths. GK-ADR-024.
- Protocol conformance for MCP 2026-07-28 and dual-era 2025-11-25, once an MCP release is in scope. GK-ADR-030.

These common conditions do not depend on the telemetry time limit or a capacity number. Audit retention uses the 7-year default or the configured period. Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved.

### GK-M-GATE-001 — Architecture and security design approval

- **Retained from:** Section 15 phase 1 exit.
- **Required proof:** Requirements, threat model, reference architecture, GIC, data model, tenancy, identity, and security design are approved.
- **Current state:** Requirements baseline approved. Artefacts A, B, D, F, G, and H are approved. Approval of those artefacts does not close their open queries. This gate has not passed.
- **Open items that do not by themselves waive the gate:** Proposed decisions that those designs left open remain open. Those design artefacts were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries. This gate has not passed.

### GK-M-GATE-002 — Architecture baseline

- **Retained from:** Section 29 architecture baseline.
- **Required proof:** Approved GIC, component boundaries, hosting patterns, deployment profiles, and threat model.
- **Trace:** Artefacts B, D, H, and I. Hosting patterns and deployment profiles are in artefact I.
- **Current state:** Not passed. The GIC, architecture, threat model, and deployment patterns are approved. Approval of those artefacts does not close their open queries.

### GK-M-GATE-003 — Integrated core services

- **Retained from:** Section 15 phase 2 exit.
- **Required proof:** Identity, inventory, policy administration and decision, risk, manifest registry, HITL, Governance MCP Server, and portal foundation operate as integrated core services.
- **Release conditions:** Honest labels for advisory query. Fail-closed checks. Protocol conformance for the Governance MCP Server on both supported revisions.
- **Current state:** Not passed. Service designs are approved. Approval of artefact E does not close its open queries. No implementation is in this programme record.

### GK-M-GATE-004 — Integration readiness

- **Retained from:** Section 29 integration readiness.
- **Required proof:** Working interoperability tests across different languages and clients, frameworks, MCP servers, and non-MCP adapters.
- **Release conditions:** Absence of a GateKeeper SDK does not block governance. Interoperability claims cite the SDK revision actually tested. GK-ADR-033, GK-REQ-0165.
- **Current state:** Not passed. Artefact L defines the tests. They have not been run. Java Tier 1 is not claimed.

### GK-M-GATE-005 — Runtime enforcement readiness

- **Retained from:** Section 15 phase 3 exit, “both MCP modes integrated”, and section 29 runtime enforcement readiness.
- **Required proof:** Governance MCP query mode and gateway-routed mode are integrated. Gateway routing and bypass controls are demonstrated. Enforcement coverage is measurable. Both MCP modes means the advisory Governance MCP Server path and the gateway-enforced path, each with its honest label. GK-ADR-003, GK-ADR-021.
- **Release conditions:** Fail-closed enforcement. Protocol conformance for both revisions on the gateway. Bypass controls or declared uncovered paths. A bridge enforces only mediated traffic. An unmediated call is denied or reported uncovered.
- **Does not require:** Further invented action names. Prevention on a path that is already controlled can be proven. The duty to force an approved privileged class onto a controlled path can be tested against the starter catalogue. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. GK-ADR-036, GK-A-AC-028.
- **Current state:** Not passed.

### GK-M-GATE-006 — Security and assurance certification

- **Retained from:** Section 15 phase 4 exit.
- **Required proof:** Immutable evidence, drift analytics, incident management, supply-chain controls, compliance mapping, and adversarial testing support security and assurance certification.
- **Release conditions:** Evidence integrity. Minimum behaviour assurance remains present. GK-ADR-025. Hash match is not safety certification. GK-ADR-007.
- **Does not require:** A retention period. Evidence integrity can be certified as a control. Audit retention-duration acceptance uses the 7-year default or the configured period. GK-G-OPEN-001.
- **Current state:** Not passed.

### GK-M-GATE-007 — Governance readiness

- **Retained from:** Section 29 governance readiness.
- **Required proof:** Policy catalogue, configurable packs, identity, risk, manifest, HITL, and evidence are validated.
- **Release conditions:** Transaction-bound HITL. Changed parameters invalidate approval. Fail closed.
- **Dependency note:** On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The digest rules are approved. Chosen pieces are recorded. The concrete canonical form is published. The HMAC key stays unnamed. Governance readiness can use the published form and cannot invent a key. GK-L section 4.
- **Current state:** Not passed.

### GK-M-GATE-008 — Operational readiness

- **Retained from:** Section 15 phase 5 exit, “production readiness approval”, and section 29 operational readiness.
- **Required proof:** Identity-provider, SIEM, ITSM, secrets, and connector integration. Disaster recovery, load testing, penetration testing, runbooks, and the operational model. Upgrade and rollback, backup and restore, monitoring, support ownership, incident response, and disaster recovery are tested.
- **Release conditions:** Recovery does not fail open. Acknowledged evidence is not reported lost. Protocol conformance remains required.
- **Does not require:** An invented capacity number. Load tests compare with unvalidated planning targets only after workload inputs exist. Until then, the capacity portion of load testing stays blocked, and operational readiness cannot claim a proven capacity result. GK-J, GK-L-AREA-005.
- **Does not require:** The telemetry time limit. Telemetry remains labelled monitoring. Duration acceptance stays blocked. GK-A-AC-009.
- **Current state:** Not passed.

### GK-M-GATE-009 — Commercial adoption readiness

- **Retained from:** Section 29 commercial adoption readiness.
- **Required proof:** Small-footprint deployment, clear hosting choices, configuration experience, and transparent packaging are validated.
- **Release conditions:** Starter deployment is not labelled runtime-enforced. SaaS default and supported alternatives remain available. No client technology is mandated. GK-ADR-029, GK-ADR-039.
- **Does not require:** Invented sizing numbers. Section 30 allows quantification only after workload assumptions are stated.
- **Current state:** Not passed. Packaging and commercial artefacts are not produced in this task.

### GK-M-GATE-010 — Production acceptance

- **Retained from:** Section 15 phase 6 exit, “enterprise acceptance”, and section 29 production acceptance.
- **Required proof:** Production deployment, gateway locations, agent and server onboarding, monitoring, operational handover, and adoption. Security certification, performance, resilience, audit integrity, documentation, and operational sign-off. Enterprise acceptance includes those section 15 rollout proofs and the section 29 production-acceptance proofs.
- **Release conditions:** Honest enforcement labels, fail-closed behaviour, evidence integrity, and protocol conformance for both supported MCP revisions.
- **Does not require:** Invented threshold, telemetry duration, or capacity number. Performance acceptance that needs a capacity number stays blocked on that input. Unvalidated planning targets are not treated as proven results. GK-J.
- **Current state:** Not passed.

### 4.1 Proof coverage

| Source proof | Reconciled gate |
| --- | --- |
| Section 15 phase 1 exit, including requirements, threat model, reference architecture, GIC, data model, tenancy, identity, and security design | GK-M-GATE-001 |
| Section 29 architecture baseline: approved GIC, component boundaries, hosting patterns, deployment profiles, threat model | GK-M-GATE-002 |
| Section 15 phase 2 exit: integrated core services | GK-M-GATE-003 |
| Section 29 integration readiness | GK-M-GATE-004 |
| Section 15 phase 3 exit: both MCP modes integrated | GK-M-GATE-005 |
| Section 29 runtime enforcement readiness: gateway routing, bypass controls, measurable coverage | GK-M-GATE-005 |
| Section 15 phase 4 exit: security and assurance certification, including immutable evidence, drift, incidents, supply chain, compliance mapping, adversarial testing | GK-M-GATE-006 |
| Section 29 governance readiness | GK-M-GATE-007 |
| Section 15 phase 5 exit: production readiness approval, including IdP, SIEM, ITSM, secrets, connectors, DR, load testing, penetration testing, runbooks, operational model | GK-M-GATE-008 |
| Section 29 operational readiness: upgrade and rollback, backup and restore, monitoring, support ownership, incident response, DR | GK-M-GATE-008 |
| Section 29 commercial adoption readiness | GK-M-GATE-009 |
| Section 15 phase 6 exit: enterprise acceptance | GK-M-GATE-010 |
| Section 29 production acceptance: security certification, performance, resilience, audit integrity, documentation, operational sign-off | GK-M-GATE-010 |

No section 15 exit and no section 29 proof is omitted.

---

## 5. Dependencies

| ID | Dependency | Needed before | Status |
| --- | --- | --- | --- |
| GK-M-DEP-001 | Requirements baseline | Design approval | Approved 22 December 2026 |
| GK-M-DEP-002 | Approved GIC and architecture | Core build and architecture baseline | Artefacts D and B are approved. Approval of those artefacts does not close their open queries. GK-M-GATE-001 and GK-M-GATE-002 have not passed. |
| GK-M-DEP-003 | Protocol conformance for both MCP revisions | Integration readiness and runtime enforcement readiness | Tests defined in artefact L. Not run. |
| GK-M-DEP-004 | Bypass-control evidence or declared uncovered paths | Runtime enforcement readiness | Required. GK-ADR-008. |
| GK-M-DEP-005 | Workload inputs | Capacity claims, load-test completion, and sizing | Missing. GK-J-CAP-001 to GK-J-CAP-009. |
| GK-M-DEP-006 | GK-ADR-038 | Final digest tests and final HITL or manifest binding proof | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. HMAC key unnamed. |
| GK-M-DEP-007 | GK-ADR-032 | Final evidence acknowledgement proof | Approved. Evidence integrity itself remains required. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-M-DEP-008 | GK-ADR-037 | Final bridge credential certification | Approved. Credential model stays to be designed. Unmediated-call test still required. |
| GK-M-DEP-009 | GK-ADR-040 | Disconnected operational proof | Approved. Disconnected-mode degraded behaviour locked. Offline revocation channel undesigned. Fail-closed constraint still applies. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-M-DEP-010 | GK-ADR-041 | Final downstream credential proof | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. Non-passthrough still required. |
| GK-M-DEP-011 | GK-ADR-042 | Any enforcement claim beyond `tools/list` and `tools/call` | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-M-DEP-012 | GK-ADR-035 | Naming the policy engine in build acceptance | OPA/Rego is selected. GK-ADR-035 is approved because the policy ownership, testing, and approval model is selected: the platform operator authors, tests, and publishes after the risk owner approves. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-M-DEP-013 | Privileged-action catalogue | Criteria that require a privileged class to use a controlled path | Closed. Starter catalogue approved. GK-ADR-036. Further action names not invented. |
| GK-M-DEP-014 | Telemetry time limit | Only the duration acceptance criterion | Unset. GK-ADR-043. |
| GK-M-DEP-015 | Audit retention period | Retention-duration acceptance | Default 7 years, configurable, then archive. |
| GK-M-DEP-016 | Artefacts N, O, P, and Q | Backlog, operating model, production operations, and business case | Not produced in this task. |
| GK-M-DEP-017 | Section 30 additional deliverables | Commercial adoption and operational handover | Required additions. Not substitutes for A–Q. Not produced in this task. |

Section 30 additions that the programme still owes:

1. Hosting reference architectures for SaaS, client cloud, on-premises, and hybrid.
2. Network and sequence diagrams for each integration pattern.
3. Client onboarding guide.
4. Governance catalogue and policy-pack model.
5. SaaS and self-hosted maintenance and update operating model.
6. Small-footprint deployment profiles with a resource-sizing methodology.
7. Provider and client RACI.
8. Product editions and commercial packaging.
9. Operational runbooks for upgrade, rollback, key rotation, outage, incident, and disaster recovery.

Artefacts I and J cover part of hosting and runbook content. They are approved. Approval of those artefacts does not close their open queries, and they do not complete the section 30 set.

### Section 30 traces

**Status:** Review completed by the enterprise architect on 22 December 2026. This note does not claim that any programme gate has passed. Design items that are complete are implementation ready. Items that still need an unset value stay implementation-blocked.

| Section 30 item | Location | Still open |
| --- | --- | --- |
| Hosting reference architectures | `design-hosting-reference-and-network-views.md`, `GK-HRA-001` to `GK-HRA-004`. Description is implementation ready. | Regions, key ownership |
| Network and sequence diagrams | Sequence views remain in artefact B. Network views `GK-NET-001` to `GK-NET-005` are in the hosting design. | Bridge credentials |
| Client onboarding guide | `design-onboarding.md`. Guide design is implementation ready. | Client-specific values, telemetry time limit |
| Governance catalogue and policy-pack model | `design-governance-catalogue.md`. Catalogue and pack lifecycle are implementation ready. | Numeric thresholds |
| SaaS and self-hosted maintenance | Artefact P | Support window, key ownership, SBOM |
| Small-footprint profiles and sizing methodology | Profiles in artefact I. Methodology in the hosting design. | Workload inputs. No sizing number. |
| Provider and client RACI | Artefact O section 4 | Unchanged |
| Product editions and commercial packaging | Artefact Q | No price |
| Runbooks | Artefact J and artefact P | Retention, key ownership, backup frequency, RPO data-class scope |

Portal foundation in `GK-M-WS-005` now traces to `design-portal-and-dashboard.md` and to backlog stories `GK-N-STY-053` to `GK-N-STY-056`. Those portal stories are implementation ready. `GK-M-GATE-003` has not passed.

---

## 6. Staffing

Section 15.2 figures are indicative. They are an initial planning assumption. They must be refined after sizing, hosting, and integration discovery. The 33 FTE total is not a validated capacity requirement. GK-REQ-0200.

| Role group | Indicative FTE |
| --- | --- |
| Lead solution architect | 1 |
| Enterprise and platform architects | 2 |
| Product owner and business analysts | 2 |
| MCP and gateway engineers | 5 |
| Backend and governance engineers | 5 |
| Security and identity engineers | 3 |
| AI risk and behaviour assurance engineers | 3 |
| Frontend engineers | 3 |
| Data, event, and evidence engineers | 3 |
| DevSecOps and SRE engineers | 3 |
| Quality engineering and automation | 3 |
| Indicative core team total | 33 |

Shared roles, with no FTE stated: privacy, legal, regulatory, penetration testing, and internal audit. The missing input is the shared-role capacity. It is not invented.

Budget is not stated. Missing input: programme budget. Not invented.

Independent QE remains independent of the build workstreams even though its indicative headcount sits inside the 33 FTE figure. GK-REQ-0201.

---

## 7. Missing inputs

| Input | Status |
| --- | --- |
| Programme start date and calendar milestone dates | Not stated. Not invented. Month ranges remain indicative. |
| Budget | Not stated. Not invented. |
| Refined staffing after discovery | Not yet available. Indicative figures retained. |
| Shared-role FTE | Not stated. |
| Workload throughput, concurrency, retention, and availability inputs | Missing. Capacity and sizing stay unquantified. |
| Privileged-action catalogue | Principle decided. Catalogue still open. |
| Telemetry-only time limit | Unset. |
| Audit retention | Default 7 years, configurable, then archive. Other periods stay open where the records are not audit files. |
| Residency regions and key ownership | Open. |
| Validated NFR results | Not produced. Planning targets remain unvalidated. |

Correction, review completed by the enterprise architect on 22 December 2026: the privileged-action catalogue row above is stale against the later approved statement. `GK-ADR-036` approved the starter privileged-action catalogue. Further action names are not invented. The approved row is left in place and is not treated as reopening that decision.

---

## 8. Trace

| Topic | GK-REQ | GK-ADR | Earlier artefacts |
| --- | --- | --- | --- |
| Artefact M scope | GK-REQ-0185 | GK-ADR-017 | — |
| Both gate sets | GK-REQ-0171, GK-REQ-0194 | GK-ADR-028 | Matrix C-09 |
| Workstreams | GK-REQ-0199 | — | — |
| Indicative staffing | GK-REQ-0200 | — | — |
| Independent QE | GK-REQ-0201 | — | GK-L section 5 |
| Honest labels | GK-REQ-0026 | GK-ADR-021, GK-ADR-029 | GK-A-AC-003 to GK-A-AC-007, GK-K-CERT-003 |
| Fail closed | GK-REQ-0098 | GK-ADR-023 | GK-L-NEG-001 |
| Evidence integrity | GK-REQ-0124 | GK-ADR-024 | GK-L-AREA-007 |
| Protocol conformance | GK-REQ-0162 | GK-ADR-030 | GK-L-AREA-001 |
| Section 30 additions | GK-REQ-0189 | — | Q-12 |
| No invented sizing | GK-REQ-0198 | — | GK-J section 5, GK-L-AREA-005 |
| Threshold and telemetry blocks | GK-REQ-0169 | GK-ADR-036 approved; GK-ADR-043 time limit unset | GK-A-AC-009 remains blocked. GK-A-AC-010 and GK-A-AC-028 can use the starter catalogue. |

---

## 9. Open questions, risks, and approval gate

### 9.1 Open questions

| ID | Question |
| --- | --- |
| GK-M-OQ-001 | Approve this reconciled gate model. Until then, both source gate sets remain in force and this reconciled model is not the approved model. |
| GK-M-OQ-002 | Set the programme start date if calendar milestones are required. |
| GK-M-OQ-003 | Refine staffing after sizing, hosting, and integration discovery. |
| GK-M-OQ-004 | Provide the programme budget, if a budget is required for approval. |
| GK-M-OQ-005 | Provide workload inputs before capacity, load completion, or sizing claims. |
| GK-M-OQ-006 | Closed. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The gateway method-scope rules are approved. Artefact C has published the in-scope and out-of-scope operation list. The published list is approved by the enterprise architect on 22 December 2026. GK-ADR-032 is approved. GK-ADR-037 is approved. GK-ADR-040 is approved. Bridge credential model, process supervision, and failure behaviour stay to be designed. The exact offline revocation channel stays undesigned. |
| GK-M-OQ-007 | Define the telemetry time limit before the criteria that need it can pass. Audit retention uses the 7-year default or the configured period. The starter privileged-action catalogue is closed under GK-ADR-036. |
| GK-M-OQ-008 | Produce artefacts N through Q and the section 30 additions. |
| GK-M-OQ-009 | Approve artefacts A through L before the architecture and security design gate can pass. Those artefacts were approved by the enterprise architect on 22 December 2026. This query remains open. Approval of those artefacts does not close this query. |

### 9.2 Risks

| Risk | Why it remains |
| --- | --- |
| Section 29 treated as a replacement for section 15 | Both sets remain required. The reconciled model keeps both. |
| Indicative months treated as committed dates | No start date is stated. |
| Indicative 33 FTE treated as validated capacity | Staffing must be refined after discovery. |
| Release gate blocked on an open time limit or capacity number | Those items block only the criteria that need them. The starter catalogue is approved. |
| Production acceptance claimed from approved designs before later proofs exist | No gate in this plan has passed. |
| Enforcement readiness claimed without bypass proof | Coverage must be measurable, and uncovered paths must be declared. |
| Capacity or sizing stated without workload inputs | Quantification waits for those inputs. |

### 9.3 Approval gate

**Gate:** Artefact M approval.
**Approver:** Delivery director, with enterprise architect concurrence.
**Exit criteria:**

1. Workstreams, dependencies, staffing, milestones, release gates, and production acceptance are present.
2. The programme is planned as production-grade over 18 months, not as an MVP or proof of concept.
3. Section 15 and section 29 proofs both appear in one gate model.
4. Indicative staffing, timing, and milestone figures are marked indicative.
5. Missing headcount detail, budget, dates, and workload inputs are recorded and not invented.
6. Release gates require honest enforcement labels, fail-closed behaviour, evidence integrity, and protocol conformance for both supported MCP revisions.
7. No release gate depends on an invented privileged-action catalogue, telemetry time limit, or capacity number. The starter privileged-action catalogue is approved. Further action names are not invented.
8. GK-ADR-032 is approved and does not approve this artefact. Remaining proposed decisions remain unlocked. No client technology is mandated.
9. Earlier artefacts are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** N. Not produced in this task.

---

## 10. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Reconciled gate model | Not approved. GK-M-OQ-001 remains open. |
| Telemetry-only time limit | Unset. |
| Audit retention | Default 7 years, configurable, then archive. Other periods stay open where the records are not audit files. |
| Capacity numbers | Missing. |
| Earlier artefacts | Approved. Approval does not close their open queries. |
