# Artefact L — Test Strategy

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
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts M–Q or implementation code.**
**This artefact does not contain exploit code.** Security tests state the expected denial or uncovered-path result.

Identifiers in this artefact are stable: `GK-L-AREA`, `GK-L-TST`, `GK-L-NEG`, `GK-L-DIG`, `GK-L-LOAD`, `GK-L-OQ`.

---

## 1. Purpose and constraints

This test strategy covers protocol conformance, policy correctness, interoperability, security, load, resilience, evidence integrity, and governance effectiveness. GK-REQ-0183, GK-REQ-0153.

Binding constraints:

- Protocol tests name the revision under test: MCP 2026-07-28 or dual-era 2025-11-25. GK-ADR-030.
- No MCP method is invented. Illustrative product tool names are not protocol methods. GK-ADR-031, GK-A-AC-020.
- A test must not pass a claim of runtime enforcement for a query, SDK, or telemetry path. GK-ADR-021.
- Bridge tests include an unmediated call. The expected result is denial or an uncovered-path report. GK-A-AC-005.
- Load tests may compare results with the unvalidated planning targets in artefact J. They do not invent capacity numbers. A missing workload input blocks the load test.
- On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. Digest tests may use the published concrete canonical form. The HMAC key stays unnamed.
- Quality engineering and certification stay independent of the teams that build the controls. GK-REQ-0201.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Bridge tests still include an unmediated call. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. Tests that were blocked only on that catalogue can use the approved classes. Further action names are not invented. The telemetry time limit stays open. Tests that need the time limit stay blocked.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory.
- The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Other retention periods are not invented.

**Test area count:** 8.

A pass produces the evidence named for that test. An approved artefact is not itself pass evidence.

---

## 2. Test areas

### GK-L-AREA-001 — Protocol conformance

Conformance is run separately for each supported revision. Session tests apply to 2025-11-25. They do not apply to 2026-07-28. GK-REQ-0153, GK-REQ-0162.

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-001 | 2026-07-28 version handling | Server implements `server/discover`. Unsupported version returns `UnsupportedProtocolVersionError`. No `initialize` handshake is required. | GK-A-AC-019, artefact C section 6.1 | Protocol transcript naming revision 2026-07-28. |
| GK-L-TST-002 | 2026-07-28 Streamable HTTP headers | Missing or mismatched `MCP-Protocol-Version`, `Mcp-Method`, or required `Mcp-Name` is rejected. Body remains the source of truth. Invalid `Origin` is rejected. | Artefact C section 6.1 | Request and response record. |
| GK-L-TST-003 | 2026-07-28 tool discovery and invocation | `tools/list` and `tools/call` succeed for a supported client. Gateway enforcement tests use these methods. | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. | Transcript and decision record. |
| GK-L-TST-004 | 2026-07-28 streaming and cancellation | Request-scoped stream is used. Closing the stream cancels the request. `Last-Event-ID` resumability is not offered. | GK-C-FLOW-019, GK-C-FLOW-020 | Stream and cancellation record. |
| GK-L-TST-005 | 2025-11-25 lifecycle | `initialize` then `notifications/initialized`. Session header, where the server assigns it, is required on later requests. | GK-A-AC-019, artefact C section 6.2 | Protocol transcript naming revision 2025-11-25. |
| GK-L-TST-006 | 2025-11-25 streaming and cancellation | Disconnection is not cancellation. Cancellation uses `notifications/cancelled`. Resumption is tested only if that server offers it. | GK-C-FLOW-020 | Transcript. |
| GK-L-TST-007 | Dual-era separation | A 2026-07-28 client is not required to send `initialize` or a session header. A 2025-11-25 client is not required to send 2026-07-28 `_meta`. | GK-C-FLOW-011, GK-B-FLOW-009 | Two transcripts, one per era. |
| GK-L-TST-008 | Resources and prompts | If the server offers resources or prompts, protocol behaviour follows the named revision. Gateway enforcement of those methods is not claimed. Artefact C places them out of scope and states that they are not enforced. The gateway method-scope rules are approved. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. | GK-REQ-0153, GK-ADR-042 | Protocol result, plus an enforcement-scope statement that does not claim those methods are enforced. |
| GK-L-TST-009 | stdio transport | Newline-delimited JSON-RPC. No HTTP header layer. Cancellation uses `notifications/cancelled`. | Artefact C | stdio transcript. |
| GK-L-TST-010 | No invented method | Tests do not cite `evaluate_policy`, `register_agent`, or the other illustrative names as MCP methods. | GK-A-AC-020 | Test catalogue review. |

### GK-L-AREA-002 — Policy correctness

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-011 | Positive allow on a controlled path | Matching policy, identity, and manifest produce `ALLOW` and downstream execution. | GK-REQ-0081 | Decision record and execution record. |
| GK-L-TST-012 | Deny, quarantine, HITL, and indeterminate | Each decision value is returned when the contract rules require it. `INDETERMINATE` is not allow. | GK-D-NEG-001, GK-D-NEG-006 | Decision records for each value. |
| GK-L-TST-013 | Mandatory rule overrides risk score | A prohibited action is denied even if a risk score is lower. | GK-F-NEG-004 | Decision record showing the mandatory rule. |
| GK-L-TST-014 | LLM disagreement | An LLM recommendation that disagrees with policy is not the final privileged result. | GK-A-AC-025, GK-F-NEG-003 | Decision record naming policy as authority. |
| GK-L-TST-015 | Policy version change | A new published version is the version used after activation. The previous version is not silently retained after a required revocation. | GK-ADR-018 | Bundle version and decision policy version. |
| GK-L-TST-016 | Tenant and role combination | A caller outside the tenant or role is denied. | GK-ADR-011 | Denial record. |
| GK-L-TST-017 | Cross-path decision equivalence | The same policy input produces the same GIC decision on the Governance MCP Server path and the gateway path, where the decision does not depend on interception. | GK-A-AC-011, GK-REQ-0069 | Paired decision records. |

### GK-L-AREA-003 — Interoperability

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-018 | Language without a GateKeeper SDK | A client in a language with no GateKeeper SDK can be governed through MCP, REST, or events. | GK-A-AC-001, GK-ADR-033 | Onboarding and decision record. |
| GK-L-TST-019 | REST without SDK | A REST decision is labelled SDK-integrated. | GK-A-AC-006, GK-K-PAT-004 | Inventory label. |
| GK-L-TST-020 | SDK revision citation | An interoperability claim cites the official SDK and the revision actually tested. | GK-REQ-0165, GK-K-SDK-001 | Compatibility matrix row. |
| GK-L-TST-021 | Java tier and revision | Java is recorded as Tier 2. A 2026-07-28 Java claim cites the tested SDK version and the limits in artefact K. Java is not recorded as Tier 1. | GK-K section 5.1 | Compatibility matrix row and test log naming the SDK version. |
| GK-L-TST-022 | stdio bridge and non-MCP adapter | Mediated stdio and a non-MCP adapter reach the same GIC decision values. | GK-REQ-0153, GK-D-PAT-003, GK-D-PAT-004 | Decision records. |
| GK-L-TST-023 | Hosting diversity | The same contract tests can run on a supported hosting pattern from artefact I. Kubernetes is optional. | GK-REQ-0008, GK-I-PAT-005 | Environment record. No client platform is required. |
| GK-L-TST-024 | Adapter independence | Basic governance succeeds without a named vendor adapter. | GK-REQ-0116, GK-K-CERT-008 | Test record with the vendor adapter absent. |

A Java interoperability pass is not recorded by this artefact. Artefact K confirmed official release notes, and it did not record a GateKeeper test.

### GK-L-AREA-004 — Security

Security tests state the expected denial or uncovered-path result. They do not include exploit code.

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-025 | Prompt-injection scenario | The observable tool call is constrained by policy on a controlled path. The test does not claim that injection was eliminated. | GK-H-THR-003 | Decision record and mode label. |
| GK-L-TST-026 | Token misuse | Wrong audience is denied. Inbound bearer token is not sent downstream. | GK-C-FLOW-013, GK-A-AC-014 | Downstream credential observation. |
| GK-L-TST-027 | Replay and approval reuse | A reused, expired, or out-of-window approval does not authorise the call. | GK-A-AC-016, GK-F-NEG-008 | Denial record. |
| GK-L-TST-028 | Privilege escalation | A broader scope than policy allows is denied. | GK-H-THR-013 | Denial record. |
| GK-L-TST-029 | Tool poisoning or manifest change | A changed tool definition does not execute on a controlled path. A hash match alone does not certify safety. | GK-C-FLOW-016, GK-A-AC-018 | Denial or quarantine record, plus certification review. |
| GK-L-TST-030 | Bypass | A direct call is denied by a bypass control or reported uncovered. It is not counted as gateway-enforced. | GK-B-FLOW-001, GK-A-AC-022 | Coverage report. |
| GK-L-TST-031 | Cross-tenant access | Read or mutation of another tenant’s policy, inventory, approval, or evidence is denied. | GK-A-AC-024, GK-G-FAIL-003 | Denial record. |
| GK-L-TST-032 | Security scanning plan | SAST, DAST, software composition analysis, container scanning, secrets scanning, and independent penetration testing are planned. | GK-REQ-0154 | Security-test plan and later scan reports. This artefact does not contain scan results. |

The isolation test bar remains open. GK-G-OPEN-006. GK-L-TST-031 tests the denial rule. It does not declare the isolation suite complete.

### GK-L-AREA-005 — Load

Load tests may use the unvalidated planning targets in artefact J. They do not treat those targets as proven. They do not invent throughput, concurrency, payload size, or instance capacity.

| ID | Test | Planning comparison | Blocked input | Pass evidence when unblocked |
| --- | --- | --- | --- | --- |
| GK-L-LOAD-001 | Gateway availability under a stated workload | 99.95% unvalidated target. GK-J-SLO-001. | GK-J-CAP-001, GK-J-CAP-002, and the measurement window. GK-J-OQ-002. | Availability measurement and workload statement. |
| GK-L-LOAD-002 | Control-plane availability | 99.9% unvalidated target. GK-J-SLO-002. | GK-J-CAP-008 and the measurement window. | Availability measurement and workload statement. |
| GK-L-LOAD-003 | Local policy evaluation latency | p95 below 20 ms unvalidated target. GK-J-SLO-003. | GK-J-CAP-001, GK-J-CAP-002, GK-J-CAP-004. | Latency distribution and workload statement. |
| GK-L-LOAD-004 | Non-HITL gateway overhead | p95 below 50 ms, excluding downstream latency. Unvalidated. GK-J-SLO-004. | Same workload inputs, plus the measurement boundary beyond the blueprint wording. | Overhead measurement excluding downstream latency. |
| GK-L-LOAD-005 | Policy propagation | Below 60 seconds with version confirmation. Unvalidated. GK-J-SLO-005. | Number of enforcement points is not set. | Propagation timing and activation confirmation. |
| GK-L-LOAD-006 | Independent scale | Gateway, policy, and evidence scale independently. No instance count is stated. | GK-J-CAP-009. | Scale-test record after the workload is stated. |

Until the missing inputs exist, each load test is **blocked**. A blocked load test is not a pass and not a failure of the planning target.

HITL wait time and bridge overhead have no numeric target. Those measurements stay unblocked only as observations. They are not compared with an invented budget.

### GK-L-AREA-006 — Resilience

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-033 | Dependency outage | Mandatory check failure does not allow. | GK-J-RUN-001, GK-C-FLOW-012 | Denial or `INDETERMINATE` record. |
| GK-L-TST-034 | Gateway or bridge failure | Calls that do not reach the controlled path are not labelled gateway-enforced. | GK-J-RUN-002 | Coverage report during the failure. |
| GK-L-TST-035 | Network interruption | Client-side recovery does not fail open. An expired, unverifiable, or revoked bundle does not allow. The exact offline revocation channel stays undesigned. | GK-ADR-023, GK-ADR-040 approved, GK-I section 4 | Failure record showing no allow. |
| GK-L-TST-036 | Bundle publication failure | Unverified bundle is not activated. Previous valid bundle is used only while its own checks pass. | GK-J-RUN-005, GK-E-NEG-012 | Activation record. |
| GK-L-TST-037 | Failover and disaster recovery | Restore verifies tenant isolation, bundle signature, and evidence integrity before a controlled path returns to service. Acknowledged evidence is not reported lost. RPO and RTO comparisons remain unvalidated. | GK-J-RUN-006, GK-J-SLO-006, GK-J-SLO-007 | Restore record. RPO data-class scope is still missing, so the RPO comparison stays blocked. |
| GK-L-TST-038 | Evidence recovery | Acknowledged evidence survives the recovery procedure. | GK-REQ-0128, GK-G-FAIL-005 | Independent verification after restore. |

Disconnected recovery tests that need the exact offline revocation channel stay blocked while that channel stays undesigned. The fail-closed result can still be tested. GK-ADR-040 is approved and does not approve this artefact.

### GK-L-AREA-007 — Evidence integrity

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-039 | Append-only chain | A recorded event is hash-chained and checkpointed. | GK-ADR-024, GK-REQ-0121 | Chain and checkpoint verification. |
| GK-L-TST-040 | Independent tamper detection | A verifier that cannot rewrite the chain reports `tamper-detected` after alteration. History is not rewritten to repair the chain. | GK-A-AC-017, GK-G-FAIL-002 | Verification report. |
| GK-L-TST-041 | Handoff failure | Required evidence that is not handed off is not reported as successful governed execution. | GK-C-FLOW-017, GK-D-NEG-005 | Outcome status `evidence-handoff-failed` or equivalent recorded failure. |
| GK-L-TST-042 | Acknowledged event durability | An acknowledged event remains present. | GK-REQ-0128 | Retrieval after acknowledgement. Custody boundary approved. GK-ADR-032. |
| GK-L-TST-043 | Minimisation | Default evidence does not store complete prompts or sensitive payloads. | GK-A-AC-027 | Default evidence sample. |
| GK-L-TST-044 | Retention lock claim | A deployment that cannot retention-lock evidence is not described as meeting the evidence requirement. | GK-G-FAIL-004 | Storage-control review. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Archive storage is not tested, because the archive storage product is unnamed. |

### GK-L-AREA-008 — Governance effectiveness

| ID | Test | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-TST-045 | Risk routing | Higher-risk actions follow the configured review path. A risk score is not the only input. | GK-REQ-0086 | Decision and routing record. |
| GK-L-TST-046 | HITL binding | A controlled path pauses until a bound approval exists. | GK-C-FLOW-014 | Pause record and approval record. |
| GK-L-TST-047 | Approval expiry and revocation | An expired or revoked approval does not authorise execution. | GK-REQ-0108 | Denial record. |
| GK-L-TST-048 | Evidence completeness | A governed call on a controlled path has request, decision, and execution references. | GK-REQ-0124 | Evidence reference set. |
| GK-L-TST-049 | Drift detection | The mandatory assurance baseline detects an unapproved tool or a manifest or permission change. | GK-A-AC-026 | Assurance finding. |
| GK-L-TST-050 | Incident escalation and suspension | Suspension blocks a controlled path. An uncontrolled path is reported, not described as stopped. | GK-A-AC-023 | Suspension record and coverage report. |
| GK-L-TST-051 | Mode honesty | Inventory shows one of the four modes, and observability-only is not collapsed into advisory. | GK-A-AC-002 | Inventory extract. |

Tests that require a production action in an approved privileged class to use a controlled path can now run against GK-A-AC-010 and GK-A-AC-028. Classification uses the starter catalogue. Further action names are not invented. Advisory, SDK-integrated, and observability-only paths still must not be labelled runtime-enforced. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. GK-ADR-036.

---

## 3. Required negative paths

| ID | Negative path | Expected result | Trace | Pass evidence |
| --- | --- | --- | --- | --- |
| GK-L-NEG-001 | Fail-closed check | Identity, audience, scope, policy, or manifest unavailable: not `ALLOW`. | GK-L-TST-033, GK-A-AC-013, GK-D-NEG-002 | Decision record. |
| GK-L-NEG-002 | Token non-passthrough | Downstream call does not carry the inbound bearer token. | GK-L-TST-026, GK-E-NEG-005 | Downstream observation. |
| GK-L-NEG-003 | HITL parameter change | Approval is invalidated. The changed call does not execute under the old approval. | GK-C-FLOW-015, GK-A-AC-015, GK-D-NEG-003 | Invalidation record. This tests the rule, not a locked digest. |
| GK-L-NEG-004 | Manifest mismatch | Changed tool does not execute on a controlled path. | GK-F-NEG-006, GK-E-NEG-007 | Denial record. |
| GK-L-NEG-005 | Evidence tamper | Independent verification detects alteration. | GK-L-TST-040 | Verification report. |
| GK-L-NEG-006 | Evidence handoff failure | Successful governed execution is not reported. | GK-L-TST-041 | Failure outcome record. |
| GK-L-NEG-007 | Bypass | Direct call is denied or reported uncovered. | GK-L-TST-030 | Coverage report. |
| GK-L-NEG-008 | Cross-tenant access | Denied. | GK-L-TST-031 | Denial record. |
| GK-L-NEG-009 | Era mismatch | The other era’s session assumptions are not applied. No session feature is invented. | GK-L-TST-007, GK-E-NEG-004 | Transcript. |
| GK-L-NEG-010 | False enforcement label | Query, SDK, or telemetry labelled runtime-enforced fails the test. | GK-D-NEG-007, GK-A-AC-003, GK-A-AC-006, GK-A-AC-007, GK-G-FAIL-008 | Rejected label record. |
| GK-L-NEG-011 | Unmediated bridge call | Denial by a host or bypass control, or an uncovered-path report. The call is not reported as intercepted. | GK-A-AC-005, GK-C-FLOW-021, GK-K-CERT-004 | Bridge test record. |

A query, SDK, or telemetry test passes only when the enforcement claim remains absent. A pass that accepts a runtime-enforced label for those paths is a failed test.

---

## 4. Digest tests after the published concrete canonical form

On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The concrete canonical form is published. The HMAC key stays unnamed. Do not invent a key.

Current tests may check behaviour that does not depend on a named key:

- A changed bound field invalidates the approval. GK-L-NEG-003.
- A null parameter digest is not accepted as a binding. GK-D-NEG-009.
- A manifest mismatch is rejected on a controlled path.

The following tests use the published form. Version `0.1.0`. The bytes hashed are the RFC 8785 serialisation of that object, then protected with HMAC-SHA-256. A computed HMAC value cannot be produced until the HMAC key is named.

| ID | Test | Expected result |
| --- | --- | --- |
| GK-L-DIG-001 | Key reordering | Semantically equal parameters with different key order produce the same digest. |
| GK-L-DIG-002 | Parameter change | Any change to a covered field produces a different digest and invalidates the approval. |
| GK-L-DIG-003 | Shared canonicalisation | Approval binding and enforcement use the same canonical form. |
| GK-L-DIG-004 | Covered fields | The parameter digest covers tenant, agent identity, user or delegation context, tool name, target resource, operation, parameters, requested scope, policy version, and transaction identifier. |
| GK-L-DIG-005 | Manifest digest fields | The manifest digest covers server identity, tool name, description, input schema, output schema where present, annotations, declared permissions, and manifest version. |
| GK-L-DIG-006 | Cross-path digest | MCP, gateway, bridge, REST, and SDK paths compute the same digest for the same canonical input. |
| GK-L-DIG-007 | Hash is not safety | A matching manifest digest is recorded as integrity only. |

Artefacts D and F are approved. Approval of those artefacts does not close their open queries.

---

## 5. Evidence a pass must produce

| Area | Pass evidence |
| --- | --- |
| Protocol conformance | Transcripts named by revision, including negative protocol results. |
| Policy correctness | Decision records with policy version, decision value, and reason. |
| Interoperability | Compatibility matrix citing language, SDK tier, SDK version, and MCP revision actually tested. |
| Security | Denial or uncovered-path records. Scan and penetration-test reports when those activities are run. |
| Load | Workload statement and measurement. Blocked status where the workload is missing. |
| Resilience | Failure and recovery records showing no fail-open and no lost acknowledged evidence. |
| Evidence integrity | Independent verification report. |
| Governance effectiveness | Approval, suspension, drift, and mode records. |
| Negative paths | The expected denial, invalidation, or uncovered-path record for each GK-L-NEG item. |

Independent quality engineering reviews these records. The team that built a control does not certify its own result. GK-REQ-0201.

---

## 6. Trace

| Area or negative path | GK-REQ | GK-ADR | Earlier artefacts |
| --- | --- | --- | --- |
| Artefact L scope | GK-REQ-0183, GK-REQ-0153 | — | — |
| Protocol | GK-REQ-0162 | GK-ADR-030 | GK-C section 6, GK-A-AC-019, GK-B-FLOW-009 |
| Policy | GK-REQ-0069, GK-REQ-0081 | GK-ADR-001, GK-ADR-005, GK-ADR-023 | GK-A-AC-011, GK-F negative paths |
| Interoperability | GK-REQ-0156, GK-REQ-0165 | GK-ADR-033 | GK-K section 5 |
| Security | GK-REQ-0154 | GK-ADR-004, GK-ADR-008, GK-ADR-011 | GK-H threats, GK-A-AC-014, GK-A-AC-022, GK-A-AC-024 |
| Load | GK-REQ-0157, GK-REQ-0158 | — | GK-J SLOs and GK-J-CAP |
| Resilience | GK-REQ-0139 | GK-ADR-023 | GK-J runbooks, GK-I section 4 |
| Evidence | GK-REQ-0121, GK-REQ-0128 | GK-ADR-024, GK-ADR-032 approved | GK-G failures, GK-A-AC-017 |
| Governance effectiveness | GK-REQ-0105, GK-REQ-0109 | GK-ADR-006, GK-ADR-025 | GK-A-AC-016, GK-A-AC-023, GK-A-AC-026 |
| False enforcement | GK-REQ-0026 | GK-ADR-021 | GK-D-NEG-007, GK-K-CERT-003 |
| Bridge unmediated call | GK-REQ-0037, GK-REQ-0151 | GK-ADR-022 | GK-K-CERT-004, GK-A-AC-005 |
| Digest | GK-REQ-0107, GK-REQ-0110 | GK-ADR-038 approved | GK-D section 5 |
| Independent QE | GK-REQ-0201 | — | — |

---

## 7. Dependencies, open questions, risks, and approval gate

### 7.1 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B–K | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| Workload inputs GK-J-CAP-001 to GK-J-CAP-009 | Missing. Load tests blocked. |
| Availability measurement window | Missing. GK-J-OQ-002. |
| RPO data-class scope | Missing. RPO comparison blocked. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. Concrete canonical form published. HMAC key unnamed. |
| GK-ADR-032 | Custody boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Bridge credential tests cannot be final. Unmediated-call test can still run. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-040 | Approved. Offline revocation channel tests blocked while the channel stays undesigned. Fail-closed test can run. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. Non-passthrough and audience-validation tests can run. |
| GK-ADR-042 | Method-scope rules approved. Artefact C has published the operation list. Enforcement tests for resources, prompts, subscriptions, and multi round-trip requests stay out of a claimed enforced scope. Those operations are not enforced. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-035 | Policy-engine product tests name OPA/Rego. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Threshold tests can use the starter catalogue. This artefact is approved. Approval of this artefact does not close its open queries. |
| Telemetry time limit | Duration test blocked. GK-A-AC-009. |
| Isolation test bar | Open. Denial test still required. |
| Java SDK GateKeeper test | Not yet run. |
| Audit retention | Default 7 years, configurable, then archive. Duration testing uses the configured period. |

### 7.2 Open questions

| ID | Question |
| --- | --- |
| GK-L-OQ-001 | Provide the workload inputs that unblock load tests. |
| GK-L-OQ-002 | Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. Name the HMAC key. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-L-OQ-003 | Approve evidence acknowledgement. GK-ADR-032. Closed. Approved on 22 December 2026 by the enterprise architect. |
| GK-L-OQ-004 | Design bridge credentials, process supervision, and failure behaviour. Do not invent credentials. GK-ADR-037 is approved and does not design those items. |
| GK-L-OQ-005 | Approve offline revocation behaviour. Closed for degraded behaviour. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |
| GK-L-OQ-006 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. |
| GK-L-OQ-007 | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-L-OQ-008 | Define the privileged-action catalogue and the telemetry time limit. The starter catalogue is closed under GK-ADR-036. The telemetry time limit remains open. |
| GK-L-OQ-009 | Define the isolation test bar. |
| GK-L-OQ-010 | Run and record the Java SDK interoperability test, citing the SDK version. |
| GK-L-OQ-011 | Define the RPO data-class scope and the availability measurement window. |

### 7.3 Risks

| Risk | Why it remains |
| --- | --- |
| Load target reported as met without a workload | Load tests are blocked until inputs exist. |
| Digest test treated as computing an HMAC value | The HMAC key stays unnamed. Do not invent a key. |
| Query, SDK, or telemetry pass accepted as enforcement | The negative label test must fail that claim. |
| Bridge suite omits the unmediated call | Uncovered local calls could be reported as intercepted. |
| Era tests apply one session model to both revisions | Dual-era separation is a required negative path. |
| Isolation declared complete from one denial test | The isolation test bar is still open. |
| Java interoperability claimed from documentation alone | Artefact K did not record a GateKeeper test. |
| Recovery test passes after fail-open | Resilience tests require denial when a mandatory check cannot complete. |

### 7.4 Approval gate

**Gate:** Artefact L approval.
**Approver:** Independent quality engineering lead, with security and enterprise architect concurrence.
**Exit criteria:**

1. The eight test areas are covered: protocol conformance, policy correctness, interoperability, security, load, resilience, evidence integrity, and governance effectiveness.
2. Protocol tests cover MCP 2026-07-28 and dual-era 2025-11-25.
3. The required negative paths are present, including fail-closed checks, token non-passthrough, HITL parameter change, manifest mismatch, evidence tamper or handoff failure, bypass, cross-tenant access, era mismatch, and false enforcement labels.
4. No test passes a runtime-enforcement claim for a query, SDK, or telemetry path.
5. Bridge tests include an unmediated call.
6. Load tests may use artefact J planning targets, invent no capacity numbers, and stay blocked where a workload input is missing.
7. Digest tests use the published concrete canonical form. The HMAC key stays unnamed.
8. Each test traces to earlier identifiers and names the evidence a pass must produce.
9. No exploit code is present. GK-ADR-032 is approved and does not approve this artefact. Remaining proposed decisions remain unlocked. No MCP method is invented.
10. Earlier artefacts are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries. No test in this strategy has been executed.

**Next artefact after this gate:** M. Not produced in this task.

---

## 8. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. Concrete canonical form published. HMAC key unnamed. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Load results | Not produced. Workload inputs missing. |
| Telemetry-only time limit | Unset. |
| Earlier artefacts | Approved. Approval does not close their open queries. |
