# GateKeeper architecture diagram

**Date:** 22 December 2026
**Status:** The approved drawing used the architectural decisions and artefacts A through Q. On 22 December 2026 the diagram was revised to include the experience layer. Review of that revision was completed by Sagar Chitre on 22 December 2026. The diagram is implementation ready as a published view. Approval of the earlier documents does not close their open queries. Open queries stay open. This diagram does not invent values for them.

The diagram shows clients, the five integration patterns, the governance portal, dashboards, the admin console, the developer portal, the Governance MCP Server, the MCP Gateway, the managed bridge, the control plane, the runtime data plane, OPA/Rego policy decision, evidence custody, and the fail-closed rule. The portal boxes are views and commands. They do not enforce tool traffic.

A native MCP query is advisory. Gateway-routed enforcement applies only to traffic that reaches the MCP Gateway. A remote HTTP gateway does not intercept unmediated stdio. The managed bridge enforces only traffic it mediates. REST API and language SDK checks can be skipped. Event or webhook telemetry does not prevent execution. Mandatory checks fail closed. If identity, audience, scope, policy, or manifest checks cannot be completed, the governed action is not allowed.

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
