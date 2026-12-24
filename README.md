# GateKeeper

AI Governance Platform

GateKeeper is the suggested product name. The artefacts also call the product GateKeeper.AI. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.

This platform gives enterprises one place to govern AI agents and AI-enabled applications that different teams build with different languages, frameworks, model providers, clouds, agent architectures, and deployment models.

## Reading order

Read the files in this order. Later files depend on earlier ones. Open queries stay open after any approval or review.

1. This `README.md`, for the plain summary, the decisions already taken, and the items that stay open.
2. `acronyms.md`, for the short names used in the other files.
3. `GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx`, the baseline source used for the design.
4. `requirements-traceability-matrix.md`, for the approved requirements baseline.
5. `architectural-decisions.md`, for the 44 decisions approved on 22 December 2026, and for GK-ADR-045 recorded on 24 December 2026. None remain proposed.
6. `audit-retention-reference.md`, for the audit files, the default 7-year retention, the configurable period, and archive after that period.
7. `artefact-a-requirements-capability-catalogue.md` through `artefact-q-business-case.md`, in letter order. Each artefact is approved. Approval does not close its open queries.
8. `architecture-and-contract-consistency.md`, a validation report. It does not approve those artefacts.
9. `architecture-diagram.md`, the published architecture view.
10. `missing-design-index.md`, then `design-portal-and-dashboard.md`, `design-runtime-controls.md`, `design-governance-catalogue.md`, `design-onboarding.md`, `design-enterprise-adapters.md`, and `design-hosting-reference-and-network-views.md`. Review of those design files was completed by the enterprise architect on 22 December 2026.
11. `consistency-and-adversarial-review.md`, the consistency audit of 24 December 2026. It does not approve the CLI draft.
12. `design-cli.md` last. It was drafted for review on 24 December 2026 and is not approved.

## What the platform can do

The platform can give an organisation one place to govern AI agents and AI-enabled applications that different teams build in different ways.

It can:

- Keep a list of those agents and applications, and record who owns them.
- Apply one shared set of rules to every connected path.
- Answer a question about those rules. An answer is advice.
- Stop or pause an action when that action actually goes through a path the platform controls.
- Ask a person to approve one exact action. If the action later changes, that approval no longer counts.
- Keep an audit record of governed actions that another person can check later. The default retention for those audit files is 7 years. The period is configurable. After that period, the audit files are archived.
- Let teams keep the languages, tools, model providers, and clouds they already use.
- Work alongside the identity, logging, risk, secrets, and data-loss systems the organisation already has.

Four ways of working stay distinct: advice, a software check that a caller can skip, control of traffic that actually reaches a controlled path, and after-the-fact watching. Calling a path runtime-enforced is allowed only when the execution path is controlled.

## What the platform cannot do

The platform cannot:

- Stop an action it never sees.
- Treat a question to the governance service as proof that a later action was stopped.
- Treat a software check that a caller can skip as proof that the action was controlled.
- Treat after-the-fact watching as prevention.
- Guarantee that tricks against a model can be fully removed. It can limit the actions a compromised or manipulated agent can take.
- Replace the organisation's identity, logging, risk, secrets, or data-loss systems.
- Treat a dashboard count or a registration as proof that work was governed.
- Treat a matching tool description as proof that the tool is safe.
- Let a language model make the final allow or deny choice for privileged actions.
- Force every team to rebuild on one stack.
- Fill values that the documents still leave open.

Traffic that bypasses the platform's integration or enforcement points is not governed by those points. Closing that gap needs network, identity, endpoint, and downstream access controls outside the platform.

## The problem

Teams build AI solutions independently. Those solutions do not share one application architecture. A query to a governance service does not prove that a later tool call was intercepted. An SDK check can be skipped. Telemetry after the fact does not stop an action. A gateway can enforce only the traffic that actually reaches it.

The platform is meant to govern those heterogeneous solutions without forcing them onto a common stack, and without labelling a path as runtime-enforced unless the execution path is controlled.

## Main parts

### Governance

Governance covers inventory, policy, identity, risk, tool-manifest checks, human approval, and reporting. A shared governance intelligence engine is the one decision authority for every path. The control plane holds inventory, policy authoring and publication, trust, approvals, and configuration. The runtime data plane handles live requests.

The approved experience layer is the governance portal. It includes dashboards, the ten portal modules named in the blueprint, the approval centre, the admin console, and the developer portal. Review of the portal design in `design-portal-and-dashboard.md` was completed by the enterprise architect on 22 December 2026. The screen design is implementation ready. Measured baselines and results stay blocked, because none are recorded. A portal view is not isolation and is not a runtime-enforcement claim. The product is judged by discovered, governed, and enforced activity, not by the number of agents registered in the portal. No success-measure baseline or result is recorded.

A command-line interface is drafted in `design-cli.md` so the same portal capabilities can be operated from the command line: inventory, policy, approvals, audit, incidents, reporting, and administration. That draft uses the same governance decisions, identity checks, and fail-closed rules as the portal and the REST API. It was drafted for review on 24 December 2026. It is not approved. The blueprint now names the CLI as drafted text for review on 24 December 2026. That text is not approved. The approved decisions do not name a CLI. The draft proposes these command names, each proposed for review on 24 December 2026 and not approved: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, and `administration`. Flags, the executable name, a CLI credential type, a CLI transport binding, and CLI error codes stay open. A CLI result is not isolation and is not a runtime-enforcement claim. The CLI is not a bypass control. An approval recorded through the CLI authorises one exact transaction. A null digest is not a binding.

The platform has two MCP roles:

- The Governance MCP Server is for pull and query. A successful query is advisory.
- The MCP Gateway intercepts MCP traffic that reaches it.

There are four governance modes: advisory, SDK-integrated, gateway-enforced, and observability-only. Runtime-enforced is a claim, used only when the execution path is controlled.

There are five integration patterns, each with a stated limit:

- Native MCP client or server
- MCP Gateway-routed execution
- Managed bridge or sidecar
- REST API and language SDK
- Event or webhook telemetry

MCP is the first integration surface. It is not the only one. The platform also uses REST, optional language SDKs, managed bridges, and events. It does not mandate a client language, framework, model provider, cloud, agent architecture, or deployment model.

Privileged production actions must use a controlled path. A production action is privileged when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim.

### MCP gateway

The MCP Gateway authenticates the caller, inspects MCP traffic that reaches it, compares tool definitions with the approved baseline, obtains a deterministic decision, enforces obligations, pauses for a transaction-bound approval when required, calls downstream with separate credentials, and records evidence.

On both supported MCP revisions, 2026-07-28 and 2025-11-25, gateway enforcement covers `tools/list` and `tools/call` for traffic through the gateway or the bridge, including comparison with the approved baseline. Other MCP operations published in the gateway draft are out of scope and are not enforced. A protocol-valid out-of-scope method is rejected by the gateway and is not forwarded.

The gateway does not intercept traffic it never receives. A remote HTTP gateway does not intercept unmediated stdio. stdio and private tools are brought under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls. If the bridge is absent or bypassed, the path is not gateway-enforced.

On an enforcement path that receives a bearer token, the inbound token is not passed downstream. Downstream calls use separate credentials.

### Policy

Privileged allow, deny, require-approval, and quarantine outcomes come from deterministic policy-as-code. A language model is not the final authority for those outcomes.

The selected policy engine is OPA/Rego. Mandatory checks fail closed. If identity, audience, scope, policy, manifest, or downstream-authorisation checks cannot be completed, the governed action is not allowed. The decision values used across paths are `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, and `INDETERMINATE`. Those values belong to the Governance Integration Contract. They are not MCP protocol fields.

The control plane publishes signed, versioned policy bundles. An enforcement point activates a bundle only after signature and version checks. An unsigned bundle must not be activated. Local evaluation uses that published policy.

The approved policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. The author does not publish alone. Publication uses maker-checker. The security architect is consulted where the policy changes identity, bypass, fail-closed, human-approval, or evidence behaviour. The client remains accountable for tenant policy.

An approval authorises one exact transaction. If a bound parameter or context changes, that approval is invalid. A null digest is not a binding.

### Evidence

Every production governed path produces append-only, tamper-evident evidence that an independent party can verify. Runtime components capture evidence and hand it off. Custody, integrity verification, retention, and independent audit access sit behind controls that the producing runtime cannot use to rewrite history.

If required evidence cannot be recorded durably, the outcome is not reported as a successful governed execution. Default evidence stores metadata and references. Full prompts and payloads are not stored by default. A matching manifest hash is integrity evidence. It is not proof that a tool is safe.

The default audit retention period is 7 years. The period is configurable. After that period, audit files are archived. The reference is `audit-retention-reference.md`. Key ownership, residency, the evidence storage product, and the archive storage product stay open.

## Decisions already taken

The requirements baseline and the architectural decisions in `architectural-decisions.md` were approved by the enterprise architect on 22 December 2026. That file records 44 decisions approved on 22 December 2026 and none still proposed. On 24 December 2026 GK-ADR-045 recorded the default audit retention period as 7 years, configurable, with archive after that period. Approving those decisions does not approve the later architecture artefacts. Artefacts A through Q were approved separately by the enterprise architect on 22 December 2026. Approval of an artefact does not close its open queries.

A later reader may take up a choice that is still open. The approved decisions below stay the recorded choices unless a later approval changes them. Open queries stay open. Items that stay open are listed later in this file and are not filled in here.

- GK-ADR-001: Every path uses one shared governance engine and one policy lineage. A path must not keep a private allow or deny policy.
- GK-ADR-002: The control plane and the runtime data plane stay separate. Evidence custody is not collapsed into an unaudited gateway log.
- GK-ADR-003: The Governance MCP Server is for discovery, assessment, and approval requests. The MCP Gateway enforces traffic that reaches it. A successful query is not an enforcement result.
- GK-ADR-004: On an enforcement path that receives a bearer token, the inbound token is checked for this platform and is not passed downstream.
- GK-ADR-005: Privileged allow, deny, require-approval, and quarantine outcomes come from deterministic policy. A language model may inform a person. It is not the final authority.
- GK-ADR-006: An approval authorises one exact transaction. A change to a bound parameter or context invalidates that approval. A blanket approval is not permitted.
- GK-ADR-007: A tool definition is compared with the approved baseline before execution. A match is integrity evidence only. It is not proof that the tool is safe.
- GK-ADR-008: Gateway-enforced status needs a controlled path plus bypass controls outside the gateway. If a direct path stays open, the call is not gateway-enforced.
- GK-ADR-009: The Governance Integration Contract is the common model. Decision values belong to that contract. They are not MCP protocol fields.
- GK-ADR-010: Governed teams may keep their language, framework, model provider, cloud, agent architecture, and deployment model.
- GK-ADR-011: Identity, policy, inventory, approval, and evidence records are tenant-scoped. Cross-tenant access is denied.
- GK-ADR-012: MCP is the primary interface. REST, SDKs, events, and bridges are required product capabilities, each with an honest enforcement strength.
- GK-ADR-013: Human, agent, client, server, tool, workload, and downstream identities stay separate. They are not collapsed into one shared runtime account.
- GK-ADR-014: Default evidence is metadata and references. Prompt or payload retention is an explicit, classified, retention-bound choice.
- GK-ADR-015: Enterprise baseline policy comes first. A weaker local policy does not silently override a mandatory control.
- GK-ADR-016: The platform integrates with IAM, SIEM, GRC, secrets, and data-loss-prevention systems. It does not rebuild them as the system of record.
- GK-ADR-017: The planning baseline is a production-grade 18-month programme. Phase timing in the blueprint is indicative.
- GK-ADR-018: The control plane publishes signed policy. An enforcement point activates a bundle only after signature and version checks.
- GK-ADR-019: Approved and certified are different states. An asset is not reported as certified because a business owner approved it.
- GK-ADR-020: Heterogeneous solutions are governed without a rewrite. Registration, identity, configuration, and, where needed, a controlled path are the acceptable client change.
- GK-ADR-021: The four modes are advisory, SDK-integrated, gateway-enforced, and observability-only. Runtime-enforced is a claim, not a fifth mode.
- GK-ADR-022: The five integration patterns stay separate, each with its own limit. Native MCP query is advisory unless execution is also controlled.
- GK-ADR-023: Mandatory checks fail closed. An indeterminate result does not become allow.
- GK-ADR-024: Every production governed path produces append-only, tamper-evident evidence that an independent party can verify.
- GK-ADR-025: A minimum behaviour-assurance baseline is mandatory. Advanced analytics may be optional. Detection is not the privileged allow or deny authority.
- GK-ADR-026: Logical service boundaries stay. Deployable units stay compact unless scale, security, or lifecycle independence justifies a split.
- GK-ADR-027: Blueprint section 11 technologies are recommendations for this platform's own implementation. They do not constrain governed teams.
- GK-ADR-028: Both the section 15 gates and the section 29 gates apply.
- GK-ADR-029: A starter deployment without a gateway is not runtime-enforced.
- GK-ADR-030: The platform supports MCP revision 2026-07-28 and dual-era revision 2025-11-25.
- GK-ADR-031: Illustrative governance tool names are product extensions. They are not MCP protocol methods. Proposed names in artefact C are not frozen.
- GK-ADR-032: Runtime components capture evidence and hand it off. Custody sits behind controls the producing runtime cannot use to rewrite history. Key ownership, residency, and the exact storage product stay open.
- GK-ADR-033: Any language may be governed through MCP, REST, or events. Absence of a platform SDK is not a reason to refuse governance.
- GK-ADR-034: The uploaded blueprint, sections 1–31, is the baseline content. Cover and footer version strings are recorded as document-control defects.
- GK-ADR-035: The selected policy engine is OPA/Rego. Cedar is not selected. An unsigned bundle must not be activated. The platform operator authors, tests, and publishes after the risk owner approves.
- GK-ADR-036: Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. Further action names are not invented. The telemetry-only time limit stays a separate open item.
- GK-ADR-037: stdio and private tools come under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls. A remote HTTP gateway is not claimed to intercept stdio. Bridge credential model, process supervision, and failure behaviour stay to be designed.
- GK-ADR-038: Digests use one deterministic canonical form. A hash of raw JSON is not acceptable. A hash match is not a safety proof. The HMAC key, key owner, and key store stay unnamed.
- GK-ADR-039: All four hosting models are offered. The default offer is vendor-managed SaaS. On-premises and disconnected support are not withdrawn.
- GK-ADR-040: An enforcement point may use a signed offline bundle only within its expiry and only if that version is not revoked. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned.
- GK-ADR-041: There is no token passthrough. The HTTP hop uses MCP Bearer. Downstream exchange uses RFC 8693. The stdio or bridge credential type is Environment-retrieved stdio credential. Proof-of-possession is not applicable to those named types. The bridge credential model stays to be designed.
- GK-ADR-042: Gateway enforcement covers `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge. Other published MCP operations are out of scope and are not enforced. The 2025-11-25 unknown-method code stays unnamed.
- GK-ADR-043: Telemetry-only onboarding is transitional only and is labelled monitoring, never enforcement. The time limit stays unset.
- GK-ADR-044: A protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code stays unnamed until a citation names one.
- GK-ADR-045: The default audit retention period is 7 years. The period is configurable. After that period, audit files are archived. The archive storage product stays unnamed.

## Architecture diagram

The approved diagram showed clients, the five integration patterns, the two planes, OPA/Rego, evidence custody, and the fail-closed rule. The version below adds the governance portal, dashboards, admin console, and developer portal. Review of that experience-layer revision was completed by the enterprise architect on 22 December 2026. The diagram is implementation ready as a published view. Open queries stay open.

A further revision drafted for review on 24 December 2026 adds the command-line interface. That CLI addition is not approved. The CLI box is a view. It does not enforce tool traffic. The draft drawing places the CLI in the experience layer and does not draw a CLI transport binding. The CLI transport binding stays open.

```mermaid
flowchart TB
  subgraph clients [Clients]
    Client[Client]
    SDK[Language SDK]
  end

  subgraph patterns [Five integration patterns]
    Native[Native MCP client or server]
    GatewayRouted[MCP Gateway-routed execution]
    BridgePattern[Managed bridge or sidecar]
    RestSdk[REST API and language SDK]
    EventTelemetry[Event or webhook telemetry]
  end

  Client --> Native
  Client --> GatewayRouted
  Client --> BridgePattern
  Client --> RestSdk
  SDK --> RestSdk
  Client --> EventTelemetry

  subgraph experience [Experience layer]
    Portal[Governance portal]
    Dash[Dashboards]
    Admin[Admin console]
    DevPortal[Developer portal]
    CLI[Command-line interface]
  end

  subgraph control [Control plane]
    GovMCP[Governance MCP Server]
    REST[REST API]
    Events[Event or webhook]
    subgraph engine [Shared governance intelligence engine]
      OPA[OPA/Rego policy decision]
    end
  end

  Portal --> Dash
  Portal --> Admin
  Portal --> DevPortal
  Portal --> GovMCP
  Portal --> REST

  subgraph data [Runtime data plane]
    Gateway[MCP Gateway]
    Bridge[Managed bridge]
  end

  subgraph custody [Evidence custody]
    Capture[Runtime capture]
    Custody[Evidence custody]
  end

  FailClosed[Fail-closed rule: if identity, audience, scope, policy, manifest, or downstream-authorisation checks cannot complete, the governed action is not allowed]

  Native -->|advisory query| GovMCP
  GatewayRouted -->|routed MCP| Gateway
  BridgePattern -->|mediated traffic| Bridge
  RestSdk --> REST
  EventTelemetry --> Events

  GovMCP --> OPA
  REST --> OPA
  Gateway --> OPA
  Bridge --> OPA

  OPA --> FailClosed

  Gateway -->|durable handoff| Capture
  Bridge -->|durable handoff| Capture
  Events --> Capture
  Capture --> Custody
```

## What the repository contains

This repository currently holds the architecture source, the architecture diagram, the approved artefacts A through Q, and the missing-design documents whose review was completed by the enterprise architect on 22 December 2026. It also holds `design-cli.md`, drafted for review on 24 December 2026 and not approved, and `acronyms.md`. It does not contain implementation code. Review completion does not close open queries.

| File | What it is |
| --- | --- |
| `README.md` | This overview |
| `architecture-diagram.md` | Architecture diagram drawn from the approved decisions and artefacts A through Q |
| `GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx` | Baseline blueprint used for the design. Saved cover Version 1.4. Footer still Version 2.0 |
| `requirements-traceability-matrix.md` | Requirements traceability matrix. The requirements baseline is approved |
| `architectural-decisions.md` | Architectural decision record. The decisions are approved |
| `audit-retention-reference.md` | Audit files, default 7-year retention, configurable period, and archive after that period. Recorded on 24 December 2026 |
| `architecture-and-contract-consistency.md` | Validation report for the architecture and contract artefacts. It is not an approval |
| `artefact-a-requirements-capability-catalogue.md` | Artefact A. Requirements and capability catalogue |
| `artefact-b-architecture.md` | Artefact B. Logical and physical architecture |
| `artefact-c-mcp-server-gateway.md` | Artefact C. MCP server and MCP gateway design |
| `artefact-d-governance-integration-contract.md` | Artefact D. Governance Integration Contract |
| `artefact-e-service-decomposition.md` | Artefact E. Service decomposition and interface catalogue |
| `artefact-f-control-designs.md` | Artefact F. Control designs |
| `artefact-g-data-evidence-model.md` | Artefact G. Data model, evidence architecture, and retention model |
| `artefact-h-threat-model.md` | Artefact H. Threat model and security control catalogue |
| `artefact-i-deployment-patterns.md` | Artefact I. Deployment patterns |
| `artefact-j-nfr-slo-operations.md` | Artefact J. NFRs, SLOs, capacity, resilience, and operational runbooks |
| `artefact-k-integration-certification.md` | Artefact K. Enterprise integration strategy and adapter certification |
| `artefact-l-test-strategy.md` | Artefact L. Test strategy |
| `artefact-m-programme-plan.md` | Artefact M. Programme plan |
| `artefact-n-engineering-backlog.md` | Artefact N. Engineering backlog |
| `artefact-o-operating-model.md` | Artefact O. Governance operating model |
| `artefact-p-production-operations.md` | Artefact P. Production operations |
| `artefact-q-business-case.md` | Artefact Q. Executive business case |
| `design-portal-and-dashboard.md` | Portal, dashboard, admin console, and developer portal. Review completed by the enterprise architect on 22 December 2026 |
| `design-cli.md` | Command-line interface for inventory, policy, approvals, audit, incidents, reporting, and administration. Proposed commands: `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, `administration`. Drafted for review on 24 December 2026. Not approved |
| `design-runtime-controls.md` | Rate limiting, action budgets, and output validation. Review completed by the enterprise architect on 22 December 2026 |
| `design-governance-catalogue.md` | Non-goals, agent patterns, governance domains, policy packs, model governance, and Control Mapping. Review completed by the enterprise architect on 22 December 2026 |
| `design-onboarding.md` | Onboarding journey, samples, client guide, and conformance pack. Review completed by the enterprise architect on 22 December 2026. No conformance test has been run |
| `design-enterprise-adapters.md` | Adapter designs for section 13 categories left undesigned. Review completed by the enterprise architect on 22 December 2026. Not certified |
| `design-hosting-reference-and-network-views.md` | Hosting reference architectures, network views, and sizing methodology. Review completed by the enterprise architect on 22 December 2026 |
| `missing-design-index.md` | Index of the gaps covered by these designs. Review completed by the enterprise architect on 22 December 2026. CLI rows drafted for review on 24 December 2026. Not approved |
| `acronyms.md` | Acronyms used in the blueprint and the approved platform documents. A platform expansion is cited. A standard public expansion is marked as a standard public term. An expansion stays open only when the acronym is ambiguous or has no standard expansion |
| `consistency-and-adversarial-review.md` | Consistency audit and adversarial architecture review of 24 December 2026. It records corrections and leftover findings. It does not approve the CLI draft |

## Document status

Artefacts A through Q are approved by the enterprise architect on 22 December 2026. Approval of an artefact does not close its open queries. The consistency report is a validation report. It does not approve those artefacts.

Review of the design text added on 22 December 2026, including the files named `design-*.md` other than `design-cli.md`, `missing-design-index.md`, the added sections in artefacts A, C, F, G, K, M, and N, and the evidence-note update in the requirements matrix, was completed by the enterprise architect on 22 December 2026. Open queries stay open. Items that still need an unset value, a certification, or a test result stay implementation-blocked.

`design-cli.md`, and the CLI additions to `README.md`, `architecture-diagram.md`, artefact N, the requirements matrix, `missing-design-index.md`, and the blueprint, were drafted for review on 24 December 2026. That draft is not approved. Approval of earlier documents does not approve the CLI draft. The blueprint acronym section, and `acronyms.md`, were added on 24 December 2026. The consistency and adversarial review of 24 December 2026 is recorded in `consistency-and-adversarial-review.md`. That review does not approve the CLI draft.

Read the files in the order given at the top of this README. Open items named in those files stay open.

## Still open

The approved artefacts name these items as still open. They are not filled in here.

- The time limit for transitional telemetry-only onboarding is unset.
- Bridge credential model, process supervision, and failure behaviour stay to be designed.
- The HMAC key, key owner, and key store stay unnamed.
- Key ownership, residency, and the exact storage product stay open.
- The archive storage product stays unnamed. How long archived audit files are kept after archive is not set.
- Retention periods for inventory, policy, manifests, and runtime events stay open where those records are not audit files.
- The exact offline revocation channel stays undesigned.
- The error code for rejecting a protocol-valid out-of-scope method stays unnamed until a citation names one.
- The 2025-11-25 unknown-method code stays unnamed.
- Proposed Governance MCP Server product tool names in artefact C are not frozen.
- The isolation test bar is still to be specified before production claims.
- The CLI draft proposes command names `inventory`, `policy`, `approvals`, `audit`, `incidents`, `reporting`, and `administration`. Each name is proposed for review on 24 December 2026 and is not approved. Flags, the executable name, the CLI credential type, the CLI transport binding, and CLI error codes stay unnamed. `design-cli.md` was drafted for review on 24 December 2026 and is not approved.
