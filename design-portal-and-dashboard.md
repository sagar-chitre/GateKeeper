# Portal, dashboard, admin console, and developer portal

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open.
**Date:** 22 December 2026
**Inputs:** Blueprint v4 sections 4, 11, 15, 15.1, 17, 18, 22, 25, and 28.1; `README.md`; artefacts A, B, E, J, M, O, and Q; `architectural-decisions.md`; `requirements-traceability-matrix.md`.
**This document does not approve any artefact, close any open query, or claim a published URL.**

Identifiers: `GK-PORTAL`, `GK-DASH`, `GK-SCR`.

---

## 1. Purpose and constraints

Blueprint section 4 names the experience layer as “Governance portal, dashboards, approval centre, admin console”, with responsibilities “Inventory, policy authoring, risk, approvals, audit, incidents and reporting”. Blueprint section 17 names ten portal modules. Blueprint section 25 names a developer portal. This design specifies those surfaces.

Constraints that stay in force:

- Portal filtering is not isolation. `GK-ADR-011` rejects “Isolation by convention or by portal filtering only”.
- A screen does not create a runtime-enforcement claim. Four governance modes and five integration patterns stay as approved. `GK-ADR-021`, `GK-ADR-022`.
- The product is judged by discovered, governed, and enforced activity, not by the number of agents registered in the portal. Blueprint section 22. `GK-REQ-0012`.
- Coverage is reported against discovered activity. Blueprint section 18.
- Section 11 recommends React + TypeScript for the portal. That recommendation is adopted here as the design basis for the portal implementation. It is not rewritten into a mandatory stack. `GK-ADR-027` still treats section 11 as a recommendation, not a selected stack, and still forbids a client technology mandate.
- No baseline, result, price, region, or date is invented. The default audit retention period is 7 years and is configurable. Artefact Q records that no section 18 measure has a recorded baseline or a recorded result.

The governance portal is the experience host. Dashboards, the approval centre, the admin console, and the developer portal are surfaces inside that experience. They call control-plane services. They do not execute downstream tools. `GK-E-SVC-001`, `GK-B-CMP-001`.

---

## 2. What is published

The published experience is the governance portal and its surfaces below. No release, URL, or hosting address is stated in the sources. None is invented.

| Surface | Blueprint source | Who uses it | Enforcement claim |
| --- | --- | --- | --- |
| Governance portal | Section 4; `GK-B-CMP-001`; `GK-E-SVC-001` | Roles in section 3 of this document | None. Views and commands only. |
| Dashboards | Section 4; section 17 executive command centre and runtime operations | Platform operator, enterprise architect, risk owner, business owner | None. A displayed figure is not enforcement. |
| Approval centre | Section 4; section 17 | Human approver | None by itself. A pause is enforced only on a controlled path. `GK-ADR-006`. |
| Admin console | Section 4 | Platform operator, with client accountability for tenant policy | None. |
| Developer portal | Section 25; `GK-REQ-0055` | AI solution developer | None. Onboarding does not create a runtime-enforced label. |

Owner of the portal service remains the platform operator. `GK-E-SVC-001`. The client remains accountable for tenant policy. `GK-ADR-035`.

---

## 3. Who uses each surface

Roles are the artefact A personas and the artefact O roles. No new role is invented.

| Role | Surfaces |
| --- | --- |
| AI solution developer | Developer portal; AI asset registry for assets that role may see; onboarding steps |
| Agent business owner | AI asset registry; risk centre; approval of production according to client policy |
| Security architect | Runtime operations; MCP registry; administration views of identity and bypass status |
| Human approver | Approval centre |
| Compliance auditor | Audit and evidence centre; control-mapping views |
| Platform operator | All operational surfaces, including runtime operations, incident centre, and admin console |
| MCP server or tool owner | MCP registry |
| Risk owner | Policy centre approval; risk centre; command centre |
| Enterprise architect | Command centre; administration of organisational scope |

A caller sees only the tenant and assets that caller is allowed to see. Cross-tenant read is denied. `GK-ADR-011`, `GK-A-AC-024`. The isolation test bar stays open. This design does not set it.

---

## 4. Ten portal modules

Blueprint section 17 is the module list. Each module states what the screen shows, who uses it, and which approved measure or signal it presents. No measured result is shown, because none exists.

### GK-PORTAL-001 — Executive governance command centre

- **Shows:** Enterprise inventory counts; risk posture from recorded assessments; coverage figures; exceptions; trends only where a later measurement exists.
- **Users:** Enterprise architect, risk owner, agent business owner, platform operator.
- **Presents:** `GK-Q-OUT-001` asset discovery coverage, `GK-Q-OUT-002` governance coverage, `GK-Q-OUT-003` enforcement coverage. Each figure is shown as missing until a baseline and a result exist. Coverage uses discovered activity. A rate calculated only among registered agents is not shown as success. `GK-REQ-0152`, blueprint section 22.
- **Does not show:** A runtime-enforced claim for an uncontrolled path. Registered-agent count as the success criterion.

### GK-PORTAL-002 — AI asset registry

- **Shows:** Agents, models, MCP servers, tools, owners, versions, lifecycle status, governance mode, and uncovered paths. Inventory fields are those in `GK-G-ENT-003`. Lifecycle statuses are the eight statuses in blueprint section 16.1: Registered, Assessed, Approved, Certified, Monitored, Restricted, Suspended, Retired. Approved and Certified stay distinct. `GK-ADR-019`.
- **Users:** Developer, business owner, platform operator, tool owner.
- **Presents:** Mode label for each onboarded path: `advisory`, `sdk-integrated`, `gateway-enforced`, or `observability-only`. `GK-A-FR-006`.
- **Model rows:** Model provider, model identifier, and approved usage are shown where those fields are observable. Where they are not observable, the row says the model identity is not observed. Private model reasoning is not shown. Blueprint section 26, matrix note on `GK-REQ-0057`.

### GK-PORTAL-003 — Policy centre

- **Shows:** Policy authoring, testing, approval, versioning, publication, and rollback. Active policy version, test-result reference, and signed bundle reference after publication. `GK-G-ENT-005`.
- **Users:** Platform operator authors and tests. Risk owner approves. The author does not publish alone. Security architect is consulted where the policy changes identity, bypass, fail-closed, human-approval, or evidence behaviour. `GK-ADR-035`.
- **Presents:** Bundle version, signature status, and activation result. An unsigned bundle is shown as not activated. `GK-ADR-018`, `GK-ADR-035`.
- **Engine:** The selected engine is OPA/Rego. Cedar is not selected. This screen does not offer Cedar as the selected engine.

### GK-PORTAL-004 — MCP registry

- **Shows:** Server provenance, manifest baselines, tool schemas, trust, and change history. Change class is `metadata-only`, `functional-or-permission`, or `suspicious`. `GK-G-ENT-007`, `GK-F-CTL-004`.
- **Users:** MCP server or tool owner, security architect, platform operator.
- **Presents:** `GK-Q-OUT-005` manifest integrity, as missing until measured. A matching hash is shown as integrity evidence. It is not shown as proof that the tool is safe. `GK-ADR-007`. Digest proof that needs the unnamed HMAC key is shown as incomplete.

### GK-PORTAL-005 — Approval centre

- **Shows:** Transaction details, approver authority, delegation, escalation, expiry, and decision evidence. Binding fields are those in `GK-G-ENT-008` and blueprint section 8.
- **Users:** Human approver. Risk owner is consulted. `GK-O-ROLE-004`.
- **Presents:** `GK-Q-OUT-006` HITL effectiveness, as missing until measured. A changed bound parameter is shown as an invalidated approval. `GK-ADR-006`.
- **Limit:** An approval recorded here does not enforce a pause on a path that is not controlled. Product HITL is not MCP elicitation.

### GK-PORTAL-006 — Risk centre

- **Shows:** Assessments, residual risk, mitigations, exceptions, and ownership. Risk dimensions are the eight dimensions in blueprint section 5.2, as already used by `GK-F-CTL-003`. A numeric score is not the only decision input.
- **Users:** Risk owner, business owner, platform operator.
- **Presents:** Starter privileged-action classes from `GK-ADR-036`. Further action names are not invented. Exception records use the governed-exception rule in artefact O.
- **Does not show:** Invented numeric risk thresholds. None are stated.

### GK-PORTAL-007 — Runtime operations

- **Shows:** Gateway health, decisions, latency, blocked calls, and integration status. Blueprint section 17. Artefact J section 9 also names bundle version, activation result, evidence handoff result, and suspension state. Those signals are shown on this module because artefact J already names them as operational signals.
- **Users:** Platform operator, security architect.
- **Presents:** `GK-Q-OUT-004` policy decision coverage, `GK-Q-OUT-007` prevented unauthorised actions, `GK-Q-OUT-011` gateway overhead, and `GK-Q-OUT-012` availability. Each is missing until measured. Section 12 figures remain unvalidated planning targets: gateway availability 99.95 percent, control-plane availability 99.9 percent, local policy evaluation p95 below 20 ms, non-HITL gateway overhead p95 below 50 ms excluding downstream latency. They are labelled unvalidated. They are not shown as results.
- **Honest label:** A blocked call is counted as prevention only when it was blocked at an enforcement boundary. `GK-Q-OUT-007`.

### GK-PORTAL-008 — Audit and evidence centre

- **Shows:** Searchable events, integrity verification result, retention state, and controlled export. Evidence fields are those in `GK-G-ENT-011` and the artefact D evidence-reference fields.
- **Users:** Compliance auditor, platform operator.
- **Presents:** `GK-Q-OUT-008` evidence completeness, as missing until measured. Default view does not show full prompts or payloads. `GK-ADR-014`.
- **Open display:** The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Key ownership, residency, and the exact storage product stay open. The archive storage product stays unnamed. The screen shows the default audit retention period of 7 years, or the configured period, and shows archive after that period. It shows key ownership, residency, and storage product as unset. It does not invent those open values.

### GK-PORTAL-009 — Incident centre

- **Shows:** Alerts, containment, investigation, remediation, and lessons learned. Incident fields are those in `GK-G-ENT-010`, including whether suspension was applied on a controlled path and whether an uncontrolled path was reported.
- **Users:** Platform operator, security architect, compliance auditor.
- **Presents:** `GK-Q-OUT-009` drift detection time and `GK-Q-OUT-010` incident response, as missing until measured. No duration target is stated in artefact Q, and none is invented here.
- **Limit:** Suspension is shown as prohibiting execution on controlled paths. An uncontrolled path is shown as uncovered. `GK-REQ-0109`.

### GK-PORTAL-010 — Administration

- **Shows:** Tenant, organisational scope, roles, integrations, configuration, and policy distribution. Artefact O section 7 names configuration, policy packs, integration profiles, and branding, including client name, roles, organisational hierarchy, and report templates.
- **Users:** Platform operator. The client remains accountable for tenant policy.
- **Presents:** Hosting model, integration pattern, governance mode, contract version, and uncovered paths for each registration. `GK-G-ENT-004`.
- **Does not show:** A client name, logo, or region that the sources do not state. The default audit retention period is 7 years and is configurable.

**Module count:** 10.

---

## 5. Dashboard and tracking

The dashboard is the command-centre view plus the runtime-operations view. It tracks product measures and programme gates. It does not invent progress.

### 5.1 Product measures

| ID | Measure | Dashboard rule | Baseline | Result |
| --- | --- | --- | --- | --- |
| GK-Q-OUT-001 | Asset discovery coverage | Registered discovered assets divided by discovered assets. Denominator is discovered activity. | Missing | Missing |
| GK-Q-OUT-002 | Governance coverage | Production agents with an approved governance profile divided by discovered production agents | Missing | Missing |
| GK-Q-OUT-003 | Enforcement coverage | Eligible tool traffic on an enforced path divided by eligible tool traffic | Missing | Missing |
| GK-Q-OUT-004 | Policy decision coverage | Governed calls with a recorded policy decision divided by governed calls | Missing | Missing |
| GK-Q-OUT-005 | Manifest integrity | Active tools matching approved definitions divided by active registered tools | Missing | Missing |
| GK-Q-OUT-006 | HITL effectiveness | Approval, rejection, timeout, and escalation rates, with risk context | Missing | Missing |
| GK-Q-OUT-007 | Prevented unauthorised actions | Confirmed prohibited actions blocked at an enforcement boundary | Missing | Missing |
| GK-Q-OUT-008 | Evidence completeness | Executions with all required evidence fields and integrity references | Missing | Missing |
| GK-Q-OUT-009 | Drift detection time | Time between material deviation and detection or containment | Missing | Missing |
| GK-Q-OUT-010 | Incident response | Time to acknowledge, contain, and remediate | Missing | Missing |
| GK-Q-OUT-011 | Gateway overhead | Incremental governance latency, excluding downstream latency | Missing | Missing |
| GK-Q-OUT-012 | Availability | Control-plane and data-plane availability | Missing | Missing |

Discovery method, legal basis, and data sources remain unspecified. `GK-REQ-0138`, gap G-05. Until that method exists, the dashboard shows discovery coverage as unmeasured. It does not substitute the registered-asset count.

### 5.2 Programme gates

Artefact M records ten reconciled gates, `GK-M-GATE-001` to `GK-M-GATE-010`. No gate has passed. The reconciled gate model itself is not approved. `GK-M-OQ-001`. The dashboard reports each gate as not passed, and reports the reconciled model as not approved.

Programme start date, calendar dates, and budget are not stated. The dashboard does not display a date or a budget figure.

Portal foundation is a proof item inside phase 2 and `GK-M-GATE-003`. The dashboard reports that proof as not demonstrated, because the gate has not passed.

### 5.3 What tracking is not

Tracking on this dashboard is the display of the measures and gates above. It is not a new success target. Numeric targets beyond the unvalidated section 12 figures are not invented. `GK-REQ-0138`.

---

## 6. Admin console

The admin console is the administration surface named in blueprint section 4. It is module `GK-PORTAL-010` plus the configuration commands that module issues.

Commands the console may issue, all tenant-scoped:

- Record or update tenant configuration, organisational scope, and roles.
- Record an integration registration: pattern, mode, contract version, and uncovered paths.
- Distribute an already approved, signed policy bundle. The console does not activate an unsigned bundle.
- Show residency, key ownership, and retention as open until those values are decided.

A console command is not isolation. Authorisation is enforced by the control-plane services. `GK-ADR-011`.

---

## 7. Developer portal

Blueprint section 25 requires a developer portal, sample configurations, and conformance tests. The developer portal is the developer-facing surface of the governance portal.

It shows:

- The onboarding journey in `design-onboarding.md`.
- Sample configuration shapes, with client-specific values left blank.
- The conformance-test pack, marked not run.
- The honest mode that runtime evidence must later confirm: gateway-backed, SDK-backed, advisory, or observability-only.

It does not issue a runtime-enforced label. It does not require a client language, framework, model provider, cloud, agent architecture, or deployment model. `GK-ADR-010`.

---

## 8. Open items this design leaves open

- Portal URL, release name, and publication date.
- Discovery method for coverage denominators.
- Baselines and results for `GK-Q-OUT-001` to `GK-Q-OUT-012`.
- Isolation test bar.
- Key ownership, residency, and storage product. Audit retention default is 7 years, configurable, then archive.

## 9. Implementation readiness

Review completed by the enterprise architect on 22 December 2026. No test has been run. No programme gate has passed.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Ten portal modules, admin console, approval centre, and developer portal screens | Implementation ready | None for the screen design. A production isolation claim stays blocked on the isolation test bar. |
| Dashboard display of the twelve measures and ten gates | Implementation ready for the display rule: show Missing, and show each gate as not passed | Measured baselines and results stay blocked. None exist. Discovery coverage stays blocked on the unspecified discovery method. |
| Portal URL, release name, and publication date | Implementation-blocked | No date or publication address is stated. |
| Retention, key ownership, residency, and storage product shown as unset | Implementation ready to display them as unset | Configuring those values stays blocked. They are not set. |
