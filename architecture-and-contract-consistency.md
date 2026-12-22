# Architecture and Contract Consistency

**Product:** GateKeeper.AI
**Date:** 22 December 2026
**Status:** Validation report. Not an approval of artefacts A–D.
**Scope:** Architecture and interface contracts before any service design. Artefact E and later artefacts were not produced. No code was written.

Inputs read:

- `requirements-traceability-matrix.md`
- `architectural-decisions.md`
- `artefact-a-requirements-capability-catalogue.md`
- `artefact-b-architecture.md`
- `artefact-c-mcp-server-gateway.md`
- `artefact-d-governance-integration-contract.md`

Approved baseline used: requirements and decisions approved on 22 December 2026 by the enterprise architect, Sagar Chitre. Proposed decisions were not locked to make the documents agree. No stricter approved requirement was weakened.

---

## 1. Checks performed

| ID | Check | Result |
| --- | --- | --- |
| CHK-01 | Terminology for governance modes, integration patterns, GIC decision values, and MCP roles | Pass. Four modes and five patterns are used consistently. Decision values are `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, `INDETERMINATE`. |
| CHK-02 | Identifier traces from B, C and D to artefact A | Pass. Cited `GK-A-*` identifiers exist, including GK-A-CAP-017, GK-A-CAP-022, GK-A-FR-001, GK-A-FR-011, GK-A-FR-014, GK-A-FR-015, GK-A-FR-020, GK-A-FR-025, GK-A-FR-035 and GK-A-AC-014. |
| CHK-03 | Enforcement claims | Pass in the narrative of B, C and D. A query, SDK call, or event is not runtime enforcement. Gateway enforcement is limited to traffic that reaches a controlled path. Bridge enforcement is limited to mediated traffic. |
| CHK-04 | Protocol revisions | Pass. MCP 2026-07-28 and dual-era 2025-11-25. Dual-era session rule is preserved. |
| CHK-05 | Invented MCP method, header, error code, or session feature | Pass. Product tool names are marked as product tools invoked through `tools/call`. GIC fields are not MCP methods or headers. Cited methods, headers and error codes match the official revisions looked up on 22 December 2026. |
| CHK-06 | HITL binding | Narrative pass in A–D. Artefact D schema initially allowed a null digest reference on an approval. Fixed. See FIX-01. |
| CHK-07 | Fail-closed behaviour | Pass. `INDETERMINATE` is not `ALLOW`. Mandatory-check failure does not allow. |
| CHK-08 | Token non-passthrough | Pass on HTTP enforcement paths. stdio does not inherit HTTP bearer rules. Exchange mechanism stays proposed. |
| CHK-09 | Evidence failure | Narrative pass: failed handoff is not successful governed execution. Artefact D evidence schema initially allowed a null integrity digest. Fixed. See FIX-01. |
| CHK-10 | Decisions that must stay unlocked | Pass. GK-ADR-032, GK-ADR-035, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041 and GK-ADR-042 remain proposed in B, C, D and the decision list. Enforcement threshold, telemetry-only time limit, and artefact C product tool names remain open. |
| CHK-11 | Universal integration principle | Pass. No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. Kubernetes is not required. SDKs are optional. |
| CHK-12 | GIC compatibility versus fail-closed field handling | Artefact D text initially contradicted itself. Fixed. See FIX-03. |
| CHK-13 | Schema enforcement of honest mode labels | Artefact D prose was correct. The response schema did not state the pairing rule. Fixed. See FIX-02. |

---

## 2. Findings

Finding count: **8**.

| ID | Finding | Severity | Disposition |
| --- | --- | --- | --- |
| F-01 | Artefact D digest reference allowed `null`. An approval or evidence integrity record could omit the digest object. That diverged from the approved HITL binding and from mandatory evidence integrity metadata. | Contradiction with the approved baseline | Fixed in artefact D. FIX-01. |
| F-02 | Artefact D decision-response schema could carry `governanceMode` `gateway-enforced` without `enforcementClaim` `controlled-path-only`. The prose forbade that claim. The schema did not. | Contract gap against GK-ADR-021 | Fixed in artefact D. FIX-02. |
| F-03 | Artefact D compatibility text said receivers ignore unknown additive fields and also said unknown fields are rejected. | Internal contradiction against GK-ADR-009 and fail-closed handling | Fixed in artefact D. FIX-03. |
| F-04 | Artefact A section 1 lists still-proposed decisions and omits GK-ADR-036. The same section and section 3.3 keep the enforcement threshold open. Later artefacts include GK-ADR-036 as proposed. | Documentation inconsistency. Not a lock. | Not fixed. Artefact A was not the later draft that diverged, and the threshold is not treated as locked. |
| F-05 | Artefacts A and B summarise required 2026-07-28 headers as `MCP-Protocol-Version`, `Mcp-Method` and `Mcp-Name`. Artefact C also cites `Mcp-Param-{Name}` when a tool schema marks `x-mcp-header`, which is official 2026-07-28 behaviour. | Detail gap. Not an invented header. | Not fixed. Earlier drafts are not false; artefact C is the later, fuller protocol design. |
| F-06 | Artefact C lists `GK-C-ERR-010` after `GK-C-ERR-012`. | Identifier order only | Not fixed. The identifiers and behaviours are present. |
| F-07 | Artefact D still allows a digest `value` to be null, and marks `algorithmStatus` and `canonicalisationRule` as `proposed`. | Remaining open decision, not a contradiction | Not fixed. Locking a digest algorithm would violate the instruction to leave GK-ADR-038 proposed. |
| F-08 | Approval gates for B, C and D are not passed. Lock conditions still require GK-ADR-032 before B and G, GK-ADR-037 and GK-ADR-042 before C, and GK-ADR-038 before D and F. | Remaining approval condition | Not fixed. These decisions stay proposed. |

No finding showed an invented MCP method, a runtime-enforcement claim for an uncontrolled path, token passthrough, fail-open mandatory checks, or a mandated client technology.

---

## 3. Fixes made

Only artefact D was changed. Artefacts A, B and C, the matrix, and the decision list were not revised.

| ID | File | Fix |
| --- | --- | --- |
| FIX-01 | `artefact-d-governance-integration-contract.md` | Digest reference is now an object, not `null`. Approval `parameterDigest` and evidence `recordDigest` require that object. A request action may still omit the digest or send `null` when parameters are supplied. A null digest is not an approval binding. GK-D-NEG-009 records that rule. The digest algorithm stays proposed. |
| FIX-02 | `artefact-d-governance-integration-contract.md` | Added the rule that `gateway-enforced` requires `enforcementClaim` `controlled-path-only`, and that advisory, SDK-integrated and observability-only modes require `enforcementClaim` `none`. GK-D-NEG-008 records the rejection. |
| FIX-03 | `artefact-d-governance-integration-contract.md` | Compatibility text now says an additive field is accepted only after the receiver negotiates the minor version that defines it. A request that claims `0.1.0` and includes an undefined field is rejected. Unknown fields are not ignored. |

These fixes do not approve contract `0.1.0`, do not lock GK-ADR-038, and do not change the decision vocabulary.

---

## 4. Remaining inconsistencies and open items

- F-04 remains in artefact A. It does not unlock or lock GK-ADR-036.
- F-05 remains as a summary gap in A and B. Artefact C is the protocol design of record for `Mcp-Param-{Name}`.
- F-06 remains a cosmetic identifier order in artefact C.
- F-07 remains because the digest value cannot be an approved binding proof until GK-ADR-038 is approved.
- F-08 remains. Draft consistency is not artefact approval.
- GK-ADR-032 custody timing, GK-ADR-035 policy engine, GK-ADR-037 bridge credentials, GK-ADR-040 disconnected behaviour, GK-ADR-041 token exchange and proof-of-possession, and GK-ADR-042 wider gateway method scope remain proposed.
- The enforcement threshold and the telemetry-only time limit remain unset.
- Artefact C product tool names remain proposed.
- Session-header spelling differs by official page: the 2025-11-25 transports page uses `MCP-Session-Id`; the 2026-07-28 compatibility text uses `Mcp-Session-Id`. Artefact C records that HTTP header names are case-insensitive on the 2026 revision. This is not treated as a contradiction.

---

## 5. Readiness to start artefact E

Artefacts B, C and D are consistent enough to start artefact E, the service decomposition and interface catalogue.

Conditions:

- B, C and D remain drafts. Their approval gates are not passed.
- Artefact E must not treat those drafts as approved architecture or an approved contract.
- Artefact E must not lock GK-ADR-032, GK-ADR-035, GK-ADR-036, GK-ADR-037, GK-ADR-038, GK-ADR-040, GK-ADR-041 or GK-ADR-042.
- Artefact E must keep the enforcement threshold, the telemetry-only time limit, and artefact C product tool names open.
- Artefact E must not claim runtime enforcement unless the execution path is controlled, and must not mandate a client language, framework, model provider, cloud, agent architecture, or deployment model.
- Artefact E was not produced by this validation.

**Conclusion:** No remaining contradiction blocks the start of artefact E. Approval of B, C and D still depends on the proposed decisions named above.
