# Artefact F — Control Designs

**Product:** GateKeeper.AI
**Document status:** Draft for artefact F approval. Not an approved control design.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect, Sagar Chitre.
**Inputs:**
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-b-architecture.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-c-mcp-server-gateway.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-d-governance-integration-contract.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-e-service-decomposition.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Draft status of inputs:** Artefacts B, C, D and E remain drafts. This artefact uses them and does not treat them as approved.
**This artefact does not produce artefacts G–Q, a backlog, or implementation code.**

Identifiers in this artefact are stable: `GK-F-CTL`, `GK-F-NEG`.

---

## 1. Purpose and constraints

This design specifies seven controls:

1. Identity and trust
2. Deterministic policy
3. Contextual risk
4. Manifest registry and pinning
5. Transaction-bound HITL
6. Data classification and egress
7. Behaviour assurance and drift detection

Every control maps its result to draft contract `0.1.0`. Decision values remain `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE` and `INDETERMINATE`.

Binding rules:

- An LLM is not the final authority for a privileged allow or deny. GK-ADR-005.
- A hash match is not proof that a tool is safe. GK-ADR-007.
- A changed approval parameter invalidates the approval. GK-ADR-006.
- Mandatory checks fail closed. `INDETERMINATE` does not become `ALLOW`. GK-ADR-023.
- An inbound bearer token is not passed downstream. GK-ADR-004.
- Evidence on a production governed path is independently verifiable. GK-ADR-024.
- Runtime enforcement is claimed only when the execution path is controlled. GK-ADR-021.
- No MCP method is invented. No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory.

Not selected, and not locked: policy engine GK-ADR-035, digest algorithm and canonical form GK-ADR-038, token exchange and proof-of-possession GK-ADR-041. Also still proposed: GK-ADR-032, GK-ADR-036, GK-ADR-037, GK-ADR-040, GK-ADR-042. The enforcement threshold, the telemetry-only time limit, and artefact C product tool names stay open.

This draft may be reviewed. Artefact F is not approved while GK-ADR-035, GK-ADR-038 and GK-ADR-041 remain proposed, because those lock conditions apply before artefact F is locked.

---

## 2. Contract mapping used by every control

| Control result | GIC `0.1.0` field | Rule |
| --- | --- | --- |
| Validated identities | `principal` | Caller-supplied identity is not proof. The enforcement point validates independently. |
| Asset and tool baseline | `asset` | Manifest version is recorded when known. Absence is representable. |
| Intended action | `action` | Parameters or a digest reference may be supplied. Canonical form is proposed. |
| Data constraints | `data` and obligations | Missing required data context is not allow. |
| Final outcome | `decision` | Only the deterministic policy control sets the privileged outcome. |
| Why | `reasonCodes`, `policyVersion` | The response is explainable. |
| What must still happen | `obligations` | An obligation marked `mustSatisfyBeforeExecution` blocks execution on a controlled path. |
| Approval | `approvalId` and the approval binding | One transaction. |
| Evidence | `evidence` | Integrity metadata is required. Custody timing stays proposed. |
| Enforcement honesty | `governanceMode`, `enforcementClaim` | A query, SDK call, or event uses `enforcementClaim` `none`. |

A control that cannot complete returns a result the policy control must not convert to `ALLOW`.

---

## 3. GK-F-CTL-001 — Identity and trust

**Services:** GK-E-SVC-004. Runtime validation also runs in the gateway and bridge units.

### Inputs

- Tenant
- Human subject, when applicable
- Agent identity
- MCP client identity
- MCP server identity, where the action targets an MCP server
- Tool identity, where the action names a tool
- Workload identity
- Downstream identity, recorded separately from the inbound identity
- Delegated authority
- Authentication context: method, issuer, audience, expiry, scopes
- Trust status of the agent, client, and server

These classes stay distinct. One powerful service account is not used for every agent. Attribution is preserved across human initiator, agent, MCP client, gateway or bridge workload, and downstream execution identity. GK-REQ-0075, GK-REQ-0076, GK-ADR-013.

### Decision rules

1. Reject a request with no tenant or no authenticated caller.
2. Validate issuer, audience, scope and expiry independently of caller-supplied labels.
3. Require the audience to be GateKeeper on an HTTP path that presents a bearer token.
4. Do not forward that inbound bearer token downstream. The downstream call uses a separate credential. GK-ADR-004.
5. Record the downstream identity used. Do not treat the inbound token as that identity.
6. Deny cross-tenant use of an identity. GK-ADR-011.
7. Apply delegation only when the delegated authority is present and unexpired.
8. Treat an untrusted or suspended agent, client, or server as not authorised.
9. On stdio, do not apply HTTP bearer rules as if the protocol required them. The bridge credential model stays proposed. GK-ADR-037.
10. Proof-of-possession and the downstream exchange mechanism are not selected. GK-ADR-041 proposed. Until they are selected, a path that receives a bearer token still validates audience and still does not forward the token.

### Outputs

- Validated `principal` context
- Trust status used by policy
- Attribution chain for evidence

### Failure behaviour

Invalid, expired, wrong-audience, or unverifiable identity is not `ALLOW`. The policy result is `DENY` or `INDETERMINATE`. A mandatory identity check that times out fails closed.

### Contract mapping

The validated identities populate `principal`. Failure produces a decision response with `decision` `DENY` or `INDETERMINATE`, a reason code, `policyVersion`, and `correlationId`. On an advisory query, `enforcementClaim` is `none`.

---

## 4. GK-F-CTL-002 — Deterministic policy

**Services:** GK-E-SVC-006, GK-E-SVC-007, GK-E-SVC-016.

### Inputs

- GIC decision request `0.1.0`
- Activated policy version
- Results of identity, risk, manifest, HITL, data, and assurance controls
- Obligations already required by mandatory rules

### Decision rules

1. The final privileged outcome is produced by deterministic policy-as-code. The same inputs and policy version produce the same decision. GK-REQ-0082.
2. An LLM may assist discovery, classification, or investigation. If that assistance disagrees with policy, policy wins. GK-ADR-005.
3. A risk score is not the only input. Mandatory rules override numeric thresholds for prohibited actions, restricted data, untrusted manifests, and other critical conditions. GK-REQ-0086.
4. `ALLOW` is returned only when every mandatory control passed and every pre-execution obligation can be satisfied.
5. `DENY` is returned when policy prohibits the action or identity is unauthorised.
6. `REQUIRE_HITL` is returned when a human decision is mandatory. On a controlled path, execution pauses.
7. `QUARANTINE` is returned when the asset or execution is untrusted or suspicious.
8. `INDETERMINATE` is returned when required context or policy is unavailable or ambiguous. It is not converted to `ALLOW`.
9. The data-plane evaluation uses the activated signed bundle. It does not use a second policy. A missing, unverifiable, or expired bundle fails closed. GK-ADR-018.
10. The policy engine product is not selected. GK-ADR-035 proposed.

### Requirements any later engine must satisfy

- Deterministic evaluation for the same inputs and policy version
- Explainable reason codes and obligations
- No LLM in the final privileged decision
- Same decision vocabulary on every integration path
- Fail closed when policy cannot be evaluated
- Versioned publication, with the data plane activating only a verified bundle

OPA, Rego, Cedar, or any other engine remains an example until GK-ADR-035 is approved.

### Outputs

- GIC decision response: `decision`, `policyVersion`, `reasonCodes`, `obligations`, `expiresAt`, `correlationId`
- `governanceMode` and `enforcementClaim` set from the path, not from the decision value alone

### Failure behaviour

Policy unavailable, bundle unverifiable, or evaluation timeout yields `INDETERMINATE` or `DENY`. It does not yield `ALLOW`.

### Contract mapping

This control is the only control that writes the final `decision`. Other controls contribute reason codes, obligations, and blocking results. The response uses contract `0.1.0`.

---

## 5. GK-F-CTL-003 — Contextual risk

**Service:** GK-E-SVC-008.

### Inputs

Risk dimensions from the approved baseline:

- Business impact and potential harm
- Data sensitivity and privacy impact
- Privilege and scope of downstream permissions
- Agent autonomy and human supervision
- Action reversibility
- Internal, external, and third-party exposure
- Observed behaviour and deviation from baseline
- Regulatory and contractual obligations

Also: asset baseline, action context, and the current assurance findings.

### Decision rules

1. Produce a risk assessment reference for the transaction.
2. Configurable weights and thresholds may raise the assessment. They do not override a mandatory deny, quarantine, or HITL rule.
3. A missing mandatory risk input is incomplete context.
4. Risk assessment does not by itself prove enforcement.
5. The enforcement threshold that would make a controlled path mandatory stays open. GK-ADR-036. This control does not invent that threshold.
6. An LLM recommendation may inform the assessment. It does not set the privileged decision.

### Outputs

- `riskAssessmentRef` for HITL binding
- Risk reason codes supplied to policy
- No standalone `ALLOW`

### Failure behaviour

If risk cannot be assessed and policy marks risk as mandatory for that action, the result is `INDETERMINATE` or `REQUIRE_HITL` according to policy. It is not `ALLOW`.

### Contract mapping

The assessment reference is stored with the approval binding and cited in evidence. The policy decision response carries the resulting `decision` and reason codes.

---

## 6. GK-F-CTL-004 — Manifest registry and pinning

**Service:** GK-E-SVC-009.

### Inputs

Registry record fields:

- Server identity
- Publisher or source provenance
- Tool name, description, input schema, output schema where available, annotations
- Declared behaviour, version, permissions
- Risk classification
- Approval history
- Manifest version
- Digest reference, with algorithm and canonical form still proposed

Runtime input: the tool definition used for invocation, obtained through the supported revision’s `tools/list` and used at `tools/call`. Those are protocol methods. Registry, digest, and approval history are product records.

### Decision rules

1. Discover or register the server and establish identity and provenance.
2. Retrieve tool definitions. Normalisation must later be deterministic. The canonical form is not selected. GK-ADR-038.
3. Review description, schema, annotations, permissions, dependencies, and provenance before approving a version.
4. Annotations are untrusted unless they come from a trusted server. Trust is a GateKeeper product decision, not an MCP field.
5. Publish an approved baseline for a specific version.
6. At runtime, before execution on a controlled path, compare the tool definition used for invocation with the approved baseline.
7. Classify a change as metadata-only, functional or permission change, or suspicious or unauthorised.
8. A material change requires reapproval before execution.
9. A suspicious change is quarantined.
10. A match is recorded as integrity against the baseline only. It is not proof the tool is safe. Certification also needs provenance, dependency, permission, and behaviour evidence. GK-ADR-007.
11. Detection of a manifest change occurs before execution of the affected tool on a controlled path.

### Requirements any later digest must satisfy

- Deterministic and versioned
- Computed over the canonical form, not an arbitrary serialisation
- Stable across integration paths
- Same parameter canonicalisation for approval binding and enforcement
- Hash match remains insufficient as a safety proof
- Tests must later include key reordering and parameter change

The algorithm, encoding, and protection method stay proposed. GK-ADR-038.

### Outputs

- Approved baseline reference and manifest version
- Comparison result: match, reapproval required, or quarantine
- Integrity result distinct from safety certification

### Failure behaviour

Unavailable baseline, failed comparison, or comparison timeout does not allow execution on a controlled path. The policy result is `DENY`, `QUARANTINE`, or `INDETERMINATE`.

### Contract mapping

`asset.manifestVersion` and `asset.toolId` carry the baseline identity. A mismatch maps to `decision` `DENY` or `QUARANTINE`, with a reason code. Evidence records the comparison result and does not record a hash match as safety certification.

---

## 7. GK-F-CTL-005 — Transaction-bound HITL

**Service:** GK-E-SVC-010.

### Inputs

The approval binding is the approved union:

- Requesting agent
- Authenticated or delegated user
- Exact tool
- Downstream resource and operation
- Parameter digest reference
- Policy version
- Risk assessment
- Unique approval identifier
- Expiry and permitted execution window
- Approver identity, authority, decision, and rationale
- Replay protection and idempotency key
- Transaction identifier
- Maker-checker, escalation, delegation, and emergency revocation state

Product HITL is not MCP elicitation and not a 2026-07-28 multi round-trip result. Artefact C remains the draft protocol design for how a waiting client is informed.

### Decision rules

1. `REQUIRE_HITL` pauses execution only where the path is controlled. An advisory client that ignores the result is not gateway-enforced.
2. One approval authorises one transaction. A blanket or reusable approval is rejected.
3. The approval is bound to the fields above. A null digest is not a binding.
4. Any change to a bound parameter or context invalidates the approval. The changed call does not execute under the old approval.
5. An expired approval, or a call outside the execution window, does not authorise execution.
6. A reused approval identifier or idempotency key does not authorise a second transaction.
7. Emergency revocation invalidates an unused approval.
8. The digest value is not treated as an approved binding proof while GK-ADR-038 remains proposed.
9. Approver authority is checked. Maker-checker applies where configured.

### Outputs

- Approval status: `pending`, `approved`, `denied`, `expired`, `invalidated`, or `revoked`
- `approvalId` on the decision response when an approval exists

### Failure behaviour

Missing approval, invalid binding, expiry, revocation, or parameter change means the controlled path does not execute. The decision remains `REQUIRE_HITL` or becomes `DENY`. It does not become `ALLOW`.

### Contract mapping

The approval object is the draft GIC approval binding. The decision response references `approvalId`. Evidence references the approval. On a controlled path, execution waits for status `approved` and a still-valid binding.

---

## 8. GK-F-CTL-006 — Data classification and egress

**Service:** GK-E-SVC-011.

### Inputs

- Data classification
- Residency
- Sensitivity labels
- Data subject or record scope, where permitted
- Data-flow direction
- Requested operation and target
- Configured egress and sensitive-field rules

### Decision rules

1. Evaluate classification, residency, minimisation, sensitive-field restriction, and egress before execution on a controlled path.
2. A prohibited egress or restricted-data action is denied by mandatory rule, regardless of risk score.
3. Missing required data context is not allow.
4. Default evidence stores metadata and references. Prompt or payload retention is an explicit, classified, retention-bound configuration. GK-ADR-014.
5. Obligations may require field limitation or minimisation. On a query, SDK, or event path, the obligation is returned and is not claimed as enforced.
6. External DLP or egress systems may be adapters. They are not mandated products. GK-ADR-016.

### Outputs

- Data obligations on the decision response
- Reason codes for deny, quarantine, or HITL
- Minimised evidence references

### Failure behaviour

Unavailable classification or egress policy fails a mandatory data check closed. The result is not `ALLOW`.

### Contract mapping

Inputs populate `data`. Outputs populate `obligations` and may change `decision`. Evidence references classification and obligation identifiers, not full payloads by default.

---

## 9. GK-F-CTL-007 — Behaviour assurance and drift detection

**Service:** GK-E-SVC-012.

### Inputs

Approved agent baseline: business purpose, model or provider metadata where available, tools, permissions, data categories, autonomy, expected execution patterns, and risk thresholds.

Observed events: tool use, server connections, manifest or permission changes, approval and policy outcomes, violation counts, and downstream outcomes where recorded.

### Decision rules

Mandatory minimum detections:

- Unapproved tool use
- New server connection
- Manifest or permission change
- Approval or policy bypass attempt
- Repeated policy violations

The approved scenario set also includes unusual frequency, volume or sequencing, unexpected data access or egress, changes in model, configuration, tool schema or permissions, abnormal failures, and unexpected downstream outcomes. GK-REQ-0130.

Rules:

1. The minimum baseline is mandatory. Advanced statistical analytics may be optional. GK-ADR-025.
2. Deterministic controls handle known constraints. Statistical detection may raise a finding.
3. A finding leads to a defined response: continue, alert, restrict, require review, quarantine, or suspend.
4. AI detection is not the final authority for a privileged allow or deny.
5. Detection on an uncontrolled path is monitoring. It does not make that path runtime-enforced.
6. Suspension stops execution only on a controlled path. An uncontrolled path is reported.
7. Telemetry-only observation is labelled monitoring. The time limit stays unset. GK-ADR-043.

### Outputs

- Assurance finding
- Recommended response supplied to policy
- Coverage gap when expected events are missing

### Failure behaviour

Missing assurance telemetry is a coverage gap. It is not proof of safe behaviour and not proof of enforcement. If policy requires a current assurance check and that check cannot complete, the decision is not `ALLOW`.

### Contract mapping

Findings contribute reason codes and may cause `decision` `DENY`, `REQUIRE_HITL`, or `QUARANTINE`. Events carry the finding identifier, correlation identifier, and mode. `enforcementClaim` stays `none` unless the finding was observed on a controlled path and the response reports that path honestly.

---

## 10. Evidence produced by these controls

Every production governed path produces append-only, tamper-evident evidence that an independent party can verify. GK-ADR-024.

Controls write references for request, decision, approval, execution, and verification, with timestamps, outcome status, and integrity metadata. The producing runtime cannot rewrite custody history. The custody acknowledgement point stays proposed. GK-ADR-032.

If required evidence cannot be handed off, the outcome is not reported as successful governed execution. GK-A-AC-017.

Default evidence minimises prompts and payloads. GK-ADR-014.

---

## 11. Path honesty

| Path | What these controls do | Enforcement claim |
| --- | --- | --- |
| Governance MCP query | Evaluate and return a decision or assessment | Advisory. `enforcementClaim` `none`. |
| Gateway, controlled `tools/list` and `tools/call` | Evaluate and enforce before downstream execution | Gateway-enforced only for traffic that reached the gateway and cannot bypass it. Wider methods stay proposed. GK-ADR-042. |
| Bridge | Evaluate and enforce mediated traffic | Only mediated traffic. Credential model proposed. GK-ADR-037. |
| REST or SDK | Evaluate and return a decision | SDK-integrated. The application can skip the call. |
| Event or webhook | Record and notify | Observability-only. Not prevention. |

No control in this artefact requires the client to adopt a particular language, framework, model provider, cloud, agent architecture, or deployment model.

---

## 12. Negative paths

| ID | Negative path | Required behaviour | Trace |
| --- | --- | --- | --- |
| GK-F-NEG-001 | Identity cannot be validated | Not `ALLOW`. | GK-ADR-023, GK-F-CTL-001 |
| GK-F-NEG-002 | Inbound bearer token presented for downstream use | Do not forward it. | GK-ADR-004 |
| GK-F-NEG-003 | LLM recommendation disagrees with policy | Policy wins. | GK-ADR-005 |
| GK-F-NEG-004 | Risk score conflicts with a mandatory rule | Mandatory rule wins. | GK-REQ-0086 |
| GK-F-NEG-005 | Manifest hash matches, safety evidence missing | Integrity recorded. Not certified safe. | GK-ADR-007 |
| GK-F-NEG-006 | Manifest mismatch before execution | Do not execute on a controlled path. | GK-REQ-0089 |
| GK-F-NEG-007 | Bound approval parameter changes | Approval invalidated. | GK-ADR-006 |
| GK-F-NEG-008 | Approval reused, expired, or outside its window | Do not authorise the call. | GK-REQ-0108 |
| GK-F-NEG-009 | Required data context missing | Not `ALLOW`. | GK-D-NEG-001 |
| GK-F-NEG-010 | Mandatory check unavailable | Fail closed. | GK-ADR-023 |
| GK-F-NEG-011 | Evidence cannot be verified or handed off | Do not report successful governed execution. | GK-ADR-024, GK-A-AC-017 |
| GK-F-NEG-012 | Assurance finding on an uncontrolled path | Record and report. Do not claim enforcement. | GK-ADR-021, GK-ADR-025 |
| GK-F-NEG-013 | Query, SDK, or event result treated as enforcement | Reject the claim. | GK-D-NEG-007 |

---

## 13. Trace

| Control | GK-REQ | GK-ADR | Artefact A | Artefact B | Artefact C | Artefact D | Artefact E |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Identity and trust | GK-REQ-0074, GK-REQ-0075, GK-REQ-0076, GK-REQ-0143 | GK-ADR-004, GK-ADR-013 | GK-A-CAP-007 | GK-B-TB-005 | GK-C-FLOW-013 | GK-D principal | GK-E-SVC-004 |
| Deterministic policy | GK-REQ-0082, GK-REQ-0086, GK-REQ-0094 | GK-ADR-005 | GK-A-CAP-008 | GK-B-CMP-004 | GK-C section 7.4 | GK-D decision response | GK-E-SVC-007 |
| Contextual risk | GK-REQ-0084, GK-REQ-0086 | GK-ADR-005 | GK-A-CAP-009 | GK-B section 7.1 | — | GK-D approval `riskAssessmentRef` | GK-E-SVC-008 |
| Manifest pinning | GK-REQ-0087, GK-REQ-0089, GK-REQ-0091, GK-REQ-0112 | GK-ADR-007 | GK-A-CAP-010 | GK-B section 7 | GK-C-FLOW-016 | GK-D digest coverage | GK-E-SVC-009 |
| HITL | GK-REQ-0105 to GK-REQ-0108 | GK-ADR-006 | GK-A-CAP-012 | GK-B-FLOW-005 | GK-C-FLOW-014, GK-C-FLOW-015 | GK-D approval binding | GK-E-SVC-010 |
| Data and egress | GK-REQ-0097, GK-REQ-0127 | GK-ADR-014 | GK-A-CAP-014 | GK-B section 7.2 | — | GK-D data context | GK-E-SVC-011 |
| Assurance and drift | GK-REQ-0129, GK-REQ-0130 | GK-ADR-025 | GK-A-CAP-015 | GK-B-CMP-004 | — | GK-D obligations | GK-E-SVC-012 |
| Evidence verifiability | GK-REQ-0124, GK-REQ-0125 | GK-ADR-024 | GK-A-CAP-017 | GK-B-FLOW-004 | GK-C-FLOW-017 | GK-D evidence reference | GK-E-SVC-013, GK-E-SVC-014 |

---

## 14. Dependencies, open questions, risks, and approval gate

### 14.1 Dependencies

| Dependency | Status |
| --- | --- |
| Draft artefacts B–E | Used. Not approved. |
| Contract `0.1.0` | Draft mapping target. |
| GK-ADR-035 | Engine not selected. Requirements stated. |
| GK-ADR-038 | Digest not selected. Requirements and covered fields stated in draft D. |
| GK-ADR-041 | Exchange and proof-of-possession not selected. Non-passthrough still required. |
| GK-ADR-032 | Evidence failure behaviour stated. Custody timing proposed. |
| GK-ADR-037 | stdio credential model proposed. |
| GK-ADR-040 | Disconnected evaluation not designed here. |
| GK-ADR-042 | Runtime pinning described for confirmed tool methods only. |
| GK-ADR-036 | No enforcement threshold stated. |
| Telemetry time limit | Unset. |
| Artefact C product tool names | Proposed. |

### 14.2 Open questions

| ID | Question |
| --- | --- |
| GK-F-OQ-001 | Select the policy engine. GK-ADR-035. |
| GK-F-OQ-002 | Approve canonical form, digest algorithm, and protection method. GK-ADR-038. |
| GK-F-OQ-003 | Approve token exchange and proof-of-possession. GK-ADR-041. |
| GK-F-OQ-004 | Approve evidence custody timing. GK-ADR-032. |
| GK-F-OQ-005 | Approve the bridge credential model. GK-ADR-037. |
| GK-F-OQ-006 | Define the enforcement threshold. GK-ADR-036. |
| GK-F-OQ-007 | Define the telemetry-only time limit. GK-ADR-043. |
| GK-F-OQ-008 | Approve disconnected control behaviour. GK-ADR-040. |
| GK-F-OQ-009 | Approve gateway scope beyond `tools/list` and `tools/call`. GK-ADR-042. |
| GK-F-OQ-010 | Approve artefact C product tool names. |
| GK-F-OQ-011 | Decide evidence retention periods before artefact G is locked. GK-ADR-014. |

### 14.3 Risks

| Risk | Design response |
| --- | --- |
| LLM used as the allow/deny authority | Section 4. |
| Hash match treated as safety | Section 6. |
| Stale approval reused after a parameter change | Section 7. |
| Mandatory check failure treated as allow | Sections 3–9 and GK-F-NEG-010. |
| Token passthrough | Section 3. |
| Evidence that an independent party cannot verify | Section 10. |
| Unselected engine, digest, or exchange mechanism treated as chosen | Sections 1, 3, 4 and 6. |
| Uncontrolled path labelled enforced | Section 11. |

### 14.4 Approval gate

**Gate:** Artefact F approval.
**Approver:** Security architect, with enterprise architect concurrence.
**Exit criteria:**

1. Each of the seven controls states inputs, decision rules, outputs, failure behaviour, and contract `0.1.0` mapping.
2. LLM is not the final privileged authority. Hash match is not safety. Changed approval parameters invalidate approval.
3. Mandatory checks fail closed. Inbound bearer tokens are not passed downstream. Evidence is independently verifiable.
4. Negative paths in section 12 are present.
5. GK-ADR-035, GK-ADR-038 and GK-ADR-041 are approved, or this artefact remains unapproved. This draft leaves them proposed.
6. GK-ADR-032, GK-ADR-036, GK-ADR-037, GK-ADR-040 and GK-ADR-042 remain unlocked unless separately approved.
7. Enforcement threshold, telemetry-only time limit, and artefact C product tool names remain open.
8. No MCP method is invented. No client technology is mandated. Runtime enforcement is claimed only for a controlled path.
9. B through E are not treated as approved by this artefact.

**Current state:** Draft. Gate not passed.

**Next artefact after this gate:** G. Not produced in this task.

---

## 15. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Proposed. Evidence custody timing not locked. |
| GK-ADR-035 | Proposed. Policy engine not selected. |
| GK-ADR-036 | Proposed. Enforcement threshold open. |
| GK-ADR-037 | Proposed. Bridge credential model not locked. |
| GK-ADR-038 | Proposed. Digest algorithm and canonical form not selected. |
| GK-ADR-040 | Proposed. Disconnected behaviour not locked. |
| GK-ADR-041 | Proposed. Token exchange and proof-of-possession not selected. |
| GK-ADR-042 | Proposed. Wider gateway method scope not locked. |
| Telemetry-only time limit | Unset. |
| Artefact C product tool names | Still proposed. |
| Draft artefacts B–E | Not approved. |
| Contract `0.1.0` | Draft. |
