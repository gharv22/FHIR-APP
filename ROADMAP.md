# My Health Record — development roadmap

Educational SMART on FHIR R4 prototype. Not for production clinical use.

## Mission

Empower patients to access, understand, manage and share their health information while reducing barriers to care, particularly in rural and medically underserved communities. Rural health is a foundational focus, not a limit on who the application serves.

## Design principles
- Reduce repetitive intake and patient burden.
- Improve care coordination, particularly in rural settings.
- Support accessible, patient-centered design and autonomy.
- Preserve clinical accuracy, privacy, provenance and original records.
- Prioritize health equity, mobile-first and low-bandwidth access, plain language, accessible navigation and affordability.
- Explore validated multilingual support, authorized caregiver access and printable/offline options without compromising privacy.

## Current milestones
- [x] SMART patient authentication and read-only dashboard
- [x] Demographics, allergies, prescription records, conditions, immunizations and selected observations
- [x] Grouped histories and readable dates and units
- [x] IPS-inspired local FHIR document export (basic structural checks only)
- [x] Encrypted SMART Health Link / QR demonstration with fixed fictional data, successfully scanned in independent viewer
- [ ] Formal IPS validation
- [ ] Production-grade secure sharing, expiry, revocation and recipient authentication

## Next development steps
- [x] Clinical trends implemented; weight, HDL and blood pressure visually tested in sandbox (remaining scenarios pending)
- [x] Navigation, persistent identity/allergy banner and summary formatting; user confirmed navigation works
- [ ] Initial condition display organization implemented (source categories, explicit synthetic-example labels, status and exact coded grouping; testing pending). No validated clinical significance algorithm yet.
- [ ] Clinical information prioritization: reviewed code-based rules, provider flags and patient-selected highlights; deferred
- [x] Hospitalizations and surgical/procedural history (Encounter, Procedure): sandbox records rendered successfully; broader testing pending
- [x] Expandable record source/verification details: visually tested in sandbox
- [x] Routine medication documentation grouped in PR #15; visually tested
- [ ] Simplify wording, group repeated procedures and hide routine medication documentation from clinical views while retaining original records: implemented in PR #16; sandbox testing pending
- [ ] Significant medical events and historical clinical risks (e.g., documented AKI, sepsis, C. difficile, prior bleeding): use reviewed clinical code sets and explicit record relationships; no diagnosis inference
- [ ] Care team and preferred pharmacy: initial implementation (patient-linked general practitioner and CareTeam references, authorized provider reads, page-memory fictional pharmacy preference); sandbox testing pending. Further contact and role coverage, durable patient preferences and validated reconciliation remain planned.
- [ ] Upcoming appointments and visit preparation, printable summary and patient questions
- [ ] Patient-centered customizable visit summary: initial on-screen appointment presets, optional category selection, active prescriptions and latest measurements/immunizations implemented; browser testing pending. Individual record selection, clinically validated prioritization, printable summaries and selective FHIR/SHL sharing deferred.
- [ ] Patient record review: flag missing, incorrect or outdated information, preserve original record and label pending verification
- [ ] Patient-contributed outside records and document review (core health equity priority; see dedicated workstream below)
- [ ] Community resource navigation and access to care (core health equity priority; see dedicated workstream below)
- [ ] Medication display readability: tested initial formatting; simplify incomplete doses and remove non-targeted education links pending validation of revised display
- [ ] Medication-specific education links using validated terminology mapping; avoid generic landing pages and unsuccessful label searches
- [ ] Initial optional RxNorm lookup implemented; sandbox testing pending. RxNorm-based brand/generic mapping with exact product/strength/form checks, preserving source label and distinguishing possible brands from actual prescribed/dispensed product
- [ ] Patient-reported medication discrepancies: initial page-memory review prototype implemented; sandbox testing pending; temporary review prototype, no EHR writes; later clinical reconciliation including OTC and patient-reported medicines
- [ ] Preventive care and vaccine decision support: versioned, reviewed CDC/ACIP rules, uncertainty, eligibility, guideline maintenance
- [ ] Pediatric growth charts with validated age/sex reference data; adult height remains historical record
- [ ] Multi-organization connections with identity matching, deduplication, provenance and authorized access

## Core health equity workstream: patient-contributed outside records

Goal: help patients bridge gaps in interoperability when primary care, hospitals, specialists, laboratories and pharmacies do not exchange complete records. Do not require patients to manually retype entire discharge summaries or visit records.

### Planned sequence
- [ ] Synthetic-only document upload prototype: PDF, image or photo of discharge/after-visit summaries, external laboratory results, immunizations, surgical reports and medication lists.
- [ ] Preserve original documents and source/date metadata; investigate DocumentReference, Binary and Provenance.
- [ ] Local or appropriately protected OCR/text extraction with quality checks and uncertainty indicators; prototype using fictional documents only.
- [ ] Extract candidate diagnoses, encounters, procedures, medications, results and follow-up instructions, showing the supporting text/page and distinguishing explicit information from uncertain extraction.
- [ ] Patient review and correction of transcription; identify possible duplicates and discrepancies against connected records.
- [ ] Maintain a separate patient-contributed, pending-verification layer; never automatically change source EHR records or present extracted content as clinically confirmed.
- [ ] Clinician/pharmacist reconciliation workflow, including medication changes and potentially significant historical medical events.
- [ ] Validate accuracy, accessibility and low-bandwidth usability; evaluate incomplete and conflicting records.
- [ ] Before real patient documents: secure authentication, authorization, protected storage/processing, retention/deletion controls, audit logs, appropriate consent and regulatory/security review. Never use the public teaching host for real documents.

This is a core capability even without multi-facility connectivity, not a replacement for interoperable clinical records. Patient confirmation of transcription is not clinical verification.

## Core health equity workstream: community resources and access to care

Goal: help patients in rural, urban and suburban underserved communities find practical support, coordinate specialty care and address barriers to accessing healthcare. Resource navigation complements, not replaces, clinical care or emergency services.

- [ ] Patient-controlled ZIP code/county search, without requiring precise location or sharing clinical records with directory providers.
- [ ] Explore official/local directories and partnerships: HRSA health centers, 211, Medicare Care Compare, state/local health departments, Area Agencies on Aging and community organizations. Verify access terms, data accuracy and refresh cadence.
- [ ] Resource categories: primary and specialty care, pharmacies, free/sliding-scale clinics, medication and financial assistance, transportation, food, housing, behavioral health, screenings/vaccinations, aging and disability support.
- [ ] Where verifiable, show contact information, distance, accessibility, eligibility, insurance/affordability and transportation options; label unknown values and last verification date.
- [ ] Connect resource navigation to upcoming appointments and care-team information, with patient choice and no automatic referrals or unsupported clinical recommendations.
- [ ] Test with rural and other underserved populations, including older adults, people with disabilities, limited English proficiency, limited connectivity and uninsured/underinsured patients.
- [ ] Use plain language, accessible controls, low-bandwidth and printable options; investigate authorized caregiver access and validated translations.
- [ ] Maintain directory provenance, update and correction processes; verify resources before representing them as available. Avoid sharing sensitive patient data with third-party directories.

## Release guardrails
No real patient data on public demo hosting. No clinical recommendations from trends alone. No extra FHIR scopes until needed and reviewed. Distinguish absent data from unavailable records. Test with synthetic patients before merging. Seek clinical and patient usability feedback before clinical deployment.

## Post-course development: data integration and security

- [ ] Separate source clinical records, patient contributions and imported documents; preserve provenance, timestamps, original values and verification status.
- [ ] Define structured patient-entry schemas, terminology and unit mapping, chronology, duplicate detection and conflict review. Do not silently merge or overwrite records; validate reconciliation with patients and clinicians.
- [ ] Integrate multiple authorized sources with completeness, error, pagination and data-quality checks; test outside-record import and patient-confirmed extraction before real data.
- [ ] Design production privacy and security architecture: threat modeling, least privilege, secure authentication and token handling, encrypted storage/transmission, access controls, consent, audit trails, retention/deletion, secure upload processing and incident response.
- [ ] Validate selective sharing, expiration and revocation; assess applicable privacy/regulatory obligations and conduct independent security testing before use with real patient data.
