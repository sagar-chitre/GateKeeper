# Artefact K — Enterprise Integration Strategy and Adapter Certification Framework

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
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-i-deployment-patterns.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/artefact-j-nfr-slo-operations.md`
- `/cursor/stores/bc-9c84182a-9c76-4cf9-8b66-d3e064b25399/docs/architecture-and-contract-consistency.md`

**Status of inputs:** Artefacts used as inputs were approved by the enterprise architect on 22 December 2026. Approval of those artefacts does not close their open queries.
**This artefact does not produce artefacts L–Q or implementation code.**

Identifiers in this artefact are stable: `GK-K-ADP`, `GK-K-PAT`, `GK-K-SDK`, `GK-K-CERT`, `GK-K-OQ`.

---

## 1. Purpose and constraints

This artefact defines the enterprise integration strategy and the adapter certification framework. GK-REQ-0182.

Covered adapter classes: identity providers, SIEM, ITSM, secrets, GRC, and DLP.
Covered integration patterns: Native MCP, gateway-routed MCP, managed bridge, REST and SDK, and event or webhook telemetry. GK-ADR-022.

Binding constraints:

- GateKeeper complements IAM, SIEM, GRC, secrets management, and DLP. It does not replace them. GK-ADR-016, GK-REQ-0115.
- Named products are examples. A product-specific adapter is not a condition of basic governance. GK-REQ-0079, GK-REQ-0116.
- Every adapter, SDK, and gateway connector maps to the Governance Integration Contract in approved artefact D. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. GK-REQ-0060.
- Approved and certified remain different states. Business or risk approval does not imply technical certification. GK-ADR-019, GK-REQ-0056.
- An SDK is optional. Absence of a GateKeeper SDK is not a reason to refuse governance. GK-ADR-033, GK-REQ-0156.
- Certification fails a claim of universal interception. GK-ADR-022, GK-REQ-0040.
- A query, SDK, or telemetry adapter is not certified as runtime enforcement. GK-ADR-021.
- No client language, framework, model provider, cloud, agent architecture, or deployment model is mandatory. GK-ADR-010.
- No MCP method is invented. Product tool names in artefact C remain proposed and are not MCP methods. GK-ADR-031.
- GK-ADR-032 is approved. That approval does not approve this artefact. GK-ADR-036 is approved and does not approve this artefact. GK-ADR-037 is approved and does not approve this artefact. A remote HTTP gateway is not claimed to intercept stdio. If the bridge is absent or bypassed, the path is not gateway-enforced. Bridge credential model, process supervision, and failure behaviour stay to be designed. Credentials are not invented. GK-ADR-040 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. The exact offline revocation channel stays undesigned. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. On 22 December 2026 the enterprise architect selected OPA/Rego as the policy engine. Cedar is not selected. Bundle activation requires signature verification. An unsigned bundle must not be activated. This is a GateKeeper rule; published OPA signing is not automatic. GateKeeper still maps the OPA result onto the five GIC decision values ALLOW, DENY, REQUIRE_HITL, QUARANTINE, and INDETERMINATE. This text does not invent that mapping. Fail-closed behaviour stays a GateKeeper rule: undefined, missing, unverifiable, expired, or revoked policy must not become ALLOW. OPA's keep-previous-bundle behaviour is not the GateKeeper expired or unverifiable rule. Determinism stays a GateKeeper rule. Time and http.send can change a result across evaluations; that published OPA fact is recorded and does not add a new requirement. No forbidden Rego builtin list is invented here. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. GK-ADR-035 is approved by the enterprise architect on 22 December 2026. That approval does not approve this artefact. Artefact F is not locked or approved by the GK-ADR-035 approval. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. GK-ADR-041 is approved by the enterprise architect on 22 December 2026 and does not approve this artefact. On 22 December 2026 the enterprise architect chose that coverage evidence-record uses the artefact D evidence-reference fields. The concrete canonical form version `0.1.0` is published for the named parameter-binding, manifest-baseline, and evidence-record fields. Evidence-record members, named as artefact D already names the evidence-reference fields: requestRef; decisionRef; approvalRef; executionRef; verificationRef; requestedAt; decidedAt; approvedAt; executedAt; outcomeStatus; recordDigest; chainRef; custodyAcknowledged. RFC 8785, SHA-256, and HMAC-SHA-256 stay chosen. The HMAC key stays unnamed. The published lists cover every named coverage. GK-ADR-038 is approved by the enterprise architect on 22 December 2026. That approval does not approve any artefact. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.

**Enterprise adapter class count:** 6.
**Integration pattern count:** 5.

Artefact B lists enterprise adapters as identity, SIEM, ITSM, secrets, and GRC. GK-B-CMP-014. This artefact adds DLP because the approved boundary names DLP. GK-ADR-016.

---

## 2. Integration strategy

GateKeeper is MCP-first and not MCP-only. GK-ADR-012. A solution may be governed through MCP, REST, events, or a bridge. Framework-specific adapters are optional. GK-REQ-0011.

Each integration records:

- the pattern
- the governance mode
- uncovered paths
- the contract version
- the honest enforcement claim

A blueprint Tier 2 label does not certify gateway-routed MCP and a managed bridge as one enforcement strength. GK-ADR-022.

Agent-platform integrations, such as GitHub Copilot, Azure AI, and custom frameworks, are examples of possible consumers. They are not mandatory, and interception is not claimed for a platform path that has not been certified. GK-REQ-0117.

Least-privilege adapter credentials are required. Secrets are not embedded in configuration files. Adapter failure is recorded. It does not fail open a mandatory governance check. GK-E-SVC-021, GK-ADR-023.

---

## 3. Enterprise adapter classes

Enterprise adapters do not enforce tool calls. Their honest enforcement claim is none. A successful adapter delivery is not runtime enforcement.

### GK-K-ADP-001 — Identity provider

- **Contract mapping:** Supplies authentication context for the GIC principal: tenant, human subject where applicable, agent identity, client identity, workload identity, and delegated authority. Schema `GK-D-SCH-001`. The identity product is not named as mandatory.
- **Prerequisites:** Tenant-scoped identity configuration, audience rules, and short-lived credential rules. Examples only: Microsoft Entra ID, Okta, and other enterprise IAM.
- **Certification tests:** Authenticate a caller through the configured provider. Reject a missing or invalid identity. Reject a token whose audience is not GateKeeper on an HTTP path that uses authorization. Confirm that the inbound bearer token is not passed downstream. GK-ADR-004. Confirm that absence of one named identity product does not block governance.
- **Failure behaviour:** Identity failure is not `ALLOW`. The adapter does not become the policy authority.
- **Honest enforcement claim:** None. Identity success is not runtime enforcement.
- **Open limit:** The credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. RFC 6750 and RFC 8693 are the cited mechanisms. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. The HTTP hop stays MCP Bearer. Proof-of-possession is not applicable to that bearer credential type. Downstream exchange stays RFC 8693. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. Artefact F is approved. Approval of artefact F does not close its open queries.

### GK-K-ADP-002 — SIEM

- **Contract mapping:** Receives governance, decision, incident, and evidence-reference events. Event fields may carry the decision response and evidence reference. `GK-D-SCH-002`, `GK-D-SCH-004`, `GK-D-PAT-005`.
- **Prerequisites:** Tenant-scoped outbound delivery, least-privilege credential, and an event identifier for retry.
- **Certification tests:** Deliver a recorded event and confirm the SIEM receipt or the recorded delivery failure. Confirm that a SIEM alert does not by itself change a decision to `ALLOW`. Confirm that telemetry export is labelled monitoring.
- **Failure behaviour:** Delivery failure is recorded. The original decision is unchanged. GK-E-NEG-015.
- **Honest enforcement claim:** None. SIEM visibility is not runtime prevention.
- **Examples only:** A client SIEM or security-operations product. No SIEM product is mandatory.

### GK-K-ADP-003 — ITSM

- **Contract mapping:** May open or update an operational record for an approval, incident, or exception. The GateKeeper approval binding remains the product record. `GK-D-SCH-003`. Product HITL is not MCP elicitation.
- **Prerequisites:** Tenant-scoped ITSM credential and a correlation identifier back to the GateKeeper record.
- **Certification tests:** Create the linked record for one approval or incident. Confirm that an ITSM ticket state of approved does not certify the asset. GK-ADR-019. Confirm that ITSM unavailability does not convert a required approval into allow.
- **Failure behaviour:** ITSM delivery failure is recorded. A required HITL pause on a controlled path remains a pause. The ITSM system is not the approval authority unless a later approved design says so. This artefact does not make that change.
- **Honest enforcement claim:** None.
- **Examples only:** ServiceNow and other enterprise service-management products.

### GK-K-ADP-004 — Secrets

- **Contract mapping:** Supplies secret references for gateway, bridge, and adapter credentials. The GIC does not carry secret values. Configuration files do not embed secrets. GK-REQ-0196.
- **Prerequisites:** Least-privilege retrieval, rotation support, and tenant scope. Client secrets-manager integration is allowed. Key ownership remains open. GK-G-OPEN-002.
- **Certification tests:** Retrieve a credential by reference. Confirm that the secret value is not written to logs or default evidence. Confirm that a retrieval failure does not fall back to an embedded secret or to allow.
- **Failure behaviour:** Credential retrieval failure fails the dependent check closed. GK-ADR-023.
- **Honest enforcement claim:** None. Secret custody is not tool-call enforcement.
- **Examples only:** Azure Key Vault, HashiCorp Vault, and other client secret stores. No secrets product is mandatory.
- **Open limit:** Bridge credentials stay to be designed. GK-ADR-037 is approved and does not invent credentials. stdio credential handling is not copied from HTTP bearer rules.

### GK-K-ADP-005 — GRC

- **Contract mapping:** Receives control, evidence, and exception references for the client’s risk and compliance records. GateKeeper remains the source of the governance decision and the evidence chain. Legal applicability of a framework is decided by legal and compliance specialists. This artefact does not assert that mapping.
- **Prerequisites:** Tenant-scoped export authority and an evidence reference that an independent verifier can check. GK-ADR-024.
- **Certification tests:** Export a control-evidence reference. Confirm that a GRC acceptance does not mark an asset certified unless technical certification evidence exists. GK-ADR-019. Confirm that GRC unavailability does not change a deny into allow.
- **Failure behaviour:** Export failure is recorded. Evidence integrity is unchanged.
- **Honest enforcement claim:** None.
- **Examples only:** Enterprise risk registers, compliance platforms, and audit platforms.

### GK-K-ADP-006 — DLP

- **Contract mapping:** May supply or receive data-classification and egress findings used in GIC data context: classification, residency label, sensitivity labels, and flow direction. `GK-D-SCH-001`. Residency regions remain open. GK-G-OPEN-003.
- **Prerequisites:** Tenant-scoped DLP or classification integration where the client uses one. A DLP product is not required for basic governance. GateKeeper data rules still apply on a controlled path. GK-F-CTL-006.
- **Certification tests:** Confirm that a prohibited egress or restricted-data action is denied on a controlled path. Confirm that DLP unavailability does not allow a mandatory data check to default to allow. Confirm that a DLP finding on a query or telemetry path is not labelled runtime prevention.
- **Failure behaviour:** Missing required data context is not `ALLOW`. DLP delivery failure is recorded.
- **Honest enforcement claim:** None by itself. Prevention of egress exists only on a controlled path or through an external egress control. GK-H-THR-015.
- **Examples only:** A client DLP product. No DLP product is mandatory.

---

## 4. Integration patterns

Each pattern states contract mapping, prerequisites, certification tests, failure behaviour, and the honest enforcement claim. The pattern specifications are GK-D-PAT-001 to GK-D-PAT-005.

### GK-K-PAT-001 — Native MCP

- **Contract mapping:** A client queries the Governance MCP Server. Product tool arguments map to principal, asset, action, and data. The tool result carries the decision response. `enforcementClaim` is `none`. Mode is `advisory`. GK-D-PAT-001. The query uses protocol methods of the supported revision, including `tools/call` of a product tool. No new MCP method is defined.
- **Prerequisites:** Registered asset, owner, tenant, honest mode label, and a supported MCP revision: 2026-07-28 or dual-era 2025-11-25. GK-ADR-030.
- **Certification tests:** A successful query returns a GIC decision. The same asset is not labelled runtime-enforced when later execution is uncontrolled. An unsupported protocol version is rejected with the official error behaviour of that revision. Dual-era tests confirm that 2026-07-28 session assumptions are not applied to a 2025-11-25 client, and the reverse.
- **Failure behaviour:** Missing context, identity failure, or policy unavailability does not become allow. The query result is advisory.
- **Honest enforcement claim:** Not runtime-enforced. A query does not prove that a later tool call was intercepted. GK-A-FR-009.

### GK-K-PAT-002 — Gateway-routed MCP

- **Contract mapping:** The gateway builds the decision request from the received MCP call and validated identity. The GIC decision controls whether downstream `tools/call` occurs. The client receives a protocol-valid MCP response. The GIC decision value is not an MCP method. GK-D-PAT-002. Confirmed enforcement scope in the approved design is `tools/list` and `tools/call`. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed.
- **Prerequisites:** Approved connection, independent identity validation, approved manifest baseline, non-passthrough, and bypass-control evidence or a declared uncovered path. GK-ADR-008.
- **Certification tests:** Route `tools/list` and `tools/call` through the gateway and confirm the decision is applied before downstream execution. Attempt a direct tool call outside the gateway and confirm it is not counted as gateway-enforced. Confirm that a claim of universal interception fails. Confirm that presence of a gateway without bypass evidence or a declared uncovered path fails certification. GK-A-AC-004.
- **Failure behaviour:** Identity, policy, manifest, or evidence failure does not become allow. Traffic the gateway does not receive is not intercepted. GK-C-FLOW-018.
- **Honest enforcement claim:** Gateway-enforced only for controlled traffic that reached the gateway. `enforcementClaim` is `controlled-path-only` only then.

### GK-K-PAT-003 — Managed bridge

- **Contract mapping:** The bridge maps a mediated tool call to the same decision request and applies the same decision values. GK-D-PAT-003.
- **Prerequisites:** Bridge on the actual path, host controls where enforcement is claimed, and an uncovered-path record. The remote HTTP gateway does not see unmediated stdio. If the bridge is absent or bypassed, the path is not gateway-enforced. Credential model stays to be designed. GK-ADR-037 approved.
- **Certification tests:** Mediate a stdio, private, or non-MCP call and confirm the shared decision is applied. Test an unmediated call and expect either denial by a host or bypass control, or an uncovered-path report. Certification fails if the unmediated call is reported as intercepted. Certification fails if the bridge is certified as gateway-routed HTTP. GK-D-PAT-003.
- **Failure behaviour:** Bridge absence or bypass is reported as uncovered. It is not reported as intercepted. Mandatory-check failure does not become allow.
- **Honest enforcement claim:** Enforced only for mediated, controlled traffic. Otherwise not runtime-enforced. This is not the same strength as gateway-routed HTTP.

### GK-K-PAT-004 — REST and SDK

- **Contract mapping:** The REST body is the decision request. The REST response is the decision response. GK-D-PAT-004. An SDK is an optional wrapper over that contract. GK-B-CMP-007.
- **Prerequisites:** Registered asset, authenticated caller, and contract version. No client language is required. No GateKeeper SDK is required.
- **Certification tests:** Obtain a decision over REST from a client that has no GateKeeper SDK. Confirm the path is labelled SDK-integrated. A label of gateway-enforced or runtime-enforced fails certification. Confirm that a skipped check is not reported as prevented execution. GK-A-UC-020.
- **Failure behaviour:** The application can skip the call or execute after `DENY`, `REQUIRE_HITL`, `QUARANTINE`, or `INDETERMINATE`. Those executions are not prevented by this pattern.
- **Honest enforcement claim:** Not runtime-enforced, unless a separate controlled execution path is the path actually used.

### GK-K-PAT-005 — Event or webhook telemetry

- **Contract mapping:** The event may include the recorded decision response and evidence reference. Absence of a prior decision is recorded as uncovered or ungoverned, not as `ALLOW`. GK-D-PAT-005.
- **Prerequisites:** Registered asset, tenant, and an honest monitoring label. Telemetry-only onboarding is transitional. The time limit is unset. GK-ADR-043.
- **Certification tests:** Confirm the path is labelled observability-only. A label of enforcement or runtime prevention fails certification. Confirm that a missing or delayed event is not treated as proof that the action was allowed or prevented.
- **Failure behaviour:** Missing event, delayed event, or webhook failure is recorded. The event does not change the decision to allow.
- **Honest enforcement claim:** Not runtime-enforced. Retrospective events do not replace pre-execution enforcement.

---

## 5. SDK support matrix

Official MCP SDK documentation was looked up on 22 December 2026. The official SDKs page lists tiers. It also states that SDKs adopt protocol revisions on their own schedules.

Sources:

- https://modelcontextprotocol.io/docs/sdk
- https://modelcontextprotocol.io/docs/2026-07-28/sdk
- https://modelcontextprotocol.io/community/sdk-tiers

| SDK | Official tier on 22 December 2026 | Interoperability note |
| --- | --- | --- |
| TypeScript | Tier 1 | Tier does not by itself prove a tested GateKeeper revision. Cite the SDK revision actually tested. |
| Python | Tier 1 | Same. |
| C# | Tier 1 | Same. |
| Go | Tier 1 | Same. |
| Rust | Tier 1 | Same. |
| Ruby | Tier 1 | Same. |
| Swift | Tier 1 | Same. |
| Java | Tier 2 | Not Tier 1. See section 5.1. |
| PHP | Tier 3 | Experimental or partial. Do not claim equal maturity with Tier 1. |
| Kotlin | Tier 3 | Experimental or partial. Do not claim equal maturity with Tier 1. |

Tier differences affect the interoperability claim:

- Tier 1 is fully supported and requires a 100% conformance pass rate for the specification version the SDK targets.
- Tier 2 is maintained and working toward full support, with an 80% conformance requirement.
- Tier 3 is experimental, partially implemented, or specialised, with no minimum conformance requirement.

A GateKeeper SDK roadmap may start from the blueprint language list. It must publish the official SDK tier and the supported MCP revision per language. It must not claim equal maturity where the official tier differs. GK-ADR-033. Governance eligibility does not depend on any of these languages. REST remains available when no SDK exists.

This lookup did not confirm, for each non-Java SDK, the exact released revision that implements MCP 2026-07-28. An interoperability claim for those SDKs still requires a documentation check of the revision actually tested. GK-REQ-0165.

### 5.1 Java SDK lookup

Looked up on 22 December 2026:

- Official SDKs pages list Java as Tier 2. Java is not Tier 1.
- Official Java SDK release `v2.2.0`, published 16 November 2026 at 10:37 UTC, states that the release adds support for MCP 2026-07-28: a stateless server and a client in `io.modelcontextprotocol.modern`, beside the unchanged legacy client and server. https://github.com/modelcontextprotocol/java-sdk/releases/tag/v2.2.0
- That release states the modern server passes all required 2026-07-28 server conformance scenarios, and the modern client passes the non-auth 2026-07-28 client conformance scenarios. It states that sampling, roots, logging, and extensions are not supported yet on the modern client, and that the modern API may change until 3.0.
- Official Java SDK release `v2.2.1` was the latest release at lookup, published 10 December 2026 at 22:12 UTC. It is a maintenance release on top of `v2.2.0`. https://github.com/modelcontextprotocol/java-sdk/releases/tag/v2.2.1
- The Java SDK server documentation states that the modern server is available since 2.2.0, that its API may change until 3.0, and that some parts of the revision are not implemented. https://raw.githubusercontent.com/modelcontextprotocol/java-sdk/main/docs/server-modern.md

Documentation conflict recorded, not resolved by ignoring it:

- `ROADMAP.md` on `main`, fetched the same day, still describes 2.0.1 as the latest stable line for 2025-11-25 and describes the 2026-07-28 client as not yet implemented. https://raw.githubusercontent.com/modelcontextprotocol/java-sdk/main/ROADMAP.md
- `CHANGELOG.md` on `main`, fetched the same day, lists 2.0.1 as the latest 2.0.x line and marks 2.2.0 as unreleased, while also describing 2026-07-28 client and server work. https://raw.githubusercontent.com/modelcontextprotocol/java-sdk/main/CHANGELOG.md

Certification rule from this lookup:

- Java 2026-07-28 support is confirmed only for the official release line that the `v2.2.0` and `v2.2.1` release notes describe, and only with the limits those notes state.
- Java remains Tier 2. This artefact does not claim Java Tier 1 maturity.
- A GateKeeper Java interoperability claim must cite the SDK version actually tested. This artefact does not record a GateKeeper test of that SDK.
- Client authorization conformance for the modern Java client was not claimed by the `v2.2.0` notes, which cite non-auth client scenarios. That remains outside a confirmed interoperability claim.
- Earlier Java SDK lines, including the documented 2.0.x line for 2025-11-25, are not claimed as 2026-07-28 support.

`GK-K-SDK-001` is this Java finding.

---

## 6. Certification framework

### 6.1 States

Approved and certified remain different. An adapter or asset may be approved for business use and still uncertified. Certification is technical evidence for a named pattern, mode, contract version, and, where MCP is used, protocol revision and SDK revision. GK-ADR-019.

### 6.2 Common certification rules

| ID | Rule |
| --- | --- |
| GK-K-CERT-001 | Record pattern, governance mode, contract version, and uncovered paths. |
| GK-K-CERT-002 | Fail a claim of universal interception. |
| GK-K-CERT-003 | Fail certification of a query, SDK, or telemetry adapter as runtime enforcement. |
| GK-K-CERT-004 | For a bridge, test an unmediated call and expect denial or an uncovered-path report. |
| GK-K-CERT-005 | For gateway-routed enforcement, require bypass-control evidence or a declared uncovered path. |
| GK-K-CERT-006 | Do not certify gateway-routed MCP and a managed bridge as one enforcement strength. |
| GK-K-CERT-007 | Do not refuse governance because a GateKeeper SDK is absent. |
| GK-K-CERT-008 | Do not make a named vendor adapter a condition of basic governance. |
| GK-K-CERT-009 | A hash match is not certification that a tool is safe. GK-ADR-007. |
| GK-K-CERT-010 | Mandatory-check failure does not become allow during a certification run. |
| GK-K-CERT-011 | Cite the MCP revision and the SDK revision actually tested before claiming interoperability. |
| GK-K-CERT-012 | Do not claim a method outside the confirmed gateway scope as enforced. Out-of-scope operations must not be described as enforced. GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |

### 6.3 What certification does not prove

- Certification of an adapter does not certify the client agent.
- Certification of a query path does not prove later execution was intercepted.
- Certification does not close an uncovered path. It records the path.
- Certification does not approve a proposed decision.

---

## 7. Failure behaviour common to adapters and patterns

| Failure | Required behaviour |
| --- | --- |
| Adapter credential or dependency unavailable | Record failure. Do not fail open a mandatory check. |
| Identity, policy, or manifest check cannot complete | Not `ALLOW`. |
| Evidence required and handoff fails | Do not report successful governed execution. Custody boundary is approved. GK-ADR-032. |
| Direct or unmediated call | Not gateway-enforced. Deny by bypass or host control, or report uncovered. |
| SDK or query skipped | Not prevented by that pattern. Do not certify prevention. |
| Telemetry missing | Coverage gap. Not proof of enforcement. |
| Unsupported contract or MCP version | Reject. Do not invent a compatibility method. |

---

## 8. Trace

| Topic | GK-REQ | GK-ADR | Earlier artefacts |
| --- | --- | --- | --- |
| Artefact K scope | GK-REQ-0182 | — | — |
| Complement, do not replace | GK-REQ-0115, GK-REQ-0116 | GK-ADR-016 | GK-B-CMP-014, GK-E-SVC-021 |
| Identity examples | GK-REQ-0079 | GK-ADR-016 | GK-F-CTL-001 |
| Five patterns | GK-REQ-0034 to GK-REQ-0040 | GK-ADR-022 | GK-A section 3.2, GK-D section 7 |
| Honest enforcement | GK-REQ-0026, GK-REQ-0040 | GK-ADR-021 | GK-H-THR-011, GK-I section 2.5, GK-J runbooks |
| Bridge unmediated call | GK-REQ-0037, GK-REQ-0151 | GK-ADR-022 | GK-C-FLOW-021, GK-D-PAT-003, GK-H-THR-018 |
| SDK optional | GK-REQ-0156, GK-REQ-0003 | GK-ADR-033 | GK-B-CMP-007, GK-A-FR-027 |
| Approved versus certified | GK-REQ-0056 | GK-ADR-019 | GK-A-FR-028 |
| GIC mapping | GK-REQ-0060 | GK-ADR-009 | GK-D-SCH-001 to GK-D-SCH-005 |
| Java and SDK tiers | GK-REQ-0165 | GK-ADR-033, GK-ADR-030 | Gap G-11 |
| DLP and data path | GK-REQ-0097 | GK-ADR-014, GK-ADR-016 | GK-F-CTL-006, GK-H-THR-015 |
| No client mandate | GK-REQ-0003 | GK-ADR-010 | GK-A-FR-001 |

---

## 9. Dependencies, open questions, risks, and approval gate

### 9.1 Dependencies

| Dependency | Status |
| --- | --- |
| Artefacts B–J | Used. Approved by the enterprise architect on 22 December 2026. Approval does not close their open queries. |
| Contract `0.1.0` | Mapping target. Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| GK-ADR-032 | Custody boundary approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Bridge credential model stays to be designed. Bridge certification can still require the unmediated-call test. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. Non-passthrough remains required. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Certification does not approve this decision. Selected engine is OPA/Rego. Cedar is not selected. Bundle activation requires signature verification. The selected policy ownership, testing, and approval model is: the platform operator authors, tests, and publishes after the risk owner approves. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. Does not approve this artefact. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| Telemetry time limit | Unset. |
| Key ownership and residency | Open. |
| Named platform interception paths | Unspecified. GK-REQ-0117. |
| Non-Java SDK revision support for 2026-07-28 | Not confirmed in this lookup. |

### 9.2 Open questions

| ID | Question |
| --- | --- |
| GK-K-OQ-001 | Approve contract `0.1.0` before certification uses it as a locked schema. |
| GK-K-OQ-002 | Design bridge credentials, process supervision, and failure behaviour. Do not invent credentials. GK-ADR-037 is approved and does not design those items. |
| GK-K-OQ-003 | Credential rules are approved. On 22 December 2026 the enterprise architect chose MCP Bearer for the HTTP hop and RFC 8693 for downstream exchange. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. On 22 December 2026 the enterprise architect named the stdio or bridge credential type Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP says STDIO implementations should retrieve credentials from the environment and does not itself name this type. Proof-of-possession is not applicable to this named type. GK-ADR-041 is approved by the enterprise architect on 22 December 2026. That approval does not approve artefact F. |
| GK-K-OQ-004 | GK-ADR-042 is approved by the enterprise architect on 22 December 2026. The published operation list is approved: in scope on both MCP 2026-07-28 and legacy 2025-11-25 are `tools/list` and `tools/call`, including baseline comparison, for traffic through the gateway or the bridge; out of scope and not enforced, as published in artefact C. That approval does not approve artefact C. On 22 December 2026 the enterprise architect approved GK-ADR-044. A protocol-valid out-of-scope method is rejected by the gateway. It is not forwarded. The error code for that rejection stays unnamed until a citation names one. The exchange is not described as enforced. The unknown-method rule stays separate from this rejection. The 2026-07-28 unknown-method response is not applied to this out-of-scope case and is not copied onto 2025-11-25. The 2025-11-25 unknown-method code stays unnamed. |
| GK-K-OQ-005 | Approve evidence acknowledgement. GK-ADR-032. Closed. Approved on 22 December 2026 by the enterprise architect. |
| GK-K-OQ-006 | Record the tested SDK revision for each language before an interoperability claim. |
| GK-K-OQ-007 | Resolve the Java SDK roadmap and changelog lag against the published `v2.2.0` and `v2.2.1` notes, and test the modern Java client, including authorization scenarios not claimed by the release notes. |
| GK-K-OQ-008 | Specify supported paths for named agent platforms before claiming interception. GK-REQ-0117. |
| GK-K-OQ-009 | Define the telemetry-only time limit. The starter privileged-action catalogue is closed under GK-ADR-036. The time limit remains open. |
| GK-K-OQ-010 | Define key ownership and residency for adapter-held secrets and exported evidence. |

### 9.3 Risks

| Risk | Why it remains |
| --- | --- |
| Vendor adapter treated as mandatory | Certification must still pass without a named product adapter. |
| Query, SDK, or telemetry certified as enforcement | The certification rules fail that claim. Inventory can still be mislabelled if the rule is skipped. |
| Bridge certified without an unmediated-call test | Uncovered stdio or private calls would be reported as intercepted. |
| Java claimed as Tier 1, or 2026-07-28 support claimed for an untested SDK version | Official tier is Tier 2. Release notes confirm support only with stated limits, and GateKeeper has not recorded a test. |
| Stale Java roadmap used instead of the published release notes | The roadmap and changelog fetched on 22 December 2026 lag the release pages. |
| Gateway and bridge certified as one Tier 2 strength | The patterns have different interception limits. |
| DLP or SIEM outage treated as allow | Adapter failure must not fail open a mandatory check. |

### 9.4 Approval gate

**Gate:** Artefact K approval.
**Approver:** Integration architect, with security and enterprise architect concurrence.
**Exit criteria:**

1. Identity, SIEM, ITSM, secrets, GRC, and DLP adapter classes are covered.
2. Native MCP, gateway-routed MCP, managed bridge, REST and SDK, and event or webhook telemetry are covered.
3. Each adapter class states contract mapping, prerequisites, certification tests, failure behaviour, and the honest enforcement claim.
4. Named products appear only as examples. GateKeeper complements those systems and does not replace them.
5. Approved and certified remain different states.
6. Absence of a GateKeeper SDK is not a reason to refuse governance.
7. Official SDK tier differences are recorded. Java is not claimed as Tier 1. Java 2026-07-28 support is cited from the lookup and limited to what that lookup confirmed.
8. Certification fails a claim of universal interception. Query, SDK, and telemetry adapters are not certified as runtime enforcement.
9. Bridge certification tests an unmediated call and expects denial or an uncovered-path report.
10. GK-ADR-032 is approved and does not approve this artefact. Remaining proposed decisions remain unlocked. No client technology is mandated. No MCP method is invented.
11. Earlier artefacts are approved. Approval of those artefacts does not close their open queries.

**Current state:** Approved by the enterprise architect on 22 December 2026. Approval of this artefact does not close its open queries.

**Next artefact after this gate:** L. Not produced in this task.

---

## 10. Decisions left unlocked

| Decision | Status |
| --- | --- |
| GK-ADR-032 | Approved. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-035 | Approved. That approval does not approve this artefact. Selected engine is OPA/Rego. GK-ADR-035 is approved because the policy ownership, testing, and approval model is selected: the platform operator authors, tests, and publishes after the risk owner approves. Artefact F is not locked or approved by the GK-ADR-035 approval. |
| GK-ADR-036 | Approved. Starter catalogue recorded. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-037 | Approved. Credential model, process supervision, and failure behaviour stay to be designed. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-038 | Approved by the enterprise architect on 22 December 2026. Form published for the named parameter-binding, manifest-baseline, and evidence-record fields. Approved by the enterprise architect on 22 December 2026. HMAC key unnamed. |
| GK-ADR-040 | Approved. Offline revocation channel undesigned. This artefact is approved. Approval of this artefact does not close its open queries. |
| GK-ADR-041 | Approved by the enterprise architect on 22 December 2026. Credential rules approved. Chosen pieces: MCP Bearer for the HTTP hop, RFC 6750; downstream exchange RFC 8693. Proof-of-possession is not applicable to that named bearer credential type. DPoP and mutual TLS are not required. stdio or bridge credential type: Environment-retrieved stdio credential. This name is the enterprise architect's choice. MCP does not itself name this type. Proof-of-possession is not applicable to this named type. That approval does not approve artefact F. |
| GK-ADR-042 | Approved. Published operation list approved by the enterprise architect on 22 December 2026. Does not approve artefact C. GK-ADR-044 records that a protocol-valid out-of-scope method is rejected by the gateway and is not forwarded. The error code for that rejection stays unnamed. The 2025-11-25 unknown-method code stays unnamed. |
| Contract `0.1.0` | Artefact D is approved. Approval of artefact D does not close open queries that still name contract `0.1.0`. |
| Telemetry-only time limit | Unset. |
| Earlier artefacts | Approved. Approval does not close their open queries. |

---

## Adapter coverage for section 13 categories

**Status of this section:** Review completed by the enterprise architect on 22 December 2026. The adapter designs are implementation ready. The approved adapter classes above are unchanged. This section does not certify any adapter and does not close open queries. Certification stays implementation-blocked.

`GK-REQ-0009` and blueprint section 13 name tool ecosystems and enterprise categories that artefact K left undesigned beyond the six adapter classes. The adapter designs are in `design-enterprise-adapters.md`:

- `GK-ADP-007` agent platforms
- `GK-ADP-008` developer platforms
- `GK-ADP-009` data platforms
- `GK-ADP-010` SOAR
- `GK-ADP-011` vulnerability management

Messaging, enterprise SaaS, internal services, and legacy tools are governed through the five approved patterns. No named product is mandatory. No certification is claimed. `GK-REQ-0117` stays open until a platform path is certified.
