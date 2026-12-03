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
- [ ] Hospitalizations and surgical/procedural history (Encounter, Procedure): implementation proposed; sandbox permissions and data testing pending
- [ ] Consistent record cards and expandable source/verification details: implemented in PR #14; verify in sandbox
- [ ] Significant medical events and historical clinical risks (e.g., documented AKI, sepsis, C. difficile, prior bleeding): use reviewed clinical code sets and explicit record relationships; no diagnosis inference
- [ ] Care team, PCP, specialists, office contacts and preferred pharmacy; distinguish reported vs recorded preferences
- [ ] Upcoming appointments and visit preparation, printable summary and patient questions
- [ ] Patient record review: flag missing, incorrect or outdated information, preserve original record and label pending verification
- [ ] Medication reconciliation including OTC and patient-reported medicines
- [ ] Preventive care and vaccine decision support: versioned, reviewed CDC/ACIP rules, uncertainty, eligibility, guideline maintenance
- [ ] Pediatric growth charts with validated age/sex reference data; adult height remains historical record
- [ ] Multi-organization connections with identity matching, deduplication, provenance and authorized access

## Release guardrails
No real patient data on public demo hosting. No clinical recommendations from trends alone. No extra FHIR scopes until needed and reviewed. Distinguish absent data from unavailable records. Test with synthetic patients before merging. Seek clinical and patient usability feedback before clinical deployment.
