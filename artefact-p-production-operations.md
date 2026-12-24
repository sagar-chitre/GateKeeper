# Artefact P — Production Operations

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Approved on 22 December 2026 by the enterprise architect. Approval of this artefact does not close its open queries.
**Date:** 22 December 2026
**Requirements baseline:** Approved on 22 December 2026 by the enterprise architect.
**Inputs:** Approved artefacts, the requirements matrix, and the decision records under `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/`, including artefacts I, J, and O.
**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefact Q or implementation code.**
**This artefact does not replace artefact J.** Where J already defines a runbook, this artefact references that runbook and states the operations process around it.

Identifiers: `GK-P-SUP`, `GK-P-INC`, `GK-P-CHG`, `GK-P-UPG`, `GK-P-DEC`, `GK-P-RUN`, `GK-P-OQ`.

**Support-level count:** 5.

---

## 1. Purpose and constraints

This artefact is the production operations model required by GK-REQ-0188. It covers the support model, incident response, change management, version upgrades, and decommissioning.

It also covers the requirements traced to P:

- GK-REQ-0198: a defined product lifecycle for SaaS and client-hosted deployment, including signed artefacts, SBOM, vulnerability remediation, compatibility matrices, rollback, offline updates, and the support levels in section 2. Pricing is not solely by registered agents if that discourages discovery. Resource requirements are quantified only after workload assumptions are stated. Those assumptions are still missing. This artefact does not invent sizing numbers.
- GK-REQ-0204: for client-hosted deployment, signed versioned packages, staged rollout, migration and rollback or forward-fix, version pinning within a support window, offline signed updates, and the provider-versus-client responsibility split.
- GK-REQ-0207: for SaaS, the provider operates infrastructure, availability, backups, monitoring, vulnerability remediation, and routine upgrades, using rolling or blue/green deployment, published release notes and compatibility matrices, and tenant configuration that upgrades do not overwrite with product defaults.

Binding constraints:

- Roles are those in artefact O: GK-O-ROLE-001 to GK-O-ROLE-012. This artefact does not invent people.
- Four governance modes stay distinct: advisory, SDK-integrated, gateway-enforced, and observability-only. A query, SDK, or telemetry path is not runtime enforcement. GK-ADR-021.
- Incident and change procedures keep fail-closed behaviour, honest labels, and evidence integrity. GK-ADR-023, GK-ADR-024.
- A failed upgrade does not allow traffic that a mandatory check cannot verify.
- Blueprint section 12 figures in artefact J remain unvalidated planning targets. They are not measured SLOs.
- GK-ADR-032 is approved. That approval does not approve this artefact.
- Open items stay open: telemetry time limit, HMAC key, bridge credentials, disconnected revocation, retention, key ownership, residency, the exact storage product, and missing capacity inputs. The digest rules are approved. The credential rules are approved. The gateway method-scope rules are approved.
- GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. GK-ADR-036 is approved and does not approve this artefact.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. GK-ADR-010.
- No MCP method is invented. Product incident reporting may use a proposed product tool invoked by `tools/call`. That name is not an MCP method. GK-ADR-031.
- The default audit retention period is 7 years and is configurable. After that period, audit files are archived. Other retention periods are not invented. Decommissioning does not set a deletion date.

---

## 2. Support model — GK-REQ-0198

The provider owns a defined product lifecycle for SaaS and for client-hosted deployment. Blueprint section 27. Support has five levels.

| ID | Support level | Responsibility | Accountable role |
| --- | --- | --- | --- |
| GK-P-SUP-001 | L1 — Client or service desk | User access, basic usage, initial triage, and known-issue handling | Client, for the client service desk. Platform operator where the provider operates the desk under a managed service |
| GK-P-SUP-002 | L2 — Platform operations | Tenant configuration, connector health, gateway availability, policy deployment, and incident coordination | Platform operator |
| GK-P-SUP-003 | L3 — Product engineering | Defects, code-level issues, protocol compatibility, hotfixes, and complex integration failures | Platform operator coordinates. Product engineering performs the fix. The accountable operations role remains the platform operator |
| GK-P-SUP-004 | Security response | Threat triage, vulnerability response, key compromise, containment, and customer notification | Security architect |
| GK-P-SUP-005 | Product governance | Roadmap, release approval, deprecation, policy-template maintenance, and customer change communication | Enterprise architect, with platform operator for customer communication of an approved release |

**Support-level count:** 5.

L1 does not change a policy, a mode label, or an evidence record. L2 does not certify its own change. Independent quality engineering remains independent of the team that builds the control. GK-REQ-0201.

Hosting changes who operates the infrastructure. It does not change the five support levels. Artefact I, GK-I-HST-001 to GK-I-HST-004. Artefact O section 4.

| Hosting model | Who operates infrastructure | Who supplies product fixes and supported artefacts | Enforcement note |
| --- | --- | --- | --- |
| SaaS, GK-I-HST-001 | Provider | Provider | A SaaS control plane with no customer-side enforcement point is not gateway enforcement of client tool traffic. |
| Client-managed cloud, GK-I-HST-002 | Client | Provider supplies signed packages. Client applies them unless a managed service is contracted. | Same mode rules. |
| Private or on-premises, GK-I-HST-003 | Client, including restricted networks | Provider supplies signed packages and offline signed updates. Client applies infrastructure and network changes. | Disconnected-mode degraded behaviour is approved. GK-ADR-040. Offline revocation channel undesigned. |
| Hybrid, GK-I-HST-004 | Split by where each unit runs | Provider supplies supported artefacts for units the provider hosts. Client operates client-hosted units. | Custody boundary approved. GK-ADR-032. Residency stays open. |

### 2.1 Product lifecycle items required by GK-REQ-0198

| Item | Operations rule | Limit |
| --- | --- | --- |
| Signed artefacts | Release artefacts are signed. Provenance is verified before deployment. | Signing-key ownership stays open. GK-G-OPEN-002. |
| SBOM | Each release publishes a software bill of materials. | No SBOM has been produced. This artefact does not contain one. |
| Vulnerability remediation | Scan dependencies, images, and build artefacts. Operate disclosure and coordinated remediation. Separate routine releases, security hotfixes, and breaking changes. | Severity-based remediation times are not numbered. This artefact does not invent them. |
| Compatibility matrices | Publish tested compatibility for the Governance Integration Contract, MCP revisions, gateway and bundle versions, SDKs, and adapters. | A compatibility claim cites the revision and SDK version actually tested. Java remains Tier 2. Artefact K. |
| Rollback | A failed release rolls back or forward-fixes. See section 5. | Rollback does not fail open. |
| Offline updates | Disconnected environments receive offline signed update bundles, with signature verification and release provenance. | Disconnected-mode degraded behaviour is approved. GK-ADR-040. Offline revocation channel undesigned. |
| Support levels | The five levels in this section. | Support-window length is not set. |
| Pricing constraint | Do not price solely by registered agents if that discourages discovery. | Commercial packaging is artefact Q. Not produced here. Discovery method remains open. GK-REQ-0138. |
| Sizing | Quantify resource requirements only after workload assumptions are stated. | GK-J-CAP-001 to GK-J-CAP-009 are unset. No instance count, throughput, or memory figure is stated. |

Blueprint section 12 figures remain unvalidated planning targets in artefact J: gateway availability 99.95 percent, control-plane availability 99.9 percent, local policy p95 below 20 ms, non-HITL gateway overhead p95 below 50 ms excluding downstream latency, policy propagation below 60 seconds, RPO 5 minutes, and RTO 60 minutes. Operations does not present those figures as measured SLOs. Evidence durability, that no acknowledged event is lost, remains an accepted requirement. The custody boundary is approved. GK-REQ-0128, GK-ADR-032.

---

## 3. Incident response

An incident is recorded before a recovery action is treated as complete. The incident record includes tenant, affected path, mode, pattern, correlation identifier, and whether the path was controlled.

Incident response uses the runbooks already defined in artefact J. This section does not replace those runbooks.

| Incident class | Artefact J runbook | Operations process around the runbook |
| --- | --- | --- |
| Mandatory check unavailable | GK-J-RUN-001 | L2 opens the incident. The controlled path stays closed. L2 restores the missing dependency. Re-evaluation happens only after the check can complete. Security architect is consulted if the outage is treated as a possible control failure. |
| Gateway or bridge failure | GK-J-RUN-002 | L2 marks the path unavailable and confirms whether traffic is failing closed or bypassing. Uncovered paths are reported. The gateway-enforced label is restored only after bypass controls are rechecked. A query, SDK check, or telemetry event is not used as a replacement enforcement point. |
| Evidence handoff failure | GK-J-RUN-003 | L2 does not report successful governed execution where evidence is required. Retry uses the same event identifier. Compliance auditor is informed when evidence integrity is in question. Custody boundary approved. |
| Emergency suspension | GK-J-RUN-004 | Platform operator suspends within tenant scope. Security architect concurs. Controlled paths prohibit execution. Uncontrolled paths are reported as uncovered. |
| Bundle publication failure | GK-J-RUN-005 | L2 does not activate an unverified bundle. The previous valid bundle continues only while its own checks pass. If no valid bundle remains, mandatory checks fail closed. |
| Site or service loss | GK-J-RUN-006 | See section 7. Recovery verifies tenant isolation, bundle signature, and evidence integrity before a controlled path returns to service. |

### 3.1 Incident process — GK-P-INC-001

1. Detect or receive the report. A product incident report, if offered, is a product extension invoked by `tools/call`. It is not an MCP method.
2. L1 triages access and known issues. Anything that affects a control, a label, or evidence moves to L2.
3. L2 records the incident, the path, the mode, and whether traffic still reaches a controlled point.
4. Apply the matching artefact J runbook. Do not convert a failed mandatory check into `ALLOW`.
5. If the incident is a suspected compromise, key issue, or vulnerability, security response leads containment. L2 coordinates tenant communication.
6. Restore service only after the mandatory checks for that path can complete.
7. Record the honest label after recovery. A restored query or SDK path remains advisory or SDK-integrated. Gateway-enforced status returns only for traffic that again reaches a controlled path and cannot bypass it.
8. Compliance auditor can verify evidence independently. History is not rewritten to repair a gap.
9. Close the incident only when the record states the residual uncovered path, if any.

Suspension and incident handling use the approved starter privileged-action catalogue and do not set the telemetry time limit. Privileged production actions must use a controlled path. A privileged action on an uncontrolled path cannot be described as prevented by GateKeeper. Telemetry-only remains transitional monitoring. GK-ADR-036, GK-ADR-043.

---

## 4. Change management

A change is a release, a configuration change, a policy publication, a certificate or key rotation, or a hosting change. Each change has an owner, a rollback or forward-fix path, and a record.

| Change class | Approval | Operations rule |
| --- | --- | --- |
| Routine product release | Product governance approves the release. | Separate from security hotfixes and from breaking contract or protocol changes. Publish release notes and the compatibility matrix. |
| Security hotfix | Security architect approves containment and the fix scope. Product governance records the release. | Emergency patch follows the same fail-closed rule as a routine upgrade. |
| Breaking Governance Integration Contract or protocol change | Enterprise architect approves. | Breaking contract changes require a major version and a migration period. GK-REQ-0068. Supported MCP revisions remain 2026-07-28 and dual-era 2025-11-25. GK-ADR-030. |
| Policy publication | Risk owner approves. The author does not publish alone. Artefact O. | Activate only a signed, versioned bundle after signature and version checks. GK-ADR-018. |
| Tenant configuration | Client accountable for tenant policy. Platform operator applies the change on SaaS. | An upgrade does not overwrite tenant configuration or policy with product defaults. GK-REQ-0207. |
| Customer-side gateway or bridge change | Client accountable for the customer-side unit. | A change does not create a gateway-enforced label for traffic the unit does not receive. |

### 4.1 Change process — GK-P-CHG-001

1. Record the change, the hosting model, the affected units, and the current mode labels.
2. Check compatibility against the published matrix for contract version, MCP revision, bundle schema, and adapter version.
3. Test in non-production. Independent quality engineering reviews the evidence for a control change. The building team does not certify its own change.
4. Notify the client of a material change. The maintenance-window length is not set.
5. Roll out under section 5. Keep mandatory checks in force during the change.
6. If health checks fail, or a mandatory check cannot verify the new version, stop the rollout and roll back or forward-fix. Do not allow unverified traffic.
7. Confirm tenant configuration and policy were preserved.
8. Confirm evidence capture still records the path that handled the traffic. A failed evidence handoff is handled by GK-J-RUN-003.
9. Record the resulting mode labels. A change that removes a gateway returns the affected path to advisory, SDK-integrated, or observability-only. It does not remain gateway-enforced.

Policy changes may tighten controls. They must not override a mandatory enterprise control unless a governed exception is approved under artefact O. An exception cannot weaken fail-closed behaviour, tenant isolation, honest labels, or evidence integrity.

---

## 5. Version upgrades

### 5.1 SaaS upgrades — GK-REQ-0207

The provider operates infrastructure, availability, backups, monitoring, vulnerability remediation, and routine upgrades.

| Step | Rule |
| --- | --- |
| Prepare | Publish release notes, security advisories where relevant, deprecation notices, and the compatibility matrix. |
| Deploy | Use rolling or blue/green deployment with health checks. |
| Preserve tenant state | Keep tenant-specific configuration and policy through the upgrade. Do not overwrite client policy with product defaults. |
| Verify | Confirm health, bundle activation, honest labels, and evidence handoff. |
| Fail | Automated rollback. If rollback cannot restore a verifiable mandatory check, the affected controlled path fails closed. |
| Notify | Notify the client of a material change. The notice period is not set. |

Backup frequency is not set. Artefact J, GK-J-OQ-004. Provider operation of backups does not select key ownership or residency. The default audit retention period is 7 years and is configurable. After that period, audit files are archived.

### 5.2 Client-hosted upgrades — GK-REQ-0204

| Step | Rule |
| --- | --- |
| Packages | Provider publishes signed, versioned container images, deployment packages, and infrastructure templates. Helm charts are a packaging option, not a requirement. Kubernetes is not mandatory. GK-REQ-0008. |
| Upgrade path | An upgrade controller or documented pipeline checks compatibility, dependencies, configuration migrations, and health. |
| Staged rollout | Non-production, then a canary gateway, then a selected production zone, then broad rollout. A canary gateway enforces only traffic that reaches it. |
| Migration | Pre-checks and backups precede migration. Rollback or forward-fix is defined before the migration starts. |
| Pinning | The client may pin a supported version within the support window. The support-window length is not set. A pinned version still receives the fail-closed rule. |
| Offline updates | Disconnected environments receive offline signed update bundles. The client verifies signature and provenance before apply. |
| Responsibility | Provider supplies product fixes and supported artefacts. Client applies infrastructure and network changes unless a managed service is contracted. |

### 5.3 Upgrade failure — GK-P-UPG-001

A failed upgrade must not silently allow traffic that a mandatory check cannot verify.

- If the new version cannot validate identity, policy, manifest, or bundle signature, the controlled path returns denial or `INDETERMINATE`.
- If the gateway or bridge is unavailable during the upgrade, follow GK-J-RUN-002. Do not keep the gateway-enforced label for traffic that bypasses the failed point.
- If evidence cannot be handed off, follow GK-J-RUN-003.
- If the previous version is restored, it is used only while its own signature, version, and revocation checks pass. GK-J-RUN-005.
- A restored control plane is not gateway enforcement by itself. GK-J-RUN-006.

Compatibility rules that upgrades must preserve:

| Component | Rule |
| --- | --- |
| Governance Integration Contract | Semantic versioning. Additive changes are compatible. Breaking changes need a major version and a migration period. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| MCP endpoint | Support 2026-07-28 and dual-era 2025-11-25. Do not apply one era’s session rules to the other. No invented method. |
| Gateway | Remain compatible with the activated bundle and manifest schema. Reject an unsupported critical version safely. Enforcement claim stays limited to `tools/list` and `tools/call` under approved GK-ADR-042. The gateway method-scope rules are approved. Artefact C has published the in-scope and out-of-scope operation list. The published list is approved by the enterprise architect on 22 December 2026. |
| SDKs and adapters | Independently versioned. An SDK upgrade is not required for every server-side release. Absence of an SDK does not block governance. |
| Policy bundles | Immutable version identifiers, signatures, effective dates, rollback, and expiry or revocation. |
| Data schema | Controlled migration and recovery. Forward or backward compatibility where feasible. |

### 5.4 Section 30 runbook additions

Blueprint section 30 asks for operational runbooks for upgrade, rollback, key rotation, outage, incident, and disaster recovery. Those additions do not replace artefacts A–Q. Artefact J already contains outage, incident-related, and disaster-recovery runbooks. This section states the operations procedure for the items J does not already own, and marks each limit.

| Section 30 topic | Where the procedure lives | Status |
| --- | --- | --- |
| Outage | Artefact J, GK-J-RUN-001 and GK-J-RUN-002. Operations process in section 3 of this artefact. | Procedure stated. J is not replaced. |
| Incident | Section 3 of this artefact, using GK-J-RUN-001 to GK-J-RUN-005. | Procedure stated in approved artefact P. Approval of this artefact does not close its open queries. |
| Disaster recovery | Artefact J, GK-J-RUN-006. Operations process in section 7 of this artefact. | Procedure stated. RPO and RTO remain unvalidated. RPO data-class scope is missing. |
| Upgrade | Sections 5.1, 5.2, and 5.3 of this artefact. | Procedure stated in approved artefact P. Approval of this artefact does not close its open queries. No upgrade has been run. |
| Rollback | GK-P-RUN-001 below. | Procedure stated in approved artefact P. Approval of this artefact does not close its open queries. |
| Key rotation | GK-P-RUN-002 below. | Procedure stated, with key ownership left open. |

#### GK-P-RUN-001 — Rollback

- **Trigger:** A release, migration, or bundle activation fails health checks, compatibility checks, or a mandatory verification.
- **Action:** Stop the rollout. Restore the previous signed version, or apply the defined forward-fix. Verify signature and version before the restored unit serves a controlled path. Confirm tenant configuration and policy were not replaced by product defaults. Record the rollback.
- **Prohibited action:** Do not leave the failed version in service because rollback is slow. Do not fail open. Do not activate an unsigned or unverifiable bundle. Do not rewrite evidence to hide the failed release.
- **Honest label:** During rollback, a path that cannot complete a mandatory check is not reported as successfully governed. Gateway-enforced status applies only after the controlled path again receives the traffic.
- **Limit:** No rollback has been tested. Backup frequency is unset.

#### GK-P-RUN-002 — Key rotation

- **Trigger:** Scheduled rotation, suspected compromise, or trust-root rollover for signing, evidence, or credential keys.
- **Action:** Rotate the affected key. Publish the new trust material to enforcement points that must verify it. Keep the previous key valid only for the overlap the rotation record states. After the overlap, reject artefacts signed only by the retired key. Record the rotation. If compromise is suspected, security response contains the incident and notifies the client.
- **Prohibited action:** Do not embed the key in configuration files or default evidence. Do not skip verification because rotation is in progress. Do not treat an unverifiable signature as valid.
- **Honest label:** A path that cannot verify the current trust material fails closed. Rotation does not change a query, SDK, or telemetry path into runtime enforcement.
- **Limit:** Key ownership is open. GK-G-OPEN-002. Client-managed keys are allowed by the baseline and are not selected as the default. The overlap duration is not set. The custody boundary is approved. GK-ADR-032. This procedure does not decide who holds the keys.

Section 30 documents outside these procedures are not claimed finished. Hosting reference architectures, network diagrams, the client onboarding guide, commercial packaging, and any separate runbook files are not produced by this artefact.

---

## 6. SaaS and client-hosted maintenance split

This section reconciles GK-REQ-0204 and GK-REQ-0207 with artefacts I and O.

For SaaS:

- Provider operates infrastructure, availability, backups, monitoring, vulnerability remediation, and routine upgrades.
- Client operates any customer-side gateway or bridge and the client-side bypass controls.
- Client remains accountable for tenant policy.
- Provider does not overwrite that policy during an upgrade.

For client-hosted deployment:

- Provider supplies signed versioned packages, compatibility information, migration guidance, and offline signed updates.
- Client operates the deployment, applies upgrades, and operates customer-side enforcement and bypass controls.
- Client may pin a supported version within the support window.

For hybrid:

- Each unit follows the rule of the party that hosts it.
- A site that cannot verify policy or complete a mandatory check fails closed for its controlled path.

Restricted or disconnected operation may use offline signed updates. GK-ADR-040 is approved: an enforcement point may use a signed offline bundle only within its expiry and only if the bundle version is not revoked by the last trusted revocation information available to that deployment. When the bundle is expired, unverifiable, or revoked, mandatory checks fail closed. Degraded mode must not silently allow privileged actions. Operations does not claim disconnected operation as a governance mode. The exact offline revocation channel stays undesigned. If bundle status cannot be established, mandatory checks fail closed.

---

## 7. Disaster recovery operations

Artefact J defines GK-J-RUN-006. Operations around that runbook:

1. Platform operator declares the recovery and records the affected hosting model and tenants.
2. Restore from the last recoverable state. Backup frequency remains unset.
3. Before returning a controlled path to service, verify tenant isolation, bundle signature, and evidence integrity.
4. Confirm that acknowledged evidence present before the incident is still present. Do not report it lost.
5. Keep mandatory checks fail closed until they can complete.
6. Compare recovery with the unvalidated planning targets only as planning comparisons. Do not report 5 minutes or 60 minutes as a measured result. RPO store scope is still missing.
7. Restore honest labels. A restored Governance MCP Server or REST path is not runtime enforcement.
8. Compliance auditor may verify evidence independently after restore.

---

## 8. Decommissioning

Decommissioning covers an asset, a tool baseline, a tenant integration, and a product version. It uses the configured audit retention period. The default is 7 years. After that period, audit files are archived.

### 8.1 Asset retirement — GK-P-DEC-001

1. Agent business owner requests retirement. Platform operator records lifecycle status Retired. Artefact O, GK-O-LIFE-008.
2. Controlled gateway and bridge paths stop new execution for that asset. An uncontrolled path is reported as uncovered. Retirement is not described as stopping a path that was never controlled.
3. Inventory keeps the owner, mode, pattern, and uncovered-path record for the retained history. Version history retention duration is not set where the record is not an audit file. GK-G-OPEN-001.
4. Evidence for past governed calls remains subject to the evidence integrity bar. Deletion before the configured audit retention period is not performed. After that period, audit files are archived.
5. Credentials for the retired asset are revoked. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. Non-passthrough still applies until retirement completes.
6. Certification for the retired asset is not carried forward as current certification.

### 8.2 Tool and server decommissioning — GK-P-DEC-002

MCP server or tool owner requests withdrawal of a baseline. Platform operator removes the tool from approved invocation on controlled paths. A later call that presents the retired definition does not execute on a controlled path. A hash match to a retired baseline is not a safety certification.

### 8.3 Version deprecation — GK-P-DEC-003

Product governance approves deprecation. The compatibility matrix records the deprecated contract, SDK, adapter, or package version and the migration period. A deprecated version inside its support window may remain pinned. After the window, an unsupported critical version is rejected safely. The support-window length is not set.

Breaking removal of MCP revision 2025-11-25 is not authorised by this artefact. Dual-era support remains the approved protocol baseline. GK-ADR-030.

### 8.4 Tenant or deployment decommissioning — GK-P-DEC-004

1. Client and platform operator record the hosting model and the units to remove.
2. Stop new governed traffic to those units. Report any path that can still reach a tool outside the controlled path.
3. Export evidence for an authorised auditor of that tenant before the deployment is removed. Controlled export does not give another tenant access.
4. Do not delete retention-locked evidence to finish decommissioning. Retention duration, key ownership, and residency stay open.
5. Remove customer-side gateway or bridge packages only after the client confirms the tool paths are retired, redirected to another controlled path, or accepted as uncovered.
6. Record the final coverage statement. Decommissioning does not convert historical query, SDK, or telemetry activity into runtime enforcement.

---

## 9. Open questions, risks, and approval gate

| ID | Question |
| --- | --- |
| GK-P-OQ-001 | What support-window length, maintenance-notice period, and key-rotation overlap apply? Not set. |
| GK-P-OQ-002 | What severity-based remediation times apply? Not set. |
| GK-P-OQ-003 | What backup frequency applies after workload assumptions are stated? GK-J-OQ-004. |
| GK-P-OQ-004 | What workload inputs allow sizing? GK-J-CAP-001 to GK-J-CAP-009 remain unset. |
| GK-P-OQ-005 | Which stores are inside the RPO scope, and what measurement window applies to availability? GK-J-OQ-002, GK-J-OQ-003. |
| GK-P-OQ-006 | Who owns keys, and which regions are used? The default audit retention period is 7 years and is configurable. After that period, audit files are archived. GK-G-OPEN-001, GK-G-OPEN-002, GK-G-OPEN-003. |
| GK-P-OQ-007 | Which custody acknowledgement point and disconnected revocation design apply? GK-ADR-032 is approved. GK-ADR-040 is approved for disconnected-mode degraded behaviour. The exact offline revocation channel stays undesigned. |
| GK-P-OQ-008 | What telemetry-only time limit applies? The starter privileged-action catalogue is closed under GK-ADR-036. The time limit remains open. |
| GK-P-OQ-009 | The selected engine is OPA/Rego. When will the HMAC key be named? On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. The stdio or bridge credential type is Environment-retrieved stdio credential. The concrete canonical form is published. Gateway method scope is approved under GK-ADR-042. The digest rules are approved. Chosen pieces: RFC 8785, SHA-256 from NIST FIPS 180-4, HMAC from NIST FIPS 198-1 using SHA-256. The HMAC key stays unnamed. The concrete canonical form is published. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The gateway method-scope rules are approved. Artefact C has published the in-scope and out-of-scope operation list. The published list is approved by the enterprise architect on 22 December 2026. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. Bridge credentials, process supervision, and failure behaviour stay to be designed. GK-ADR-037 is approved and does not invent credentials. |

| Risk | Why it remains |
| --- | --- |
| A failed upgrade is recovered by allowing unverified traffic | GK-P-UPG-001 and the artefact J runbooks forbid that recovery. |
| A query, SDK, or telemetry path is used as fallback enforcement during an outage | GK-J-RUN-002 and the incident process forbid that substitution. |
| An upgrade overwrites tenant policy with product defaults | SaaS and client-hosted upgrade rules require tenant state to be preserved. |
| Section 12 figures are reported as measured SLOs | This artefact keeps them as unvalidated planning targets. |
| Decommissioning deletes evidence because a retention period was assumed | The default audit retention period is 7 years and is configurable. Deletion before the configured period is not performed. After that period, audit files are archived. |
| Key rotation is documented as if key ownership were decided | GK-P-RUN-002 leaves ownership open. |
| Section 30 runbooks are treated as a finished separate set | This artefact states the procedures it contains and marks their limits. It does not claim separate section 30 documents are finished. |

**Gate:** Artefact P approval.
**Approver:** Platform operator, with security architect and enterprise architect concurrence.
**Exit criteria:** Support model, incident response, change management, version upgrades, and decommissioning are present. GK-REQ-0188, GK-REQ-0198, GK-REQ-0204, and GK-REQ-0207 are covered. Five support levels are named. Artefact J runbooks are referenced and not replaced. Fail-closed behaviour, honest labels, and evidence integrity are preserved through incident, change, upgrade, and decommissioning. Section 12 figures are not presented as measured SLOs. Open decisions stay open. No sizing number is invented. No code.
**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.
**Next artefact after this gate:** Q. Not produced in this task.

---

## 10. Decisions left unlocked

GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego. Cedar is not selected. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve any artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries. Retention, key ownership, residency, the exact storage product, telemetry time limit, capacity inputs, support-window length, backup frequency, remediation times, and the core stack remain open. Earlier artefacts are approved. Approval of those artefacts does not close their open queries.
