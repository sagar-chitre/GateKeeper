# Audit retention reference

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Recorded on 24 December 2026. The default audit retention period is 7 years. The period is configurable. After that period, audit files are archived.
**Date:** 24 December 2026
**Inputs:** `artefact-g-data-evidence-model.md`; `architectural-decisions.md`; `design-portal-and-dashboard.md`; `requirements-traceability-matrix.md`.
**This document does not invent key ownership, residency, the evidence storage product, the archive storage product, or a retention period for records that are not audit files.**

---

## 1. Decision

On 24 December 2026 the default audit retention period was set to 7 years. The period is configurable. A deployment may set a different period. After the configured period, audit files are archived.

This decision is `GK-ADR-045`. It does not rewrite `GK-ADR-032`. Key ownership, residency, and the exact evidence storage product stay open. The archive storage product stays unnamed.

A 7-year figure appears in some financial record rules. It is not a single rule for every financial firm or every jurisdiction. The default here is the recorded platform default. A configured period may be longer or shorter where the deployment requires it.

---

## 2. What an audit file is

An audit file is an evidence record for a production governed path, and an approval or decision record kept so that evidence can be correlated.

| Record | Audit file | Default retention | After the period |
| --- | --- | --- | --- |
| Evidence | Yes | 7 years, configurable | Archive |
| Approvals | Yes. Kept for correlation with evidence. | 7 years, configurable | Archive |
| Decisions | Yes. Kept for correlation with evidence. | 7 years, configurable | Archive |
| Inventory, policy, and manifest version history | No. Not an audit file. | Period stays open. | Not set by this decision. |
| Runtime events | No. These are not the custody store. | Period stays open. Events may be shorter than evidence if the evidence record remains. | Not set by this decision. |
| Payload captures | Only when payload capture is explicitly configured. | When captured as evidence, the audit retention period applies. Otherwise period stays open. | Archive when the capture is an audit file. |

Default evidence stores metadata and references. Full prompts and payloads are not stored by default. `GK-ADR-014`.

The platform records actions on governed paths it actually sees. A query, a skipped software check, or traffic that bypasses the platform is not claimed as a controlled, evidenced action.

---

## 3. Actions recorded for audit

Artefact G already names these runtime events. They are the recorded actions used for audit correlation.

| Event | What it records |
| --- | --- |
| `request-received` | A request reached a governed path. |
| `decision-recorded` | The policy decision for that request. |
| `approval-changed` | An approval was recorded, expired, revoked, or invalidated. |
| `execution-recorded` | Execution on the gateway or bridge that handled the call. |
| `evidence-handoff` | Evidence handoff succeeded or failed. |
| `incident-recorded` | An incident was recorded. |
| `assurance-finding` | A behaviour-assurance finding. Detection is not the allow or deny authority. |
| `coverage-gap` | Traffic was unmediated or bypassed. |

No event type is an MCP method.

---

## 4. Retention and archive rules

1. The default audit retention period is 7 years.
2. The period is configurable. The configured value is the period used by that deployment.
3. During the period, evidence stays retention-locked for the integrity bar. `GK-ADR-024`.
4. Deletion before the configured period is not performed.
5. After the configured period, audit files are archived.
6. Archived audit files remain available for independent verification and authorised auditor export.
7. The archive storage product stays unnamed. Do not invent it.
8. Key ownership and residency stay open. `GK-G-OPEN-002`, `GK-G-OPEN-003`.
9. A legal hold, if later required, is not invented here.
10. How long an archived audit file is kept after archive is not set by this decision.

---

## 5. What stays open

- Key ownership.
- Residency.
- The exact evidence storage product.
- The archive storage product.
- Retention periods for inventory, policy, manifests, and runtime events, where those records are not audit files.
- How long archived audit files are kept after archive.
- The telemetry-only time limit. `GK-ADR-043`.
