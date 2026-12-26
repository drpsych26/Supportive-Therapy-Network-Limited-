# Supportive Therapy Network Limited

This repository is the **STN governance and project-direction record**. It is not the application source repository and it is not the public marketing website.

Supportive Therapy Network Limited is developing a digital mental-health platform intended to connect whole-person assessment, safety screening, clinical decision support, care navigation, therapeutic services and outcome monitoring.

## Canonical STN repositories

| Repository | Purpose |
|---|---|
| [STN-Website](https://github.com/drpsych26/STN-Website) | Public informational website and general business enquiries. It must not collect clinical records or identifiable health information. |
| [STN-Assessment-Application-](https://github.com/drpsych26/STN-Assessment-Application-) | Assessment application, Flutter source, browser prototypes, API, engineering tests, infrastructure templates and release-readiness controls. |
| Supportive-Therapy-Network-Limited- (this repository) | Non-confidential governance records, owner-reported project direction and repository-level administrative context. |

## Legal, IP and Health NZ readiness

- [Intellectual-property, copyright and licensing register](docs/legal/IP-AND-LICENSING-REGISTER.md)
- [Website policy approval and publication register](docs/legal/WEBSITE-POLICY-APPROVAL-REGISTER.md)
- [Health NZ / Te Whatu Ora supplier-readiness and onboarding plan](docs/compliance/HEALTH-NZ-ONBOARDING-AND-HISF-ROADMAP.md)

These are working registers and readiness plans, not legal advice, instrument licences, Health NZ approval or evidence of certification. The Health NZ roadmap was updated on 26 December 2026 with a New Zealand applicability map and evidence-based gap register covering the current Health Information Privacy Code (including Rule 3A), HDC consumer rights, practitioner registration/scope, conditional NZS 8134 certification, health-record retention scope, the Mental Health Act 2026 transition, medical-device/WAND classification, Māori data governance, HISO supplier controls and the exact outstanding implementation evidence.

## Governance records

See [governance/README.md](governance/README.md) for an index of the development-continuation instruction and owner-reported external-authorisation statements.

These records distinguish:
- a Director's administrative instruction to continue engineering;
- owner-reported statements that external approvals are held confidentially;
- evidence independently inspected and verified by the engineering/release process; and
- the separate release decision for any exact application candidate.

An owner attestation is not an independently verified legal opinion, regulator approval, professional registration, instrument licence, clinical validation, privacy certification or security certification.

## Development and release boundary

Engineering, integration, documentation and testing may continue in non-production environments. The assessment application remains synthetic-data-only until every applicable technical, privacy, security, clinical, operational and legal gate is evidenced and approved for the exact release candidate.

The current application release gate is maintained in the assessment repository:
[STN Production Go-Live Gate](https://github.com/drpsych26/STN-Assessment-Application-/blob/main/docs/release/PRODUCTION-GO-LIVE-GATE.md).

## Information-handling rules

- Do not store client/patient information, health records, credentials, access tokens, signing keys or recovery codes in this repository.
- Do not upload privileged legal advice or confidential approval documents to GitHub.
- Record only non-confidential references, scope, custodian, date and verification status where appropriate.
- Do not mark work, tests, approvals or deployments complete unless they were actually performed and evidence exists.
- Keep public website content separate from the clinical application and governance repository.

**Repository status:** public. Treat every committed file as publicly accessible.


## Repository reconciliation — 26 December 2026

The three canonical STN repositories were inspected on 26 December 2026:

| Repository | Visibility | Default branch | Inspected branch protection | Open PRs |
|---|---|---|---|---:|
| [STN-Website](https://github.com/drpsych26/STN-Website) | Public | `main` | Not protected; no required checks | 0 |
| [STN-Assessment-Application-](https://github.com/drpsych26/STN-Assessment-Application-) | Private | `main` | Not protected; no required checks | 13 |
| [Supportive-Therapy-Network-Limited-](https://github.com/drpsych26/Supportive-Therapy-Network-Limited-) | Public | `main` | Not protected; no required checks | 0 |

The assessment repository has thirteen open PRs, including PR #158 (the year-end documentation reconciliation). The year-end evidence snapshot is maintained in its README and release-readiness register. The website's latest main-branch Pages deployment (run #118, 26 December 2026) succeeded. Across 120 Pages workflow executions, 79 completed successfully, 14 failed and 27 were cancelled; among 76 main-branch push runs, 50 succeeded, 6 failed and 20 were cancelled. All six failed main-branch attempts skipped deployment; the latest run #118 completed successfully. Website PR #41, which prevents unnecessary Pages deployments for docs-only changes, is merged. Live public checks in multi-resolver workflow run [51901669787](https://github.com/drpsych26/STN-Website/actions/runs/51901669787) against Cloudflare, Google and Quad9 confirmed the apex GitHub Pages A records, `www` CNAME, valid Let's Encrypt certificate for both hostnames, HTTP-to-HTTPS canonical redirects, ImprovMX MX records, SPF and DMARC. Six controlled inbound messages to the info, help, support, accounts, partnership and privacy aliases were received in the STN management Gmail inbox. The FormSubmit website contact-form delivery and outbound domain-authentication path remain unverified. The current SPF record includes ImprovMX only; no outbound sender, Gmail send-as alias, SMTP configuration or DKIM selector is documented, so no Google/Microsoft SPF or DKIM record has been added. The public Terms of Use is still labelled 'Draft for review' and the Privacy Notice 'Operational draft'; no final approval for those exact published texts or named privacy-officer designation is evidenced in the website repository. The assessment application remains private and synthetic-data-only; production clinical use remains gated by the exact-candidate evidence and required approvals.

**Governance finding:** all three canonical STN default branches were reported unprotected by the GitHub branch API at inspection. Required status-check enforcement was off. This is an outstanding governance risk; it is not permission to bypass review. Configure branch protection only through the authorised repository governance process, with required checks selected after validating their exact names and scope.

The additional accessible repositories `Hendriks-company-android` and `ediabaslib` are not listed as canonical STN repositories here. Their current status is recorded separately in the year-end execution audit.
