# STN Health New Zealand / Te Whatu Ora supplier-readiness and onboarding plan

**Status:** Readiness plan only. This is not Health New Zealand approval, certification, procurement acceptance, a data-access authorisation or a contract.  
**Jurisdiction:** Aotearoa New Zealand  
**Last updated:** 26 December 2026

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

## 9. New Zealand legislation and health-system applicability map — 26 December 2026

This is an engineering and procurement applicability map, not a legal opinion or a declaration that STN is compliant. Applicability depends on the actual legal entity, service model, provider status, intended use, data flows, contracts and users. STN's New Zealand lawyer and relevant clinical/privacy leads must confirm the final interpretation.

| Instrument / framework | Applicability to STN | Required design / evidence action |
|---|---|---|
| Privacy Act 2020 | Applies to personal information held by STN. | Maintain privacy officer, data inventory, purpose/necessity, notices, access/correction, retention/disposal, safeguards, processor contracts, overseas disclosure assessment and breach response. |
| Health Information Privacy Code 2020 (consolidated version in force 1 May 2026) | Applies where STN is a health agency handling identifiable health information. | Map Rules 1–13 to the real collection, use, storage, access, disclosure and retention workflows. Rule 3A applies to indirect collection from 1 May 2026 unless an exception applies; record source, notice, exception and timing. Do not rely on the pre-May 2026 notice model. |
| Privacy Amendment Act 2025 / IPP 3A | The relevant indirect-collection amendment commenced 1 May 2026 and is reflected in HIPC Rule 3A. | Add direct and indirect collection paths to the PIA and test notice/exception handling. |
| Health and Disability Commissioner Act 1994 and Code of Health and Disability Services Consumers' Rights Regulations 1996 | Applies to providers of health and disability services; the Code imposes duties on providers regardless of whether the service is paid. | Map consumer rights to service operations: respect, privacy, freedom from coercion, dignity, appropriate standards, effective communication, information, informed choice/consent, support persons, complaints and continuity. The app must support, not replace, provider duties. |
| Health Practitioners Competence Assurance Act 2003 | Applies to practitioners regulated under the Act and their scopes of practice; not a blanket software certification. | Verify each regulated clinician's current registration, scope, practising status and conditions before granting clinical privileges. Enforce role/scope boundaries and human accountability for clinical decisions. |
| Health and Disability Services (Safety) Act 2001 and Ngā Paerewa NZS 8134:2021 | Conditional on the service types and provider category. The Ministry identifies categories including mental health, residential addiction, disability, hospice, inpatient, age-related residential care, fertility and primary birthing services. Do not assume every independent outpatient practice has the same certification duty. | Obtain a written service-category and certification applicability determination. If STN provides a covered service, confirm certification, scope, audit and standard requirements before operating. |
| Health (Retention of Health Information) Regulations 1996 | The 10-year minimum in regulations 5–6 applies to the provider categories defined in regulation 4; it is not safe to state that the same statutory minimum automatically applies to every organisation or record. | Obtain legal advice on STN's provider category and records. Configure a documented retention schedule by record class, statutory basis, contractual requirements, legal hold and disposal rules. Do not hard-code a universal 10-year period without that determination. |
| Mental Health (Compulsory Assessment and Treatment) Act 1992 / Mental Health Act 2026 | The 1992 Act remains the operative compulsory-treatment statute until the new Mental Health Act 2026 commences on 1 July 2028, subject to the limited early commencement specified in section 2(2). | Do not implement compulsory assessment, status, detention or treatment powers as automated app decisions. Map current statutory pathways only if STN is authorised to deliver them. Plan a controlled legal/clinical review before the 2028 transition. |
| Medicines Act 1981 and Medicines (Database of Medical Devices) Regulations 2003 / Medsafe WAND | Product classification depends on intended purpose and statutory definitions. WAND notification is not Medsafe approval. The regulatory position for standalone software must not be inferred from overseas law. | Obtain a New Zealand regulatory/legal classification opinion for the exact intended purpose, claims, diagnostic/scoring functions and supply model. If the product is a medical device within the NZ regime, identify sponsor/manufacturer/importer obligations and WAND notification requirements. |
| Pae Ora (Healthy Futures) Act 2022, Te Tiriti o Waitangi and Māori Data Governance | Relevant to health-system relationships, equity, Māori participation and governance of Māori health data; contractual and public-sector expectations may add obligations. | Establish meaningful Māori partnership and governance for Māori data across design, collection, access, sharing, use, storage and disposal. Document authority, purpose, stewardship, collective interests, equity impacts and engagement; do not treat privacy consent alone as a complete Māori data-governance model. |
| HISO 10029:2022 HISF and HISO 10029.4:2025 supplier guidance | Health-sector security expectations; supplier guidance is relevant where STN supplies software/services or subcontractors to the health sector. Health NZ supplier assessment is not itself a statutory certification. | Complete the current supplier self-assessment (44 questions / 68 requirements), control evidence, maturity assessment, subcontractor map, incident response, continuity and assurance pack. Confirm the correct organisational segment and any customer-specific contract requirements. |
| Health NZ digital standards, SNOMED CT, National Health Index (NHI), approved APIs and Digital Services Hub | Required or expected for particular Health NZ digital services and integrations; no general NHI access arises from building software. | Obtain written integration scope and authorisation before using NHI, national terminology services or Health NZ data. Use current HISO standards, approved APIs, identity and security patterns only within the approved integration environment. |
| Copyright Act 1994 and assessment-instrument licences | Applies to source materials and third-party instrument content; publishers may impose separate licence conditions. | Maintain an instrument-by-instrument register with owner, version, permitted use, scoring/derivative rights, user limits, evidence and expiry. Keep unlicensed item text out of production. |

### Legal and system-specific release tests

Before any live client or Health NZ data is processed, require evidence for:
1. a signed-off service and intended-purpose statement, including whether STN is a health agency, service provider, supplier, or more than one;
2. a privacy impact assessment covering direct and indirect collection, Rule 3A, processors, overseas access, retention, rights requests and notifiable-breach response;
3. a named privacy officer and documented 24/7 incident escalation route appropriate to the service;
4. clinician registration/scope verification, clinical governance, consumer rights and complaint handling;
5. the correct certification determination under the Health and Disability Services (Safety) Act and NZS 8134:2021, where applicable;
6. a written New Zealand medical-device / software regulatory classification decision for the exact product claims and intended purpose;
7. HISO 10029.4 supplier assessment and evidence for all applicable controls;
8. Māori data governance and engagement appropriate to the actual data and partnership context;
9. an approved retention schedule that distinguishes statutory minimums from contractual and operational retention;
10. an exact-candidate clinical safety case, licensed instruments, human review, accessibility, security test, backup/restore and release sign-off.

## 10. Current STN status — evidence-based gap register

This status is based on the repository evidence and supplied production/deployment requirements inspected on 26 December 2026. It is not a formal audit, legal opinion, certification or proof of compliance. A framework being listed in this roadmap does not mean its controls have been implemented.

| Requirement / control domain | Current evidence status | Gap / next evidence required |
|---|---|---|
| Privacy Act 2020 and HIPC 2020 | <strong>Mapped in this roadmap</strong>; production PIA and exact-environment approval are not evidenced. | Approve PIA, data inventory, purpose/necessity, notices, access/correction, disclosure, processor and overseas-access controls. |
| HIPC Rule 3A / indirect collection | <strong>Mapped in this roadmap</strong>; operational workflow and test evidence not verified. | Implement notice/exception handling for indirect collection from 1 May 2026; test provenance, notice, timing and exception recording. |
| HDC Code / consumer rights | <strong>Mapped in this roadmap</strong>; production service procedures and UAT not verified. | Evidence rights information, effective communication, informed consent, support-person choice, complaints, continuity and appropriate care processes. |
| HPCA registration and scope | Clinician identity/API code foundation exists; production registration/scope verification not evidenced. | Verify current registration, practising status, scope and conditions for every clinician; enforce role and scope boundaries server-side. |
| Health and Disability Services (Safety) Act / NZS 8134:2021 | Service-category applicability not yet determined. | Obtain a written service-model/certification determination. If a covered service is provided, complete certification and applicable standard evidence before operating. |
| Health information retention | No approved STN retention schedule or enforced disposal evidence located. | Determine which statutory retention provisions apply to STN's provider category; approve a record-class schedule, legal holds and deletion/backup disposal controls. |
| Mental Health Act transition | New Mental Health Act 2026 is recorded as commencing 1 July 2028; no statutory compulsory-care feature is approved or evidenced. | Keep statutory compulsory assessment/treatment decisions out of automated app logic. Complete legal/clinical transition review before 2028 if in scope. |
| Medical-device / WAND classification | No written New Zealand regulatory classification opinion for the exact software intended purpose located. | Obtain legal/regulatory classification for diagnostic screening, scoring and decision-support claims; determine sponsor and WAND obligations if applicable. |
| Māori data governance / Te Tiriti | Principles recorded; no documented Māori partnership, engagement or data-governance approval located. | Establish appropriate Māori governance and engagement for the actual data, service and partnership context; record stewardship and decision rights. |
| HISO 10029:2022 / HISO 10029.4:2025 supplier controls | Framework identified; supplier self-assessment and control evidence pack not completed. | Complete the current Health NZ supplier assessment (44 questions / 68 requirements), map evidence/owners/maturity and close gaps. |
| Health NZ standards / SNOMED CT / NHI / APIs | No authorised Health NZ data access, NHI access or live integration verified. | Obtain written Health NZ integration scope and access approval before using national identifiers, terminology services or Health NZ data. |
| Azure tenant/subscription and resources | Not independently authenticated or inventoried in this execution. | Verify tenant/subscription ownership, region, data residency, administrator access, secrets, logs, backup and subprocessors. |
| Backend and persistence | Backend code foundation and staging contract exist; no live managed PostgreSQL deployment verified. | Deploy approved managed persistence only after architecture, residency, privacy, security and operational approvals. |
| Clinician identity/RBAC | Design and code foundation present; production IdP, MFA, tenant isolation and access reviews not verified. | Complete approved OIDC/JWT verifier, MFA, RBAC, server-side authorisation, joiner/mover/leaver and privileged access controls. |
| Audit, consent, access/correction and breach response | Requirements are documented; end-to-end production control evidence not verified. | Implement immutable audit, consent/version records, rights workflows, incident playbooks and tested notifiable-breach escalation. For a notifiable serious privacy breach, notify the Privacy Commissioner as soon as practicable (the OPC expects notification within 72 hours) and notify affected people as soon as possible unless an exception applies. |
| Clinical safety, instruments and exact candidate | Owner reports external approvals are held in controlled records; candidate-specific signed evidence, credentials, instrument licences and exact version mapping are not independently indexed here. | Record controlled evidence against the exact release candidate; complete clinical safety case, instrument-by-instrument permission, UAT and registered-clinician sign-off. |
| Security, backup/restore and production operations | No current independent penetration-test closure, production backup/restore test or live incident/continuity test evidenced. | Complete independent security testing, remediation, restore/DR exercises, monitoring, alerting and operational readiness. |

### Overall New Zealand readiness conclusion

The website's public DNS, TLS, redirects and inbound ImprovMX alias routing have been verified separately; that does not establish clinical-platform compliance. The supplied production requirements and deployment checklist continue to classify the browser build as a demonstration/staging system until the identity, persistence, audit, privacy, clinical safety, security, backup/restore and governance controls above are evidenced for an exact release candidate.

Do not claim STN is HISO-conformant, Health NZ-approved, certified under NZS 8134, authorised to access NHI/Health NZ data, or legally cleared as a medical device until the relevant assessment and written decision exist.

## 11. Official references

- Health NZ — [IT vendor/developer onboarding for Health NZ digital assets](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/digital-services-hub/for-it-vendors-and-developers/onboarding-to-our-digital-assets)\n- Health NZ — [Cyber security resources for health suppliers](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/cyber-security-hub/cyber-security-resources-for-suppliers)\n- Health NZ — [Digital Services Hub onboarding assessments for health providers](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/digital-services-hub/for-health-service-providers/digital-services-hub-onboarding-assessments-for-health-providers)
- Health NZ — [How to use health data and digital standards](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/data-and-standards/health-information-standards/how-to-use-health-standards)
- Health NZ — [Health information governance](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/data-and-standards/health-information-standards/approved-health-information-standards/information-governance)
- Health NZ — [Health security frameworks](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/cyber-security-hub/health-security-frameworks)
- Office of the Privacy Commissioner — [Health Information Privacy Code 2020, current version](https://www.privacy.org.nz/privacy-principles/codes-of-practice/health-information-privacy-code-2020/)
- Office of the Privacy Commissioner — [HIPC Rule 3A guidance](https://www.privacy.org.nz/resources-and-learning/a-z-topics/ipp3a/hipc-rule-3a/)
- Office of the Privacy Commissioner — [Health Information Privacy Code 2020, in force 1 May 2026](https://www.privacy.org.nz/privacy-principles/codes-of-practice/health-information-privacy-code-2020/health-information-privacy-code-2020-in-force-1-may-2026/)
- Office of the Privacy Commissioner — [Notifiable privacy breach guidance](https://www.privacy.org.nz/resources-and-learning/knowledge-base/view/536/)
- New Zealand Legislation — [Health Practitioners Competence Assurance Act 2003](https://www.legislation.govt.nz/act/public/2003/0048/latest/whole.html)
- New Zealand Legislation — [Health and Disability Services (Safety) Act 2001](https://www.legislation.govt.nz/act/public/2001/93/en/latest/)
- Ministry of Health — [Ngā Paerewa NZS 8134:2021](https://www.health.govt.nz/regulation-legislation/certification-of-health-care-services/services-standard)
- New Zealand Legislation — [Health (Retention of Health Information) Regulations 1996](https://www.legislation.govt.nz/regulation/public/1996/0343/latest/whole.html)
- New Zealand Legislation — [Mental Health Act 2026](https://www.legislation.govt.nz/act/public/2026/44/en/latest/)
- Ministry of Health — [Replacing the Mental Health Act](https://www.health.govt.nz/regulation-legislation/mental-health-and-addiction/repealing-and-replacing-the-mental-health-act)
- Health & Disability Commissioner — [Code of Health and Disability Services Consumers' Rights](https://www.hdc.org.nz/your-rights/about-the-code/code-of-health-and-disability-services-consumers-rights/)
- Medsafe — [Medical device definitions](https://www.medsafe.govt.nz/Regulatory/DevicesNew/1Definition.asp)
- New Zealand Legislation — [Medicines (Database of Medical Devices) Regulations 2003](https://www.legislation.govt.nz/regulation/public/2003/0325/latest/whole.html)
- Medsafe — [WAND database explanation](https://www.medsafe.govt.nz/regulatory/devicesnew/3-2Explanation.asp)
- Health NZ — [Information sharing and Māori data governance](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/digital-technologies/information-sharing-security-awareness)
- Health NZ — [HISO health information standards and interoperability](https://www.healthnz.govt.nz/health-professionals/guidance-standards/topic/data-and-standards/health-information-standards/how-to-use-health-standards)

**Do not describe STN as Health NZ-approved, Te Whatu Ora-authorised, HISO-certified or approved to access national health data unless the relevant written decision and exact scope have been received and verified.**
