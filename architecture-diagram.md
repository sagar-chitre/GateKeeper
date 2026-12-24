# GateKeeper architecture diagram

**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.

**Date:** 22 December 2026. CLI addition drafted for review on 24 December 2026.
**Status:** The approved drawing used the architectural decisions and artefacts A through Q. On 22 December 2026 the diagram was revised to include the experience layer. Review of that revision was completed by the enterprise architect on 22 December 2026. The portal revision is implementation ready as a published view. Approval of the earlier documents does not close their open queries. Open queries stay open. This diagram does not invent values for them.

On 24 December 2026 the diagram was revised again to include the command-line interface. That CLI addition is drafted for review. It is not approved. The CLI box is an experience-layer view. It does not draw a CLI transport binding. The CLI transport binding stays open.

The diagram shows clients, the five integration patterns, the governance portal, dashboards, the admin console, the developer portal, the command-line interface, the Governance MCP Server, the MCP Gateway, the managed bridge, the control plane, the runtime data plane, OPA/Rego policy decision, evidence custody, and the fail-closed rule. The portal boxes and the CLI box are views and commands. They do not enforce tool traffic.

A native MCP query is advisory. Gateway-routed enforcement applies only to traffic that reaches the MCP Gateway. A remote HTTP gateway does not intercept unmediated stdio. The managed bridge enforces only traffic it mediates. REST API and language SDK checks can be skipped. Event or webhook telemetry does not prevent execution. The CLI does not intercept tool traffic and is not a bypass control. Mandatory checks fail closed. If identity, audience, scope, policy, manifest, or downstream-authorisation checks cannot be completed, the governed action is not allowed. On an enforcement path that receives a bearer token, the inbound token is not passed downstream. An approval authorises one exact transaction. A null digest is not a binding.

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
