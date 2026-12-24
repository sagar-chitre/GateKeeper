# Onboarding journey, sample configurations, client onboarding guide, and conformance-test pack

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open.
**Date:** 22 December 2026
**Inputs:** Blueprint v4 sections 3.3, 25, and 25.1; artefacts A, K, L, and O; `GK-REQ-0054`; `GK-REQ-0055`.
**This guide does not invent client endpoints, credentials, or regions. The default audit retention period is 7 years and is configurable. No conformance test has been run.**

Identifiers: `GK-ONB`, `GK-SAMP`, `GK-CONF`.

---

## 1. Journey

The journey adopts blueprint section 3.3 and section 25. Both apply. `GK-REQ-0054`, `GK-REQ-0055`. Artefact O already restates the journey. This guide specifies the steps.

| Step | ID | What happens | Honest result |
| --- | --- | --- | --- |
| 1 | GK-ONB-001 | Discover and classify the AI asset: agent, owner, purpose, environment, framework or runtime, model provider where available, tools, data categories, and business criticality. | Discovery method for unknown assets remains unspecified. `GK-REQ-0138`. This step records what the client declares. It does not invent a discovery scan. |
| 2 | GK-ONB-002 | Choose the governance pattern: native MCP query, gateway-routed MCP, managed bridge, REST or SDK, or event or webhook telemetry. | The pattern’s approved limit is recorded. `GK-ADR-022`. |
| 3 | GK-ONB-003 | Register the asset, assign owner and environment, declare tools, and obtain an agent or workload identity. | Registration is not enforcement. |
| 4 | GK-ONB-004 | Connect identity through the approved enterprise identity process. HTTP paths use the approved credential rules. stdio uses Environment-retrieved stdio credential. Bridge credential model, process supervision, and failure behaviour stay undesigned. | Credentials are not invented. |
| 5 | GK-ONB-005 | Connect to the Governance MCP endpoint, route downstream MCP through the gateway, or place a managed bridge in front of local stdio. | A query is advisory. Gateway enforcement applies only to traffic that reaches the gateway. |
| 6 | GK-ONB-006 | Discover or receive declared tools, canonicalise manifests, assess provenance and permissions, and approve the required versions. | A hash match is not proof of safety. |
| 7 | GK-ONB-007 | Select a policy pack, data classification, risk tier, approval rules, and enforcement mode. Retention uses the default audit period of 7 years unless a different period is configured. | The period is configurable. After that period, audit files are archived. |
| 8 | GK-ONB-008 | Run conformance checks in a non-production governance environment. | No conformance test has been run. |
| 9 | GK-ONB-009 | Obtain asset-owner, security, architecture, and risk or compliance approval according to client policy. | Approved and Certified stay distinct. `GK-ADR-019`. |
| 10 | GK-ONB-010 | Activate production: publish the signed policy bundle, enable approved routes, and monitor coverage. | Runtime evidence confirms whether enforcement is gateway-backed, SDK-backed, advisory, or observability-only. |
| 11 | GK-ONB-011 | Operate and review alerts, exceptions, drift, evidence completeness, and recertification. | Recertification interval stays unset. |

Telemetry-only onboarding is transitional, labelled monitoring, and never enforcement. The time limit is unset. `GK-ADR-043`. `GK-A-AC-009` stays blocked.

A production action in an approved privileged class must use a controlled path. `GK-ADR-036`. Further action names are not invented.

Onboarding does not require a rewrite. Endpoint, identity, or routing configuration is not a rewrite. `GK-REQ-0004`.

---

## 2. Developer portal, samples, and tests

Blueprint section 25 recommends a guided journey, a developer portal, sample configurations, and conformance tests. That recommendation is adopted as the design basis.

The developer portal is specified in `design-portal-and-dashboard.md`. This guide supplies the sample shapes and the conformance pack.

---

## 3. Sample configuration approach

A sample configuration is a shape. Client-specific values stay blank. The sample does not contain a real endpoint, credential, tenant name, or region. The default audit retention period is 7 years and is configurable.

### GK-SAMP-001 — Native MCP query

| Field | Sample value |
| --- | --- |
| Pattern | `native-mcp` |
| Governance mode | `advisory` |
| MCP revision | `2026-07-28` or `2025-11-25` |
| Endpoint | Client supplies the Governance MCP endpoint |
| Credential | Client supplies the approved identity credential. The value is not stored in the sample. |
| Enforcement claim | `none` |

### GK-SAMP-002 — Gateway-routed MCP

| Field | Sample value |
| --- | --- |
| Pattern | `mcp-gateway` |
| Governance mode | `gateway-enforced` only when routing and bypass controls are real |
| Downstream route | Client supplies the gateway route |
| Bypass controls | Client records downstream ACLs, egress controls, and workload identity, or declares the uncovered path |
| Enforcement claim | `controlled-path-only` only for traffic that reaches the gateway and cannot bypass it |

### GK-SAMP-003 — Managed bridge

| Field | Sample value |
| --- | --- |
| Pattern | `managed-bridge` |
| Credential type name | Environment-retrieved stdio credential |
| Credential value | Not supplied in the sample. Bridge credential model stays undesigned. |
| Uncovered paths | Unmediated stdio is declared uncovered |
| Enforcement claim | Controlled only for mediated traffic |

### GK-SAMP-004 — REST or SDK

| Field | Sample value |
| --- | --- |
| Pattern | `rest-sdk` |
| Governance mode | `sdk-integrated` |
| Client language | Any. No GateKeeper SDK is required. |
| Enforcement claim | `none` |

### GK-SAMP-005 — Event or webhook

| Field | Sample value |
| --- | --- |
| Pattern | `event-webhook` |
| Governance mode | `observability-only` |
| Label | Monitoring. Transitional if used for telemetry-only onboarding. |
| Time limit | Unset |
| Enforcement claim | `none` |

No sample names a client, a cloud, or a model provider as required.

---

## 4. Client onboarding guide — integration examples

Blueprint section 25.1. Adopted as the client-facing scenarios. Each scenario states what the client team changes. None of these scenarios is certified by this design.

| Scenario | Integration method | What the client team changes | What is not claimed |
| --- | --- | --- | --- |
| MCP-native agent | Governance MCP Server for query. MCP Gateway for enforcement where interception is required. | MCP endpoint, identity, and routing configuration. No rewrite of the agent framework. | A query alone is not interception. |
| Local stdio MCP tools | Managed bridge near the runtime | Bridge deployment and tool routing configuration | Unmediated stdio is not intercepted by a remote HTTP gateway. |
| Non-MCP legacy application | REST or SDK, plus a controlled adapter or proxy where enforcement is required | A bounded integration call or proxy configuration | A skipped SDK check is not prevention. |
| Agent platform with a central tool broker | Gateway at the broker or tool boundary, if that path is later certified | Broker configuration to use the governed gateway endpoint | GitHub Copilot, Azure AI, and custom frameworks are examples. No platform path is certified here. |
| Restricted on-premises environment | Local gateway, and a client-hosted control plane where required | Network, identity, and deployment configuration | Disconnected operation uses the approved fail-closed rule. The offline revocation channel stays undesigned. |
| Telemetry-only initial onboarding | Event API or webhook | Event connector | Monitoring, not enforcement. Time limit unset. |

Non-negotiable truth, blueprint section 25: if an agent can call a downstream tool directly outside the gateway, that call is not gateway-enforced. The product shows the enforcement level and the uncovered paths.

---

## 5. Conformance-test pack

The pack is the client-facing set of checks named by blueprint section 25: identity propagation, policy outcomes, manifest pinning, approval flow, audit events, failure behaviour, and bypass controls. Tests are the approved artefact L and artefact K checks. None has been run.

| ID | Check | Existing test | Pass rule | Status |
| --- | --- | --- | --- | --- |
| GK-CONF-001 | Identity propagation and audience | `GK-L-TST-026` | Wrong audience denied. Inbound bearer token not sent downstream. | Not run |
| GK-CONF-002 | Policy outcomes, including fail closed | `GK-L-TST-012`, `GK-L-NEG-001` | `INDETERMINATE` is not allow | Not run |
| GK-CONF-003 | Manifest pinning | `GK-L-TST-029` | Changed definition does not execute on a controlled path. Hash match is not safety. | Not run |
| GK-CONF-004 | Approval flow and invalidation | `GK-L-TST-027`, `GK-A-AC-015` | Changed bound parameter rejects the old approval | Not run. Final digest proof still needs the unnamed HMAC key. |
| GK-CONF-005 | Audit events and evidence handoff | `GK-L-TST-041` | Failed handoff is not successful governed execution | Not run |
| GK-CONF-006 | Failure behaviour | `GK-L-TST-033` | Mandatory check failure does not allow | Not run |
| GK-CONF-007 | Bypass controls | `GK-L-TST-030` | Direct call denied or reported uncovered. Not counted as gateway-enforced. | Not run |
| GK-CONF-008 | Honest mode label | `GK-A-AC-003`, `GK-A-AC-006`, `GK-A-AC-007` | Query, SDK, and telemetry paths are not labelled runtime-enforced | Not run |
| GK-CONF-009 | Dual-era MCP, where MCP is used | `GK-L-TST-007` | One era’s session rules are not applied to the other | Not run |
| GK-CONF-010 | Unmediated bridge call | `GK-K-PAT-003` certification tests | Unmediated call is not reported as intercepted | Not run. Bridge credentials stay undesigned. |

Independent quality engineering runs certification. The building team does not certify its own result. `GK-REQ-0201`.

---

## 6. Open items

- Discovery method, legal basis, and data sources.
- Telemetry-only time limit.
- Bridge credential model, process supervision, and failure behaviour.
- HMAC key.
- Archive storage product. How long archived audit files are kept after archive is not set.
- Offline revocation channel.
- Recertification interval.
- Client-specific endpoints and credentials.
- Any conformance result.

## 7. Implementation readiness

Review completed by the enterprise architect on 22 December 2026. No conformance test has been run.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Onboarding steps, blank sample shapes, and client guide scenarios | Implementation ready | Client endpoints and credentials stay blank until a client supplies them. |
| Telemetry-only duration criterion | Implementation-blocked | The time limit is unset. `GK-A-AC-009` stays blocked. |
| Bridge credential steps | Implementation-blocked | Bridge credential model, process supervision, and failure behaviour stay undesigned. |
| Conformance pack definition | Implementation ready as a test list marked not run | A passed result stays blocked. No test has been run. Digest proof stays blocked on the unnamed HMAC key. The unmediated bridge case stays blocked on bridge credentials. |
| Discovery, retention, offline revocation, and recertification | Implementation-blocked | Discovery method, offline revocation channel, and recertification interval are not set. Audit retention default is 7 years, configurable, then archive. |
