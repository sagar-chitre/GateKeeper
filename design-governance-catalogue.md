# Governance catalogue, policy packs, model governance, and Control Mapping

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open.
**Date:** 22 December 2026
**Inputs:** Blueprint v4 sections 1.2, 3.1, 6, 10, 14, and 26; artefacts A, F, G, and O; `architectural-decisions.md`; matrix rows `GK-REQ-0005`, `GK-REQ-0007`, `GK-REQ-0057`, `GK-REQ-0059`, `GK-REQ-0072`.
**This document does not assess a regulatory framework and does not invent a risk threshold.**

Identifiers: `GK-CAT`, `GK-PACK`, `GK-G-ENT-012`.

---

## 1. Non-goals

Blueprint section 1.2. Adopted as the collected non-goals list. `GK-REQ-0005`.

| ID | Non-goal |
| --- | --- |
| GK-CAT-NG-001 | The platform does not dictate how an organisation builds its agents or which model or framework it uses. |
| GK-CAT-NG-002 | The platform does not guarantee that prompt injection or model manipulation can be eliminated. It limits the actions a compromised or manipulated agent can perform. |
| GK-CAT-NG-003 | The platform cannot transparently govern traffic that bypasses its integration or enforcement points. Bypass prevention requires network, identity, endpoint, and downstream access controls. |
| GK-CAT-NG-004 | The platform is not a replacement for enterprise IAM, SIEM, GRC, secrets management, or data-loss-prevention systems. It integrates with them. |
| GK-CAT-NG-005 | The platform must not depend on an LLM to make final allow or deny decisions for privileged actions. |

These non-goals match `GK-ADR-005`, `GK-ADR-008`, `GK-ADR-010`, and `GK-ADR-016`.

---

## 2. Agent-pattern coverage

Blueprint section 3.1. `GK-REQ-0007`. No agent architecture is required. `GK-ADR-010`.

| Pattern named by the blueprint | How GateKeeper governs it | Limit that stays true |
| --- | --- | --- |
| Single agent | Register the agent. Integrate by one of the five approved patterns. | Registration is not enforcement. |
| Multi-agent | Register each agent identity. Do not treat one agent’s query as enforcement of another agent’s tool call. | Attribution stays separate. `GK-ADR-013`. |
| Supervisor/worker | Register supervisor and worker identities. A worker tool call is governed only on the path that call actually uses. | A supervisor query is advisory unless execution is controlled. |
| Hierarchical | Same identity and path rules as supervisor/worker. | Hierarchy is not an enforcement claim. |
| Event-driven | Events may use event or webhook telemetry. | Retrospective events do not prevent execution. `GK-ADR-021`. |
| Workflow | Workflow steps that invoke tools are governed only where that invocation uses a supported pattern. | A workflow engine is not itself a controlled path. |
| Embedded | Embedded or local tool calls use a managed bridge where a remote gateway cannot see them. | Unmediated embedded calls are uncovered. `GK-ADR-037`. |
| Autonomous | High autonomy with no human approval is a privileged class and must use a controlled path. `GK-ADR-036`. Action budgets apply where configured. | A budget value is not invented in this catalogue. |

**Pattern count:** 8.

---

## 3. Twelve governance domains

Blueprint section 26. Each domain names controls, policy inputs, enforcement points, evidence, and an accountable owner. Owners are artefact O roles. `GK-REQ-0057`.

| ID | Domain | Controls | Policy inputs | Enforcement points | Evidence | Accountable owner |
| --- | --- | --- | --- | --- | --- | --- |
| GK-CAT-DOM-001 | AI asset and lifecycle governance | Registration, ownership, risk tier, approval, certification, periodic review, retirement | Asset record, owner, lifecycle status | Control plane inventory | Inventory record and lifecycle change | Agent business owner |
| GK-CAT-DOM-002 | Identity and access governance | Authentication, least privilege, scoped delegation, expiry, revocation, separation of duties | Principal context, audience, scope | Gateway, bridge, REST, Governance MCP Server | Identity decision record | Security architect |
| GK-CAT-DOM-003 | Tool and capability governance | Allowlist, manifest pinning, schema validation, permission analysis, provenance, change approval | Approved baseline, change class | Gateway and bridge at `tools/list` and `tools/call` | Comparison result. A hash match is not safety. | MCP server or tool owner |
| GK-CAT-DOM-004 | Runtime action governance | Policy decision, parameter constraints, transaction limits, rate limits, deny, approval, allow | GIC action context, configured rate and budget where set | Controlled path only | Decision record and rate or budget result | Risk owner |
| GK-CAT-DOM-005 | Data and privacy governance | Classification, minimisation, masking, residency, retention, egress, DLP integration | Data context | Controlled path. Query and telemetry paths return obligations and do not claim enforcement. | Minimised evidence references | Risk owner, with compliance auditor for mapping |
| GK-CAT-DOM-006 | Risk and autonomy governance | Risk tiers, action budgets, mandatory human review, restricted operating modes | Eight risk dimensions, starter privileged classes | Policy and controlled path | Risk assessment and budget result | Risk owner |
| GK-CAT-DOM-007 | Human oversight governance | Maker-checker, transaction-bound approval, expiry, escalation, revocation, evidence | Approval binding | Controlled path for the pause | Approval record | Human approver for the transaction. Risk owner for the approval rule. |
| GK-CAT-DOM-008 | Security and threat governance | Constrained tools, independent validation, secret controls, anomaly detection, quarantine | Threat controls in artefact H | Gateway, bridge, identity, evidence layer | Threat and denial records | Security architect |
| GK-CAT-DOM-009 | Model governance | Approved model inventory, version or change tracking, use restrictions, provider risk records, where model identity and change are observable | Model provider and model identifier where available | Inventory, and controlled path where the model identity is present in the governed call | Model inventory change record | Agent business owner |
| GK-CAT-DOM-010 | Operational governance | SLOs, alerting, runbooks, rate and cost budgets, incident and problem management | Operational signals in artefact J | Operations of control plane and data plane | Operational signal and incident record | Platform operator |
| GK-CAT-DOM-011 | Outcome and behaviour assurance | Drift detection, outcome sampling, policy compliance, performance and quality evidence | Mandatory minimum baseline. Advanced analytics optional. | Assurance service. Prevention only on a controlled path. | Assurance finding | Platform operator |
| GK-CAT-DOM-012 | Compliance and audit governance | Control mapping, evidence collection, exception tracking, audit reports, recertification | Client framework catalogue when supplied | Compliance mapping service | Control Mapping record | Compliance auditor |

**Domain count:** 12.

Model governance applies where model identity and change are observable. The blueprint does not claim observation of private model reasoning. Matrix note on `GK-REQ-0057`. Where model identity is not observable, the domain record says the identity was not observed. It does not invent a model identifier.

Periodic recertification interval is not set. Artefact O. It stays open.

Cost budgets are named by blueprint section 26 under operational governance. No cost figure is stated. Cost-budget values stay open.

---

## 4. Policy-pack model

Blueprint section 26.1. `GK-REQ-0059`. Artefact O already requires policy packs to be validated, versioned, testable, reviewable, and reversible. Configuration precedence is `GK-REQ-0058` and `GK-ADR-015`.

### 4.1 Named packs

The blueprint names these packs. They are configuration templates, not separate codebases.

| ID | Pack | Intended use | What the pack may set | What the pack must not do |
| --- | --- | --- | --- | --- |
| GK-PACK-001 | Baseline enterprise | Default enterprise controls | Mandatory baseline controls | Weaken fail-closed, isolation, honest labels, or evidence integrity |
| GK-PACK-002 | Regulated or high-risk | Higher-risk use | Additional restrictions, HITL rules, data controls | Override a mandatory enterprise control without a governed exception |
| GK-PACK-003 | Developer sandbox | Non-production development | Narrower tool allowlists and sandbox identity | Label a sandbox path runtime-enforced unless the path is controlled |
| GK-PACK-004 | Production | Production operation | Production approval rules and controlled-path requirements from `GK-ADR-036` | Treat telemetry-only as a steady production state |
| GK-PACK-005 | Restricted data | Restricted data handling | Classification, masking, egress destinations | Store full prompts or payloads by default |

**Pack count:** 5.

### 4.2 Pack contents

A pack may carry the configuration dimensions named in blueprint section 26.1:

- risk thresholds, using client-defined values when the client supplies them
- enforcement actions: observe, advise, block, require approval, quarantine. These are policy actions, not governance modes.
- approval rules
- data controls
- tool-trust settings
- evidence settings
- deployment settings

Safe defaults until a client configures a pack: default evidence omits full prompts and payloads. `GK-ADR-014`. Retention duration, key ownership, and residency are not filled by a default value. Artefact O section 7.

No numeric risk threshold is stated. None is invented. A pack with no client threshold leaves that threshold unset.

### 4.3 Lifecycle

1. Platform operator authors and tests the pack.
2. Risk owner approves.
3. Platform operator publishes a signed version after that approval.
4. An enforcement point activates the bundle only after signature and version checks. An unsigned bundle must not be activated.
5. Rollback returns to a previous signed version.
6. More specific policy may add restrictions. It must not override mandatory enterprise controls unless a governed exception is approved.

OPA/Rego remains the selected engine. This pack model does not select Cedar.

---

## 5. Control Mapping entity

Blueprint section 10 lists Control Mapping with framework, requirement, control, test, and evidence references. `GK-REQ-0072`. Artefact O defines the mapping method `GK-O-MAP-001` and the status values. This design adds the entity. It does not assess any framework.

**Identifier:** `GK-G-ENT-012` — Control Mapping.

| Field | Meaning |
| --- | --- |
| `mappingId` | Mapping record |
| `tenantId` | Required |
| `frameworkId` | Client or candidate framework identifier |
| `frameworkRequirementId` | Requirement identifier inside that framework |
| `controlId` | GateKeeper control identifier |
| `testId` | Test identifier that can prove the control |
| `evidenceRef` | Evidence reference |
| `mappingAuthor` | Author role |
| `mappingStatus` | `unassessed`, `assessed-applicable`, `assessed-not-applicable`, or `gap` |

Rules, from artefact O:

- A mapping is assessed only after a legal or compliance specialist records applicability for that client.
- Missing evidence is a gap. It is not recorded as mapped compliance.
- A hash match is integrity evidence only.
- No named framework has been assessed. Candidate frameworks in artefact O section 9.2 stay unassessed.
- The applicable UK sector set is not named. It stays unnamed.

Logical storage remains the artefact G split: governance master data, operational transaction data, evidence data, and analytics data. No database product is selected by this entity. PostgreSQL is a section 11 recommendation. `GK-ADR-027` leaves the core stack unselected. This entity does not lock PostgreSQL.

---

## 6. Manifest change classes

Artefact F and artefact G already record the classes. This catalogue restates them as the named table the comparison found missing as a collected list.

| Class | Handling |
| --- | --- |
| `metadata-only` | Record the change. Reapproval follows the approved manifest rule for a material change. Artefact F requires reapproval for a material change. |
| `functional-or-permission` | Reapproval required before execution on a controlled path. |
| `suspicious` | Quarantine. |

A hash match remains integrity evidence only.

Continuous revalidation of source, dependencies, vulnerabilities, and observed behaviour is required by blueprint section 6. `GK-REQ-0091` already requires provenance, dependency scanning, permission analysis, behavioural monitoring, and periodic review. This catalogue records that vulnerability revalidation is part of tool and capability governance. No scanner product, severity time, or scan result is stated. None is invented. No SBOM has been produced. Artefact P.

---

## 7. Open items

- Numeric risk thresholds, rate limits, action budgets, and cost budgets.
- Periodic recertification interval.
- Framework assessments.
- UK sector set.
- Model identifiers that are not observable.
- Core database product.

## 8. Implementation readiness

Review completed by the enterprise architect on 22 December 2026. No framework has been assessed.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Non-goals, agent-pattern coverage, twelve governance domains, policy-pack names and lifecycle, Control Mapping fields, and manifest change classes | Implementation ready | None for those designs. |
| Model governance where identity and change are observable | Implementation ready | An unobserved model identifier stays unset. It is not invented. |
| Numeric risk thresholds, rate limits, action budgets, and cost budgets | Implementation-blocked | No numeric value is stated. |
| Periodic recertification interval | Implementation-blocked | The interval is not set. |
| Framework assessment and UK sector set | Implementation-blocked | No framework has been assessed. The UK sector set is not named. |
| Core database product | Implementation-blocked | `GK-ADR-027` leaves the core stack unselected. |
