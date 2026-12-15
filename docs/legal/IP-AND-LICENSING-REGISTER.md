# STN intellectual-property, copyright and licensing register

**Owner:** Supportive Therapy Network Limited (STN)  
**Status:** Working register — not a legal opinion or proof of title.  
**Last updated:** 16 December 2026  
**Rule:** Never claim ownership, licence, permission, registration or exclusivity without inspectable evidence.

## 1. Purpose

This register records the rights that must be established before STN distributes, deploys, modifies, commercialises or permits third parties to use its website, application, assessment content, clinical instruments, branding or documentation.

Copyright and other intellectual-property rights are asset-specific. A blanket website statement does not create ownership of third-party works, override open-source licences, extinguish lawful exceptions, or prove that all contributors assigned their rights to STN.

## 2. STN-created assets — evidence required

| Asset class | Repository/source | Evidence required | Status |
|---|---|---|---|
| STN original software source and architecture | `drpsych26/STN-Assessment-Application-` | Author/contributor history; employment and contractor agreements; signed IP assignments; third-party code scan; exact release tag | Ownership chain not fully verified |
| STN website original copy and design | `drpsych26/STN-Website` | Authorship records; contributor assignments; asset provenance; third-party asset audit | Ownership chain not fully verified |
| STN name, logo and brand assets | Website and app repositories | Original source files; creator/assignment evidence; NZ Companies/IPONZ trademark search and any application/registration evidence | Trademark status not verified |
| Assessment workflows, original question wording and documentation | App repository and supplied source packs | Item-level provenance; author identity; source comparison; contributor assignments; clinical review | Mixed provenance; item-level rights review required |
| Business plans, policies and governance documents | Governance repository and controlled records | Author/contractor terms; source attribution; confidential-document controls | Document-specific review required |

Do not publish private ownership contracts, legal advice, personal details or confidential certificates in a public repository.

## 3. Third-party clinical instruments and frameworks

For every instrument, capture the exact title, rights holder, edition/version, source URL, language, item count, scoring method, translations, adaptation history and the precise rights granted.

Permission must expressly cover the actual intended use, where applicable:
- reproduction of item wording and response options;
- electronic/digital implementation and display;
- scoring, interpretation and derived outputs;
- adaptation, modification, translation and accessibility changes;
- commercial use and use by multiple clinicians/organisations;
- distribution in a mobile/web application;
- storage of responses and display in clinical reports;
- sublicensing or access by customers and subcontractors;
- territory, duration, renewal, fees, attribution and termination.

| Instrument/content family | Required evidence | Release treatment |
|---|---|---|
| PHQ-9 / PHQ-2 | Confirm official source, copyright/permission terms, translations and intended digital/commercial use | Do not assume blanket permission; record source and terms |
| GAD-7 / GAD-2 | Confirm rights holder, exact wording/version, digital and commercial-use terms | Do not assume blanket permission |
| PCL-5 | Obtain and retain the applicable VA/National Center for PTSD terms and any required permission/conditions for exact implementation | Block until verified |
| AUDIT / AUDIT-C | Confirm WHO/other rights, translation, scoring and digital-use terms for selected version | Block until verified |
| DSM-5 / DSM-5-TR content | Do not reproduce proprietary text, criteria tables or derivative content without a documented licence | Use only properly licensed/independently authored material |
| Te Whare Tapa Whā and other cultural frameworks | Record source, attribution, consultation, adaptation permissions and appropriate Māori engagement | Do not imply endorsement or ownership by STN |
| Any other questionnaire, scale, clinical framework or screening tool | Complete the same item-level rights assessment | Block from live distribution until evidence is approved |

Presence in a prototype, public availability, a research citation or non-commercial use in another setting is not proof of permission for a commercial digital clinical product.

## 4. Software, dependencies, fonts and media

For every application and website release:
1. Generate a Software Bill of Materials (SBOM) for direct and transitive dependencies.
2. Record package name, exact version, source, licence identifier, copyright notice and licence text.
3. Review copyleft, attribution, notice, patent, source-disclosure and redistribution conditions.
4. Retain required `LICENSE`, `NOTICE`, attribution and third-party copyright files in distributed artifacts.
5. Verify fonts, icons, illustrations, photographs, stock media and embedded libraries separately.
6. Block unknown, incompatible, unlicensed or high-risk dependencies pending legal review.
7. Re-run the audit on dependency upgrades and every release candidate.

Open-source software is not automatically public domain or free of conditions. No STN notice may purport to override the relevant upstream licence.

## 5. Copyright and permitted use notice

The website may state that original STN-owned content and software are protected by applicable intellectual-property law and that no licence is granted for unauthorised commercial reuse. The notice must preserve:
- third-party copyright and licence terms;
- open-source licence rights and obligations;
- permissions granted in writing by STN;
- uses permitted by applicable law, including non-excludable statutory exceptions.

Do not state that STN owns every questionnaire, all clinical content, all underlying ideas, or every asset displayed in a build unless the evidence proves that exact claim.

## 6. Required controlled evidence

Maintain a restricted evidence record for:
- contributor agreements and signed assignments;
- contractor and employee IP clauses;
- third-party instrument licences and correspondence;
- dependency SBOMs and notices;
- font/media licences;
- trademark searches and registrations;
- software release hashes and source tags;
- legal review and approval dates.

Each entry must record custodian, source, date obtained, scope, permitted use, expiry/review date, evidence location and reviewer. Do not upload confidential licences or legal advice to a public repository.

## 7. Release gate

No assessment instrument or third-party component may be enabled for live clinical use until its exact rights and version are verified, the relevant notices are included, and the named clinical/product owner accepts the implementation. Unknown rights are a release blocker, not an implied permission.
