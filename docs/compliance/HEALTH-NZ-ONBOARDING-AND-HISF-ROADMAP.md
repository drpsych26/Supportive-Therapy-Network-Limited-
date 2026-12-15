# STN Health New Zealand / Te Whatu Ora supplier-readiness and onboarding plan

**Status:** Readiness plan only. This is not Health New Zealand approval, certification, procurement acceptance, a data-access authorisation or a contract.  
**Jurisdiction:** Aotearoa New Zealand  
**Last updated:** 16 December 2026

## 1. What approval is actually being sought

STN must distinguish three separate activities:

1. **Operating STN's own service:** comply with applicable New Zealand law, professional obligations, privacy/security requirements and clinical governance for the actual service and intended use.
2. **Supplying software/services to a health organisation:** complete that organisation's procurement, supplier due diligence, security/privacy assurance, integration and contracting requirements.
3. **Accessing information held by Health New Zealand | Te Whatu Ora:** complete the relevant Health NZ access and organisational assessments before any access or data-sharing agreement. Passing a technical build does not grant this access.

There is no general approval created by deploying an Azure tenant or building a client–clinician portal. Approval is specific to the organisation, service, data, purpose, users, integrations, environment and contract.

## 2. Health NZ Digital Services Hub assessment

Health NZ's published onboarding process describes two key assessments:

### Initial organisation assessment
Prepare evidence showing:
- STN's legal identity and legitimate operating presence;
- the health-sector services STN actually delivers;
- compliance arrangements for the Privacy Act 2020 and Health Information Privacy Code 2020;
- the organisation's conformance with HISO 10029:2022 Health Information Security Framework.

### Organisational compliance assessment
Prepare:
- all subcontractors, processors, cloud services and systems that may access patient information;
- onshore/offshore processing, storage, support and administrator access;
- actual, potential and perceived conflicts of interest;
- evidence of controls, policies, procedures and operational effectiveness;
- any relevant Foundation Standard evidence where Health NZ says it applies.

Health NZ states that these assessments inform whether access can be approved, the level of access and any conditions or mitigations. The assessments must be completed before agreements are signed and are required each time access to Health NZ-held information is sought, according to its published onboarding guidance. Confirm the current process and scope directly with Health NZ before applying.

## 2A. Integrating STN with a Health NZ digital asset

If STN seeks to integrate its product or service with a specific Health NZ digital asset (rather than simply seeking general supplier status), follow the separate IT vendor/developer onboarding route.

Prepare for the Information Sharing Risk Assurance process:
- identify the exact Health NZ digital asset and proposed integration;
- complete the Information Sharing Risk Assurance Form for the organisation and integration;
- self-assess the organisation's cyber security practices against HISO 10029.4:2025, Health Information Security Framework — Guidance for Suppliers;
- record conflicts of interest involving STN, individuals, third parties and subcontractors;
- document data flows, access, processing/storage/support locations, controls and any mitigations;
- refresh the information when requesting access to a new digital asset and confirm that previous risk-assessment information remains accurate.

Health NZ's supplier assessment workbook contains 44 questions covering 68 supplier framework requirements. Use the official current workbook and guidance rather than treating this summary as the assessment itself.

This route is specific to an intended Health NZ digital-asset integration. It is not a general certification or approval of the STN platform, and it does not replace any Digital Services Hub assessment required for access to Health NZ-held information.

## 3. Applicable security framework

Use the current Health Information Security Framework and the correct segment:
- HISO 10029:2022 — overarching Health Information Security Framework;
- HISO 10029.4 supplier guidance — relevant to suppliers and subcontractors;
- HISO 10029.2 guidance — micro-to-small health organisations where the organisation fits that scope;
- HISO 10029.3 guidance — medium-to-large organisations where the organisation fits that scope.

STN is developing software and may itself be a supplier to health organisations. Do not assume that the micro/small organisation guide alone covers the supplier obligations. Map controls to the supplier guidance and have the customer/Health NZ confirm the applicable profile.

## 4. Standards and interoperability

For a proposed integration, obtain a written interface and conformance scope from the receiving health organisation. Assess, as applicable:
- published HISO standards, roadmaps and architecture guidance;
- SNOMED CT and the national health terminology service;
- National Health Index (NHI) requirements and authorised access;
- approved APIs and Digital Services Hub integration patterns;
- identity federation, authentication assurance and delegated access;
- data quality, provenance, audit, consent and patient matching;
- secure messaging, event exchange, logging and operational support.

Do not use, create or test against real NHI or Health NZ patient data without explicit lawful authority and the approved access environment.

## 5. STN client–clinician platform minimum architecture

The non-production target design must demonstrate:

### Identity and roles
- unique account per clinician and staff member; no shared logins;
- MFA for workforce accounts, with stronger controls for privileged roles;
- organisation-scoped RBAC and least privilege;
- roles such as organisation administrator, clinical lead, clinician, reviewer, care coordinator (restricted), privacy officer, auditor and support engineer;
- separation of duties for account administration, clinical sign-off, audit access and platform operations;
- joiner/mover/leaver workflow, prompt revocation, periodic access review and emergency/break-glass access with enhanced audit;
- server-side authorisation on every client, assessment, attachment, export and sign-off operation.

### Client and clinical data
- organisation/tenant isolation enforced server-side;
- explicit client identity and duplicate-resolution workflow;
- consent and collection notice version captured with purpose and timestamp;
- source/provenance and version for every assessment response and instrument;
- no browser localStorage as authoritative record;
- encrypted transport and managed database encryption;
- managed key and secret lifecycle; no secrets in source control;
- immutable/tamper-evident audit for reads, changes, exports, consent, role changes and clinical sign-off;
- access/correction, retention, disposal, legal hold and breach response workflows;
- backup, restore and disaster recovery tested with documented RPO/RTO;
- clinical safety escalation assigned to a named human service with tested operating hours and response coverage.

### Environment separation
- separate development, test, staging and production subscriptions/resources;
- synthetic data only in development, test and staging;
- production credentials and patient data excluded from CI logs and artifacts;
- production access limited to authorised people with monitored privileged access;
- no production deployment until formal release gate approval.

## 6. Azure design and evidence pack

Before provisioning or connecting production data, document:
- tenant and subscription identity, billing owner, RBAC and emergency access;
- approved Azure region and service-by-service regional availability;
- data residency, backups, replicas, telemetry, support access and subprocessors;
- virtual network, private endpoints, firewall/WAF, DNS and TLS;
- managed identity, Key Vault, rotation and recovery;
- application hosting, managed PostgreSQL, storage and encryption;
- monitoring, alerting, security events and audit export;
- backup policy, restore test, continuity and disaster recovery;
- vulnerability management, patching and supported-version policy;
- cost budgets, quotas, alerts and shutdown controls;
- infrastructure-as-code, peer review, deployment approvals and rollback.

A New Zealand region choice alone does not prove all data, support, telemetry, backups and subprocessors remain in New Zealand. Document each flow and obtain the required customer/privacy approval.

## 7. Privacy and clinical governance evidence

Prepare and approve:
- Privacy Impact Assessment and data-flow maps;
- data inventory, purposes, minimum fields, direct and indirect collection notices;
- Privacy Act 2020 and Health Information Privacy Code 2020 mapping, including IPP 3A / HIPC Rule 3A from 1 May 2026;
- consent and withdrawal handling;
- access and correction procedures;
- disclosure, overseas processing and subcontractor register;
- retention, disposal and backup deletion rules;
- incident and notifiable privacy breach response;
- clinical safety case, hazard log, escalation and after-hours operating protocol;
- instrument-by-instrument licence and scoring/version evidence;
- clinician credential and scope verification;
- independent clinical validation and usability/UAT;
- training, complaints, support and continuity plans.

## 8. Evidence pack for each application or procurement

Prepare a controlled, versioned pack:
1. company identity and operating model;
2. service description, intended purpose and clinical boundaries;
3. architecture and data-flow diagrams;
4. hosting and subprocessor register;
5. HISO control mapping with evidence, owner and status;
6. privacy impact assessment and privacy notices;
7. security policies, threat model, SBOM and independent test report;
8. identity/RBAC matrix and access-review evidence;
9. backup/restore and incident-response test results;
10. clinical governance, hazard and instrument-licence registers;
11. integration/API and interoperability specifications;
12. UAT, accessibility, performance and release evidence;
13. support, service levels, business continuity and exit/data portability plan;
14. named accountable contacts and insurance/contracting information where required.

## 9. Current STN status

| Area | Status |
|---|---|
| Azure tenant/subscription and resources | Not independently authenticated or inventoried in this execution |
| Backend code foundation | Exists in assessment repository; not evidence of live deployment |
| Clinician identity/RBAC | Design and code foundation present; production IdP and tenant operation not verified |
| Managed database | No live managed PostgreSQL deployment verified |
| HISO control assessment | Not completed or independently evidenced |
| Privacy Impact Assessment | Not approved for an exact deployed environment |
| Health NZ Digital Services Hub assessments | Not submitted/approved in the evidence available |
| Health NZ data access or integration agreement | Not evidenced |
| Clinical approval / exact release | Not approved for production use |

## 10. Official references

- Health NZ — [IT vendor/developer onboarding for Health NZ digital assets](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/digital-services-hub/for-it-vendors-and-developers/onboarding-to-our-digital-assets)\n- Health NZ — [Cyber security resources for health suppliers](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/cyber-security-hub/cyber-security-resources-for-suppliers)\n- Health NZ — [Digital Services Hub onboarding assessments for health providers](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/digital-services-hub/for-health-service-providers/digital-services-hub-onboarding-assessments-for-health-providers)
- Health NZ — [How to use health data and digital standards](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/data-and-standards/health-information-standards/how-to-use-health-standards)
- Health NZ — [Health information governance](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/data-and-standards/health-information-standards/approved-health-information-standards/information-governance)
- Health NZ — [Health security frameworks](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/cyber-security-hub/health-security-frameworks)
- Office of the Privacy Commissioner — [Health Information Privacy Code 2020, current version](https://www.privacy.org.nz/privacy-principles/codes-of-practice/health-information-privacy-code-2020/)
- Office of the Privacy Commissioner — [HIPC Rule 3A guidance](https://www.privacy.org.nz/resources-and-learning/a-z-topics/ipp3a/hipc-rule-3a/)

**Do not describe STN as Health NZ-approved, Te Whatu Ora-authorised, HISO-certified or approved to access national health data unless the relevant written decision and exact scope have been received and verified.**
