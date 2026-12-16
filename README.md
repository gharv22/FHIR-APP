# My Health Record

A patient-facing SMART on FHIR R4 educational prototype for patients, particularly people experiencing fragmented care and barriers to access in rural and medically underserved communities. It organizes authorized synthetic health records into a readable dashboard, medical history, medication list, trends and portable health summary. Not for clinical use.

## Launch the application

1. Open the [patient standalone launcher](https://gharv22.github.io/FHIR-APP/launch.html).
2. In the SMART Health IT R4 sandbox, select a fictional patient and complete sign-in/authorization if prompted.
3. The browser returns to `index.html`. Review the patient identity and browse the dashboard.
4. Select Care team to review recorded contacts or try the fictional preferred pharmacy field. Use Sign out and sign in again after scope changes.

[App home](https://gharv22.github.io/FHIR-APP/) · [Hosting health check](https://gharv22.github.io/FHIR-APP/health.html) · [Source repository](https://github.com/gharv22/FHIR-APP)

These are the expected GitHub Pages project URLs. Independent launch testing of this revision is pending. Use synthetic data only. The app depends on the SMART Health IT sandbox and the fhir-client CDN; sharing also depends on the separate demo hosting service and viewer. If sign-in fails, retry in a fresh browser session. For an outage, record the server name, time and error (without tokens).

## Architecture and SMART settings

Static HTML, CSS and JavaScript on GitHub Pages, with fhir-client 3.0.1. No custom backend. `launch.html` initiates authorization; `index.html` completes authorization and presents the record.

| Setting | Implementation |
| --- | --- |
| Launch mode | Patient standalone; sandbox launch option 3. The sandbox supplies patient context. |
| Issuer | SMART Health IT R4 simulated FHIR base URL, constructed from URL-safe encoded launch options. The client discovers authorization endpoints using the server's SMART configuration. |
| Client ID | `my_web_app`, a public sandbox client identifier, not a secret or access token. |
| Redirect URI | `index.html`, resolved to the app's full return URL; must match the authorized client configuration. |
| `FHIR.oauth2.authorize()` | Runs in launch.html and starts browser authorization. |
| `FHIR.oauth2.ready()` | Runs in index.html; completes the authorization code exchange or restores the session, then passes the authorized client to loadRecord. |

Requested permissions are not guaranteed grants. Clinical data requests are read-only and patient-specific. Provider directory requests use user-level read scopes because the referenced resources are not patient-compartment clinical records; the implementation reads only explicit relative references, not broad searches. No client secret is embedded.

| Requested scope | Use |
| --- | --- |
| launch/patient | Obtain patient context |
| openid, fhirUser | Request identity information |
| patient/Patient.read | Demographics and recorded primary care references |
| patient/Observation.read | Selected vitals, lab results and trends |
| patient/AllergyIntolerance.read | Allergies and reactions |
| patient/MedicationRequest.read | Prescription records, not proof of current use |
| patient/Condition.read | Medical conditions |
| patient/Immunization.read | Immunization history |
| patient/Encounter.read | Documented inpatient encounters |
| patient/Procedure.read | Procedures, grouped for readability |
| patient/CareTeam.read | Recorded care teams |
| user/Practitioner.read | Explicitly referenced practitioner details |
| user/PractitionerRole.read | Explicitly referenced roles and specialties |
| user/Organization.read | Explicitly referenced organizations |
| user/Location.read | Explicitly referenced locations |

## Workflow

```mermaid
sequenceDiagram
    actor Patient
    participant App as Browser app
    participant FHIR as FHIR sandbox
    participant Auth as Authorization server
    Patient->>App: Open standalone launch
    App->>FHIR: Discover SMART settings at issuer
    FHIR-->>App: Authorization and token endpoints
    App->>Auth: authorize — client ID, scopes, redirect URI
    Patient->>Auth: Select synthetic patient and approve access
    Auth-->>App: Return authorization code to index.html
    App->>Auth: ready — exchange code for token
    Auth-->>App: Access token and patient context
    App->>FHIR: Authorized patient read and resource requests
    FHIR-->>App: FHIR resources
    App-->>Patient: Organized health record
```

## Implementation and contributions

The starter app displayed basic demographics. This project expands it with clinical history, allergies, prescription records, results/trends, navigation, source details, procedure grouping, local FHIR summary export, fictional SMART Health Link sharing, and an initial care team/pharmacy view. Clinical requirements, design decisions and sandbox testing were directed by the student with AI-assisted programming.

Care team: `Patient.generalPractitioner` supplies primary care references; a patient-specific CareTeam search supplies recorded participants. The app attempts to resolve explicit same-server relative references only, shows roles as recorded, and marks unavailable details rather than guessing. It does not infer a preferred pharmacy from a prescription. The fictional pharmacy form is a page-memory prototype: no persistence, FHIR write, transmission or export. Care team and pharmacy are not yet included in the summary export.

Clinical safeguards: missing allergy records do not mean no known allergies; prescriptions do not establish current medication use; missing or failed requests are distinguished; routine medication documentation is hidden from the procedure view but preserved in the local export. Trends are visualizations, not clinical recommendations.

Medication readability: common strength units and dosage-form capitalization are normalized without changing drug-name spelling or intentional Tall Man lettering. Simple recorded frequencies use plain language. Incomplete structured doses are preserved in expandable record details; the main view prompts dose confirmation rather than guessing a unit or displaying an incomplete administration instruction. Source dosage text remains unchanged. General drug education links were removed after user testing found them insufficiently targeted. Medication name lookup uses an unambiguous recorded RxNorm code and an explicit user-triggered RxNav request to display generic and related branded products. A single general MedlinePlus drug directory link replaces unsuccessful per-medication links. Temporary patient-reported concerns and missing medications (including OTC and supplements) appear in the review list and health summary preview, clearly labeled unverified; neither is persisted, transmitted, or included in FHIR export or fictional QR sharing. The section-level verification reminder remains. Browser testing of this revision pending.

Condition display: current and past conditions, clinical findings, care reminders, social/personal history, uncertain records and other health concerns are grouped in expandable sections. The initial classification uses a source category and a small explicit label allowlist for observed synthetic examples, plus recorded status and finding labels. It is not a validated terminology classification or significance algorithm. Identical coded concepts with matching clinical and verification status are grouped for display only; each original record remains accessible and exports are unchanged. Sensitive history is collapsed by default, not removed from full export. Broader code-based classification and selective sharing remain future work.

## Prepare for my visit

The on-screen summary is a selected review view, separate from the comprehensive history. Primary care, specialty care, pharmacy and custom templates select optional categories, while patient identity and allergy information remain visible. The templates are convenience defaults rather than validated clinical recommendations. Active prescription orders and temporary medication concerns are prioritized; medical conditions retain expandable source-based grouping; latest dated finalized supported measurements with units are separated into vitals and laboratory results, grouped by recorded calendar date, and latest vaccine records are displayed concisely. Conflicting latest numeric results are flagged rather than chosen arbitrarily, and separate blood pressure measurements are not combined. Hospitalizations and grouped procedures remain expandable. No clinical significance inference or record deletion occurs. The full local FHIR export is unchanged and includes sensitive or unselected records; the QR example remains a separate fixed fictional document. Selections and patient-entered notes are not included in either export. Browser and usability testing pending.

## Health summary and sharing

The local JSON download assembles an IPS-inspired FHIR R4 document from the authorized sandbox record. Formal IPS conformance is not established. The separate QR demonstration uses fixed fictional data, not the signed-in patient's record: assemble a document, encrypt it in the browser, upload encrypted content to the public teaching service, generate a SMART Health Link and QR, and open it in a compatible viewer. Never use the public demo service for real data. Expiry/revocation and production security are not validated.

## Limitations and future work

Care team resource support and newly requested provider scopes must be tested in the sandbox. References may be incomplete, permissions denied or resources unavailable. The application is read-only; patient-entered preferences are simulated. Appointments, patient-contributed documents, medication reconciliation, community resource navigation and production security are future work. See [ROADMAP.md](ROADMAP.md).

## Acknowledgments and references

Based on the HL7 Break the Code starter application and SMART Health IT sandbox. AI-assisted development; the student is responsible for reviewing, testing and explaining implementation. [SMART App Launch](https://hl7.org/fhir/smart-app-launch/) · [FHIR R4](https://hl7.org/fhir/R4/) · [GitHub Pages](https://docs.github.com/en/pages).

### Patient allergy review

Patients can record whether the displayed allergies look correct, report no known allergies, indicate changes or uncertainty, and add a substance and reaction. These page-memory notes appear separately in the allergy banner, history and visit preview, never override existing alerts or clinical verification, and are not exported or transmitted. Missing source records are not evidence of no allergies. Synthetic data only; browser testing pending.

### Patient-friendly review and temporary contributions

The interface uses concise language and a shared prototype notice while retaining medication safety, allergy discrepancy, export and public demo sharing warnings. Patients can add, edit or remove temporary notes in medical conditions, immunizations, hospitalizations, procedures, vitals, labs, care contacts and visit questions. These are separate free-text patient-reported entries, not structured FHIR updates; they remain in page memory and appear in relevant selected summary sections. Care team and pharmacy are optional visit preview categories. The full FHIR export and fixed fictional QR payload remain unchanged. No data reconciliation or persistent storage is implemented. Browser testing pending.
