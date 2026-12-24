# Consistency and adversarial review

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Date:** 24 December 2026
**Status:** Review record. This file does not approve the CLI draft, close open queries, or reopen approved decisions.
**Scope:** Naming, scope, non-goals, and numbering across the blueprint, `README.md`, `architecture-diagram.md`, `architectural-decisions.md`, artefacts A through Q, the reviewed design files, `design-cli.md`, `acronyms.md`, `missing-design-index.md`, and `requirements-traceability-matrix.md`. Adversarial checks covered bypass boundaries, token passthrough, fail-closed defaults, and HITL binding.
**Rule:** A real inconsistency or architecture defect was corrected unless the fix would invent an unset value or reopen an approved decision. The saved blueprint cover stays Version 1.4.

---

## 1. Sources read

- `C:\Users\Me\Documents\GateKeeper\GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx`
- `C:\Users\Me\Documents\GateKeeper\README.md`
- `C:\Users\Me\Documents\GateKeeper\architecture-diagram.md`
- `C:\Users\Me\Documents\GateKeeper\architectural-decisions.md`
- `C:\Users\Me\Documents\GateKeeper\architecture-and-contract-consistency.md`
- Artefacts A through Q in `C:\Users\Me\Documents\GateKeeper`
- `C:\Users\Me\Documents\GateKeeper\design-portal-and-dashboard.md`
- `C:\Users\Me\Documents\GateKeeper\design-cli.md`
- `C:\Users\Me\Documents\GateKeeper\design-runtime-controls.md`
- `C:\Users\Me\Documents\GateKeeper\design-governance-catalogue.md`
- `C:\Users\Me\Documents\GateKeeper\design-onboarding.md`
- `C:\Users\Me\Documents\GateKeeper\design-enterprise-adapters.md`
- `C:\Users\Me\Documents\GateKeeper\design-hosting-reference-and-network-views.md`
- `C:\Users\Me\Documents\GateKeeper\missing-design-index.md`
- `C:\Users\Me\Documents\GateKeeper\acronyms.md`
- `C:\Users\Me\Documents\GateKeeper\requirements-traceability-matrix.md`

Blueprint extract on 24 December 2026: cover `Version 1.4 | 22 December 2026`. Footer `Enterprise Architecture Blueprint • Version 2.0 • 22 December 2026`. Filename remains v4.

---

## 2. Consistency and contradiction audit

### Checks that already agreed

- Product naming: GateKeeper and GateKeeper.AI are both used. README states that the artefacts also call the product GateKeeper.AI.
- Four governance modes: advisory, SDK-integrated, gateway-enforced, observability-only. Runtime-enforced is a claim, not a fifth mode. `GK-ADR-021`.
- Five integration patterns, each with an honest limit. `GK-ADR-022`. The CLI draft does not add a sixth pattern.
- Non-goals in `design-governance-catalogue.md` match blueprint section 1.2 and `GK-ADR-005`, `GK-ADR-008`, `GK-ADR-010`, and `GK-ADR-016`.
- Decision values remain `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, and `INDETERMINATE`. They are contract values, not MCP fields.
- Gateway enforcement scope remains `tools/list` and `tools/call` for traffic through the gateway or the bridge. `GK-ADR-042`.
- `acronyms.md` lists 74 acronyms. CI/CD and SSE stay open because they are ambiguous. The CLI expansion is cited as drafted blueprint text, not as an approved decision.
- Identifier families stay stable. CLI groups are `GK-CLI-001` to `GK-CLI-007`. CLI backlog addition uses `GK-N-EP-022` and `GK-N-STY-066` to `GK-N-STY-069`.

### Findings corrected

| ID | Finding | Correction |
| --- | --- | --- |
| C-01 | The working blueprint names a CLI as drafted text. `missing-design-index.md`, the matrix CLI note, `GK-REQ-0052`, `GK-REQ-0206`, and `design-cli.md` still said the blueprint does not name a CLI. | Those statements now say the working blueprint names a CLI as drafted text for review on 24 December 2026, that the text is not approved, and that no approved decision names a CLI. Approved requirement statements were not rewritten. |
| C-02 | `missing-design-index.md` called the approved mode model “the five governance modes as approved (four modes plus the runtime-enforced claim rule)”. Approved naming is four modes plus the claim rule. | The sentence now says four governance modes and the runtime-enforced claim rule. |
| C-03 | README called the experience layer the governance portal only, while the draft diagram and blueprint now also show a CLI. | README now says the approved experience layer is the governance portal. The CLI remains drafted and not approved. |
| C-04 | The draft diagram and README drawing showed `CLI --> REST` and `CLI --> GovMCP` while every CLI text left the transport binding open. That drawing invented a binding. | Those arrows were removed. The drawing places the CLI in the experience layer and does not draw a CLI transport binding. |
| C-05 | Artefact B still recorded `GK-ADR-038` as proposed, and said the enterprise architect kept it proposed, after that decision was approved. Artefacts M and N opened the same dependency cells with `Proposed.` | Those cells now record the approved status. The HMAC key stays unnamed. |
| C-06 | Artefact E recorded managed-bridge authentication as `Proposed.` after the credential type was named. | The cell now records Environment-retrieved stdio credential, and that the credential model, process supervision, and failure behaviour stay undesigned. |
| C-07 | `architectural-decisions.md` section 4 still said “decisions still proposed” and “These decisions are not locked”, while the index records 44 approved and 0 proposed. | The headings now record that those decisions were approved on 22 December 2026. |
| C-08 | Current-state citations still described the saved cover as Version 1.0 after the cover was saved as Version 1.4. | Current-state notes record cover Version 1.4. Historical C-01 and GK-ADR-034 citations of the 22 December 2026 cover Version 1.0 stay as the approval record. This does not reopen GK-ADR-034. |
| C-09 | Artefact N CLI story `GK-N-STY-066` said exact typed command strings stay open, while `design-cli.md` proposes command names. | The story now records the proposed names as proposed and not approved. Flags stay unnamed. |
| C-10 | The blueprint experience-layer table listed the CLI without saying the CLI text is drafted and not approved. | The table cell now marks the CLI as drafted for review on 24 December 2026 and not approved. Cover remains Version 1.4. |

### Findings left uncorrected

| ID | Finding | Why it was left |
| --- | --- | --- |
| L-01 | Blueprint footer still reads Version 2.0 while the saved cover reads Version 1.4. Filename remains v4. | The instruction was to keep the saved cover Version 1.4. Changing the footer would invent a version mark that no source sets. Historical C-01 stays. |
| L-02 | Approved requirement statements `GK-REQ-0052` and `GK-REQ-0206` still name the portal surfaces and do not name a CLI. | Rewriting an approved requirement statement would reopen the approved requirements baseline. Notes record the CLI draft. |
| L-03 | Approved artefacts A, B, E, and the approved portal design still omit the CLI. Artefact B’s approved logical drawing still shows only the governance portal in the experience layer. | Adding the CLI into those approved texts would treat an unapproved draft as approved design. The published diagram and README carry the draft CLI box. |
| L-04 | Companion paths in several approved files still point at `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/...`. | Those paths are historical companion citations. Replacing them is not required to resolve a product contradiction, and the files in this repository remain the working set. |
| L-05 | `architecture-and-contract-consistency.md` still contains historical scope statements from the earlier A–D validation. | That file is a dated validation report. It is not rewritten as a new approval. |
| L-06 | Open values stay open: HMAC key, key owner, and key store; retention, key ownership, residency, and storage product; telemetry-only time limit; bridge credential model, process supervision, and failure behaviour; offline revocation channel; out-of-scope and 2025-11-25 error codes; proposed Governance MCP tool names; isolation test bar; CLI flags, executable name, credential type, transport binding, and error codes; numeric rates, budgets, and thresholds. | Filling any of these would invent an unset value. |

---

## 3. Adversarial architecture review

The review asked whether a caller can bypass a controlled path, pass an inbound token downstream, obtain allow from a failed mandatory check, or reuse or unbound a human approval.

### 3.1 Bypass boundaries

Approved position, still in force:

- The gateway enforces only traffic that reaches it. A remote HTTP gateway does not intercept unmediated stdio. `GK-ADR-008`, `GK-ADR-037`.
- The managed bridge enforces only traffic it mediates. If the bridge is absent or bypassed, the path is not gateway-enforced.
- A portal view, SDK check, query, or telemetry event is not a bypass control and is not runtime enforcement.
- Certification of an enforced path needs bypass-control evidence or a declared uncovered path.

CLI draft risk: a command-line success could be read as closing a bypass, or as an enforcement point.

Correction: `design-cli.md`, README, the published diagram, and the blueprint CLI paragraphs now state that the CLI does not intercept tool traffic and is not a bypass control. A CLI result is not isolation and is not a runtime-enforcement claim.

Leftover: bridge credential model, process supervision, and failure behaviour stay undesigned. Inventing those controls would invent an open design.

### 3.2 Token passthrough

Approved position, still in force:

- On every enforcement path that receives a bearer token, the inbound token is validated for GateKeeper and is not forwarded. Downstream calls use separate credentials. `GK-ADR-004`.
- HTTP hop: MCP Bearer. Downstream exchange: RFC 8693. stdio or bridge type: Environment-retrieved stdio credential. HTTP bearer rules are not copied onto stdio. `GK-ADR-041`.

CLI draft risk: the first draft restated non-passthrough for an HTTP path, but did not say the CLI itself must not become a passthrough hop if a later HTTP transport is chosen. The CLI credential type stays unnamed, so a credential type was not invented.

Correction: `design-cli.md` and `GK-N-STY-067` now state that the CLI does not call a downstream resource server, and that if a later CLI transport uses HTTP authorization, the inbound token is still not passed downstream. HTTP bearer rules are not copied onto stdio.

Leftover: CLI credential type stays unnamed.

### 3.3 Fail-closed defaults

Approved position, still in force:

- Mandatory identity, audience, scope, policy, manifest, and downstream-authorisation checks fail closed. `INDETERMINATE` is not `ALLOW`. `GK-ADR-023`.
- An unsigned, expired, unverifiable, or revoked bundle does not allow a privileged action. `GK-ADR-018`, `GK-ADR-035`, `GK-ADR-040`.
- Observe may continue only on an intentionally advisory or observability-only path, and that path is not runtime-enforced.

Defect found: README, the published diagram, and `design-cli.md` restated the fail-closed rule without downstream-authorisation, which `GK-ADR-023` includes.

Correction: those restatements now include downstream-authorisation. The CLI draft also states that a CLI operation is not allowed when a mandatory check for that operation cannot complete, and that a timeout is not allow.

Leftover: the exact offline revocation channel stays undesigned. Fail-closed behaviour when a bundle is expired, unverifiable, or revoked stays approved.

### 3.4 HITL binding

Approved position, still in force:

- An approval authorises one exact transaction. Binding includes agent, user or delegation context, tool, target, parameter digest, policy version, expiry, and transaction, plus blueprint section 8. `GK-ADR-006`.
- A null digest is not a binding. A blanket or reusable approval is rejected. Artefact D, artefact F `GK-F-CTL-005`, `GK-G-ENT-008`.
- Product HITL is not MCP elicitation. A pause is enforced only on a controlled path.
- Approval binding uses the same parameter canonicalisation that enforcement uses. HMAC key stays unnamed. `GK-ADR-038`.

CLI draft risk: the first CLI approvals text named the binding fields, but did not state the null-digest rule, the blanket-approval rejection, or that a missing, expired, revoked, reused, or invalidated approval does not become `ALLOW`.

Correction: `design-cli.md`, README, the published diagram, and the blueprint CLI paragraphs now state those rules. A CLI approval still does not enforce a pause on an uncontrolled path.

Leftover: HMAC key, key owner, and key store stay unnamed. Digest proof that needs that key stays incomplete.

---

## 4. What this review did not do

- It did not approve `design-cli.md`, the CLI additions, or `acronyms.md`.
- It did not close an open query.
- It did not invent a CLI credential, transport, flag, executable name, error code, HMAC key, retention period, rate, budget, or date.
- It did not reopen OPA/Rego, signed bundle activation, fail-closed mandatory checks, non-passthrough, four governance modes, five integration patterns, or the HITL binding union.
- It did not change the saved blueprint cover from Version 1.4.

---

## 5. Document control after correction

| Item | State |
| --- | --- |
| Blueprint cover | Version 1.4, 22 December 2026. Kept. |
| Blueprint footer | Version 2.0. Left uncorrected. See L-01. |
| CLI draft | Drafted for review on 24 December 2026. Not approved. |
| Open queries | Stay open, except the audit retention default recorded later on 24 December 2026 in `audit-retention-reference.md` and GK-ADR-045. |
| Audit retention | Default 7 years, configurable, then archive. Recorded after this review. |
| Tests, certifications, gates | None claimed. |
