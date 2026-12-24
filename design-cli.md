# Command-line interface

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Drafted for review on 24 December 2026. Not approved.
**Date:** 24 December 2026
**Inputs:** Blueprint v4 sections 1.1, 2, 4, 11, 17, 22, and 25; `README.md`; `design-portal-and-dashboard.md`; artefacts A, B, D, E, F, and O; `architectural-decisions.md`; `requirements-traceability-matrix.md`.
**This document does not approve any artefact, close any open query, lock a command name, or claim a published URL. Every command name in this document is proposed for review on 24 December 2026. None is approved.**

Identifiers: `GK-CLI`.

---

## 1. Purpose and constraints

This design specifies a command-line interface so GateKeeper can be operated from the command line as well as from the governance portal. It covers the portal capabilities that already exist: inventory, policy, approvals, audit, incidents, reporting, and administration.

No approved decision names a CLI. The working blueprint now names a CLI as drafted text for review on 24 December 2026. That text is not approved. The approved blueprint surfaces remain:

- Section 1.1: “Offer equivalent governance capabilities through REST APIs, language SDKs, event interfaces and managed integration bridges where needed.”
- Section 2 integration surfaces: Governance MCP Server, MCP Gateway, REST APIs, Language SDKs.
- Section 4 experience layer: “Governance portal, dashboards, approval centre, admin console”.
- Section 4 integration layer: “Governance MCP Server, MCP Gateway, REST API, SDKs, webhooks, adapters”.
- Section 11 portal reference technology: “React + TypeScript”. That recommendation is the portal design basis. It is not a CLI technology.

This draft uses those existing surfaces. It does not add a sixth integration pattern. The five approved patterns stay as approved. `GK-ADR-022`.

Constraints that stay in force:

- A CLI command is not isolation. `GK-ADR-011` rejects “Isolation by convention or by portal filtering only”. The same rule applies to a command-line filter.
- A CLI result does not create a runtime-enforcement claim. Four governance modes and five integration patterns stay as approved. `GK-ADR-021`, `GK-ADR-022`.
- The product is judged by discovered, governed, and enforced activity, not by the number of agents registered in the portal or listed by a CLI. Blueprint section 22. `GK-REQ-0012`.
- Coverage is reported against discovered activity. Blueprint section 18.
- The CLI uses the same governance decisions, identity checks, and fail-closed rules as the portal and the REST API. `GK-ADR-001`, `GK-ADR-009`, `GK-ADR-013`, `GK-ADR-023`, `GK-E-SVC-001`, `GK-E-SVC-017`.
- The CLI does not execute downstream tools. `GK-B-CMP-001`. A REST or CLI success does not authorise downstream execution by itself. `GK-E-SVC-017`.
- Proposed Governance MCP Server product tool names stay proposed. This design does not reuse those names as locked CLI command names. `GK-ADR-031`, `GK-C-OQ-001`.
- Exact REST URL paths stay unlocked. `GK-E-OQ-010`. This design does not invent a URL.
- No HMAC key, credential value, rate, budget, URL, date, or error code is invented.
- Section 11 technologies stay recommendations. `GK-ADR-027`. This draft does not select a CLI language or a core stack.
- The CLI is not a client mandate. Governed teams may keep their language, framework, model provider, cloud, agent architecture, and deployment model. `GK-ADR-010`.

The command-line interface is an experience surface beside the governance portal. It calls control-plane services. It does not sit on the runtime data plane. `GK-E-DU-001`, `GK-ADR-002`.

Owner of this draft surface is the platform operator, the same owner as the portal service. `GK-E-SVC-001`. The client remains accountable for tenant policy. `GK-ADR-035`.

---

## 2. Same decisions, identity, and fail-closed rules

Every CLI operation that carries a governance decision uses the shared governance intelligence engine and Governance Integration Contract `0.1.0`. `GK-ADR-001`, `GK-ADR-009`. Decision values stay `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, and `INDETERMINATE`. `INDETERMINATE` is not `ALLOW`.

Identity checks match the portal and the REST API:

- The caller is authenticated before a privileged operation. `GK-ADR-013`, artefact E section 3.
- Tenant, role, and scope are checked. Cross-tenant access is denied. `GK-ADR-011`, `GK-A-AC-024`.
- An approver cannot approve outside granted authority. Artefact E, `GK-E-SVC-001`.
- Human, agent, client, and workload identities stay distinct. One shared runtime account is not used for every agent. `GK-ADR-013`.
- On an HTTP path that presents a bearer token, the inbound token is not forwarded. `GK-ADR-004`. The CLI does not call a downstream resource server. If a later CLI transport uses HTTP authorization, that inbound token is still not passed to a downstream resource server. HTTP bearer rules are not copied onto stdio. `GK-ADR-037`, `GK-ADR-041`. The approved HTTP credential pieces stay MCP Bearer and RFC 8693. This draft does not invent a CLI credential type.
- A missing or invalid caller identity does not produce `ALLOW`. Artefact N, `GK-N-STY-007`.

Fail-closed rules match the portal and the REST API:

- If identity, audience, scope, policy, manifest, or downstream-authorisation checks cannot complete, the governed action is not allowed. `GK-ADR-023`. A CLI operation is not allowed when a mandatory check for that operation cannot complete.
- A mandatory check that cannot complete does not apply a privileged change. Artefact E, `GK-E-SVC-001`: an operator request times out without applying a partial privileged change.
- A timeout is not treated as allow. Artefact E section 3.
- An unsupported contract version is rejected and is not evaluated as `0.1.0`. `GK-D-NEG-004`.
- An unsigned bundle is not activated. `GK-ADR-018`, `GK-ADR-035`.
- Undefined, missing, unverifiable, expired, or revoked policy must not become `ALLOW`. `GK-ADR-035`.

A CLI query or REST-equivalent call uses `enforcementClaim` of `none`. Runtime enforcement is recorded only for a controlled path that received the traffic. `GK-ADR-021`, `GK-N-STY-001`.

Default CLI output stores or shows metadata and references. Full prompts and payloads are not shown by default. `GK-ADR-014`.

---

## 3. What is drafted

No release, URL, executable name, or hosting address is stated in the sources. None is invented. The approved documents do not name CLI commands. The working blueprint names proposed command names as drafted text. Those names are not approved. This draft therefore proposes one command name for each covered capability. Each proposed name uses the capability word already used for the portal. Each name is proposed for review on 24 December 2026. None is approved. Flags stay unnamed. The executable name stays unnamed.

| ID | Capability | Proposed command | Status |
| --- | --- | --- | --- |
| `GK-CLI-001` | Inventory | `inventory` | Proposed for review on 24 December 2026. Not approved. |
| `GK-CLI-002` | Policy | `policy` | Proposed for review on 24 December 2026. Not approved. |
| `GK-CLI-003` | Approvals | `approvals` | Proposed for review on 24 December 2026. Not approved. |
| `GK-CLI-004` | Audit | `audit` | Proposed for review on 24 December 2026. Not approved. |
| `GK-CLI-005` | Incidents | `incidents` | Proposed for review on 24 December 2026. Not approved. |
| `GK-CLI-006` | Reporting | `reporting` | Proposed for review on 24 December 2026. Not approved. |
| `GK-CLI-007` | Administration | `administration` | Proposed for review on 24 December 2026. Not approved. |

These proposed names are CLI command names. They are not MCP methods. They are not the proposed Governance MCP Server product tool names. `GK-ADR-031`, `GK-C-OQ-001`. They do not lock REST URL paths. `GK-E-OQ-010`.

| Surface | Source used as design basis | Who uses it | Enforcement claim |
| --- | --- | --- | --- |
| Command-line interface | This draft. Portal capabilities from blueprint section 4 and `design-portal-and-dashboard.md`. Control-plane rules from artefacts B, E, and F. | Same roles as the portal, section 4 of this document | None. Views and commands only. |
| Governance portal | `design-portal-and-dashboard.md` | Roles in that document | None. Unchanged by this draft. |
| REST API | `GK-B-CMP-006`, `GK-E-SVC-017` | Systems without MCP | `none` for a query or REST-equivalent call. The REST API and language SDK pattern is `sdk-integrated` unless a controlled path also exists. `GK-ADR-022`. The CLI is not that pattern. |

The CLI is not a substitute for the MCP Gateway or the managed bridge. A command-line success is not gateway enforcement. The CLI is not a bypass control. It does not close an uncovered path. `GK-ADR-008`.

---

## 4. Who uses each command group

Roles are the artefact A personas and the artefact O roles. No new role is invented. A caller sees only the tenant and assets that caller is allowed to see. Cross-tenant read is denied. `GK-ADR-011`. The isolation test bar stays open. This design does not set it.

| Role | Command groups |
| --- | --- |
| AI solution developer | Inventory for assets that role may see; onboarding records already named in `design-onboarding.md` |
| Agent business owner | Inventory; reporting of recorded assessments |
| Security architect | Audit; administration views of identity and bypass status |
| Human approver | Approvals |
| Compliance auditor | Audit; reporting of control-mapping views |
| Platform operator | All operational groups, including incidents, reporting, and administration |
| MCP server or tool owner | Inventory of MCP registry fields the portal already names |
| Risk owner | Policy approval; reporting |
| Enterprise architect | Reporting; administration of organisational scope |

---

## 5. Command groups

Each group names the portal capability it covers, the proposed command, the control-plane service it calls, and the result it may return. Each command name is proposed for review on 24 December 2026. None is approved.

### GK-CLI-001 — Inventory

- **Proposed command:** `inventory`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability “inventory”. Blueprint section 4. Modules `GK-PORTAL-002` and `GK-PORTAL-004`. Service `GK-E-SVC-005`.
- **Operations:** Read or record inventory fields already named in `GK-G-ENT-003` and `GK-G-ENT-004`: agents, models, MCP servers, tools, owners, versions, lifecycle status, governance mode, integration pattern, contract version, and uncovered paths. Lifecycle statuses stay Registered, Assessed, Approved, Certified, Monitored, Restricted, Suspended, and Retired. Approved and Certified stay distinct. `GK-ADR-019`.
- **Mode labels:** `advisory`, `sdk-integrated`, `gateway-enforced`, or `observability-only`. `GK-A-FR-006`.
- **Model rows:** Show model identity only where it is observable. Otherwise the output says the model identity is not observed.
- **Does not:** Label an uncontrolled path runtime-enforced. Invent a discovery method. `GK-REQ-0138` stays a gap.
- **Fail closed:** An unauthenticated or cross-tenant inventory request is denied. It does not return another tenant’s assets.

### GK-CLI-002 — Policy

- **Proposed command:** `policy`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability “policy authoring”. Blueprint section 4. Module `GK-PORTAL-003`. Services `GK-E-SVC-006` and `GK-E-SVC-016`.
- **Operations:** Author, test, approve, version, publish, and roll back policy. Show active policy version, test-result reference, signed bundle reference, signature status, and activation result.
- **Ownership:** The platform operator authors, tests, and publishes after the risk owner approves. The author does not publish alone. Publication uses maker-checker. The security architect is consulted where the policy changes identity, bypass, fail-closed, human-approval, or evidence behaviour. `GK-ADR-035`.
- **Engine:** The selected engine is OPA/Rego. Cedar is not selected. The CLI does not offer Cedar as the selected engine.
- **Activation:** The CLI may distribute an already approved, signed policy bundle. It does not activate an unsigned bundle. `GK-ADR-018`.
- **Does not:** Invent a numeric risk threshold. None is stated.

### GK-CLI-003 — Approvals

- **Proposed command:** `approvals`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability “approvals”. Blueprint section 4. Module `GK-PORTAL-005`. Approval centre.
- **Operations:** Show transaction details, approver authority, delegation, escalation, expiry, and decision evidence. Submit an approval decision for one exact transaction. Binding fields are those in `GK-G-ENT-008` and blueprint section 8.
- **Binding:** One approval authorises one transaction. A blanket or reusable approval is rejected. A null digest is not a binding. `GK-ADR-006`, artefact D, artefact F `GK-F-CTL-005`.
- **Invalidation:** A changed bound parameter or context is shown as an invalidated approval. `GK-ADR-006`.
- **Limit:** An approval recorded through the CLI does not enforce a pause on a path that is not controlled. Product HITL is not MCP elicitation.
- **Fail closed:** An approver outside granted authority is denied. A missing approval binding is not treated as approval. A missing, expired, revoked, reused, or invalidated approval does not become `ALLOW`.

### GK-CLI-004 — Audit

- **Proposed command:** `audit`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability “audit”. Blueprint section 4. Module `GK-PORTAL-008`. Evidence fields in `GK-G-ENT-011` and the artefact D evidence-reference fields.
- **Operations:** Search recorded events. Show integrity verification result, retention state, and controlled export. Show the default audit retention period of 7 years, or the configured period, and show archive after that period. Show key ownership, residency, and storage product as unset.
- **Digest:** A matching manifest hash is shown as integrity evidence. It is not shown as proof that the tool is safe. `GK-ADR-007`. Digest proof that needs the unnamed HMAC key is shown as incomplete.
- **Does not:** Show full prompts or payloads by default. `GK-ADR-014`. Invent a key owner, region, or storage product. The default audit retention period is 7 years and is configurable.
- **Custody:** Runtime capture stays separate from control-plane evidence custody. `GK-ADR-032`. The CLI does not rewrite evidence history.

### GK-CLI-005 — Incidents

- **Proposed command:** `incidents`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability “incidents”. Blueprint section 4. Module `GK-PORTAL-009`. Incident fields in `GK-G-ENT-010`.
- **Operations:** Show alerts, containment, investigation, remediation, and lessons learned. Show whether suspension was applied on a controlled path and whether an uncontrolled path was reported.
- **Limit:** Suspension is shown as prohibiting execution on controlled paths. An uncontrolled path is shown as uncovered. `GK-REQ-0109`.
- **Does not:** Invent a duration target. Artefact Q states none.

### GK-CLI-006 — Reporting

- **Proposed command:** `reporting`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability “reporting”. Blueprint section 4. Modules `GK-PORTAL-001`, `GK-PORTAL-006`, and `GK-PORTAL-007`. Dashboard rules in `design-portal-and-dashboard.md`.
- **Operations:** Show inventory counts, risk posture from recorded assessments, coverage figures, exceptions, gateway health, decisions, latency, blocked calls, and integration status, using only recorded signals.
- **Measures:** `GK-Q-OUT-001` to `GK-Q-OUT-012` are shown as missing until a baseline and a result exist. Coverage uses discovered activity. A rate calculated only among registered agents is not shown as success. `GK-REQ-0152`.
- **Gates:** Each programme gate is shown as not passed. The reconciled gate model is shown as not approved. `GK-M-OQ-001`.
- **Honest label:** A blocked call is counted as prevention only when it was blocked at an enforcement boundary. `GK-Q-OUT-007`.
- **Does not:** Invent a baseline, result, date, or budget. Display a registered-agent count as success.

### GK-CLI-007 — Administration

- **Proposed command:** `administration`. Proposed for review on 24 December 2026. Not approved.
- **Covers:** Portal capability named through the admin console and module `GK-PORTAL-010`. Blueprint section 4. Artefact O section 7.
- **Operations:** The same administration commands the portal design already names, all tenant-scoped:
  - Record or update tenant configuration, organisational scope, and roles.
  - Record an integration registration: pattern, mode, contract version, and uncovered paths.
  - Distribute an already approved, signed policy bundle. The CLI does not activate an unsigned bundle.
  - Show residency, key ownership, and retention as open until those values are decided.
- **Branding:** Fields named by artefact O section 7 may be recorded when a client supplies them. No client name, logo, or region is invented. The default audit retention period is 7 years and is configurable.
- **Limit:** A CLI administration command is not isolation. Authorisation is enforced by the control-plane services. `GK-ADR-011`.
- **Fail closed:** A timed-out or unauthenticated administration mutation does not apply a partial privileged change. Artefact E, `GK-E-SVC-001`.

**Command-group count:** 7.

---

## 6. Mapping to the portal and the REST API

| Portal capability | Portal module or surface | CLI group | Proposed command | REST or control-plane basis already named |
| --- | --- | --- | --- | --- |
| Inventory | `GK-PORTAL-002`, `GK-PORTAL-004` | `GK-CLI-001` | `inventory`. Proposed for review on 24 December 2026. Not approved. | `GK-E-SVC-005`. REST “Read inventory mode” is a proposed operation. Exact URL paths are not locked. |
| Policy | `GK-PORTAL-003` | `GK-CLI-002` | `policy`. Proposed for review on 24 December 2026. Not approved. | `GK-E-SVC-006`, `GK-E-SVC-016`. |
| Approvals | `GK-PORTAL-005` | `GK-CLI-003` | `approvals`. Proposed for review on 24 December 2026. Not approved. | REST “Read approval” and “Submit approval decision” are proposed operations. Exact URL paths are not locked. |
| Audit | `GK-PORTAL-008` | `GK-CLI-004` | `audit`. Proposed for review on 24 December 2026. Not approved. | REST “Read evidence reference” is a proposed operation. Exact URL paths are not locked. |
| Incidents | `GK-PORTAL-009` | `GK-CLI-005` | `incidents`. Proposed for review on 24 December 2026. Not approved. | Incident fields already named in `GK-G-ENT-010`. |
| Reporting | `GK-PORTAL-001`, `GK-PORTAL-006`, `GK-PORTAL-007`, dashboards | `GK-CLI-006` | `reporting`. Proposed for review on 24 December 2026. Not approved. | Dashboard display rules in `design-portal-and-dashboard.md`. |
| Administration | `GK-PORTAL-010`, admin console | `GK-CLI-007` | `administration`. Proposed for review on 24 December 2026. Not approved. | Admin console commands in `design-portal-and-dashboard.md` section 6. |

The CLI does not add operations that the portal and the approved control plane do not already name. Developer-portal screens stay in the portal design. This draft does not invent a separate CLI onboarding vocabulary.

---

## 7. Open items this draft leaves open

- Approval of the proposed command names `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, and `administration`. Each name is proposed for review on 24 December 2026. None is approved.
- Flags and executable name. No source names them.
- CLI credential type and how a terminal session obtains an operator credential. No source names a CLI credential. Approved HTTP and stdio credential pieces are not copied onto an unnamed CLI credential.
- CLI transport: whether the CLI calls REST, the Governance MCP Server, or both. REST and MCP are approved surfaces. A CLI binding to either is not approved by this draft.
- REST URL paths. `GK-E-OQ-010`.
- Proposed Governance MCP Server product tool names. `GK-C-OQ-001`.
- CLI error codes. No source names them. Gateway error codes for out-of-scope rejection and the 2025-11-25 unknown-method code stay unnamed.
- CLI language and packaging. `GK-ADR-027` leaves the core stack unselected. Section 11 recommends React + TypeScript for the portal, not for a CLI.
- Portal URL, release name, and publication date.
- Discovery method for coverage denominators.
- Baselines and results for `GK-Q-OUT-001` to `GK-Q-OUT-012`.
- Isolation test bar.
- HMAC key, key owner, and key store.
- Key ownership, residency, and storage product. Audit retention default is 7 years, configurable, then archive.
- Telemetry-only time limit.
- Bridge credential model, process supervision, and failure behaviour.
- Offline revocation channel.
- Numeric rates, budgets, and thresholds.

## 8. Implementation readiness

Drafted for review on 24 December 2026. Not approved. No test has been run. No programme gate has passed.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Seven command groups for inventory, policy, approvals, audit, incidents, reporting, and administration | Drafted for review. Proposed commands: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, `administration`. | Review is not complete. Each command name is proposed for review on 24 December 2026. None is approved. |
| Proposed command names | Drafted for review | Not approved. Flags and the executable name stay unnamed. |
| Shared decision, identity, and fail-closed rules | Drafted for review. The rules are the approved portal and REST rules, restated for the CLI. | A production isolation claim stays blocked on the isolation test bar. |
| Reporting display of missing measures and unpassed gates | Drafted for review for the display rule: show Missing, and show each gate as not passed | Measured baselines and results stay blocked. None exist. Discovery coverage stays blocked on the unspecified discovery method. |
| CLI credential, executable name, flags, transport binding, and error codes | Implementation-blocked | No source names them. None are invented. The proposed command names do not fill these items. |
| Retention, key ownership, residency, and storage product shown as unset | Drafted for review to display them as unset | Configuring those values stays blocked. They are not set. |
| Digest proof that needs the HMAC key | Implementation-blocked | HMAC key, key owner, and key store stay unnamed. |
