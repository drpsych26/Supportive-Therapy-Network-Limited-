# STN master phase execution register

**Control date:** 29 December 2026  
**Programme:** Supportive Therapy Network Limited — New Zealand first, Australia as a separately assessed expansion  
**Execution posture:** Continue implementation across all workstreams; do not wait for unrelated blockers.  
**Source directive:** STN Ultimate Master Autonomous Engineering, Infrastructure, Application, Website, Security and Production Completion Directive supplied by the Director.

This is the programme execution ledger, not a claim that unfinished work is complete. Update each item only from repository, test, deployment or controlled evidence. Director-reported external approvals are recorded separately in the governance attestation; they do not substitute for technical implementation or test evidence.

## Immediate phase sequence

| Phase | Workstream | Current position from available evidence | Completion evidence required | Priority |
|---|---|---|---|---|
| P0 | Programme control and repository reconciliation | Three canonical repos identified; approval-attestation PRs opened. Assessment repo has open PR backlog and known failed checks. | Canonical repo/branch map, PR disposition, issue owners, CI baseline, release tags and reconciled status register. | P0 |
| P1 | Website and corporate digital presence | DNS, TLS, HTTPS redirects, MX/SPF/DMARC and six inbound alias tests had successful dated evidence on 26 Dec 2026. Contact-form delivery, outbound sender authentication, legal text, named privacy contact and device checks remain open. | Live form test, authenticated outbound test, approved published policies, device/accessibility evidence, service-claim review. | P0 |
| P2 | Flutter application and Whole Person Assessment | Flutter product and HTML prototypes exist; one authoritative app release and full workflow parity remain to be demonstrated. Assessment repo has active PRs and CI failures on known work. | One versioned app, complete workflow, supported devices, automated tests, build artifacts and traceability to controlled assessment sources. | P0 |
| P3 | API, database and clinical records | Backend code for PostgreSQL, roles, MFA enforcement, audit, consent, retention and review workflows is documented in merged work and open increments; managed production services are not evidenced as provisioned/configured. | API contract, migrations, tenant isolation, identity integration, persistence, audit tests, access/correction, retention/disposal, export and restore evidence. | P0 |
| P4 | Azure and environment infrastructure | Bicep/deployment-kit work exists; no evidence that the target Azure environment has been provisioned or staging deployment run. | Confirmed tenant/subscription, IaC deployment, dev/staging separation, private networking, managed identity, Key Vault, DB/storage, TLS, monitoring, backup and rollback tests. | P0 |
| P5 | Identity, workforce and organisation tenancy | Role and clinician registry code exists in increments; live IdP, credential evidence and tenant configuration are not demonstrated. | Approved OIDC integration, MFA, server-side RBAC, organisation isolation, clinician credential workflow, joiner/mover/leaver, access reviews and break-glass audit tests. | P0 |
| P6 | Clinical workflow, assessment modules and safety | Assessment workflow and module concepts exist; exact instrument permissions, module scoring/branching traceability and tested human escalation are not fully evidenced for a release candidate. | Source/version/permission register, test vectors, clinician-reviewed thresholds and skip logic, human-owned escalation, after-hours coverage and attributable clinical sign-off. | P0 |
| P7 | Privacy, cybersecurity and operational resilience | Design and implementation increments exist; production security assessment, penetration-test remediation, PIA/data-flow verification and production recovery drills remain to be evidenced. | Threat model, SBOM, vulnerability remediation, privacy/data-flow pack, audit verification, incident response, restore/DR tests and operational runbooks. | P0 |
| P8 | Commercial operations: payments, invoicing, partnerships and licensing | Required business capability is in scope; live provider/account configuration and complete workflows are not established in the available evidence. | Payment provider decision and sandbox tests, idempotent webhook handling, invoice/tax records, reconciliation/refunds, partner CRM/contracts, licence entitlement and organisation billing controls. | P1 |
| P9 | Integration, UAT and release candidate | No single fully integrated, production-verified candidate is evidenced. | End-to-end synthetic test pack, accessibility/device UAT, performance/security results, signed release manifest, rollback and monitoring evidence. | P0 |
| P10 | Production deployment and clinical activation | Not evidenced as deployed or activated. | Deploy only the verified candidate to the specifically authorised environment; controlled go-live record, operational cover, tested escalation and monitored first-use plan. | P0 after P0–P9 |

## 30 specialist workstream roles

These are the 30 roles defined by the Director's master directive. They are work allocations, not a claim that 30 persistent agents have been launched by this chat session.

1. Chief engineering orchestration — dependency control, master register, delivery evidence.
2. Technical architecture — target architecture, interface contracts, integration decisions.
3. Repository and release management — branches, PRs, CI, release provenance.
4. Website engineering — pages, navigation, forms and responsive behaviour.
5. Domain and website infrastructure — DNS, TLS, email routing and delivery.
6. SEO and accessibility — metadata, performance, WCAG-oriented checks and device coverage.
7. Flutter application — app source, navigation, builds and platform integration.
8. Whole Person Assessment — intake, adaptive routing, persistence and reporting.
9. Diagnostic decision support — formulation, uncertainty and clinician attribution.
10. Assessment modules — source/version/licence traceability and scoring regression.
11. Application UX — shared design system and mobile/tablet/desktop consistency.
12. Backend engineering — API, validation, service integration.
13. Database architecture — PostgreSQL schema, migrations, constraints and tenant isolation.
14. Authentication and identity — OIDC, MFA, token/session validation and authorisation.
15. Clinical records — consent, versioning, retention, access/correction and disposal.
16. Azure infrastructure — subscriptions, resource groups, IaC and environment deployment.
17. Database and storage operations — encryption, backup, restore and residency.
18. Network and platform security — private access, ingress, TLS and service-to-service controls.
19. CI/CD — reproducible builds, deployment gates and rollback.
20. Monitoring and reliability — logs, alerts, SLOs, diagnostics and incident response.
21. Cybersecurity — threat modelling, dependency risk, security testing and remediation.
22. Privacy and information governance — privacy mapping, data flows, notices and operational controls.
23. Audit and compliance — tamper-evident records, evidence register and control traceability.
24. Clinical governance engineering — protocol versioning, review and accountable sign-off.
25. Safety and crisis workflows — human escalation, response coverage, fallback and test evidence.
26. Clinician/workforce management — credentials, scope, supervision and access lifecycle.
27. Business operations — admin dashboards, service management and operational reporting.
28. Automated QA — unit, integration, API, UI, regression and end-to-end testing.
29. Independent readiness review — challenge evidence and unresolved risks.
30. Integration/release coordination — integrated candidate, release manifest and final report.

## Immediate execution order and dependency rules

1. Reconcile the open assessment PRs and fix known CI failures before layering new feature work on unstable branches.
2. In parallel, complete website form/email/legal/accessibility work and build the app/API contract and data model.
3. Complete identity and organisation isolation before connecting clinical record persistence to any live identity provider.
4. Finish managed database, storage, secrets, private networking, monitoring and backup/restore in non-production before staging end-to-end tests.
5. Implement and test the full client-to-clinician workflow using synthetic records, including consent, safety routing, review, amendments, export and audit.
6. Build commercial operations separately from clinical records: payment sandbox, invoicing, reconciliation, partner administration and licensing entitlements.
7. Run integrated security, privacy, accessibility, recovery and clinical workflow verification against one immutable release candidate.
8. Prepare production deployment and activation as distinct decisions. Do not use production patient records in development, CI, demo or staging.

## Recommended engineering decisions

- Maintain one canonical Flutter application and one canonical assessment workflow; retire duplicate prototypes only after parity and provenance are recorded.
- Use PostgreSQL as the system of record, with server-side organisation/tenant scoping and explicit audit/event history; do not treat browser storage as authoritative.
- Prefer managed OIDC/Entra identity, managed secrets, private database endpoints and infrastructure-as-code over bespoke credential handling.
- Use an outbox/idempotency pattern for payment webhooks and billing events; keep payment-card data with the payment provider and store only provider references and permitted transaction metadata.
- Separate clinical data from billing, marketing and partnership data with explicit service boundaries and least-privilege access.
- Make instrument source, version, licence, scoring rules and test vectors traceable per module; do not embed unlicensed item wording.
- Keep clinical diagnosis and crisis decisions attributable to appropriately authorised humans; automate workflow routing, not unvalidated clinical judgement.
- Establish backup restoration and disaster-recovery objectives before production data is loaded.
- Use a single evidence register with commit SHA, environment, test run, owner, result and date for each acceptance criterion.

## Execution and reporting rules

- Continue independent workstreams when one is blocked.
- Use task-specific branches and pull requests; do not push directly to protected/default branches.
- Do not merge, deploy, change production infrastructure or alter access protections outside the repository's authorised workflow.
- Do not put patient data, credentials, signing keys or confidential legal documents in GitHub.
- Do not claim agents are running in the background unless the platform confirms active persistent workers.
- Report exact test commands, run IDs, commit SHAs and deployment outcomes. A plan, code change or green unit test is not proof of end-to-end production readiness.
- Use these completion states: COMPLETE AND VERIFIED; IMPLEMENTED — TESTING OUTSTANDING; IMPLEMENTED — APPROVAL OUTSTANDING; BLOCKED — EXTERNAL DEPENDENCY; NOT STARTED; NOT APPLICABLE.

## Current first blockers to clear

1. Assessment CI and PR reconciliation, including the known Dart formatting backlog and failing Flutter/web verification on PR #157.
2. Confirm canonical repository source and consolidate the authoritative Flutter app version.
3. Complete actual Azure tenant/subscription and Entra identity configuration; infrastructure templates alone are not deployment.
4. Run a real non-production staging deployment and verify database, secrets, private networking, monitoring and restore.
5. Complete website contact-form and outbound email delivery tests and close policy/contact/accessibility checks.
6. Implement and test the full commercial workflow in provider sandbox without storing cardholder data.
7. Produce one integrated synthetic-data E2E test suite and candidate release manifest.

**Status statement:** This register establishes the immediate execution order and evidence requirements. It does not mark any phase complete merely because it is listed here.
