# Artefact Q — Executive Business Case

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:** Approved artefacts, the requirements matrix, and the decision records under `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/`, including artefacts A, I, M, O, and P.
**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**Programme position:** The requirements baseline is approved. No programme gate has passed. GK-M-GATE-001 to GK-M-GATE-010 have not passed.
**This artefact does not contain implementation code.**
**This artefact does not invent prices, budgets, ROI, customer counts, market share, or measured outcomes.**

Identifiers: `GK-Q-DIF`, `GK-Q-PKG`, `GK-Q-OUT`, `GK-Q-RSK`, `GK-Q-ASM`, `GK-Q-OQ`.

**Outcome-measure count:** 12.

---

## 1. Purpose and constraints

This artefact is the executive business case required by GK-REQ-0184. It covers differentiators, risks, assumptions, and measurable outcomes.

It also covers GK-REQ-0192: package the core control plane, runtime gateway, integration connector, evidence extension, and advanced assurance extension as described, and do not let commercial optionality remove a mandatory control. C-04 and C-06 were approved on 22 December 2026 by the enterprise architect. Tamper-evident, independently verifiable evidence is mandatory for production governed paths. The minimum behaviour-assurance baseline is mandatory. An optional extension may add capability. It must not be the only place a mandatory control lives. GK-ADR-024, GK-ADR-025.

Commercial and outcome requirements traced elsewhere are consumed here and are not dropped:

| Source | Requirement | How this business case consumes it |
| --- | --- | --- |
| Artefact A | GK-REQ-0012, GK-REQ-0138, GK-REQ-0152 | Outcomes are judged by discovered activity, not by registered-agent counts. Coverage of registered agents alone is not success. |
| Artefact I | GK-REQ-0191, GK-REQ-0193, GK-REQ-0208 | Deployment profiles are packaging choices. SaaS is the default offer. Client-managed and on-premises hosting remain supported alternatives. A deployment without a gateway is not runtime-enforced. |
| Artefact M | GK-REQ-0170, GK-REQ-0200 | The programme is an 18-month production programme, not an MVP. The 33 FTE figure is an indicative planning assumption. No budget is stated. |
| Artefact P | GK-REQ-0198 | Do not price solely by registered agents if that discourages discovery. Quantify resources only after workload assumptions are stated. Those assumptions are still missing. |

Binding constraints:

- GateKeeper is technology-, language-, framework-, model-provider-, and architecture-agnostic. No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. GK-ADR-010.
- Four governance modes stay distinct: advisory, SDK-integrated, gateway-enforced, and observability-only. A query, SDK, or telemetry path is not runtime enforcement. GK-ADR-021.
- Advisory and observability paths are guidance or monitoring. They are not enforcement.
- Bypass remains possible where traffic does not reach a controlled path. Downstream ACLs, egress controls, workload identity, and managed bridges reduce bypass. They do not make an uncovered path enforced. GK-ADR-008.
- Blueprint section 12 figures remain unvalidated planning targets. They are not measured results.
- GK-ADR-032 is approved. That approval does not approve this artefact.
- Open items stay open: telemetry time limit, HMAC key, bridge credentials, disconnected revocation, key ownership, residency, the exact storage product, the archive storage product, and missing capacity inputs. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. The digest rules are approved. The credential rules are approved. The gateway method-scope rules are approved.
- GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. GK-ADR-036 is approved and does not approve this artefact.
- The GateKeeper core implementation language stays unselected. GK-ADR-027.

---

## 2. Business need

Enterprise AI solutions are built by different teams, in different languages, frameworks, models, agent patterns, tools, and deployment environments. The enterprise still needs one governance model for identity, policy, risk, tool trust, human approval, evidence, and honest coverage.

The defining need is to govern those heterogeneous solutions without requiring a rewrite or a common client stack. MCP is the primary interoperability interface. Governance is not limited to MCP. REST, optional SDKs, events, and managed bridges cover systems that do not use MCP. GK-REQ-0006, GK-ADR-022.

The business case is for a production governance capability. It is not a case for an MVP or a proof of concept. GK-ADR-017. The designs that would implement it are approved. Approval of those artefacts does not close their open queries. No measured operating result is available.

---

## 3. Differentiators

Each differentiator states the honest limit.

| ID | Differentiator | Honest limit |
| --- | --- | --- |
| GK-Q-DIF-001 | One governance model across heterogeneous AI solutions, without a mandated client language, framework, model provider, cloud, agent architecture, or deployment model. | Integration still requires registration, identity, configuration, and, where enforcement is required, routing through a controlled path or bridge. That is not a rewrite. GK-ADR-020. |
| GK-Q-DIF-002 | MCP-first governance through a Governance MCP Server and an MCP Gateway, with REST, optional SDKs, events, and managed bridges for other runtimes. | MCP support alone is not the differentiator. A query to the Governance MCP Server is advisory. It does not prove that a later tool call was intercepted. |
| GK-Q-DIF-003 | One shared decision model on every path: `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, or `INDETERMINATE`. | The same decision vocabulary does not give every path the same enforcement strength. |
| GK-Q-DIF-004 | Four distinct modes: advisory, SDK-integrated, gateway-enforced, and observability-only. | Gateway-enforced applies only when the execution path is controlled and the traffic reached that path. |
| GK-Q-DIF-005 | Runtime enforcement on traffic that reaches a gateway or a mediating bridge, with bypass controls outside GateKeeper. | Traffic that does not reach the controlled path is not enforced by that path. Bypass controls reduce bypass. They do not convert an uncovered path into an enforced path. |
| GK-Q-DIF-006 | Deterministic policy for the privileged decision. An LLM is not the final allow or deny authority. | On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-Q-DIF-007 | Transaction-bound human approval, with invalidation when a bound parameter changes. | An advisory client that ignores the approval result is not gateway-enforced. On 22 December 2026 the enterprise architect chose RFC 8785, SHA-256 from NIST FIPS 180-4 computed over that form, and HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-Q-DIF-008 | Tamper-evident, independently verifiable evidence on every production governed path. | The evidence extension is not what turns integrity on. Custody boundary approved. GK-ADR-032. Default audit retention is 7 years, configurable, then archive. |
| GK-Q-DIF-009 | A mandatory minimum behaviour-assurance baseline. | Advanced analytics may be optional. Detection is not the privileged allow or deny authority. |
| GK-Q-DIF-010 | SaaS as the default offer, with client-managed cloud, on-premises, and hybrid alternatives. | SaaS hosting of the control plane is not gateway enforcement of client tool traffic. Residency regions are not numbered. |

---

## 4. Packaging — GK-REQ-0192

Blueprint section 23.2 names five packages. Commercial optionality applies only to capability beyond the mandatory baseline.

| ID | Package | Contents as described | Commercial status | Mandatory control that stays in the baseline |
| --- | --- | --- | --- | --- |
| GK-Q-PKG-001 | Core control plane | Administration and API, Governance MCP endpoint, configuration, policy management, asset registry, and basic audit | Required | Basic audit on a production governed path meets the evidence integrity bar: append-only, tamper-evident, independently verifiable. GK-ADR-024. The minimum assurance baseline is included: unapproved tool use, new server connections, manifest or permission change, approval or policy bypass attempts, and repeated policy violations, with a defined response. GK-ADR-025. |
| GK-Q-PKG-002 | Runtime gateway | MCP proxy and enforcement, manifest checks, local policy evaluation, and execution telemetry | Optional per environment or zone. Deployed where interception is required. | Where a gateway is deployed, it enforces only traffic that reaches it. A package without a gateway is not runtime-enforced. GK-ADR-029. |
| GK-Q-PKG-003 | Integration connector | REST and event adapters, identity integration, and optional SDK packages | Installed only for required integrations | Absence of an SDK does not block governance. An SDK path is SDK-integrated, not runtime enforcement. |
| GK-Q-PKG-004 | Evidence extension | Immutable evidence storage integration, signing and checkpoint service, and extended retention | Optional addition only | The extension may add customer-managed keys, longer retention, or extended export. It must not be the control that turns integrity on. “Longer retention” may configure a period longer than the 7-year default. GK-G-OPEN-001. Key ownership stays open. |
| GK-Q-PKG-005 | Advanced assurance extension | Behaviour analytics, advanced risk analytics, and reporting | Optional | Drift detection in the minimum baseline stays required when this extension is not purchased. Advanced analytics do not become the privileged decision authority. |

Deployment profiles in artefact I use these packages. They are not separate codebases. GK-REQ-0191.

| Profile | What it includes | Honest commercial label |
| --- | --- | --- |
| Starter governance | Core control plane, Governance MCP Server, registry, policy, and the mandatory evidence and assurance bar | Not runtime-enforced |
| Runtime governance | Starter plus one or more gateways, and bridges where needed | Gateway-enforced only for controlled paths |
| Enterprise governance | Control plane, distributed gateways, evidence extension, and selected connectors | Same mode rules. The evidence extension does not create the integrity bar. |
| Sovereign or disconnected | Client-hosted control plane, local enforcement, offline bundles | Disconnected-mode degraded behaviour is approved. Mandatory checks still fail closed. GK-ADR-040. Offline revocation channel undesigned. |

### 4.1 Section 30 commercial packaging

This subsection is a section 30 addition. It records the blueprint edition names for the business case. It does not replace artefacts A–Q. It does not set a price.

| Edition or offer | Blueprint contents | Packaging rule in this business case |
| --- | --- | --- |
| Governance Core | Registry, identity integration, policy, risk profile, Governance MCP Server, basic audit, and portal | Base offer. Basic audit meets GK-ADR-024. The minimum assurance baseline is included even though the blueprint edition text does not name it. |
| Runtime Enforcement | MCP Gateway, manifest pinning, runtime policy, and HITL interception | Add-on where interception is required. Enforcement is claimed only for controlled traffic. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. The HMAC key stays unnamed. |
| Enterprise Assurance | Immutable evidence extension, advanced drift, compliance packs, and analytics | Optional premium capability only beyond the mandatory evidence bar and the minimum assurance baseline. Compliance mapping does not assert that a named framework has been assessed. Artefact O. |
| Managed Operations | Provider-operated deployment, upgrades, monitoring, support, and policy administration | Managed-service offer. It does not change mode labels. |
| Private or sovereign deployment | Dedicated or client-hosted control plane, local gateways, and private support | Supported alternative to SaaS. Not the mandatory architecture. GK-REQ-0208. |

Pricing rule: do not price solely by registered agents if that discourages discovery and onboarding. GK-REQ-0198. Candidate commercial metrics named by the blueprint, and not priced here, are active governed assets, gateway capacity, execution volume, and optional assurance features. No price, tier amount, or discount is stated.

SaaS is the default commercial and operational offer. A lightweight customer-side gateway is used only where runtime interception or private connectivity is required. Client-managed and on-premises deployment remain supported alternatives. GK-REQ-0193, GK-REQ-0208.

---

## 5. Measurable outcomes

The 12 outcome measures below are the blueprint section 18 success measures, consumed through GK-REQ-0012, GK-REQ-0138, and GK-REQ-0152. No measure has a recorded baseline. No measure has a recorded result. A missing baseline stays missing. Numeric targets beyond those already stated as unvalidated planning targets are not invented.

**Outcome-measure count:** 12.

| ID | Measure | Definition | Evidence that would prove it | Baseline | Target |
| --- | --- | --- | --- | --- | --- |
| GK-Q-OUT-001 | Asset discovery coverage | Known enterprise AI assets registered, divided by discovered assets | Inventory extract and a discovery record. Coverage uses discovered activity. | Missing. No discovery has been run. Discovery method, legal basis, and data sources are unspecified. GK-REQ-0138. | Missing. No numeric target is stated. |
| GK-Q-OUT-002 | Governance coverage | Production agents with an approved governance profile, divided by discovered production agents | Governance-profile records compared with the discovery record | Missing | Missing. A 100 percent rate among registered agents is not success if unknown or bypassing agents remain active. GK-REQ-0152. |
| GK-Q-OUT-003 | Enforcement coverage | Eligible tool traffic routed through an enforced path, divided by eligible tool traffic | Coverage report naming enforced paths and uncovered paths | Missing | Missing. “Eligible” uses the approved starter catalogue: a production action is privileged when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. GK-ADR-036. Further action names are not invented. No measured coverage exists. |
| GK-Q-OUT-004 | Policy decision coverage | Governed calls with a recorded policy decision, divided by governed calls | Decision records with policy version and correlation identifier | Missing | Missing |
| GK-Q-OUT-005 | Manifest integrity | Active tools matching approved definitions, divided by active registered tools | Runtime comparison records against the approved baseline | Missing | Missing. A match is integrity evidence. It is not proof the tool is safe. GK-ADR-007. Named digest proof uses the published form. The HMAC key stays unnamed. GK-ADR-038. |
| GK-Q-OUT-006 | HITL effectiveness | Approval, rejection, timeout, and escalation rates, with risk context | Approval records bound to the transaction | Missing | Missing. No rate target is stated. |
| GK-Q-OUT-007 | Prevented unauthorised actions | Confirmed prohibited actions blocked at an enforcement boundary | Denial records on a controlled path | Missing | Missing. A blocked action on a query, SDK, or telemetry path is not counted as enforcement. |
| GK-Q-OUT-008 | Evidence completeness | Executions with all required evidence fields and integrity references | Evidence reference set and independent verification result | Missing | The completeness rule is required. No percentage target is stated. Acknowledged-event durability is an accepted requirement. The custody boundary is approved. |
| GK-Q-OUT-009 | Drift detection time | Time between a material deviation and detection or containment | Assurance finding timestamps | Missing | Missing. No duration target is stated. |
| GK-Q-OUT-010 | Incident response | Time to acknowledge, contain, and remediate governance incidents | Incident records from artefact P | Missing | Missing. No response-time target is stated. |
| GK-Q-OUT-011 | Gateway overhead | Incremental latency attributable to governance processing | Latency measurement excluding downstream latency, after a stated workload | Missing | Blueprint section 12 states p95 below 50 ms for non-HITL gateway overhead, excluding downstream latency. That figure is an unvalidated planning target, not a measured result. Workload inputs are missing. |
| GK-Q-OUT-012 | Availability | Control-plane and data-plane availability | Availability measurement over a stated window | Missing. The measurement window is missing. | Blueprint section 12 states 99.95 percent gateway availability and 99.9 percent control-plane availability. Both are unvalidated planning targets. A starter deployment with no gateway has no gateway availability claim. |

Related planning figures that are not additional outcome measures, and that remain unvalidated: local policy evaluation p95 below 20 ms, policy propagation below 60 seconds, RPO of 5 minutes, and RTO of 60 minutes. Artefact J. They are not measured SLOs.

Outcome reporting rules:

- Judge the product by the proportion of real AI activity it can discover, govern, and enforce, not by the number of agents registered. GK-REQ-0012.
- Report coverage against discovered activity, not only registered assets. GK-REQ-0138.
- Do not treat a 100 percent governance rate among registered agents as success if unknown or bypassing agents remain active. GK-REQ-0152.
- Do not count advisory, SDK-integrated, or observability-only activity as enforcement coverage.

---

## 6. Risks

| ID | Risk | Mitigation already required | What remains open |
| --- | --- | --- | --- |
| GK-Q-RSK-001 | MCP alone does not cover every runtime | REST, SDKs, bridges, and network and identity controls | GK-ADR-037 is approved. Bridge credentials stay to be designed. Credentials are not invented. |
| GK-Q-RSK-002 | Teams bypass governance | Downstream ACLs, egress controls, workload identity, managed bridges, and coverage reporting | An uncovered path stays uncovered. Discovery method is unspecified. |
| GK-Q-RSK-003 | A query, SDK, or telemetry path is sold as enforcement | Honest mode labels. Advisory and observability are guidance or monitoring. | Commercial language must keep that limit. |
| GK-Q-RSK-004 | Optional packaging removes evidence integrity or the minimum assurance baseline | C-04 and C-06. GK-ADR-024 and GK-ADR-025. | Packaging approval has not passed. |
| GK-Q-RSK-005 | Gateway latency or availability is treated as proven | Section 12 figures stay unvalidated planning targets | Workload inputs and the measurement window are missing. |
| GK-Q-RSK-006 | Registered-agent pricing discourages discovery | Do not price solely by registered agents. GK-REQ-0198. | No price is set. Discovery method is open. |
| GK-Q-RSK-007 | A hash match is treated as tool safety or as certification | Integrity, provenance, and safety stay separate. Approved and Certified stay distinct. | On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. |
| GK-Q-RSK-008 | Policy differs across integration paths | One shared engine and the common contract | Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| GK-Q-RSK-009 | Ownership of AI risk is unclear | Roles and RACI in artefact O | Artefact O is approved. Approval of artefact O does not close its open queries. |
| GK-Q-RSK-010 | Open decisions are filled in to make the case look complete | Open items are listed and left open | Telemetry duration, keys, residency, storage product, archive storage product, and capacity inputs remain missing. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. The starter privileged-action catalogue is approved. Custody boundary is approved. |
| GK-Q-RSK-011 | Programme dates, staffing, or cost are read as commitments | 18 months and 33 FTE remain indicative. Budget is unstated. | No start date and no budget have been supplied. |
| GK-Q-RSK-012 | SaaS adoption is described as runtime enforcement | Customer-side gateway or bridge is required for interception. Starter SaaS is not gateway-enforced. | Residency and key ownership remain open. |

---

## 7. Assumptions

| ID | Assumption | Status |
| --- | --- | --- |
| GK-Q-ASM-001 | The requirements baseline approved on 22 December 2026 remains the requirement source. | Approved baseline. Artefacts A–Q are approved. Approval of those artefacts does not close their open queries. |
| GK-Q-ASM-002 | The programme duration is 18 months. Phase months are indicative. | Planning baseline. No calendar start date is stated. GK-REQ-0170. |
| GK-Q-ASM-003 | The core team figure of 33 FTE is an initial planning assumption. | Not validated capacity. Shared privacy, legal, regulatory, penetration-testing, and internal-audit capacity is unstated. GK-REQ-0200. |
| GK-Q-ASM-004 | No programme budget has been stated. | Missing. Not invented. |
| GK-Q-ASM-005 | Clients will accept configuration, identity, and routing changes, and will not be required to rewrite agents. | Design constraint. Not a measured adoption result. |
| GK-Q-ASM-006 | Vendor-managed SaaS is the default offer. Other hosting models remain available. | Approved hosting direction. GK-ADR-039. No cloud is selected. |
| GK-Q-ASM-007 | Workload assumptions for throughput, concurrency, tenant count, payload size, and evidence volume will be stated before sizing. | Still missing. GK-J-CAP-001 to GK-J-CAP-009. |
| GK-Q-ASM-008 | Success measures can be reported only after discovery, coverage, and test evidence exist. | No baseline and no measured outcome exist. |
| GK-Q-ASM-009 | Earlier artefacts A through P are approved inputs. Approval of those artefacts does not close their open queries. | Approved. Approval does not close their open queries. |
| GK-Q-ASM-010 | Telemetry-only onboarding may be used only as a transitional monitoring path. | Approved transitional rule. Time limit unset. GK-ADR-043. |

---

## 8. Open questions, risks already listed, and approval gate

| ID | Question |
| --- | --- |
| GK-Q-OQ-001 | What discovery method, legal basis, and data sources will support GK-Q-OUT-001 and GK-Q-OUT-002? |
| GK-Q-OQ-002 | Which production actions, data classes, or autonomy levels are eligible for mandatory enforcement? Closed. GK-ADR-036 starter catalogue approved on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-Q-OQ-003 | What telemetry-only time limit applies? GK-ADR-043. |
| GK-Q-OQ-004 | What workload inputs, measurement window, and RPO store scope will allow the section 12 figures to be tested? |
| GK-Q-OQ-005 | What commercial metric will be used, given that pricing solely by registered agents is not acceptable if it discourages discovery? No price is proposed here. |
| GK-Q-OQ-006 | What programme budget and calendar start apply? Neither is stated. |
| GK-Q-OQ-007 | Which proposed decisions and open operating inputs listed in section 1 will be approved before production claims? |
| GK-Q-OQ-008 | Which client frameworks will be assessed for compliance mapping? None has been assessed. Artefact O. |

**Gate:** Artefact Q approval.
**Approver:** Enterprise architect, with security architect concurrence on packaging of mandatory evidence and assurance controls.
**Exit criteria:** Differentiators, risks, assumptions, and measurable outcomes are present. GK-REQ-0184 and GK-REQ-0192 are covered. Commercial and outcome requirements from A, I, M, and P are consumed. Optional packaging does not remove mandatory evidence integrity or the minimum assurance baseline. Modes stay distinct. Bypass limits are stated. No price, budget, ROI, customer count, market share, or measured outcome is invented. Missing baselines stay missing. Section 12 figures remain unvalidated. Open decisions stay open. No programme gate is described as passed. No code.
**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.
**Next artefact:** None in the A–Q sequence. This artefact does not approve the programme. Approval of this artefact does not close its open queries.

---

## 9. Decisions left unlocked

GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. Retention, key ownership, residency, the exact storage product, telemetry time limit, capacity inputs, discovery method, prices, and budget remain open. Earlier artefacts are approved. Approval of those artefacts does not close their open queries. No programme gate has passed.
