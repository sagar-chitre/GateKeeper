# Hosting reference architectures and network views

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open.
**Date:** 22 December 2026
**Inputs:** Blueprint v4 sections 24 and 30; artefacts B, I, and O; `GK-ADR-039`; `GK-REQ-0189`; `GK-REQ-0196`.
**No region, key owner, sizing number, or offline revocation channel is invented.**

Identifiers: `GK-HRA`, `GK-NET`.

---

## 1. Shared rules

These views adopt the approved hosting rules. They add the reference descriptions and network views that artefact M still listed as owed.

- Vendor-managed SaaS is the default offer. `GK-ADR-039`.
- Client-side components use outbound TLS to the control plane. Inbound internet access into the client network is not required. `GK-REQ-0196`.
- A SaaS control plane with no customer-side enforcement point is not gateway enforcement. `GK-ADR-039`.
- Tenant isolation applies in shared SaaS and in dedicated hosting. `GK-ADR-011`. The isolation test bar stays open.
- Region selection is allowed. No region is named. `GK-G-OPEN-003`.
- Client-managed keys are allowed. Key ownership stays open. `GK-G-OPEN-002`.
- Kubernetes is a supported option. It is not a client mandate. Blueprint section 24.2 and section 28.
- Gateway placement, when interception is required: close to the agent and tool boundary, as a container or a small Kubernetes workload, or as a VM or container package where the client has no Kubernetes. Blueprint section 24.2. This placement statement is adopted from the blueprint hosting topology. It does not mandate Kubernetes.

Sequence views for the five patterns already exist in artefact B sections 6.1 to 6.6. This document adds the network view for each approved pattern. It does not replace those sequence views.

---

## 2. Hosting reference architectures

### GK-HRA-001 — Vendor-managed SaaS

- **Control plane:** Provider-hosted and provider-operated.
- **Gateway and bridge:** Optional, in the client network or cloud, only where interception or private connectivity requires it.
- **Connectivity:** Customer-side components initiate outbound TLS to the SaaS control plane for bundle pull, identity, and evidence handoff.
- **Trust boundary:** The client network boundary. The SaaS control plane does not receive client tool traffic unless that traffic is explicitly routed to a customer-side enforcement point.
- **Honest label:** SaaS hosting of the control plane is not gateway enforcement of client tool traffic.
- **Responsibility:** Provider operates the control plane. Client operates any customer-side enforcement point and bypass controls. Artefact O section 4.
- **Open:** Residency region, key ownership, retention, storage product.

### GK-HRA-002 — Client-managed cloud

- **Control plane:** Client cloud account.
- **Gateway and bridge:** Client cloud, near the workload, where interception is required.
- **Connectivity:** Outbound or private connectivity to the control plane the deployment uses. Inbound internet access into the client network is not required.
- **Responsibility:** Client operates infrastructure and platform lifecycle. Provider supplies supported deployment packages.
- **Open:** Cloud provider, region, key ownership.

### GK-HRA-003 — Private or on-premises

- **Control plane:** Client infrastructure, including restricted networks.
- **Gateway and bridge:** Client infrastructure, close to the tools.
- **Connectivity:** Outbound-only where the network allows a controlled path out. Where disconnected, policy sync is offline and controlled. `GK-ADR-040`.
- **Responsibility:** Client operates the deployment. Offline update and support are client-operated.
- **Open:** Offline revocation channel. Residency. Key ownership.

### GK-HRA-004 — Hybrid

- **Control plane:** Provider or client.
- **Gateway and bridge:** Close to workloads and tools at each site that requires interception.
- **Connectivity:** Each client-side component uses outbound connectivity to the control plane it is registered with. Bundle distribution and evidence routing are required for every site that cannot use the default SaaS path.
- **Honest label:** Each call is labelled from the path that actually handled it.
- **Open:** Which sites host the control plane is a client hosting choice. No site list is invented.

---

## 3. Network views for the five integration patterns

### GK-NET-001 — Native MCP client or server

```mermaid
flowchart LR
  Agent[Agent] -->|MCP query| GovMCP[Governance MCP Server]
  Agent -->|Direct tool call| Tool[Downstream tool]
```

The query crosses to the Governance MCP Server. The later tool call, if it does not reach a controlled path, stays outside GateKeeper. The path is advisory.

### GK-NET-002 — MCP Gateway-routed execution

```mermaid
flowchart LR
  Agent[Agent] -->|Routed MCP| Gateway[MCP Gateway]
  Gateway -->|Separate downstream credential| Tool[Downstream MCP server]
  Gateway -->|Outbound evidence handoff| Custody[Evidence custody]
  Bypass[Direct call outside gateway] -.->|Uncovered or denied by bypass control| Tool
```

Enforcement applies only to traffic that reaches the gateway. Bypass controls sit outside the gateway.

### GK-NET-003 — Managed bridge or sidecar

```mermaid
flowchart LR
  Agent[Agent] -->|Mediated call| Bridge[Managed bridge]
  Bridge --> Local[Local stdio or private tool]
  Agent -.->|Unmediated call| Local
```

The remote HTTP gateway does not see unmediated stdio. Bridge credentials stay undesigned.

### GK-NET-004 — REST API and language SDK

```mermaid
flowchart LR
  App[Application] -->|Optional pre-check| REST[GateKeeper REST API]
  App -->|Tool call the application makes| Tool[Downstream tool]
```

The application can skip the check. The path is SDK-integrated.

### GK-NET-005 — Event or webhook telemetry

```mermaid
flowchart LR
  Platform[Agent platform] -->|Lifecycle or execution event| Events[Event or webhook ingest]
  Platform -->|Tool call| Tool[Downstream tool]
```

The event does not prevent the tool call. The path is observability-only.

**Network-view count:** 5.

---

## 4. Sizing methodology

Section 30 requires small-footprint profiles with a sizing methodology, and forbids invented sizing without throughput, concurrency, retention, and availability inputs.

The profiles remain `GK-I-PRF-001` to `GK-I-PRF-004`. They are packaging choices.

Sizing method, with no numbers:

1. State the workload inputs artefact J names as missing: throughput, concurrency, tenant count, payload size, evidence volume, HITL volume, and query volume. `GK-J-CAP-001` to `GK-J-CAP-009`.
2. State the configured audit retention period. The default is 7 years. After that period, audit files are archived.
3. State the availability target as the unvalidated section 12 planning target, and measure it only after a measurement window exists.
4. Size the control plane, gateway, and evidence path separately, because they scale independently. `GK-REQ-0159`.
5. Do not publish a CPU, memory, or instance count before those inputs exist.

No sizing number is stated in this design.

---

## 5. Section 30 items already designed elsewhere

| Section 30 item | Where it lives | Limit |
| --- | --- | --- |
| Hosting reference architectures | This document | Regions and keys open |
| Network and sequence diagrams | Sequence views in artefact B. Network views in this document. | Bridge credentials open |
| Client onboarding guide | `design-onboarding.md` | No client values invented |
| Governance catalogue and policy-pack model | `design-governance-catalogue.md` | Thresholds open |
| SaaS and self-hosted maintenance | Artefact P | Support window and key ownership open |
| Small-footprint profiles and sizing methodology | Profiles in artefact I. Methodology in this document. | Workload inputs missing |
| Provider and client RACI | Artefact O section 4 | Unchanged |
| Product editions and commercial packaging | Artefact Q | No price stated |
| Runbooks | Artefact J and artefact P | Several limits remain open |

---

## 6. Open items

- Residency regions.
- Key ownership.
- Offline revocation channel.
- Isolation test bar.
- Workload inputs and sizing numbers.
- Bridge credentials.

## 7. Implementation readiness

Review completed by the enterprise architect on 22 December 2026. No sizing number is stated. No gate has passed.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Hosting reference architectures `GK-HRA-001` to `GK-HRA-004` | Implementation ready as placement and connectivity descriptions | Region and key-ownership values stay blocked. They are not set. |
| Network views `GK-NET-001` to `GK-NET-005` | Implementation ready | The bridge view stays blocked for credential behaviour. Bridge credentials are undesigned. |
| Sizing methodology | Implementation ready as the method | Sizing numbers stay blocked until workload inputs exist. |
| Disconnected operation | Implementation-blocked for revocation | The offline revocation channel stays undesigned. Fail-closed degraded behaviour stays as approved. |
| Isolation production claim | Implementation-blocked | The isolation test bar is not stated. |
