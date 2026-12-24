# Enterprise adapter designs for section 13 categories left undesigned

**Product:** GateKeeper.AI
**Suggested product name:** GateKeeper.AI, also written GateKeeper. A person who clones this repository may keep any product name. Historical identifiers such as GK-ADR stay as recorded.
**Document status:** Review completed by the enterprise architect on 22 December 2026. Open queries stay open.
**Date:** 22 December 2026
**Inputs:** Blueprint v4 section 13; artefact K; `GK-REQ-0009`; `GK-REQ-0117`; `GK-ADR-016`.
**These are adapter designs only. No adapter is certified. No named product is mandatory.**

Identifiers: `GK-ADP`.

---

## 1. Rules

Artefact K already designs identity, SIEM, ITSM, secrets, GRC, and DLP. This document designs the section 13 categories the approved set left undesigned.

- GateKeeper complements those systems. It does not replace them. `GK-ADR-016`.
- Named products are examples.
- Every adapter maps to the Governance Integration Contract.
- Adapter success is not runtime enforcement. The honest enforcement claim is none, unless a separate controlled path actually carries the tool call.
- Least-privilege, tenant-scoped credentials. Secrets are not embedded in configuration files.
- Adapter failure is recorded. It does not fail open a mandatory check. `GK-ADR-023`.
- Basic governance succeeds when a vendor adapter is absent. `GK-REQ-0116`.

---

## 2. GK-ADP-007 — Agent platforms

- **Examples only:** GitHub Copilot, Azure AI, and custom agent frameworks.
- **Supported path rule:** An agent platform is governed only through a supported integration path: native MCP, gateway-routed MCP, managed bridge, REST or SDK, or event or webhook telemetry. `GK-ADR-022`. `GK-REQ-0117`.
- **Contract mapping:** The platform’s call is mapped to GIC principal, asset, action, and data context. The decision response is the GIC decision.
- **Prerequisites:** Registered asset, owner, tenant, honest mode label, and a supported path.
- **Design tests, not certification:** Record the pattern and mode. Do not label the platform runtime-enforced unless the execution path is controlled. Do not claim interception for a platform path that has not been certified.
- **Failure behaviour:** If the platform can call a tool outside the controlled path, that call is uncovered.
- **Honest enforcement claim:** None for the adapter. Enforcement exists only on a controlled path that received the traffic.
- **Certification:** Not claimed. `GK-REQ-0117` stays a gap until supported paths are certified.

---

## 3. GK-ADP-008 — Developer platforms

- **Examples only:** GitHub, GitLab, Azure DevOps.
- **Intent:** Lifecycle signals for source, dependency, and change that supply-chain governance can use. Blueprint section 6 requires continuous revalidation of source, dependencies, vulnerabilities, and observed behaviour.
- **Contract mapping:** The adapter may supply provenance and change references to the manifest and inventory records. It does not decide allow or deny.
- **Prerequisites:** Tenant-scoped read credential. No developer-platform product is required for basic governance.
- **Design tests, not certification:** A missing developer-platform adapter does not block registration. A platform webhook does not certify a tool. A hash or commit match is not proof the tool is safe.
- **Failure behaviour:** Delivery failure is recorded. Mandatory checks do not become allow.
- **Honest enforcement claim:** None.
- **Open:** No scanner product and no vulnerability result is named.

---

## 4. GK-ADP-009 — Data platforms

- **Examples only:** SQL, Snowflake, Databricks, and internal data services.
- **Intent:** Govern tool access to those platforms through the appropriate integration pattern. `GK-REQ-0009`. A direct unmanaged database call is not governed execution.
- **Contract mapping:** Data classification, residency label where recorded, sensitivity, and flow direction enter GIC data context. Residency regions stay open.
- **Prerequisites:** The data operation is reached through MCP, a controlled adapter or proxy, REST or SDK, or telemetry. Least-privilege downstream credential. Inbound bearer token is not passed through on an HTTP enforcement path.
- **Design tests, not certification:** A prohibited egress or restricted-data action is denied on a controlled path. A telemetry event of a database call is labelled monitoring. A skipped SDK check is not prevention.
- **Failure behaviour:** Missing required data context is not `ALLOW`.
- **Honest enforcement claim:** None for the adapter. Prevention exists only on a controlled path.
- **Open:** No data-platform product is selected. No residency region is named.

---

## 5. GK-ADP-010 — SOAR

- **Examples only:** A client SOAR product. Blueprint section 13 lists SOAR with SIEM under security, and section 4 lists SIEM/SOAR adapters.
- **Intent:** Send governance, incident, and suspension events to the client SOAR. Receive an operational response request only as an input to GateKeeper. The SOAR does not become the policy authority.
- **Contract mapping:** Events carry decision and evidence references. A SOAR playbook result does not change a decision to `ALLOW`.
- **Prerequisites:** Tenant-scoped outbound delivery and an event identifier for retry.
- **Design tests, not certification:** Record receipt or delivery failure. Confirm that SOAR unavailability does not convert deny into allow. Confirm that a SOAR action is not labelled runtime enforcement unless a controlled path applied it.
- **Failure behaviour:** Delivery failure is recorded. The original decision is unchanged.
- **Honest enforcement claim:** None.
- **Relation to SIEM:** Artefact K `GK-K-ADP-002` remains the SIEM adapter. This design separates SOAR. It does not replace the SIEM adapter.

---

## 6. GK-ADP-011 — Vulnerability management

- **Examples only:** A client vulnerability-management product.
- **Intent:** Supply vulnerability findings for MCP servers, tools, and release artefacts. Blueprint section 6 and section 27.4 require vulnerability revalidation and remediation. Artefact P records that no SBOM has been produced.
- **Contract mapping:** A finding may contribute to manifest review, quarantine, or recertification. It does not by itself certify a tool as safe, and a missing finding is not proof of safety.
- **Prerequisites:** Tenant-scoped finding reference. No vulnerability product is mandatory.
- **Design tests, not certification:** A tool with an open material finding is not certified from a hash match alone. Vulnerability-adapter failure does not convert a mandatory check to allow. Where policy requires a current vulnerability check and that check cannot complete, the decision is not `ALLOW`.
- **Failure behaviour:** Record the failure. Do not invent a severity time. Artefact P leaves severity-based remediation times unset.
- **Honest enforcement claim:** None.
- **Open:** SBOM, severity times, and scan results.

---

## 7. Messaging and SaaS tool ecosystems

`GK-REQ-0009` also names messaging systems, enterprise SaaS, internal services, and legacy tools. Those tools are governed through the five approved patterns, the same way as data platforms: MCP, controlled adapter or proxy, REST or SDK, or telemetry. No messaging product or SaaS product is named as mandatory. A direct unmanaged call is not governed execution. No product-specific messaging adapter is certified by this design.

---

## 8. Open items

- Certification of any named platform or product.
- Bridge credentials for stdio tool paths.
- Residency regions.
- Vulnerability severity times and SBOM.

## 9. Implementation readiness

Review completed by the enterprise architect on 22 December 2026. No adapter is certified.

| Item | Readiness | Blocker, if any |
| --- | --- | --- |
| Adapter designs `GK-ADP-007` to `GK-ADP-011`, and the rule that messaging, SaaS, internal, and legacy tools use the five approved patterns | Implementation ready as optional adapter designs | None for the design. |
| Certification of a named platform or product | Implementation-blocked | No path has been certified. `GK-REQ-0117` stays a gap. |
| stdio tool paths that need bridge credentials | Implementation-blocked | Bridge credentials stay undesigned. |
| Residency, vulnerability severity times, and SBOM | Implementation-blocked | No region, severity time, or SBOM is stated. |
