# Missing-design index

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open. The CLI rows added on 24 December 2026 are drafted for review and are not approved.
**Date:** 22 December 2026. CLI addition dated 24 December 2026.
**Source of gaps:** Blueprint scope comparison, and the blueprint v4 sections that comparison named.
**Rule:** A recommendation was used only where the blueprint or an approved GateKeeper document stated one. Otherwise the item stayed open. No value was invented. Review completion does not close an open query, and it does not claim a test, a certification, or a passed gate.

---

## Gaps and where they are covered

| Gap | File that now covers it | Recommendation used, or item left open |
| --- | --- | --- |
| Dashboard, including what it tracks | `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` | Recommendation used: blueprint sections 4, 17, 18, and 22. Baselines and results stayed open. No baseline or result exists. |
| Ten section 17 portal modules | `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` | Recommendation used: blueprint section 17 module list, adopted as the module set. |
| Admin console | `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` | Recommendation used: blueprint section 4 names the admin console. |
| Developer portal | `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` and `C:\Users\Me\Documents\GateKeeper\design-onboarding.md` | Recommendation used: blueprint section 25. |
| Portal technology | `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` | Recommendation used as design basis only: blueprint section 11, React + TypeScript. `GK-ADR-027` is not rewritten into a mandatory stack. |
| Governance portal reduced responsibility list | `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` | Recommendation used: blueprint section 4 responsibilities. |
| Rate limiting | `C:\Users\Me\Documents\GateKeeper\design-runtime-controls.md` | Control design adopted from blueprint sections 4 and 26. Numeric rate left open. No rate is stated. |
| Action budgets | `C:\Users\Me\Documents\GateKeeper\design-runtime-controls.md` | Control design adopted from blueprint sections 7 and 26. Numeric budget and window left open. |
| Output validation | `C:\Users\Me\Documents\GateKeeper\design-runtime-controls.md` | Duty adopted from blueprint section 4.2. Rule when no output schema is available left open. |
| Agent-pattern coverage table | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` and artefact A section 11.2 | Recommendation used: blueprint section 3.1 pattern list. |
| Non-goals list | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` and artefact A section 11.1 | Recommendation used: blueprint section 1.2. |
| Twelve governance domains | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` | Recommendation used: blueprint section 26. Owners taken from artefact O roles. |
| Model governance | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` | Recommendation used: blueprint section 26, limited to observable model identity and change. Unobserved identifiers left open. |
| Policy-pack model | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` | Recommendation used: blueprint section 26.1 pack names. Numeric thresholds left open. |
| Control Mapping entity | Artefact G Control Mapping section, `GK-G-ENT-012`, and `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` | Recommendation used: blueprint section 10 fields, and artefact O status values. No framework assessed. |
| Manifest change-class table | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` | Classes already approved in artefact F and artefact G. Restated as a table. |
| Vulnerability revalidation | `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md` and `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md` | Duty adopted from blueprint section 6. Scanner product, severity time, and SBOM left open. |
| Onboarding journey | `C:\Users\Me\Documents\GateKeeper\design-onboarding.md` | Recommendation used: blueprint sections 3.3 and 25. |
| Sample configurations | `C:\Users\Me\Documents\GateKeeper\design-onboarding.md` | Recommendation used: blueprint section 25. Client values left blank. |
| Client onboarding guide | `C:\Users\Me\Documents\GateKeeper\design-onboarding.md` | Recommendation used: blueprint section 25.1 scenarios. |
| Conformance-test pack | `C:\Users\Me\Documents\GateKeeper\design-onboarding.md` | Checks adopted from blueprint section 25 and existing artefact L and K tests. No test result. |
| Agent-platform integrations | `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md` | Adapter design only. Named platforms remain examples. Certification left open. `GK-REQ-0117` stays `gap`. |
| Developer platforms | `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md` | Adapter design only. Not certified. |
| Data platforms, messaging, SaaS tools | `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md` | Adapter design only, through the five approved patterns. Not certified. |
| SOAR | `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md` | Adapter design only. Not certified. |
| Vulnerability management | `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md` | Adapter design only. Not certified. |
| Hosting reference architectures | `C:\Users\Me\Documents\GateKeeper\design-hosting-reference-and-network-views.md` | Recommendation used: blueprint sections 24 and 24.2, and approved `GK-ADR-039`. Regions and key owners left open. |
| Network views for the five integration patterns | `C:\Users\Me\Documents\GateKeeper\design-hosting-reference-and-network-views.md` | Sequence views remain in artefact B. Network views added. Bridge credentials left open. |
| Sizing methodology | `C:\Users\Me\Documents\GateKeeper\design-hosting-reference-and-network-views.md` | Recommendation used: blueprint section 30, quantify only after workload inputs. No sizing number. |
| Section 30 deliverable register | Artefact M section 30 traces | Locations recorded. Review completed. No gate has passed. |
| Backlog stories for portal and the other missing capabilities | Artefact N section 6 | Review completed. Stories that need an unset rate or budget stay implementation-blocked. |
| README and architecture diagram omit the portal | `C:\Users\Me\Documents\GateKeeper\README.md` and `C:\Users\Me\Documents\GateKeeper\architecture-diagram.md` | Published summary now includes the portal. Review completed by the enterprise architect on 22 December 2026. |
| Matrix rows confirmed while named evidence was missing | `C:\Users\Me\Documents\GateKeeper\requirements-traceability-matrix.md` notes, plus the evidence in artefacts A, C, F, and G | Evidence added. Status left `confirmed` because the design could be written without an invented value. Review completed. |
| Stale programme-plan sentence that the privileged-action catalogue is still open | Artefact M correction note | Later approved `GK-ADR-036` is the governing statement. The approved sentence was not silently rewritten. Review completed. |
| Branding and report templates | Portal administration module in `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md` | Fields named by artefact O section 7. No client brand value and no template layout invented. |
| Command-line interface for portal capabilities | `C:\Users\Me\Documents\GateKeeper\design-cli.md` | The working blueprint now names a CLI as drafted text for review on 24 December 2026. That text is not approved. No approved decision names a CLI. Drafted for review on 24 December 2026. Not approved. Uses portal capabilities and approved fail-closed, identity, non-passthrough, bypass, and HITL decisions. The CLI transport binding stays open. Proposed commands, each proposed for review on 24 December 2026 and not approved: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, `administration`. Flags, executable name, CLI credential type, CLI transport binding, and CLI error codes left open. |

---

## Items that stayed open

| Item | Why it stayed open |
| --- | --- |
| HMAC key, key owner, and key store | No source names them. Not invented. |
| Bridge credential model, process supervision, and failure behaviour | `GK-ADR-037` leaves them undesigned. Credentials not invented. |
| Key ownership, residency, storage product, and archive storage product | No source sets them. Not invented. Audit retention default is 7 years, configurable, then archive. |
| Telemetry-only time limit | `GK-ADR-043` leaves it unset. |
| Gateway error codes for out-of-scope rejection and 2025-11-25 unknown method | No citation names them. |
| Proposed Governance MCP tool names | Still proposed. `GK-ADR-031`. |
| Isolation test bar | No source states the bar. |
| Discovery method, legal basis, and data sources | `GK-REQ-0138` remains `gap`. |
| Workload and capacity inputs, sizing numbers | Section 30 forbids invented sizing. |
| Programme start date, calendar dates, and budget | Not stated. |
| Success-measure baselines and results | Artefact Q records that none exist. |
| Numeric rate limits, action budgets, risk thresholds, and cost budgets | Not stated. |
| Output-validation rule when no output schema is available | Blueprint says validate outputs and records output schema where available. It does not state the unavailable-schema rule. |
| Offline revocation channel | `GK-ADR-040` leaves it undesigned. |
| Recertification interval, support window, severity times, SBOM | Not stated, or artefact P records that no SBOM has been produced. |
| Adapter certification for named products | No path has been certified. Designs do not claim certification. |
| Reconciled gate model | `GK-M-OQ-001` remains open. No gate has passed. |
| Core stack beyond the portal design basis | `GK-ADR-027` leaves section 11 unselected as a locked stack. |
| CLI command names | Proposed for review on 24 December 2026: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, `administration`. Not approved. |
| CLI flags, executable name, credential type, transport binding, and error codes | No source names them. `design-cli.md` was drafted for review on 24 December 2026 and is not approved. |

Approved decisions were not reopened: OPA/Rego, signed bundle activation, fail-closed, the four governance modes and the runtime-enforced claim rule, and the five integration patterns.

## Implementation readiness after review

Review completed by the enterprise architect on 22 December 2026.

Implementation ready, where the design itself is complete: portal modules and dashboard display rules; rate-limit and action-budget control rules without numeric values; output validation when an approved schema exists; non-goals, agent patterns, governance domains, policy-pack lifecycle, Control Mapping, and change classes; onboarding steps, blank samples, and the client guide; optional adapter designs; hosting reference descriptions, network views, and the sizing methodology.

Implementation-blocked: numeric rates, budgets, thresholds, and cost budgets; measure baselines and results; discovery method; telemetry time limit; bridge credentials; HMAC key; key ownership, residency, storage product, and archive storage product; unnamed error codes; isolation test bar; workload and sizing numbers; programme dates and budget; portal URL, release name, and publication date; output validation when no output schema is available; conformance results; adapter certification; offline revocation channel; recertification interval; support window; severity times; SBOM; reconciled gate model. No test has been run. No adapter is certified. No gate has passed.

CLI draft, 24 December 2026, not approved: `design-cli.md` covers inventory, policy, approvals, audit, incidents, reporting, and administration. Proposed commands, each proposed for review on 24 December 2026 and not approved: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, `administration`. Those command groups are drafted for review. They are not implementation ready as an approved design. Flags, executable name, CLI credential type, CLI transport binding, and CLI error codes stay implementation-blocked. Existing open queries stay open.
