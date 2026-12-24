# Artefact J — NFRs, SLOs, Capacity, Resilience and Operational Runbooks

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
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/uploads/GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx`

**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts K–Q or implementation code.**

Identifiers in this artefact are stable: `GK-J-NFR`, `GK-J-SLO`, `GK-J-CAP`, `GK-J-RUN`, `GK-J-OQ`.

---

## 1. Purpose and constraints

This artefact records NFRs, SLOs, capacity assumptions, performance budgets, resilience, RTO and RPO, and operational runbooks. GK-REQ-0181, GK-REQ-0139.

Binding constraints:

- Blueprint section 12 states that its figures are proposed targets for architecture planning and must be validated through workload modelling and performance testing. This artefact uses those stated figures and marks them unvalidated planning targets.
- Workload sizes, concurrency, and capacity numbers are not invented. Where a number is missing, the missing input is recorded.
- A recovery action does not fail open a mandatory check. GK-ADR-023.
- A recovery action does not report lost acknowledged evidence as success. GK-REQ-0128.
- Runtime enforcement is claimed only when the execution path is controlled. GK-ADR-021.
- The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Other retention periods are not invented. GK-G-OPEN-001.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. GK-ADR-010.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. The telemetry time limit stays open.
- No MCP method is invented.
- Section 11 technologies, including OpenTelemetry, are recommendations for the GateKeeper core. They are not client mandates. GK-ADR-027, GK-REQ-0140.

---

## 2. Figure status

| Figure | Blueprint text | Status in this artefact |
| --- | --- | --- |
| Gateway availability | 99.95% minimum target | Taken from blueprint section 12. Unvalidated planning target. |
| Control-plane availability | 99.9% minimum target | Taken from blueprint section 12. Unvalidated planning target. |
| Local policy evaluation | p95 below 20 ms target | Taken from blueprint section 12. Unvalidated planning target. |
| Non-HITL gateway overhead | p95 below 50 ms target, excluding downstream latency | Taken from blueprint section 12. Unvalidated planning target. |
| Policy propagation | Target below 60 seconds with version confirmation | Taken from blueprint section 12. Unvalidated planning target. |
| RPO | Target 5 minutes or better | Taken from blueprint section 12. Unvalidated planning target. |
| RTO | Target 60 minutes or better | Taken from blueprint section 12. Unvalidated planning target. |
| Evidence durability | No acknowledged evidence event lost | Taken from blueprint section 12. Accepted durability requirement. GK-REQ-0128. Evidence is handed off durably before the governed outcome is acknowledged. GK-ADR-032 approved. |
| Manifest change detection | Before execution of affected tool | Taken from blueprint section 12. Accepted control for a controlled path. GK-ADR-007. Not a measured latency result. |
| Scalability, security, compatibility | Qualitative design requirements | Taken from blueprint section 12. No numeric capacity is stated. |
| Throughput, concurrency, tenant count, payload size, instance count | Not stated | Missing input. Not invented. |
| HITL wait time | Not stated | Missing input. Local decisions and asynchronous HITL remain distinguished. GK-REQ-0099. |
| Audit retention period | Default 7 years, configurable | Recorded on 24 December 2026. GK-ADR-045. Archive after the period. |
| Availability measurement window, error budget, and maintenance exclusion | Not stated | Missing input. Not invented. |
| RPO and RPO data scope | Duration stated. Which stores are in the RPO scope is not stated. | Duration is an unvalidated target. Scope is a missing input. |

The 22 December 2026 baseline approval did not convert the section 12 numeric targets into validated results. Gap G-08 remains.

---

## 3. NFR catalogue

| ID | NFR | Requirement | Status |
| --- | --- | --- | --- |
| GK-J-NFR-001 | Gateway availability | 99.95% minimum target | Unvalidated planning target. GK-REQ-0157. |
| GK-J-NFR-002 | Control-plane availability | 99.9% minimum target | Unvalidated planning target. GK-REQ-0157. |
| GK-J-NFR-003 | Local policy evaluation latency | p95 below 20 ms | Unvalidated planning target. GK-REQ-0157. |
| GK-J-NFR-004 | Non-HITL gateway overhead | p95 below 50 ms, excluding downstream latency | Unvalidated planning target. GK-REQ-0157. |
| GK-J-NFR-005 | Evidence durability | No acknowledged evidence event lost | Accepted requirement. GK-REQ-0128, GK-ADR-024. |
| GK-J-NFR-006 | Policy propagation | Below 60 seconds with version confirmation | Unvalidated planning target. GK-REQ-0158. |
| GK-J-NFR-007 | Manifest change detection | Before execution of the affected tool, on a controlled path | Accepted control. Not a validated latency measurement. |
| GK-J-NFR-008 | RPO | 5 minutes or better | Unvalidated planning target. GK-REQ-0158. |
| GK-J-NFR-009 | RTO | 60 minutes or better | Unvalidated planning target. GK-REQ-0158. |
| GK-J-NFR-010 | Independent scale | Gateway, policy, and evidence services scale independently | Accepted design requirement. No capacity number. GK-REQ-0159. |
| GK-J-NFR-011 | Security | Encryption in transit and at rest, tenant isolation, least privilege | Accepted requirement. GK-REQ-0160, GK-ADR-011. |
| GK-J-NFR-012 | Compatibility | Versioned MCP and GIC support with an explicit deprecation policy | Accepted requirement. Supported MCP revisions are 2026-07-28 and dual-era 2025-11-25. GK-ADR-030. |
| GK-J-NFR-013 | Fail-safe behaviour | Mandatory identity, policy, or manifest checks do not default to allow | Accepted requirement. GK-ADR-023. |
| GK-J-NFR-014 | Predictable data-plane latency | Live request handling has predictable latency. Control plane and data plane stay separate. | Accepted structural requirement. Numeric budget is GK-J-NFR-003 and GK-J-NFR-004 only. |
| GK-J-NFR-015 | Observability | GateKeeper core is instrumented for health, decisions, latency, blocked calls, and integration status | Accepted for the GateKeeper core. OpenTelemetry is a core recommendation, not a client mandate. GK-REQ-0140. |

---

## 4. SLOs

The SLOs below restate the blueprint planning targets. They are not accepted production results.

| ID | SLO | Planning target | Validation state |
| --- | --- | --- | --- |
| GK-J-SLO-001 | Gateway availability | 99.95% | Unvalidated. Measurement window missing. |
| GK-J-SLO-002 | Control-plane availability | 99.9% | Unvalidated. Measurement window missing. |
| GK-J-SLO-003 | Local policy evaluation | p95 below 20 ms | Unvalidated. Workload model missing. |
| GK-J-SLO-004 | Non-HITL gateway overhead | p95 below 50 ms, excluding downstream latency | Unvalidated. Workload model missing. |
| GK-J-SLO-005 | Policy propagation with version confirmation | Below 60 seconds | Unvalidated. |
| GK-J-SLO-006 | Recovery point | 5 minutes or better | Unvalidated. Data-class scope missing. |
| GK-J-SLO-007 | Recovery time | 60 minutes or better | Unvalidated. |
| GK-J-SLO-008 | Acknowledged evidence durability | No acknowledged event lost | Accepted. Not a percentage target. Custody boundary approved. |

Availability SLOs apply to the GateKeeper service being measured. They do not turn a query, SDK, or telemetry path into runtime enforcement. A gateway availability target applies only where a gateway is deployed. A starter deployment with no gateway has no gateway availability claim. GK-ADR-029.

Meeting an availability target does not authorise fail-open. An unavailable mandatory check remains not allowed. GK-ADR-023.

---

## 5. Capacity assumptions

No capacity number is adopted. Blueprint section 12 requires independent scaling and does not state a workload size. Section 30 forbids invented sizing. Gap G-08 records that workload assumptions are absent.

| ID | Assumption | Value | Missing input |
| --- | --- | --- | --- |
| GK-J-CAP-001 | Tool-call throughput | Not set | Calls per second, by tenant and by gateway. |
| GK-J-CAP-002 | Concurrency | Not set | Concurrent governed executions. |
| GK-J-CAP-003 | Tenant count and isolation model | Not set | Shared SaaS or dedicated. GK-G-OPEN-006. |
| GK-J-CAP-004 | Payload and manifest size | Not set | Typical and peak definition and argument sizes. |
| GK-J-CAP-005 | Evidence volume | Not set | Events per governed call, and the configured audit retention duration. Default 7 years. GK-G-OPEN-001. |
| GK-J-CAP-006 | Gateway and bridge instance capacity | Not set | Capacity of one instance under a stated workload. |
| GK-J-CAP-007 | HITL volume | Not set | Approvals per period. Wait time is not in the 50 ms overhead target. |
| GK-J-CAP-008 | Control-plane query volume | Not set | Governance queries per period. |
| GK-J-CAP-009 | Scale unit | Independent scale of gateway, policy, and evidence | How many units are required waits for GK-J-CAP-001 to GK-J-CAP-008. |

A later capacity test uses a stated workload. Until that input exists, this artefact does not claim that any planning target has been met.

---

## 6. Performance budgets

| Budget | Stated figure | What is excluded | Status |
| --- | --- | --- | --- |
| Local policy evaluation | p95 below 20 ms | Not stated beyond the blueprint wording | Unvalidated planning target |
| Non-HITL gateway overhead | p95 below 50 ms | Downstream latency | Unvalidated planning target |
| HITL | No figure | Asynchronous HITL is distinguished from local decisions | Missing input |
| Bridge overhead | No figure | — | Missing input |
| Evidence handoff time | No figure | A failed required handoff is not successful governed execution | Missing numeric budget. Durability rule still applies. |
| Policy propagation | Below 60 seconds with version confirmation | — | Unvalidated planning target |

The 50 ms budget excludes downstream latency. It does not exclude GateKeeper identity, policy, manifest, and decision work for a non-HITL call. The exact measurement boundary beyond the blueprint wording is a missing input.

---

## 7. Resilience, RTO, and RPO

### 7.1 Resilience rules

- Control plane, gateway, policy, and evidence services can scale independently. GK-REQ-0159.
- Policies and manifests are cached only with versioning and revocation. A stale unverifiable bundle does not authorise a call. GK-REQ-0099, GK-ADR-018.
- Local low-latency decisions are distinct from remote or asynchronous HITL. A HITL wait is not converted into an allow to meet a latency target.
- Dependency outage of a mandatory check fails closed. GK-ADR-023, GK-C-FLOW-012.
- Gateway or bridge failure does not create a gateway-enforced claim for calls that no longer reach a controlled path. Those calls are uncovered, or bypass controls deny them. GK-ADR-008.
- Disconnected-mode degraded behaviour is approved. GK-ADR-040. An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. The fail-closed constraint in artefact I still applies.
- Operational resilience tests named by the blueprint are load, stress, failover, network interruption, dependency outage, evidence recovery, and disaster recovery. Those tests have not been run for this artefact.

### 7.2 RTO and RPO

| Objective | Planning target | Status |
| --- | --- | --- |
| RPO | 5 minutes or better | Unvalidated. GK-REQ-0158. |
| RTO | 60 minutes or better | Unvalidated. GK-REQ-0158. |
| Acknowledged evidence | No acknowledged event lost | Accepted. A restore that cannot show acknowledged evidence has not met the durability requirement. |

Missing inputs for recovery planning:

- Which stores are inside the RPO scope.
- Backup frequency. It is not stated. It is not invented.
- Residency region for the recovery copy. GK-G-OPEN-003.
- Key ownership for restored evidence. GK-G-OPEN-002.
- Configured audit retention period for restored evidence. Default 7 years. GK-G-OPEN-001.

RTO restoration does not include a step that allows traffic because policy, identity, or evidence checks are still unavailable.

### 7.3 Responsibility

For vendor-managed SaaS, the provider operates infrastructure, availability, backups, and monitoring. GK-REQ-0207. For client-managed, hybrid, and on-premises hosting, the operating party is the party that hosts that unit, as stated in artefact I. No cloud provider is mandated.

---

## 8. Operational runbooks

Each runbook states the trigger, the action, the prohibited action, and the honest label. Runbooks are operational procedures. They are not implementation code.

### GK-J-RUN-001 — Fail-closed outage

- **Trigger:** Identity, audience, scope, policy, manifest, or another mandatory check is unavailable or ambiguous.
- **Action:** Return denial or `INDETERMINATE`. Do not execute a controlled-path call. Record the failure. Restore the missing dependency. Re-evaluate only after the mandatory check can complete.
- **Prohibited action:** Do not convert the outage into `ALLOW`. Do not disable the mandatory check to restore availability.
- **Honest label:** A controlled path that failed closed was not successfully governed as an allow. A path that never reached GateKeeper is not claimed stopped.
- **Trace:** GK-ADR-023, GK-B-FLOW-002, GK-C-FLOW-012, GK-H-THR-010.

### GK-J-RUN-002 — Gateway or bridge failure

- **Trigger:** The gateway or the managed bridge is unavailable, or traffic stops reaching it.
- **Action:** Mark the affected path unavailable. Confirm whether traffic is failing closed at the controlled path or bypassing it. Report uncovered paths. Restore the gateway or bridge. Recheck bypass controls before any gateway-enforced label is restored.
- **Prohibited action:** Do not route clients around the failed enforcement point and keep the gateway-enforced label. Do not treat a Governance MCP query, SDK check, or telemetry event as a replacement enforcement point.
- **Honest label:** While the controlled path is down, calls that do not reach it are not gateway-enforced. Bridge failure leaves unmediated stdio uncovered. GK-ADR-037 is approved. Bridge credentials, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
- **Trace:** GK-ADR-008, GK-ADR-021, GK-C-FLOW-018, GK-C-FLOW-021, GK-H-THR-002, GK-I section 2.5.

### GK-J-RUN-003 — Evidence handoff failure

- **Trigger:** Required evidence cannot be handed to custody, or custody does not acknowledge the event.
- **Action:** Do not report successful governed execution where evidence is required. Retry with the same event identifier. Investigate the capture and custody path. Where the event was already acknowledged, recover it and do not report it lost.
- **Prohibited action:** Do not acknowledge a governed outcome as successful solely to clear the incident. Do not report lost acknowledged evidence as success. Do not rewrite the evidence chain to repair a gap.
- **Honest label:** Evidence failure is an accountability failure. It does not by itself prove that an uncontrolled path was stopped. The custody boundary is approved. GK-ADR-032.
- **Trace:** GK-REQ-0128, GK-A-AC-017, GK-C-FLOW-017, GK-G section 5.3, GK-H-THR-020.

### GK-J-RUN-004 — Emergency suspension

- **Trigger:** An operator with tenant-scoped suspension authority suspends an agent, tool, or server.
- **Action:** Record the incident and suspension. Prohibit execution on controlled gateway and bridge paths. Confirm the suspension reached those paths. Report any uncontrolled path as uncovered.
- **Prohibited action:** Do not report suspension as complete for a path that was not controlled. Do not lift suspension by failing open a mandatory check.
- **Honest label:** Suspension stops controlled paths. It does not stop a direct call that bypasses those paths. GK-REQ-0109, GK-A-FR-032, GK-E-SVC-022.
- **Trace:** GK-REQ-0109, GK-H-THR-016.

### GK-J-RUN-005 — Bundle publication failure

- **Trigger:** Bundle publication fails, or a gateway or bridge cannot verify signature, version, expiry, or revocation.
- **Action:** Do not activate the failed bundle. Retry publication of a verifiable bundle. Continue on the previous valid bundle only while that bundle’s own signature, version, expiry, and revocation checks still pass. If no valid bundle remains, mandatory checks fail closed.
- **Prohibited action:** Do not activate an unverified bundle. Do not invent a local policy. Do not treat publication delay as permission to allow.
- **Honest label:** A deployment waiting for a bundle is not enforcing a new policy that was never activated. Propagation below 60 seconds remains an unvalidated planning target. GK-ADR-040 is approved. The exact offline revocation channel stays undesigned.
- **Trace:** GK-ADR-018, GK-E-SVC-016, GK-I section 4.

### GK-J-RUN-006 — Disaster recovery

- **Trigger:** Control plane, gateway, bridge, or evidence custody must be restored after a site or service loss.
- **Action:** Restore from the last recoverable state. Verify tenant isolation, bundle signature, and evidence integrity before returning a controlled path to service. Confirm that acknowledged evidence present before the incident is still present. Measure RPO and RTO against the unvalidated planning targets after the restore. Keep mandatory checks fail closed until they can complete.
- **Prohibited action:** Do not fail open to shorten recovery time. Do not report lost acknowledged evidence as success. Do not label a restored query or SDK path as runtime-enforced.
- **Honest label:** A restored control plane is not gateway enforcement by itself. Gateway-enforced status returns only for traffic that again reaches a controlled path and cannot bypass it. RPO of 5 minutes and RTO of 60 minutes remain unvalidated planning targets.
- **Trace:** GK-REQ-0139, GK-REQ-0158, GK-ADR-023, GK-ADR-024, GK-I-PAT-008.

---

## 9. Operational signals

GateKeeper operations observe gateway health, decisions, latency, blocked calls, integration status, bundle version, activation result, evidence handoff result, and suspension state. GK-E-SVC-016, GK-E-SVC-022.

A missing assurance or coverage signal is a gap. It is not proof of safe behaviour and not proof of enforcement. GK-F section 9.

OpenTelemetry trace context is not a substitute for gateway audit. Client runtimes are not required to adopt OpenTelemetry.

---

## 10. Trace

| Topic | GK-REQ | GK-ADR | Earlier artefacts |
| --- | --- | --- | --- |
| Artefact J scope | GK-REQ-0181 | — | — |
| Availability and latency targets | GK-REQ-0157 | — | GK-A-CAP-021, gap G-08 |
| Propagation, RPO, RTO | GK-REQ-0158 | GK-ADR-018 | GK-E-SVC-016 |
| Independent scale | GK-REQ-0159 | GK-ADR-026 | GK-E section 2 |
| Security and compatibility NFRs | GK-REQ-0160 | GK-ADR-011, GK-ADR-030 | GK-A-FR-022 |
| Fail closed | GK-REQ-0098, GK-REQ-0146 | GK-ADR-023 | GK-B-FLOW-002, GK-F-NEG-010, GK-H-THR-010, GK-I section 2.6 |
| Evidence durability | GK-REQ-0128 | GK-ADR-024, GK-ADR-032 approved | GK-G section 5.3, GK-H-THR-020 |
| Honest enforcement | GK-REQ-0026 | GK-ADR-021, GK-ADR-029 | GK-H-THR-011, GK-I section 2.5 |
| Suspension | GK-REQ-0109 | GK-ADR-019 | GK-A-FR-032, GK-E-SVC-022 |
| Deployment responsibility | GK-REQ-0207 | GK-ADR-039 | GK-I section 3 |
| Observability | GK-REQ-0140 | GK-ADR-027 | GK-A-FR-027 |

---

## 11. Dependencies, open questions, risks, and approval gate

### 11.1 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B–I | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| Workload model | Missing. Capacity and latency validation wait for it. |
| GK-ADR-032 | Custody boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Latency target does not itself approve the engine. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-037 | Approved. Bridge failure runbook does not lock bridge credentials. Credentials stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. |
| GK-ADR-040 | Approved. Disconnected recovery uses the approved degraded behaviour. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| Retention, keys, residency | Open. |
| Telemetry time limit | Unset. |
| Backup frequency and RPO data scope | Missing. |

### 11.2 Open questions

| ID | Question |
| --- | --- |
| GK-J-OQ-001 | Provide throughput, concurrency, tenant count, payload size, and evidence volume. |
| GK-J-OQ-002 | Define the availability measurement window and any maintenance exclusion. |
| GK-J-OQ-003 | Define which stores are inside the RPO scope. |
| GK-J-OQ-004 | Define backup frequency after workload assumptions are stated. |
| GK-J-OQ-005 | Validate the section 12 numeric targets by workload modelling and test. |
| GK-J-OQ-006 | Define HITL wait-time and bridge overhead budgets, if they are to be numbered. |
| GK-J-OQ-007 | Approve the evidence acknowledgement point. GK-ADR-032. Closed. Approved on 22 December 2026 by the enterprise architect. |
| GK-J-OQ-008 | Approve disconnected degraded behaviour. Closed. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |
| GK-J-OQ-009 | Define key ownership and residency. Audit retention default is 7 years, configurable, then archive. |
| GK-J-OQ-010 | Define the privileged-action catalogue and the telemetry-only time limit. The starter catalogue is closed under GK-ADR-036. The telemetry-only time limit remains open. |
| GK-J-OQ-011 | Design bridge credentials, process supervision, and failure behaviour. The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. The stdio or bridge credential type is Environment-retrieved stdio credential. Name the HMAC key. The concrete canonical form is published. Gateway method scope is approved under GK-ADR-042. The digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The gateway method-scope rules are approved. Artefact C has published the in-scope and out-of-scope operation list. The published list is approved by the enterprise architect on 22 December 2026. GK-ADR-037 is approved and does not invent credentials. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |

### 11.3 Risks

| Risk | Why it remains |
| --- | --- |
| Unvalidated targets treated as proven | Workload modelling and tests have not been done. |
| Availability recovery that fails open | Operators may trade fail-closed behaviour for uptime. The runbooks forbid that trade. |
| Gateway outage labelled enforced after bypass | A restored label requires the controlled path and bypass evidence. |
| Evidence incident closed by reporting success | Acknowledged evidence must not be reported lost, and unacknowledged evidence must not be reported as successful governed execution. |
| RTO met by dropping integrity checks | Restore is incomplete until integrity and tenant isolation are verified. |
| Capacity committed without workload inputs | No capacity number is available. |

### 11.4 Approval gate

**Gate:** Artefact J approval.
**Approver:** Platform operations lead, with security and enterprise architect concurrence.
**Exit criteria:**

1. NFRs, SLOs, capacity assumptions, performance budgets, resilience, RTO and RPO, and the six required runbooks are present.
2. Blueprint section 12 figures are used and marked unvalidated planning targets, except durability and other controls the baseline already accepts.
3. Missing workload, concurrency, and capacity numbers are recorded and not invented.
4. Runbooks cover fail-closed outage, gateway or bridge failure, evidence handoff failure, emergency suspension, bundle publication failure, and disaster recovery.
5. No recovery action fails open a mandatory check or reports lost acknowledged evidence as success.
6. Runtime enforcement is not claimed without a controlled path.
7. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Other retention periods are not invented. No client technology is mandated.
8. GK-ADR-032 is approved and does not approve this artefact. Remaining proposed decisions remain unlocked.
9. Earlier artefacts are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** K. Not produced in this task.

---

## 12. Decisions left unlocked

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
| Section 12 numeric targets | Unvalidated planning targets. |
| Capacity numbers | Missing. Not invented. |
| Audit retention | Default 7 years, configurable, then archive. Other periods stay open where the records are not audit files. |
| Telemetry-only time limit | Unset. |
| Earlier artefacts | Approved. Approval does not close their open queries. |
