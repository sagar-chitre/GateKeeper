# Runtime controls: rate limiting, action budgets, and output validation

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open.
**Date:** 22 December 2026
**Inputs:** Blueprint v4 sections 4, 4.2, 6, and 7; artefact C; artefact F; artefact H; `architectural-decisions.md`.
**This document does not invent a rate, a budget, an error code, or an HMAC key.**

Identifiers: `GK-RTC`.

---

## 1. Scope

These controls apply on a controlled path: MCP Gateway-routed traffic that reaches the gateway, and managed-bridge traffic that the bridge mediates. They do not claim to stop a call the controlled path never receives. `GK-ADR-008`, `GK-ADR-037`.

Gateway enforcement scope stays `tools/list` and `tools/call`, including baseline comparison. `GK-ADR-042`. A protocol-valid out-of-scope method is rejected and not forwarded. The error code stays unnamed. `GK-ADR-044`.

Mandatory checks fail closed. `GK-ADR-023`.

---

## 2. GK-RTC-001 — Rate limiting

**Requirement:** Blueprint section 4, runtime-enforcement layer, names rate limiting. `GK-REQ-0053`. Blueprint section 26 names rate limits under runtime action governance.

**Design:**

1. On a controlled path, before downstream `tools/call`, the enforcement point evaluates the configured rate limit for the tenant, agent, tool, and action.
2. The limit value is client configuration. No numeric rate is stated in the blueprint or the approved set. None is invented here. Until a value is configured, the rate-limit check has no numeric ceiling to apply. The absence of a configured ceiling is recorded. It is not treated as an invented default rate.
3. A call that exceeds a configured rate is not allowed. The decision is `DENY` or `QUARANTINE` according to the activated policy. It is not `ALLOW`.
4. If the rate state needed for a configured limit cannot be read, the mandatory check cannot complete. The call is not allowed. `GK-ADR-023`.
5. A rate limit on a query, SDK, or telemetry path is not runtime prevention. Those paths keep `enforcementClaim` `none`.
6. The product denial uses the proposed artefact C mapping: a protocol-valid `tools/call` result with `isError` set. That mapping stays open under `GK-C-OQ-001`. No new MCP error code is allocated.

**Evidence:** Record the limit identifier, the observed count state, the decision, and the correlation identifier. Do not store the full payload by default. `GK-ADR-014`.

**Open:** The numeric rate for any tenant, agent, tool, or action.

---

## 3. GK-RTC-002 — Action budgets

**Requirement:** Blueprint section 7 names action budgets as a control for excessive autonomy. `GK-REQ-0103`. Blueprint section 26 names action budgets under risk and autonomy governance. Artefact H names action constraints. The approved starter catalogue requires a controlled path when a production action runs with high autonomy and no human approval. `GK-ADR-036`.

**Design:**

1. An action budget is a configured ceiling on governed actions for an agent, tool, or action class, over a configured window.
2. No numeric budget and no window length are stated in the sources. None is invented. A budget with no configured value is unset. An unset budget is not filled with a default number.
3. On a controlled path, a call that would exceed a configured budget is not allowed. The decision is `DENY`, `REQUIRE_HITL`, or `QUARANTINE` according to the activated policy.
4. High autonomy with no human approval remains a privileged class. `GK-ADR-036`. A budget does not replace that controlled-path rule.
5. Emergency suspension remains available. Suspension stops controlled paths and reports uncontrolled paths as uncovered. `GK-REQ-0109`.
6. If budget state cannot be read for a configured budget, the call is not allowed.

**Evidence:** Record budget identifier, configured ceiling where one exists, decision, and whether suspension was applied.

**Open:** Numeric budget, window, and any default ceiling.

---

## 4. GK-RTC-003 — Output validation

**Requirement:** Blueprint section 4.2 requires the gateway to validate outputs and capture execution evidence. `GK-REQ-0044`. Artefact C step 11 says “Validate the output as a product control.” Manifest records include output schema where available. `GK-F-CTL-004`.

**Design, at the level the blueprint requires:**

1. After a downstream `tools/call` returns, and before the gateway reports a successful governed execution, the enforcement point validates the output.
2. Where the approved baseline contains an output schema, the output is validated against that approved schema.
3. Where the approved baseline contains no output schema, schema validation cannot be performed. The record states that the output schema was unavailable. The sources do not say whether an unavailable output schema blocks the return. That rule stays open. It is not invented.
4. Output validation includes the data obligations already designed in `GK-F-CTL-006`: classification, minimisation, and sensitive-field restriction. A prohibited egress in the returned output is not reported as a successful governed execution on a controlled path.
5. If required output validation cannot complete, the outcome is not reported as a successful governed execution. Required evidence is still handed off durably before a successful governed outcome is acknowledged. `GK-ADR-032`.
6. A matching output does not prove the tool is safe. `GK-ADR-007`.
7. Output validation on the bridge applies only to mediated traffic. Unmediated traffic is uncovered.
8. No output schema, field list, or error code is invented here. Product tool names stay proposed. `GK-ADR-031`.

**Evidence:** Record validation result: matched approved schema, failed approved schema, or schema unavailable. Record the correlation identifier. Do not store the full payload by default.

**Open:** Behaviour when the approved baseline has no output schema. HMAC key, if a later digest of the output is required. The published digest coverage does not add an output-digest field, and this design does not add one.

---

## 5. Placement in the gateway call

Artefact C section 7.4 remains the call sequence. This design adds two product checks to that sequence. It does not change the approved protocol behaviour.

- Before step 10, evaluate rate limit and action budget when those checks are configured.
- Step 11 is the output validation in section 4 of this document.

Argument validation remains artefact C step 6. That step is not redesigned here. The HMAC key stays unnamed.

---

## 6. Negative paths

| ID | Condition | Result |
| --- | --- | --- |
| GK-RTC-NEG-001 | Configured rate exceeded | Not `ALLOW`. No downstream success reported as governed allow. |
| GK-RTC-NEG-002 | Configured rate state unavailable | Not `ALLOW`. |
| GK-RTC-NEG-003 | Configured action budget exceeded | Not `ALLOW`. |
| GK-RTC-NEG-004 | Configured budget state unavailable | Not `ALLOW`. |
| GK-RTC-NEG-005 | Output fails the approved output schema | Not reported as successful governed execution. |
| GK-RTC-NEG-006 | Output schema unavailable | Recorded as unavailable. Blocking rule stays open. |
| GK-RTC-NEG-007 | Call never reaches the gateway or bridge | Not intercepted. Coverage marks it uncovered or a bypass control denies it. |

---

## 7. Open items

- Numeric rate limits.
- Numeric action budgets and windows.
- Output-validation rule when no output schema is available.
- Unnamed gateway error codes.
- HMAC key, key owner, and key store.

## 8. Implementation readiness

Review completed by the enterprise architect on 22 December 2026. No test has been run.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Rate-limit control rule, including fail closed when configured state cannot be read, and recording an unset ceiling | Implementation ready | Enforcing a numeric rate stays blocked until a rate is set. No rate is stated. |
| Action-budget control rule | Implementation ready | Enforcing a numeric budget stays blocked until a budget and window are set. None are stated. |
| Output validation against an approved output schema | Implementation ready | None for that case. |
| Output validation when no output schema is available | Implementation-blocked | The unavailable-schema rule is not stated. |
| Product denial mapping and gateway error codes | Implementation-blocked | `GK-C-OQ-001` and the unnamed error codes stay open. |
| Digest proof that needs the HMAC key | Implementation-blocked | HMAC key, key owner, and key store stay unnamed. |
