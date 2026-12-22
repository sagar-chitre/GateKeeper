# GateKeeper

AI Governance Platform

GateKeeper is an AI governance platform. The artefacts also call the product GateKeeper.AI. It gives enterprises one place to govern AI agents and AI-enabled applications that different teams build with different languages, frameworks, model providers, clouds, agent architectures, and deployment models.

## The problem

Teams build AI solutions independently. Those solutions do not share one application architecture. A query to a governance service does not prove that a later tool call was intercepted. An SDK check can be skipped. Telemetry after the fact does not stop an action. A gateway can enforce only the traffic that actually reaches it.

GateKeeper is meant to govern those heterogeneous solutions without forcing them onto a common stack, and without labelling a path as runtime-enforced unless the execution path is controlled.

## Main parts

### Governance

Governance covers inventory, policy, identity, risk, tool-manifest checks, human approval, and reporting. A shared governance intelligence engine is the one decision authority for every path. The control plane holds inventory, policy authoring and publication, trust, approvals, and configuration. The runtime data plane handles live requests.

The experience layer is the governance portal. It includes dashboards, the ten portal modules named in the blueprint, the approval centre, the admin console, and the developer portal. Review of the portal design in `design-portal-and-dashboard.md` was completed by Sagar Chitre on 22 December 2026. The screen design is implementation ready. Measured baselines and results stay blocked, because none are recorded. A portal view is not isolation and is not a runtime-enforcement claim. The product is judged by discovered, governed, and enforced activity, not by the number of agents registered in the portal. No success-measure baseline or result is recorded.

GateKeeper has two MCP roles:

- The Governance MCP Server is for pull and query. A successful query is advisory.
- The MCP Gateway intercepts MCP traffic that reaches it.

There are four governance modes: advisory, SDK-integrated, gateway-enforced, and observability-only. Runtime-enforced is a claim, used only when the execution path is controlled.

There are five integration patterns, each with a stated limit:

- Native MCP client or server
- MCP Gateway-routed execution
- Managed bridge or sidecar
- REST API and language SDK
- Event or webhook telemetry

MCP is the first integration surface. It is not the only one. GateKeeper also uses REST, optional language SDKs, managed bridges, and events. It does not mandate a client language, framework, model provider, cloud, agent architecture, or deployment model.

Privileged production actions must use a controlled path. A production action is privileged when it can change access or permissions, move or disclose protected data, spend money or create a payment obligation, change a system of record, or run with high autonomy and no human approval. Read-only or advisory use may onboard without a runtime-enforcement claim.

### MCP gateway

The MCP Gateway authenticates the caller, inspects MCP traffic that reaches it, compares tool definitions with the approved baseline, obtains a deterministic decision, enforces obligations, pauses for a transaction-bound approval when required, calls downstream with separate credentials, and records evidence.

On both supported MCP revisions, 2026-07-28 and 2025-11-25, gateway enforcement covers `tools/list` and `tools/call` for traffic through the gateway or the bridge, including comparison with the approved baseline. Other MCP operations published in the gateway draft are out of scope and are not enforced. A protocol-valid out-of-scope method is rejected by the gateway and is not forwarded.

The gateway does not intercept traffic it never receives. A remote HTTP gateway does not intercept unmediated stdio. stdio and private tools are brought under enforcement only through a managed bridge or sidecar that mediates the actual tool traffic, plus host controls. If the bridge is absent or bypassed, the path is not gateway-enforced.

On an enforcement path that receives a bearer token, the inbound token is not passed downstream. Downstream calls use separate credentials.

### Policy

Privileged allow, deny, require-approval, and quarantine outcomes come from deterministic policy-as-code. A language model is not the final authority for those outcomes.

The selected policy engine is OPA/Rego. Mandatory checks fail closed. If identity, audience, scope, policy, or manifest checks cannot be completed, the governed action is not allowed. The decision values used across paths are `ALLOW`, `DENY`, `REQUIRE_HITL`, `QUARANTINE`, and `INDETERMINATE`. Those values belong to the Governance Integration Contract. They are not MCP protocol fields.

The control plane publishes signed, versioned policy bundles. An enforcement point activates a bundle only after signature and version checks. An unsigned bundle must not be activated. Local evaluation uses that published policy.

The approved policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. The author does not publish alone. Publication uses maker-checker. The security architect is consulted where the policy changes identity, bypass, fail-closed, human-approval, or evidence behaviour. The client remains accountable for tenant policy.

An approval authorises one exact transaction. If a bound parameter or context changes, that approval is invalid.

### Evidence

Every production governed path produces append-only, tamper-evident evidence that an independent party can verify. Runtime components capture evidence and hand it off. Custody, integrity verification, retention, and independent audit access sit behind controls that the producing runtime cannot use to rewrite history.

If required evidence cannot be recorded durably, the outcome is not reported as a successful governed execution. Default evidence stores metadata and references. Full prompts and payloads are not stored by default. A matching manifest hash is integrity evidence. It is not proof that a tool is safe.

## What is decided

The requirements baseline and the architectural decisions in `architectural-decisions.md` were approved by the enterprise architect, Sagar Chitre, on 22 December 2026. That file records 44 approved decisions and none still proposed. Approving those decisions does not approve the later architecture artefacts. Artefacts A through Q were approved separately by Sagar Chitre on 22 December 2026. Approval of an artefact does not close its open queries.

Among the decided points:

- One shared governance intelligence engine serves every path.
- The control plane and the runtime data plane stay separate.
- The Governance MCP Server queries. The MCP Gateway enforces traffic that reaches it.
- Mandatory checks fail closed. Inbound bearer tokens are not passed downstream.
- The policy engine is OPA/Rego. The platform operator authors, tests, and publishes policy after the risk owner approves.
- GateKeeper supports MCP 2026-07-28 and dual-era 2025-11-25.
- Gateway enforcement scope is `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge.
- Runtime evidence capture is separate from control-plane evidence custody.
- Digest rules use a deterministic canonical form. A hash of raw JSON is not acceptable.

## Architecture diagram

The approved diagram showed clients, the five integration patterns, the two planes, OPA/Rego, evidence custody, and the fail-closed rule. The version below adds the governance portal, dashboards, admin console, and developer portal. Review of that experience-layer revision was completed by Sagar Chitre on 22 December 2026. The diagram is implementation ready as a published view. Open queries stay open.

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

  FailClosed[Fail-closed rule: if identity, audience, scope, policy, or manifest checks cannot complete, the governed action is not allowed]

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

This repository currently holds the architecture source, the architecture diagram, the approved artefacts A through Q, and the missing-design documents whose review was completed by Sagar Chitre on 22 December 2026. It does not contain implementation code. Review completion does not close open queries.

| File | What it is |
| --- | --- |
| `README.md` | This overview |
| `architecture-diagram.md` | Architecture diagram drawn from the approved decisions and artefacts A through Q |
| `GateKeeper_AI_Architecture_and_Delivery_Blueprint_v4.docx` | Baseline blueprint used for the design |
| `requirements-traceability-matrix.md` | Requirements traceability matrix. The requirements baseline is approved |
| `architectural-decisions.md` | Architectural decision record. The decisions are approved |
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
| `design-portal-and-dashboard.md` | Portal, dashboard, admin console, and developer portal. Review completed by Sagar Chitre on 22 December 2026 |
| `design-runtime-controls.md` | Rate limiting, action budgets, and output validation. Review completed by Sagar Chitre on 22 December 2026 |
| `design-governance-catalogue.md` | Non-goals, agent patterns, governance domains, policy packs, model governance, and Control Mapping. Review completed by Sagar Chitre on 22 December 2026 |
| `design-onboarding.md` | Onboarding journey, samples, client guide, and conformance pack. Review completed by Sagar Chitre on 22 December 2026. No conformance test has been run |
| `design-enterprise-adapters.md` | Adapter designs for section 13 categories left undesigned. Review completed by Sagar Chitre on 22 December 2026. Not certified |
| `design-hosting-reference-and-network-views.md` | Hosting reference architectures, network views, and sizing methodology. Review completed by Sagar Chitre on 22 December 2026 |
| `missing-design-index.md` | Index of the gaps covered by these designs. Review completed by Sagar Chitre on 22 December 2026 |

## Document status

Artefacts A through Q are approved by Sagar Chitre on 22 December 2026. Approval of an artefact does not close its open queries. The consistency report is a validation report. It does not approve those artefacts.

Review of the design text added on 22 December 2026, including the files named `design-*.md`, `missing-design-index.md`, the added sections in artefacts A, C, F, G, K, M, and N, and the evidence-note update in the requirements matrix, was completed by Sagar Chitre on 22 December 2026. Open queries stay open. Items that still need an unset value, a certification, or a test result stay implementation-blocked.

Read `architectural-decisions.md` for the decided direction, and read the artefact files for the approved designs. Open items named in those files stay open.

## Still open

The approved artefacts name these items as still open. They are not filled in here.

- The time limit for transitional telemetry-only onboarding is unset.
- Bridge credential model, process supervision, and failure behaviour stay to be designed.
- The HMAC key, key owner, and key store stay unnamed.
- Retention period, key ownership, residency, and the exact storage product stay open.
- The exact offline revocation channel stays undesigned.
- The error code for rejecting a protocol-valid out-of-scope method stays unnamed until a citation names one.
- The 2025-11-25 unknown-method code stays unnamed.
- Proposed Governance MCP Server product tool names in artefact C are not frozen.
- The isolation test bar is still to be specified before production claims.
