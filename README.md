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

These are working registers and readiness plans, not legal advice, instrument licences, Health NZ approval or evidence of certification.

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
