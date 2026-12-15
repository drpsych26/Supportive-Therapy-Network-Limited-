# STN website policy approval and publication register

**Status:** Working control register. The website policy drafts are not final legal instruments.  
**Last updated:** 16 December 2026

## 1. Policy artifacts

| Artifact | Website location | Current status | Required approval |
|---|---|---|---|
| Website Terms of Use | `STN-Website/terms.html` (PR #36) | Draft; not merged or published | STN director + qualified NZ legal review |
| Website Privacy Notice | `STN-Website/privacy.html` (PR #36) | Draft; not merged or published | Named STN privacy officer + qualified NZ privacy/legal review |
| Governance / IP / licensing page | `STN-Website/legal.html` | Existing public framework; some statements require refresh | Director + legal/IP review |
| Clinical platform privacy notice | Not approved for publication | Must be written against actual deployed data flows | Privacy officer + legal adviser + security owner |
| Client terms / informed consent | Not approved | Must match actual clinical service, provider, practitioner, fees, complaints, records and care model | Clinical lead + legal adviser |
| Clinician / workforce acceptable-use policy | Not approved | Must match identity, access, audit, device and employment/contracting arrangements | Operations + privacy/security owner + legal adviser |
| Data processing / supplier agreements | Not approved | Must identify actual hosting, processors, subprocessors and support locations | Director + legal/privacy/security review |
| Copyright / licence notices | Draft framework | Must be generated from verified asset and SBOM registers | IP owner + legal review |

## 2. Pre-publication checklist

### Organisation and accountability
- [ ] Confirm the exact legal entity name, NZBN/company number and registered address from authoritative records before publishing any identifiers.
- [ ] Name the privacy officer and publish an approved contact route.
- [ ] Confirm who is accountable for website content, privacy requests, complaints and security incidents.
- [ ] Confirm the website accurately describes services actually offered, operating regions, hours and referral availability.

### Website data flows
- [ ] Verify the contact-form processor, recipient, data fields, transmission, storage, access and deletion.
- [ ] Verify the actual email host, mailbox access, forwarding, administrator access and retention.
- [ ] Identify website host/CDN, logs, fonts, analytics, cookies and all embedded third parties.
- [ ] Record processing/storage/support locations and any overseas disclosures.
- [ ] Review the provider's current terms and subprocessor list.
- [ ] Complete a website privacy risk assessment and record decisions.
- [ ] Test access/correction request handling and deletion.
- [ ] Test a controlled form submission and verify actual delivery; do not use client information.

### Clinical platform boundary
- [ ] Keep the public website contact form separate from clinical intake.
- [ ] Do not collect health information through the general enquiry form.
- [ ] Do not publish a clinical platform privacy notice until the actual API, identity provider, database, hosting, backups, telemetry and subprocessors are known.
- [ ] Complete the clinical platform Privacy Impact Assessment and HISO security mapping for the exact environment.
- [ ] Verify the notice covers direct and indirect collection, consent, purpose, disclosures, overseas processing, access/correction, retention, disposal and breach response.

### Intellectual property
- [ ] Verify contributor ownership and signed IP assignments for original STN code, copy, designs and brand assets.
- [ ] Audit all third-party instruments and frameworks for exact digital/commercial-use permission.
- [ ] Generate SBOMs and include dependency licence notices in every distributed app release.
- [ ] Verify font, icon, illustration, photograph and other media rights.
- [ ] Ensure public wording does not claim ownership of third-party works or override open-source licences or statutory exceptions.

### Legal review and release
- [ ] Obtain written NZ legal review of the terms and privacy notice.
- [ ] Record reviewer, date, version, scope and approved changes.
- [ ] Obtain director approval for publication.
- [ ] Record the exact website commit and deployed Pages artifact.
- [ ] Review after material changes to forms, processors, hosting, purposes or services.

## 3. Publication rule

Draft policies may be published only if they are conspicuously identified as drafts and do not misrepresent STN's compliance status. Final policies must not be marked approved until the required reviews and factual verifications above are complete.

A privacy notice explains actual information handling; it does not itself make the handling lawful or secure. Terms do not create rights STN does not own and cannot contract out of non-excludable statutory obligations.

## 4. Approval record

No final approval is recorded in this register as at 16 December 2026. Enter approval only after receiving the underlying signed or otherwise authoritative evidence. Do not put confidential legal advice or personal information into this public governance repository.
