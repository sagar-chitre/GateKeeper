# Artefact I — Deployment Patterns

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:**
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/requirements-traceability-matrix.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architectural-decisions.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-a-requirements-capability-catalogue.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-b-architecture.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-c-mcp-server-gateway.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-d-governance-integration-contract.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-e-service-decomposition.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-f-control-designs.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-g-data-evidence-model.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-h-threat-model.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Status of inputs:** Artefacts B, C, D, E, F, G and H were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts J–Q or implementation code.**

Identifiers in this artefact are stable: `GK-I-PAT`, `GK-I-HST`, `GK-I-PRF`, `GK-I-OQ`.

---

## 1. Purpose and constraints

This artefact defines deployment patterns for public cloud, private cloud, hybrid, on-premises, Kubernetes, VM, restricted network, and multi-region. GK-REQ-0008, GK-REQ-0180.

Each pattern states control-plane placement, gateway and bridge placement, connectivity, identity, evidence routing, failure behaviour, and the honest enforcement label.

Binding constraints:

- Vendor-managed SaaS is the default offer. Client-managed cloud, private or on-premises, and hybrid remain supported. GK-ADR-039, GK-REQ-0208.
- A SaaS control plane with no customer-side enforcement point is not gateway enforcement of client tool traffic. GK-ADR-039.
- Runtime enforcement is claimed only when the execution path is controlled. GK-ADR-021.
- Kubernetes is a supported option. It is not a client mandate. GK-REQ-0008.
- No cloud provider is mandated. No client language, framework, model provider, agent architecture, or deployment model is mandatory. GK-ADR-010.
- Client-side components use outbound connectivity to the control plane. Inbound internet access into the client network is not required. GK-REQ-0196.
- Mandatory checks fail closed. `INDETERMINATE` does not become `ALLOW`. GK-ADR-023.
- GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. The exact offline revocation channel stays undesigned.
- Residency regions and key ownership stay open. The default audit retention period is 7 years, configurable, with archive after that period. GK-G-OPEN-001, GK-G-OPEN-002, GK-G-OPEN-003.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact and are not locked here. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
- Privileged production actions must use a controlled path. The starter privileged-action catalogue is approved. The telemetry time limit stays open. GK-ADR-036, GK-ADR-043.
- No MCP method is invented.

**Pattern count:** 8.

Deployable units used here are the units in artefact E: GK-E-DU-001 control-plane core, GK-E-DU-002 runtime gateway, GK-E-DU-003 managed bridge, and GK-E-DU-004 evidence custody. The custody boundary is approved. This artefact is approved. Approval of this artefact does not close its open queries.

---

## 2. Shared rules for every pattern

### 2.1 Placement

| Component | Placement rule |
| --- | --- |
| Control plane, GK-E-DU-001 | Provider-hosted for the SaaS default, or client-hosted where the hosting model requires it. Administration only. It does not enforce client tool traffic by itself. GK-ADR-029. |
| Runtime gateway, GK-E-DU-002 | Placed close to the agent and tool network boundary, and only where interception or a private enforcement boundary is required. |
| Managed bridge, GK-E-DU-003 | Placed next to stdio, private, legacy, or non-MCP tools that must be mediated. It enforces only traffic it mediates. If the bridge is absent or bypassed, the path is not gateway-enforced. Credential model stays to be designed. GK-ADR-037 approved. |
| Evidence custody, GK-E-DU-004 | Boundary the producing runtime cannot rewrite. Custody boundary approved. GK-ADR-032. Residency, key ownership, and the exact storage product stay open. |
| Bypass controls | Downstream ACLs, egress controls, and workload identity sit in client and target infrastructure. They are not a GateKeeper service. GK-ADR-008, GK-B-CMP-015. |

Control plane, runtime enforcement, and integration components stay independently deployable. GK-ADR-002, GK-REQ-0048. The core stays compact. One microservice per feature is not required. GK-REQ-0049.

### 2.2 Connectivity

Client-side gateways, bridges, and connectors initiate outbound TLS to the control plane for bundle pull, identity, and evidence handoff. The design does not require the control plane to open an inbound internet path into the client network. Private connectivity is allowed where the client network requires it.

A client-side component that cannot reach the control plane does not invent a local policy. It may evaluate only an already activated signed bundle, and only while that bundle remains verifiable under the rules in section 4. GK-ADR-018.

### 2.3 Identity

Every identity, policy, inventory, approval, decision, and evidence record is tenant-scoped. Cross-tenant access is denied. Shared SaaS and dedicated hosting both keep that rule. GK-ADR-011. The default tenancy model and the isolation test bar remain open. GK-G-OPEN-006.

Callers authenticate with the enterprise identity provider or workload identity. The provider product is not mandated. On a controlled path, the inbound bearer token is not passed downstream. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. GK-ADR-004, GK-ADR-041.

Workload identity supports bypass controls. It does not by itself decide whether a tool action is allowed. GK-H-BYP-003.

### 2.4 Evidence routing

The gateway or bridge captures evidence for traffic it actually handled. Query and SDK evidence uses enforcement claim `none`. GK-G-EVT-001, GK-G-EVT-004.

Routing follows the evidence architecture in artefact G: capture, then handoff to custody. Gateway-local or bridge-local logs are not the evidence store. Where policy requires evidence for a governed outcome, a failed handoff is not reported as successful governed execution. Evidence is handed off durably before the governed outcome is acknowledged. GK-ADR-032 approved, GK-A-AC-017.

Default evidence minimises prompts and payloads. GK-ADR-014. Retention lock or equivalent write protection is required for the evidence claim. The default audit retention period is 7 years and is configurable. After that period, audit files are archived. GK-G-OPEN-001. Region selection for control-plane metadata and evidence is allowed. Regions are not numbered. GK-G-OPEN-003. Who owns the keys is open. Secrets are not embedded in configuration files. GK-REQ-0196, GK-G-OPEN-002.

### 2.5 Honest enforcement label

| Situation | Honest label |
| --- | --- |
| Control plane only, including SaaS with no customer-side gateway or bridge | Advisory, SDK-integrated, or observability-only. Not runtime-enforced. GK-ADR-029, GK-A-UC-018. |
| Gateway present, and the call reaches it on a path that cannot bypass it | Gateway-enforced for that call only. Confirmed gateway scope in the contract is `tools/list` and `tools/call`. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| Bridge mediates the call | Enforced only for that mediated traffic. |
| Direct, stdio, embedded, or private call that the gateway or bridge does not receive | Not gateway-enforced. Report uncovered, or show that bypass controls denied it. GK-H-THR-002, GK-H-THR-018. |
| Query, SDK, or telemetry | Not runtime prevention. GK-H-THR-011. |

Presence of a hosting pattern, a Kubernetes cluster, or a gateway package is not an enforcement claim.

### 2.6 Common failure behaviour

| Failure | Behaviour |
| --- | --- |
| Identity, audience, scope, policy, or manifest check cannot complete | Do not allow. GK-ADR-023, GK-B-FLOW-002. |
| Bundle signature or version check fails | Do not activate the bundle. Mandatory checks fail closed. GK-ADR-018. |
| Evidence handoff fails | Do not report successful governed execution. GK-C-FLOW-017. |
| Control plane unreachable, and no valid activated bundle is available | Mandatory enforcement checks fail closed. |
| Direct path remains open | The call is not gateway-enforced. GK-ADR-008. |

---

## 3. Hosting models

These four models are the approved hosting set. The eight patterns in section 5 are placements that can use these models. GK-ADR-039.

| ID | Hosting model | Control plane | Gateway and bridge | Provider and client responsibility | Enforcement note |
| --- | --- | --- | --- | --- | --- |
| GK-I-HST-001 | Vendor-managed SaaS | Provider-hosted. Default offer. | Optional customer-side gateway or bridge, only where interception or private connectivity requires it. | Provider operates the control plane. Client operates any customer-side enforcement point and the client-side bypass controls. | A SaaS control plane with no customer-side enforcement point is not gateway enforcement of client tool traffic. |
| GK-I-HST-002 | Client-managed cloud | Client cloud account. | Client cloud, near the workload. | Client operates infrastructure and the platform lifecycle. Provider supplies supported deployment packages. | Same mode rules. |
| GK-I-HST-003 | Private or on-premises | Client infrastructure. | Client infrastructure. | Client operates the deployment, including restricted networks. Offline update and support are client-operated. | Same mode rules. Disconnected-mode degraded behaviour is approved. GK-ADR-040. Offline revocation channel undesigned. |
| GK-I-HST-004 | Hybrid | Provider or client. | Close to workloads and tools. | Split by where each unit runs. Outbound connectivity, bundle distribution, and evidence routing must be designed for that split. | Same mode rules. Custody boundary approved. Residency stays open. |

SaaS and dedicated deployments both isolate tenant configuration, identities, policies, metadata, and evidence. GK-ADR-011.

---

## 4. Disconnected behaviour

GK-ADR-040 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. This section records the approved disconnected-mode degraded behaviour. It does not design the exact offline revocation channel.

Approved behaviour:

- Signed offline bundles, where used, have expiry. Blueprint section 24.2. GK-REQ-0197.
- An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. GK-ADR-040.
- An enforcement point does not continue on an unverifiable mandatory policy. GK-ADR-018, GK-ADR-023.
- When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. GK-ADR-040.
- When a mandatory check cannot complete, the decision is not `ALLOW`. Degraded mode must not silently allow privileged actions. GK-ADR-023, GK-ADR-040.
- The user-visible result of that failure is denial or `INDETERMINATE`. It is not a successful governed execution.
- Fail open while disconnected, so that tools keep working, is rejected by the approved fail-closed decision.

What stays undesigned:

- The exact offline revocation channel. It is not invented here.
- Any claim that disconnected operation is an approved GateKeeper governance mode.

A restricted or disconnected deployment may use a signed offline bundle only within the approved limits above. If bundle status cannot be established, mandatory checks fail closed. The offline revocation channel remains undesigned. This artefact is approved. Approval of this artefact does not close its open queries.

---

## 5. Deployment patterns

### GK-I-PAT-001 — Public cloud

- **Control-plane placement:** Provider-hosted SaaS by default, or the client’s public-cloud account when the client chooses client-managed cloud. No cloud provider is named or required.
- **Gateway and bridge placement:** Customer-side, in the client’s public-cloud network, only where interception or private connectivity is required. A starter SaaS deployment may omit the gateway.
- **Connectivity:** Client-side components use outbound TLS to the control plane. Inbound internet access into the client network is not required.
- **Identity:** Tenant-scoped identities. Enterprise identity provider or workload identity. Non-passthrough on any controlled path. Downstream exchange is RFC 8693. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F.
- **Evidence routing:** Capture on the path that handled the call. Handoff to custody in the selected hosting boundary. Region and key ownership open. Default audit retention is 7 years, configurable, then archive. Custody boundary approved.
- **Failure behaviour:** Section 2.6. If the customer-side path cannot complete a mandatory check, it does not allow.
- **Honest enforcement label:** SaaS or public-cloud hosting of the control plane is not gateway enforcement. Gateway-enforced applies only to client tool traffic that reaches a customer-side controlled path and cannot bypass it.

### GK-I-PAT-002 — Private cloud

- **Control-plane placement:** Client private-cloud infrastructure, or a provider control plane reached over outbound or private connectivity.
- **Gateway and bridge placement:** Inside the private cloud, close to the agent and tool boundary. Bridge where stdio, private, or non-MCP tools must be mediated.
- **Connectivity:** Outbound or private connectivity from client-side components to the control plane. Inbound internet access into the private cloud is not required.
- **Identity:** Tenant-scoped. Client identity provider and workload identity are allowed. The identity product is not mandated.
- **Evidence routing:** Same capture and handoff rules. Evidence may stay in the client boundary when the control plane is client-hosted. Region selection is allowed and not numbered.
- **Failure behaviour:** Section 2.6. A private network does not relax fail-closed checks.
- **Honest enforcement label:** Private-cloud placement is not enforcement. The label depends on whether the tool call reaches a controlled gateway or bridge path.

### GK-I-PAT-003 — Hybrid

- **Control-plane placement:** Provider or client, as chosen for that deployment.
- **Gateway and bridge placement:** Close to each workload and tool location. Distributed gateways are allowed. Bridges sit beside local or private tools.
- **Connectivity:** Each client-side component uses outbound connectivity to the control plane for bundles, identity, and evidence handoff. Inbound internet access into each client network is not required. Bundle distribution and evidence routing must be designed for every site that cannot use the default SaaS path.
- **Identity:** One tenant scope across sites. A site identity does not grant another tenant’s records. Cross-site workload identity supports bypass controls. It does not replace policy.
- **Evidence routing:** Each gateway or bridge captures only traffic it handled. Evidence is handed to the custody boundary for that deployment. Cross-site routing does not make local logs the evidence store. Custody boundary approved. Residency stays open.
- **Failure behaviour:** A site that cannot verify policy or complete a mandatory check fails closed for its controlled path. Another site’s successful check does not allow the failed site.
- **Honest enforcement label:** Hybrid placement does not create one estate-wide enforcement claim. Each call is labelled from the path that handled it. Uncovered sites and uncovered paths are reported.

### GK-I-PAT-004 — On-premises

- **Control-plane placement:** Client-hosted control plane on client infrastructure, or a remote control plane if the network allows outbound connectivity.
- **Gateway and bridge placement:** On the same client infrastructure, close to on-premises agents and tools. Bridge for local stdio and private tools.
- **Connectivity:** Outbound connectivity where the network permits it. Restricted cases are covered by GK-I-PAT-007.
- **Identity:** Client-operated identity and workload identity. Tenant scope still applies to a single-tenant on-premises deployment.
- **Evidence routing:** Capture locally. Custody may be client-hosted. Independent verification still requires a party that cannot rewrite the chain. Key ownership and region stay open. The default audit retention period is 7 years and is configurable. After that period, audit files are archived.
- **Failure behaviour:** Section 2.6. Client operation of the servers does not authorise fail-open.
- **Honest enforcement label:** An on-premises control plane is not runtime enforcement. Enforcement requires a controlled gateway or bridge path on that infrastructure.

### GK-I-PAT-005 — Kubernetes

- **Control-plane placement:** May run as Kubernetes workloads when the hosting party chooses that option. The control plane is not required to run on Kubernetes.
- **Gateway and bridge placement:** Blueprint section 24.2 prefers a container or small Kubernetes workload close to the agent and tool boundary. That preference is a supported packaging option. Clients without Kubernetes use the VM or other container package. GK-REQ-0008.
- **Connectivity:** Same outbound rule. Cluster networking does not require inbound internet access into the client network.
- **Identity:** Workload identity may be the cluster’s workload identity. The identity product is not mandated. Non-passthrough still applies on a controlled path.
- **Evidence routing:** Same capture and handoff rules. Pod or node logs are not the evidence store.
- **Failure behaviour:** Section 2.6. A failed pod does not convert a mandatory check into `ALLOW`. Traffic that misses the gateway service is not intercepted.
- **Honest enforcement label:** A Kubernetes deployment is not gateway-enforced because the gateway runs in the cluster. The label applies only to calls that reach the gateway on a controlled path.

### GK-I-PAT-006 — VM

- **Control-plane placement:** May run on VMs where the hosting party chooses that package.
- **Gateway and bridge placement:** VM or container package, including for clients without Kubernetes. Bridge may run on a VM, desktop, or on-premises host beside the tool. Blueprint section 2 names container, VM, desktop, on-premises, and restricted environments for the bridge.
- **Connectivity:** Same outbound rule.
- **Identity:** Host or workload identity on the VM. Product not mandated.
- **Evidence routing:** Same capture and handoff rules. VM logs are not the evidence store.
- **Failure behaviour:** Section 2.6.
- **Honest enforcement label:** A VM package is a placement choice. It does not change the mode rules. A bridge on a VM enforces only traffic it mediates.

### GK-I-PAT-007 — Restricted network

- **Control-plane placement:** Local gateway, and optionally a client-hosted control plane. Blueprint section 25.1.
- **Gateway and bridge placement:** Inside the restricted network, close to the tools. Bridge for local stdio and private execution that a remote gateway cannot see. GK-REQ-0151, GK-H-THR-018.
- **Connectivity:** Outbound-only where the network allows a controlled path out. Where the network is disconnected, policy sync is offline and controlled. Inbound internet access into the restricted network is not required.
- **Identity:** Local or enterprise identity as the client network allows. Workload identity remains part of bypass control. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. Bridge credentials stay to be designed. GK-ADR-037 is approved and does not invent credentials.
- **Evidence routing:** Capture inside the restricted network. Handoff uses the allowed outbound path, or remains local until that path is available. A governed outcome is not reported successful if required evidence cannot be handed off. The custody boundary is approved. How offline evidence is later transferred is not a disconnected-mode design. GK-ADR-032, GK-ADR-040.
- **Failure behaviour:** Section 2.6 and section 4. An enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. If the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Privileged actions are not silently allowed. The offline revocation channel is not designed here. GK-ADR-040 is approved and does not approve this artefact.
- **Honest enforcement label:** A restricted network is not enforcement. Calls that reach the local gateway or bridge on a controlled path may be labelled enforced for that path only. Calls the local controls do not receive are uncovered.

### GK-I-PAT-008 — Multi-region

- **Control-plane placement:** One or more control-plane regions. Region selection for control-plane metadata is allowed. No region is named. GK-G-OPEN-003.
- **Gateway and bridge placement:** Close to workloads in each region that requires interception. A gateway in one region does not intercept another region’s traffic unless that traffic is routed to it.
- **Connectivity:** Client-side components in each region use outbound connectivity to the control plane they are registered with. Inbound internet access into client networks is not required.
- **Identity:** Tenant scope crosses regions. A regional placement does not create a separate tenant, and it does not weaken cross-tenant denial. GK-ADR-011.
- **Evidence routing:** Evidence for a region is routed to the custody boundary selected for that deployment. Region selection for evidence is allowed and not numbered. Cross-region copy is not assumed. The default audit retention period is 7 years and is configurable. After that period, audit files are archived.
- **Failure behaviour:** A region that cannot complete a mandatory check fails closed for its controlled path. Another region’s availability does not allow that call.
- **Honest enforcement label:** Multi-region hosting is not an enforcement claim. Each call is labelled from the path and region that actually handled it. Traffic that never reaches a regional controlled path is not gateway-enforced.

---

## 6. Deployment profiles

Profiles are packaging choices. They use the same product contracts and release artefacts. They are not separate codebases. GK-REQ-0191.

| ID | Profile | Components | Honest label |
| --- | --- | --- | --- |
| GK-I-PRF-001 | Starter governance | Control plane, Governance MCP Server, registry, policy, evidence bar | Not runtime-enforced. GK-ADR-029. |
| GK-I-PRF-002 | Runtime governance | Starter plus one or more gateways, and bridges where needed | Gateway-enforced only for controlled paths. |
| GK-I-PRF-003 | Enterprise governance | Control plane, distributed gateways, evidence extension, selected connectors | Same mode rules. Multi-region is a placement option, not a higher enforcement grade. |
| GK-I-PRF-004 | Sovereign or disconnected | Client-hosted control plane, local enforcement, offline bundles | Disconnected-mode degraded behaviour is approved. Mandatory checks still fail closed. GK-ADR-023, GK-ADR-040. Offline revocation channel undesigned. |

Any pattern in section 5 may use any profile. A profile does not override the honest label.

---

## 7. Pattern coverage

| Required pattern | Identifier | Covered |
| --- | --- | --- |
| Public cloud | GK-I-PAT-001 | Yes |
| Private cloud | GK-I-PAT-002 | Yes |
| Hybrid | GK-I-PAT-003 | Yes |
| On-premises | GK-I-PAT-004 | Yes |
| Kubernetes | GK-I-PAT-005 | Yes. Supported option, not a client mandate. |
| VM | GK-I-PAT-006 | Yes |
| Restricted network | GK-I-PAT-007 | Yes |
| Multi-region | GK-I-PAT-008 | Yes |

Hosting models GK-I-HST-001 to GK-I-HST-004 and profiles GK-I-PRF-001 to GK-I-PRF-004 are supporting placement rules. They are not extra patterns beyond the eight required above.

---

## 8. Trace

| Topic | GK-REQ | GK-ADR | Earlier artefacts |
| --- | --- | --- | --- |
| Deployment catalogue | GK-REQ-0008, GK-REQ-0180 | GK-ADR-010, GK-ADR-039 | GK-B section 8, GK-A-CAP-022 |
| SaaS default and no false enforcement | GK-REQ-0208, GK-REQ-0026, GK-REQ-0191 | GK-ADR-029, GK-ADR-039 | GK-B section 8.1, GK-E-DU-001, GK-H-THR-011 |
| Independent deployment | GK-REQ-0048, GK-REQ-0049 | GK-ADR-002, GK-ADR-026 | GK-B section 3.3, GK-E section 2 |
| Outbound connectivity and residency | GK-REQ-0196 | GK-ADR-039 | GK-B section 8.1, GK-G-OPEN-002, GK-G-OPEN-003 |
| Bypass and honest coverage | GK-REQ-0027, GK-REQ-0151 | GK-ADR-008, GK-ADR-021 | GK-B-TB-010, GK-C-FLOW-018, GK-H section 3 |
| Fail closed | GK-REQ-0098, GK-REQ-0146 | GK-ADR-023 | GK-B-FLOW-002, GK-F-NEG-010, GK-H-THR-010 |
| Disconnected | GK-REQ-0197 | GK-ADR-040 approved. Offline revocation channel undesigned. | GK-B-OQ-007, GK-H-OQ-009 |
| Evidence routing | GK-REQ-0124, GK-REQ-0128 | GK-ADR-024, GK-ADR-032 approved | GK-C-FLOW-017, GK-G section 5, GK-H-THR-020 |
| Tenant isolation | GK-REQ-0136 | GK-ADR-011 | GK-B-TB-008, GK-G-OPEN-006, GK-H-THR-009 |
| Profiles | GK-REQ-0191 | GK-ADR-029 | GK-A-UC-018, GK-A-FR-024 |

Artefacts C and D supply the path limits used above: gateway enforcement only for traffic that reaches the gateway, contract enforcement claim `controlled-path-only` for a gateway-enforced mode, and no invented MCP method. GK-C section 3, GK-D-NEG-008.

---

## 9. Dependencies, open questions, risks, and approval gate

### 9.1 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B–H | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| GK-ADR-032 | Custody boundary approved. Residency, keys, retention, and the exact storage product stay open. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Local evaluation uses the selected engine. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-037 | Approved. Bridge placement does not lock the credential model. Credentials stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Digest rules approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. HMAC key unnamed. Concrete canonical form published. Bundle verification is required. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-ADR-040 | Approved. Disconnected-mode degraded behaviour recorded. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| Keys and residency | Open. GK-G-OPEN-002, GK-G-OPEN-003. Audit retention default is 7 years, configurable, then archive. |
| Telemetry time limit | Unset. GK-ADR-043. |
| Isolation test bar | Open. GK-G-OPEN-006. |
| Cloud provider | Not selected. None mandated. |

### 9.2 Open questions

| ID | Question |
| --- | --- |
| GK-I-OQ-001 | Approve the evidence custody boundary and acknowledgement point. GK-ADR-032. Closed. Approved on 22 December 2026 by the enterprise architect. |
| GK-I-OQ-002 | Approve disconnected offline revocation and degraded behaviour. Closed for degraded behaviour. GK-ADR-040 approved on 22 December 2026 by the enterprise architect. The exact offline revocation channel stays undesigned. |
| GK-I-OQ-003 | Design bridge credentials, process supervision, and failure behaviour. Do not invent credentials. GK-ADR-037 is approved and does not design those items. |
| GK-I-OQ-004 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. |
| GK-I-OQ-005 | Digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. Name the HMAC key. The concrete canonical form is published. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. |
| GK-I-OQ-006 | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-I-OQ-007 | The selected engine is OPA/Rego. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. This artefact does not name a hosting topology for the engine. |
| GK-I-OQ-008 | Define the privileged-action catalogue. Closed. GK-ADR-036 starter catalogue approved on 22 December 2026 by the enterprise architect. Further action names are not invented. |
| GK-I-OQ-009 | Define residency regions for control-plane metadata and evidence. |
| GK-I-OQ-010 | Define key ownership. |
| GK-I-OQ-011 | Audit retention default is 7 years, configurable, then archive. Other retention periods stay open where the records are not audit files. |
| GK-I-OQ-012 | Define the telemetry-only time limit. |
| GK-I-OQ-013 | Define the default tenancy model and isolation test bar. |
| GK-I-OQ-014 | Define backup, restore, and disaster-recovery numbers after workload assumptions are stated. GK-REQ-0198. Not invented here. |

### 9.3 Risks

| Risk | Why it remains |
| --- | --- |
| SaaS or public-cloud hosting treated as gateway enforcement | The control plane alone does not intercept client tool traffic. |
| Restricted or disconnected site allowed to continue after bundle status is unknown | Approved GK-ADR-040 requires fail closed when the bundle is expired, unverifiable, or revoked. The exact offline revocation channel stays undesigned. |
| Multi-region or hybrid call labelled enforced because another site has a gateway | Each call must be labelled from the path that handled it. |
| Kubernetes treated as required | It is a supported option only. |
| Evidence left in regional or local logs | Custody boundary approved. Local logs are not the evidence store. |
| Residency, keys, or retention assumed in order to place a deployment | Those decisions are still open. |
| Cross-tenant failure in shared SaaS or multi-region hosting | Tenant denial is required. The isolation test bar is open. |

### 9.4 Approval gate

**Gate:** Artefact I approval.
**Approver:** Enterprise architect, with platform and security concurrence.
**Exit criteria:**

1. Public cloud, private cloud, hybrid, on-premises, Kubernetes, VM, restricted network, and multi-region are each covered.
2. Each pattern states control-plane placement, gateway and bridge placement, connectivity, identity, evidence routing, failure behaviour, and the honest enforcement label.
3. Kubernetes is a supported option and is not a client mandate.
4. A SaaS control plane with no customer-side enforcement point is not gateway enforcement of client tool traffic.
5. Client-side components can use outbound connectivity. Inbound internet access into the client network is not required.
6. No cloud provider is mandated.
7. Runtime enforcement is not claimed without a controlled path.
8. GK-ADR-040 is approved and does not approve this artefact. The approved disconnected-mode degraded behaviour is stated. The exact offline revocation channel stays undesigned.
9. Residency regions are not invented. The default audit retention period is 7 years and is configurable. After that period, audit files are archived.
10. GK-ADR-032 is approved and does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. That approval does not approve this artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.
11. The starter privileged-action catalogue is approved. The telemetry time limit remains open.
12. Artefacts B through H are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** J. Not produced in this task.

---

## 10. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification; an unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact does not add a new requirement, and no forbidden Rego builtin list is invented. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Residency regions | Open. |
| Key ownership | Open. |
| Audit retention | Default 7 years, configurable, then archive. Other periods stay open where the records are not audit files. |
| Telemetry-only time limit | Unset. |
| Artefacts B–H | Approved. Approval does not close their open queries. |
