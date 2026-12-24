# Artefact H — Threat Model and Security Control Catalogue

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
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Status of inputs:** Artefacts B, C, D, E, F and G were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts I–Q or implementation code.**
**This artefact does not contain exploit code, payloads, or attack procedures.** Scenarios are stated only at the level needed to choose and test controls.

Identifiers in this artefact are stable: `GK-H-THR`, `GK-H-BYP`.

---

## 1. Purpose and constraints

This threat model covers trust boundaries, bypass, agent manipulation, credential misuse, approval abuse, manifest substitution, evidence tampering, tenant isolation, fail-open pressure, and false enforcement claims. It also covers the remaining blueprint section 7 threats so that catalogue is not dropped. GK-REQ-0205.

Binding constraints:

- A query, SDK, or telemetry path is not runtime prevention. GK-ADR-021.
- Universal interception is not claimed. GK-ADR-008, GK-REQ-0151.
- Mandatory checks fail closed. GK-ADR-023.
- Inbound bearer tokens are not passed downstream. GK-ADR-004.
- An LLM is not the final privileged authority. GK-ADR-005.
- No MCP method is invented.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. A remote HTTP gateway is not claimed to intercept stdio. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- Key ownership, residency, and the telemetry time limit are not invented. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. Further action names are not invented.

**Threat count:** 20.

Trust boundaries used here are the trust boundaries in artefact B: GK-B-TB-001 to GK-B-TB-010.

---

## 2. Threat catalogue

### GK-H-THR-001 — Trust-boundary crossing without the required check

- **Scenario:** A caller reaches a GateKeeper boundary and a required check for that boundary is skipped or treated as optional.
- **Affected path:** All paths. Highest impact on gateway and bridge paths.
- **Control:** Each trust boundary states what must be true to cross it. Identity, audience, scope, parameters, tool definitions, and downstream authorisation are validated independently. GK-REQ-0095, GK-B-TB-002, GK-B-TB-003.
- **Residual risk:** A misconfigured boundary can still admit a caller if deployment evidence is not checked.
- **Honest limit:** A successful boundary check on a query path does not prove later execution was controlled.

### GK-H-THR-002 — Gateway bypass by a direct tool call

- **Scenario:** An agent or host calls a downstream tool without sending that call through the gateway or a bridge.
- **Affected path:** Any deployment where a direct path remains open. GK-B-TB-010.
- **Control:** Gateway-enforced status requires a controlled path plus bypass controls. If the direct path remains open, the call is not gateway-enforced and the uncovered path is reported. GK-ADR-008.
- **Residual risk:** Until bypass controls are evidenced, direct calls can occur outside GateKeeper.
- **Honest limit:** The gateway does not intercept traffic it does not receive. Presence of a gateway is not enforcement.

### GK-H-THR-003 — Prompt injection and agent manipulation

- **Scenario:** Untrusted content influences an agent to request an action the business did not intend.
- **Affected path:** All paths. Prevention of the resulting tool call exists only on a controlled path.
- **Control:** Assume manipulation can occur. Treat external content as untrusted. Constrain tools and data. Validate the observable action and parameters. Apply deterministic policy. GK-REQ-0093, GK-REQ-0141.
- **Residual risk:** The agent may still form a harmful intent. Prompt injection is not eliminated.
- **Honest limit:** The gateway governs observable requests, identities, parameters, execution, and outcomes. It cannot reliably inspect a model’s private reasoning. A query or SDK check can advise. It does not prevent a later uncontrolled call.

### GK-H-THR-004 — Token passthrough

- **Scenario:** An enforcement path receives a bearer token and forwards that same token to a downstream resource server.
- **Affected path:** Gateway and any HTTP enforcement path that receives a bearer token. GK-B-TB-005.
- **Control:** Validate the inbound token for GateKeeper. Do not forward it. Use a separate downstream credential. GK-ADR-004.
- **Residual risk:** The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. A wrong downstream credential design could still over-privilege the call.
- **Honest limit:** This rule applies where a bearer token is received. stdio credential handling is not copied from HTTP rules. GK-ADR-037 is approved. The credential model stays to be designed. Credentials are not invented.

### GK-H-THR-005 — Approval replay

- **Scenario:** An approval issued for one transaction is reused for a later or different transaction.
- **Affected path:** HITL on every path. Enforcement of the pause exists only on a controlled path.
- **Control:** One approval binds one transaction, with expiry, execution window, replay protection, and idempotency key. A reused approval does not authorise a new transaction. On a controlled path, a downstream `tools/call` waits for a valid bound approval. GK-ADR-006, GK-REQ-0102, GK-REQ-0108, GK-C-FLOW-014.
- **Residual risk:** Replay defence depends on the enforcement point checking the binding. An advisory client can ignore the approval result.
- **Honest limit:** Recording an approval is not runtime prevention unless the execution path is controlled.

### GK-H-THR-006 — Approval parameter change

- **Scenario:** After approval, a bound parameter or context value differs from the approved transaction.
- **Affected path:** Controlled gateway or bridge path for prevention. Advisory path for detection only.
- **Control:** Any change to a bound parameter or context invalidates the approval. The changed call does not execute under the old approval. GK-ADR-006.
- **Residual risk:** Invalidation uses the published concrete canonical form. The HMAC key stays unnamed. The digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The invalidation rule is required. The published form covers the named parameter-binding, manifest-baseline, and evidence-record fields. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. The HMAC key stays unnamed.
- **Honest limit:** A query can report that approval is required. It cannot stop a client that then changes parameters and calls the tool directly.

### GK-H-THR-007 — Manifest substitution

- **Scenario:** The tool definition used at invocation differs from the approved baseline, or a matching digest is treated as proof the tool is safe.
- **Affected path:** Gateway and bridge runtime comparison. Registry review on the control plane.
- **Control:** Compare the tool definition used for invocation with the approved baseline before execution on a controlled path. Classify material and suspicious changes. Reapprove or quarantine. A match is integrity only. Provenance, dependency, permission, and behaviour evidence are still required. GK-ADR-007.
- **Residual risk:** The digest rules are approved, including that a hash match is not a safety proof. The concrete canonical form is published and the HMAC key stays unnamed. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. A trusted-looking definition can still be unsafe after a match.
- **Honest limit:** Pinning does not certify safety. Annotations are untrusted unless they come from a trusted server.

### GK-H-THR-008 — Evidence tampering

- **Scenario:** A producing runtime or operator alters, deletes, or reorders evidence after capture.
- **Affected path:** Evidence capture and custody. GK-B-TB-007.
- **Control:** Append-only ingestion, hash chaining, signed checkpoints, retention lock, and independent verification. The producing runtime cannot rewrite custody history. GK-ADR-024.
- **Residual risk:** Custody boundary is approved. GK-ADR-032. Key ownership stays open. The default audit retention period is 7 years and is configurable. After that period, audit files are archived.
- **Honest limit:** Detection of tampering is not prevention of the original tool call. A deployment that cannot retention-lock evidence does not meet the evidence requirement.

### GK-H-THR-009 — Cross-tenant access

- **Scenario:** A caller or service reads or changes another tenant’s identity, policy, inventory, approval, decision, or evidence.
- **Affected path:** All paths and stores. GK-B-TB-008.
- **Control:** Tenant-scoped records, tenant-bound identity, authorisation, and denial of cross-tenant access. GK-ADR-011, GK-B-FLOW-008, GK-G-FAIL-003.
- **Residual risk:** The isolation test bar and default tenancy model are still open.
- **Honest limit:** Portal filtering alone is not isolation. Shared SaaS and dedicated hosting both still require tenant scope.

### GK-H-THR-010 — Fail-open pressure

- **Scenario:** A mandatory identity, policy, manifest, or evidence check cannot complete, and the path is allowed so that work can continue.
- **Affected path:** All decision paths. Execution impact is highest on controlled paths.
- **Control:** Mandatory checks fail closed. `INDETERMINATE` does not become `ALLOW`. A missing or unverifiable bundle does not allow the action. GK-ADR-023, GK-REQ-0098.
- **Residual risk:** Disconnected-mode degraded behaviour is approved. GK-ADR-040. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned. Operators may still request an exception.
- **Honest limit:** Fail closed stops a controlled path. It does not stop a caller that never asked GateKeeper. Any later fail-open proposal must name the operation class, exclude privileged actions, and be an explicit approved decision.

### GK-H-THR-011 — False enforcement claim

- **Scenario:** A query, SDK check, telemetry event, starter deployment, or bypassed call is labelled runtime-enforced or gateway-enforced.
- **Affected path:** Inventory, reporting, and certification.
- **Control:** Runtime-enforced is claimed only when the execution path is controlled. Query, SDK, and telemetry paths are not runtime prevention. Uncovered paths are declared. GK-ADR-021, GK-ADR-029.
- **Residual risk:** A report can still be misread if coverage is omitted.
- **Honest limit:** An honest label does not itself close a bypass. It prevents a false claim.

### GK-H-THR-012 — Tool poisoning or rug pull

- **Scenario:** A previously approved tool or server later presents a changed definition or behaviour.
- **Affected path:** Registry, gateway, and bridge.
- **Control:** Versioned baseline, runtime comparison before execution, reapproval, quarantine, and later behavioural review. GK-REQ-0089, GK-ADR-007.
- **Residual risk:** Behaviour can change without a definition change. Assurance detection is required and is not a safety proof.
- **Honest limit:** Comparison protects a controlled path. An unmediated call is not compared by the gateway.

### GK-H-THR-013 — Privilege escalation

- **Scenario:** A caller obtains a broader action, scope, or downstream permission than the tenant and policy allow.
- **Affected path:** Identity, policy, gateway, and bridge.
- **Control:** Role and attribute checks, least privilege, contextual authorisation, and downstream scope restriction. GK-REQ-0100.
- **Residual risk:** Delegation design details remain tied to proposed credential decisions.
- **Honest limit:** Scope restriction applies to calls GateKeeper mediates or to bypass controls outside it.

### GK-H-THR-014 — Credential theft

- **Scenario:** A credential used by an agent, gateway, bridge, or adapter is exposed or reused beyond its intended audience and lifetime.
- **Affected path:** Identity, secrets adapters, gateway, and bridge.
- **Control:** Short-lived credentials, audience validation, secret references rather than embedded secrets, rotation, and workload identity. GK-REQ-0101.
- **Residual risk:** Bridge credential model stays to be designed. GK-ADR-037 is approved and does not invent credentials. Key ownership is open.
- **Honest limit:** Credential controls do not inspect model reasoning and do not intercept an unmediated local call.

### GK-H-THR-015 — Data exfiltration

- **Scenario:** A governed or ungoverned action sends restricted data to an unapproved destination.
- **Affected path:** Gateway and bridge for prevention. Data policy and egress controls otherwise.
- **Control:** Classification, residency labels, minimisation, sensitive-field restriction, and egress rules. External DLP products are adapters, not mandates. GK-REQ-0097.
- **Residual risk:** Residency regions are open. An uncontrolled path can still move data.
- **Honest limit:** Classification on a query or SDK path advises. It does not prevent egress unless the execution path or an external egress control is in force.

### GK-H-THR-016 — Excessive autonomy

- **Scenario:** An agent performs repeated or high-impact actions beyond the approved supervision level.
- **Affected path:** Policy, risk, HITL, assurance, and suspension.
- **Control:** Risk assessment, HITL, action constraints, and emergency suspension. A risk score is not the only input. GK-REQ-0086, GK-REQ-0103.
- **Residual risk:** A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Classification uses the approved starter catalogue. GK-ADR-036.
- **Honest limit:** Suspension stops a controlled path. An uncontrolled path is reported, not claimed stopped.

### GK-H-THR-017 — Untrusted server

- **Scenario:** An agent connects to a server that is not approved, or whose provenance is unknown.
- **Affected path:** Registry, approved connection policy, gateway, and bridge.
- **Control:** Server identity, provenance, endpoint validation, and approved connection configuration. GK-REQ-0104.
- **Residual risk:** Discovery of unknown assets is still an open operational method in the matrix.
- **Honest limit:** An unapproved server reached outside the controlled path is uncovered unless bypass controls block that path.

### GK-H-THR-018 — Unmediated stdio or private execution

- **Scenario:** A local stdio server, embedded tool, or private tool is invoked without a bridge.
- **Affected path:** Client solution boundary. The remote HTTP gateway does not see this traffic. GK-B-TB-004.
- **Control:** Managed bridge for mediated traffic, plus host controls where enforcement is claimed. Unmediated calls are reported uncovered. GK-REQ-0151.
- **Residual risk:** Bridge credential model, process supervision, and failure behaviour stay to be designed. GK-ADR-037 is approved. If the bridge is absent or bypassed, the path is not gateway-enforced.
- **Honest limit:** The bridge enforces only traffic it mediates. stdio has no HTTP header layer.

### GK-H-THR-019 — Era or session confusion

- **Scenario:** A 2026-07-28 client is handled with legacy session assumptions, or a 2025-11-25 client is required to use 2026-07-28 metadata.
- **Affected path:** Governance MCP Server and MCP Gateway.
- **Control:** Dual-era handling from artefact C. A mismatched era is rejected. No invented session feature. GK-ADR-030, GK-B-FLOW-009.
- **Residual risk:** A downstream server’s era may be unclear. Artefact C says the gateway does not forward the call in that case.
- **Honest limit:** Correct protocol handling does not by itself prove the execution path is controlled.

### GK-H-THR-020 — Lost or unverifiable evidence handoff

- **Scenario:** Required evidence is not durably handed off, or a verifier cannot confirm integrity.
- **Affected path:** Capture and custody.
- **Control:** Failed handoff is not successful governed execution. Acknowledged evidence is not lost. Independent verification can detect alteration. GK-REQ-0125, GK-REQ-0128.
- **Residual risk:** Custody boundary approved. Retention, keys, and residency open.
- **Honest limit:** Evidence supports accountability. It does not replace pre-execution control.

---

## 3. Bypass analysis

Universal interception is not claimed. Gateway-enforced status requires the call to reach a controlled path and requires bypass controls, or a declared uncovered path. GK-ADR-008.

| ID | Control | What it does | What it does not stop |
| --- | --- | --- | --- |
| GK-H-BYP-001 | Downstream ACL | Limits which identities the downstream tool or server accepts. A direct caller without the approved identity can be refused by the target. | Does not inspect MCP parameters. Does not govern a caller the ACL still permits. Does not see local stdio by itself. |
| GK-H-BYP-002 | Egress control | Restricts which destinations the agent runtime can reach, so a direct network path to an unapproved tool can be closed. | Does not evaluate policy for an allowed destination. Does not mediate an in-process or same-host tool call that never leaves the host. |
| GK-H-BYP-003 | Workload identity | Distinguishes the runtime workload so downstream and network controls can refuse an unidentified or shared account. GK-REQ-0148. | Does not by itself decide whether a tool action is allowed. Does not replace audience validation or non-passthrough. |
| GK-H-BYP-004 | Managed bridge | Mediates stdio, private, legacy, or non-MCP traffic that a remote gateway cannot see. | Does not enforce an unmediated local call. Does not make the remote HTTP gateway the stdio enforcement point. If the bridge is absent or bypassed, the path is not gateway-enforced. Credential model stays to be designed. GK-ADR-037 approved. |

Path coverage:

| Path | Bypass note |
| --- | --- |
| Direct MCP to a downstream server | Not gateway-enforced unless ACLs, egress, and workload identity close or identify the direct path. |
| stdio | Remote gateway does not intercept it. Bridge or host control must mediate it, or it is uncovered. |
| Embedded tool call | Not seen by a remote gateway. Uncovered unless a host or bridge control mediates it. |
| Private execution | Same limit as private tools. A bridge can cover only mediated traffic. |
| Query, SDK, or telemetry | These paths do not close bypass. They must not be certified as interception. |

Certification of an enforced path must show that bypass controls are in place or that uncovered paths are declared. GK-A-AC-004.

---

## 4. Control catalogue

| Control | Threats | Path limit |
| --- | --- | --- |
| Independent identity and audience validation | GK-H-THR-001, GK-H-THR-004, GK-H-THR-013 | Required on enforcement paths. Query paths authenticate the query only. |
| Non-passthrough and separate downstream credential | GK-H-THR-004 | HTTP enforcement paths that receive a bearer token. Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| Deterministic policy, fail closed | GK-H-THR-003, GK-H-THR-010, GK-H-THR-016 | Decision on every path. Prevention only where execution is controlled. |
| Transaction-bound HITL | GK-H-THR-005, GK-H-THR-006 | Pause enforced only on a controlled path. |
| Manifest pin plus provenance and behaviour review | GK-H-THR-007, GK-H-THR-012 | Runtime block only on gateway or bridge traffic that is received. |
| Data and egress controls | GK-H-THR-015 | Prevention on controlled execution or external egress control. |
| Bypass controls | GK-H-THR-002, GK-H-THR-018 | Each control has the limit in section 3. |
| Evidence integrity | GK-H-THR-008, GK-H-THR-020 | Accountability. Custody boundary approved. |
| Tenant isolation | GK-H-THR-009 | All records and services. |
| Honest mode and coverage reporting | GK-H-THR-011 | Reporting control. Not interception. |
| Dual-era protocol handling | GK-H-THR-019 | MCP paths only. Artefact C. |
| Minimum behaviour assurance | GK-H-THR-012, GK-H-THR-016 | Detection. Not the final allow/deny authority. |

---

## 5. Path honesty

| Path | What security controls can claim |
| --- | --- |
| Native MCP query | Advisory decision and detection. Not runtime prevention. |
| Gateway-routed `tools/list` and `tools/call` | Runtime prevention only for traffic that reaches the gateway and cannot bypass it. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| Managed bridge | Prevention only for mediated traffic. |
| REST or SDK | Application-level check that can be skipped. Not runtime prevention. |
| Event or webhook | Monitoring. Not prevention. Telemetry time limit unset. |

---

## 6. Trace

| Threat | GK-REQ | GK-ADR | Artefact B | Artefact C | Artefact F | Artefact G |
| --- | --- | --- | --- | --- | --- | --- |
| Bypass | GK-REQ-0027, GK-REQ-0148, GK-REQ-0151 | GK-ADR-008 | GK-B-TB-010, GK-B-FLOW-001 | GK-C-FLOW-018, GK-C-FLOW-021 | GK-F section 11 | GK-G coverage events |
| Prompt injection | GK-REQ-0093, GK-REQ-0141 | GK-ADR-005 | GK-B-TB-001 | — | GK-F-CTL-002 | — |
| Token passthrough | GK-REQ-0143 | GK-ADR-004 | GK-B-TB-005 | GK-C-FLOW-013 | GK-F-NEG-002 | — |
| Approval replay and change | GK-REQ-0102, GK-REQ-0107, GK-REQ-0108 | GK-ADR-006 | GK-B-FLOW-005 | GK-C-FLOW-014, GK-C-FLOW-015 | GK-F-CTL-005, GK-F-NEG-008 | GK-G-ENT-008 |
| Manifest substitution | GK-REQ-0089, GK-REQ-0112 | GK-ADR-007 | GK-B section 7 | GK-C-FLOW-016 | GK-F-CTL-004 | GK-G-ENT-007 |
| Evidence tampering | GK-REQ-0121, GK-REQ-0149 | GK-ADR-024 | GK-B-TB-007 | GK-C-FLOW-017 | GK-F section 10 | GK-G-FAIL-002 |
| Cross-tenant | GK-REQ-0136 | GK-ADR-011 | GK-B-TB-008, GK-B-FLOW-008 | — | GK-F-CTL-001 | GK-G-FAIL-003 |
| Fail-open | GK-REQ-0098, GK-REQ-0146 | GK-ADR-023 | GK-B-FLOW-002 | GK-C-FLOW-012 | GK-F-NEG-010 | — |
| False enforcement | GK-REQ-0026 | GK-ADR-021 | GK-B-FLOW-007 | GK-C-FLOW-022 | GK-F section 11 | GK-G-FAIL-008 |
| Era mismatch | — | GK-ADR-030 | GK-B-FLOW-009 | GK-C section 3 | — | — |
| Section 7 set | GK-REQ-0205 | GK-ADR-008 | GK-B section 4 | GK-C section 11 | GK-F controls | GK-G section 5 |

Artefacts A, D, and E supply the mode rules, contract claims, and service boundaries used above: GK-A-FR-007, GK-D-NEG-007, GK-E-NEG-009, GK-E-NEG-011.

---

## 7. Dependencies, open questions, risks, and approval gate

### 7.1 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B–G | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| GK-ADR-032 | Custody boundary approved. Retention, keys, and residency remain open. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-037 | Approved. Bridge residual risk remains because credentials, supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Approval invalidation and pinning tests may use the published concrete canonical form for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record field list is the artefact D evidence-reference fields. Approved by the enterprise architect on 22 December 2026. The HMAC key stays unnamed. |
| GK-ADR-040 | Approved. Disconnected fail-closed detail recorded. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. Downstream credential residual risk remains. |
| GK-ADR-042 | Gateway threat coverage limited to confirmed tool methods. Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| Retention, keys, residency | Open from artefact G. |
| Telemetry time limit | Unset. |
| Isolation test bar | Open. |

### 7.2 Open questions

| ID | Question |
| --- | --- |
| GK-H-OQ-001 | Approve the evidence custody boundary. GK-ADR-032. Closed. Approved on 22 December 2026 by the enterprise architect. |
| GK-H-OQ-002 | Design bridge credentials, process supervision, and failure behaviour. Do not invent credentials. GK-ADR-037 is approved and does not design those items. |
| GK-H-OQ-003 | Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. Name the HMAC key. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-H-OQ-004 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. |
| GK-H-OQ-005 | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-H-OQ-006 | Define the privileged-action catalogue. Closed. GK-ADR-036 starter catalogue approved on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-H-OQ-007 | Define retention, key ownership, and residency. |
| GK-H-OQ-008 | Define the isolation test bar. |
| GK-H-OQ-009 | Define disconnected fail-closed behaviour. Closed for degraded behaviour. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |
| GK-H-OQ-010 | Define the telemetry-only time limit. |
| GK-H-OQ-011 | The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |

### 7.3 Main residual risks

| Residual risk | Why it remains |
| --- | --- |
| Direct, stdio, embedded, or private calls outside a controlled path | Bypass controls and bridge design are not yet evidenced or fully decided. |
| Manipulated agent intent | Prompt injection is assumed and not eliminated. |
| Downstream credential over-privilege | The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. |
| HMAC key unnamed for approval or manifest binding | On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The concrete canonical form is published. |
| Evidence keys, retention, and residency | Custody boundary approved under GK-ADR-032. Keys, retention, and residency remain open G items. |
| False confidence from advisory or telemetry paths | Those paths are not prevention. |
| Cross-tenant failure before the isolation test bar is set | Tenant denial is required; the test bar is open. |

### 7.4 Approval gate

**Gate:** Artefact H approval.
**Approver:** Security architect, with enterprise architect concurrence.
**Exit criteria:**

1. Each threat states scenario, affected path, control, residual risk, and honest limit.
2. Bypass analysis covers downstream ACLs, egress controls, workload identity, and managed bridges, including what each does not stop.
3. Universal interception is not claimed. Query, SDK, and telemetry paths are not runtime prevention.
4. No exploit code, payload, or attack procedure is present.
5. Blueprint section 7 threats are covered.
6. GK-ADR-032 is approved and does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-040 is approved and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. That approval does not approve this artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
7. Retention, key ownership, residency, and telemetry time limit are not invented. The starter privileged-action catalogue is approved. Further action names are not invented.
8. No client technology is mandated. No MCP method is invented.
9. Artefacts B through G are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** I. Not produced in this task.

---

## 8. Decisions left unlocked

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
| Retention, key ownership, residency | Open. |
| Telemetry-only time limit | Unset. |
| Artefact C product tool names | Still proposed. |
| Artefacts B–G | Approved. Approval does not close their open queries. |
