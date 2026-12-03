# My Health Record — development roadmap

Educational SMART on FHIR R4 prototype. Not for production clinical use.

## Design principles
- Reduce repetitive intake and patient burden.
- Improve care coordination, particularly in rural settings.
- Support accessible, patient-centered design and autonomy.
- Preserve clinical accuracy, privacy, provenance and original records.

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
- [ ] Clinical information prioritization: reviewed code-based rules, provider flags and patient-selected highlights; deferred
- [x] Hospitalizations and surgical/procedural history (Encounter, Procedure): sandbox records rendered successfully; broader testing pending
- [x] Expandable record source/verification details: visually tested in sandbox
- [x] Routine medication documentation grouped in PR #15; visually tested
- [ ] Simplify wording, group repeated procedures and hide routine documentation from clinical views while retaining original records
- [ ] Significant medical events and historical clinical risks (e.g., documented AKI, sepsis, C. difficile, prior bleeding): use reviewed clinical code sets and explicit record relationships; no diagnosis inference
- [ ] Care team, PCP, specialists, office contacts and preferred pharmacy; distinguish reported vs recorded preferences
- [ ] Upcoming appointments and visit preparation, printable summary and patient questions
- [ ] Patient record review: flag missing, incorrect or outdated information, preserve original record and label pending verification
- [ ] Patient-contributed outside records and document review (core rural health priority; see dedicated workstream below)
- [ ] Medication reconciliation including OTC and patient-reported medicines
- [ ] Preventive care and vaccine decision support: versioned, reviewed CDC/ACIP rules, uncertainty, eligibility, guideline maintenance
- [ ] Pediatric growth charts with validated age/sex reference data; adult height remains historical record
- [ ] Multi-organization connections with identity matching, deduplication, provenance and authorized access

## Core rural health workstream: patient-contributed outside records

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

## Release guardrails
No real patient data on public demo hosting. No clinical recommendations from trends alone. No extra FHIR scopes until needed and reviewed. Distinguish absent data from unavailable records. Test with synthetic patients before merging. Seek clinical and patient usability feedback before clinical deployment.
