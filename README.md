# My Health Record

Patient-facing SMART on FHIR R4 educational prototype | HL7 Break the Code

**Purpose:** Help patients access, understand, supplement and share health information, particularly when care is fragmented or access is limited in rural and medically underserved communities. Synthetic data only; not for clinical use.

## Launch instructions — start here

1. Open [My Health Record — patient standalone launch](https://gharv22.github.io/FHIR-APP/launch.html) in a modern browser with JavaScript enabled.
2. The page starts SMART authorization against the SMART Health IT R4 simulator. The launch mode is patient standalone (option 3). No separate EHR launch is required.
3. Select a synthetic patient in the sandbox (Abdul was used during development). Complete the sandbox sign-in and authorization screens as presented. Do not enter real patient information.
4. The browser returns to [index.html](https://gharv22.github.io/FHIR-APP/index.html). Successful launch displays the selected patient's identity, allergy banner and navigation. Open Medical history, Medications, Results & trends, Care team or Health summary.
5. For the visit preview, open Health summary, choose an appointment type and adjust the selected categories. To try QR sharing, open the demo sharing preview, review the fictional data, check the consent box and create a demo health link. Open the generated link or scan the QR with a phone.

The launcher supplies the public settings automatically; no secret or manual configuration is needed for this path. Public client ID: `my_web_app`; return URL: `https://gharv22.github.io/FHIR-APP/index.html`. The configured issuer and full scope list are in Requirement 3 and [launch.html](launch.html).

If authorization fails, sign out if available and restart at the launch URL in a fresh browser session. If a sandbox outage occurs, record server, time and error without capturing tokens or credentials. GitHub Pages deployment may lag after a merge.

[Source repository](https://github.com/gharv22/FHIR-APP) · [Hosting health check](https://gharv22.github.io/FHIR-APP/health.html)

**Testing status:** Earlier iterations were tested with synthetic sandbox data, and a fictional QR summary was successfully opened on a phone. End-to-end launch and regression testing of this final revision remain pending; these instructions must be tested before submission.

## Requirement 1: Working app and clear purpose

Patients often have to navigate separate records and repeatedly recall medications, conditions and other health information. My Health Record organizes available data into a patient-friendly view, supports temporary additions and corrections, and helps prepare for appointments. Its purpose is broader than rural care, but rural and underserved access barriers motivate the design.

The starter application displayed basic demographics. Additions include allergy visibility and review, active versus historical prescriptions, medication name lookup and reconciliation notes, clinical history grouping, vital and lab trends, immunization history, care contacts and preferred pharmacy, customizable visit preview, local FHIR document export and fictional SMART Health Link/QR sharing.

The application is static HTML, CSS and JavaScript hosted on GitHub Pages. Clinical workflow and usability decisions were directed by the student, with AI-assisted programming. The student is responsible for understanding, testing and explaining the implementation.

## Requirement 2: FHIR data retrieval and use

The application connects to the SMART Health IT R4 simulated FHIR server using the authorized fhir-client SDK client. In [index.html](index.html), `loadRecord(client)` calls `client.patient.read()` to retrieve the patient in the authorized context. It then starts independent resource requests. Patient-specific searches use `client.patient.id` rather than a manually selected arbitrary ID.

Typical search pattern:

```js
const records = await client.request(
  type + "?" + new URLSearchParams({patient: client.patient.id}),
  {flat: true, pageLimit: 0}
);
```

This is the pattern used in `loadExtra`; the SDK flattens Bundle entries and follows pagination with this configuration. Each section handles errors independently.

| FHIR R4 resource | Request and use |
| --- | --- |
| Patient | `client.patient.read()`: identity, demographics and generalPractitioner references |
| AllergyIntolerance | `AllergyIntolerance?patient=...`: allergens, reactions, status and verification |
| MedicationRequest | `MedicationRequest?patient=...`: prescription name, dose, timing, status and order intent |
| Observation | `Observation?patient=...`: selected vital signs, laboratory measurements and trends, identified using LOINC |
| Condition | `Condition?patient=...`: grouped medical conditions and other recorded concerns |
| Immunization | `Immunization?patient=...`: recorded vaccinations grouped by type |
| Encounter | `Encounter?patient=...`: recorded inpatient encounters |
| Procedure | `Procedure?patient=...`: procedures and surgeries, grouped for readability |
| CareTeam | `CareTeam?patient=...`: recorded participants and roles |
| Practitioner, PractitionerRole, Organization, Location | Explicit relative resource references, e.g. `Practitioner/{id}`, resolved on the same server when encountered; no broad directory searches |

Patient context relates these resources to the same authorized patient. CareTeam participants and Patient.generalPractitioner reference providers or organizations. MedicationRequest is a prescription order, not confirmation of actual medication use. Encounter links are used only when explicitly present. Observation components can describe blood pressure within a panel; independent readings must not be paired simply because they share a date.

Relevant code: `loadRecord`, `loadAllergies`, `loadMedications`, `loadObservations`, `loadExtra`, `loadPastHistory`, `loadCareTeam`, `renderGroupedRecords`, `renderSummary`.

## Requirement 3: SMART workflow and settings

The app uses [fhir-client 3.0.1](https://github.com/smart-on-fhir/client-js), loaded from jsDelivr in both HTML pages. There is no custom backend.

| Mandatory component | Actual configuration and explanation |
| --- | --- |
| Launch type | Patient standalone. The browser opens launch.html directly; sandbox option 3 requests patient standalone login/context. The authorization response supplies the authorized patient context. |
| FHIR server base URL (iss) | launch.html constructs sandboxIss from `https://launch.smarthealthit.org/v/r4/sim/` + URL-safe Base64 encoding of the launchOptions JSON + `/fhir`. This identifies the FHIR server, not the authorization endpoint. The SDK discovers the server's SMART authorization configuration (including authorization and token endpoints). |
| Client ID | `my_web_app` identifies the public sandbox application. It is not a password, client secret or access token. No confidential client secret is embedded in this browser application. |
| Scopes | The scope string requests patient context, identity and read-only access as listed below. Requested permissions may differ from the scopes actually granted by the server. |
| Redirect URI | `index.html`, resolved by the SDK to `https://gharv22.github.io/FHIR-APP/index.html`. It must match the authorized redirect configuration. |
| Start authorization | `FHIR.oauth2.authorize({...})` in launch.html discovers the settings and redirects the browser to authorize access. |
| Complete authorization | `FHIR.oauth2.ready()` in index.html handles the return, exchanges the authorization code for an access token when needed or restores the authorized session, and passes the resulting client to `loadRecord`. |

### Requested scopes

| Scope | Why requested |
| --- | --- |
| launch/patient | Request patient context for standalone launch |
| openid | Request OpenID Connect identity |
| fhirUser | Request the FHIR identity of the authenticated user |
| patient/Patient.read | Patient identity and primary care references |
| patient/Observation.read | Vital signs, lab results and trends |
| patient/AllergyIntolerance.read | Allergies and reactions |
| patient/MedicationRequest.read | Prescription records |
| patient/Condition.read | Medical conditions |
| patient/Immunization.read | Vaccination history |
| patient/Encounter.read | Inpatient encounters |
| patient/Procedure.read | Surgeries and procedures |
| patient/CareTeam.read | Care team participants |
| user/Practitioner.read | Resolve explicitly referenced practitioners |
| user/PractitionerRole.read | Resolve explicitly referenced roles |
| user/Organization.read | Resolve explicitly referenced organizations |
| user/Location.read | Permit resolution of explicitly referenced locations when supported |

User-level directory scopes are broader than patient-compartment scopes; the implementation limits requests to explicit relative references. Scope grants and resource support are controlled by the sandbox. No clinical write scope is requested.

### Authorization sequence

```mermaid
sequenceDiagram
    actor Patient
    participant Launch as launch.html
    participant FHIR as FHIR sandbox
    participant Auth as Authorization server
    participant App as index.html
    Patient->>Launch: Open standalone launch URL
    Launch->>FHIR: SDK discovers SMART configuration at iss
    FHIR-->>Launch: Authorization and token endpoints
    Launch->>Auth: authorize(client ID, scopes, redirect URI)
    Patient->>Auth: Select synthetic patient and authorize
    Auth-->>App: Browser redirect with authorization code
    App->>Auth: ready() exchanges code for access token
    Auth-->>App: Access token and patient context
    App->>FHIR: SDK sends authorized patient read and searches
    FHIR-->>App: FHIR R4 resources
    App-->>Patient: Organized record and visit preview
```

The authorization code is an intermediate credential, not the access token. The SDK handles protocol mechanics and supplies the bearer token for authorized requests; application code uses the authorized client rather than manually constructing token-bearing URLs.

## Requirement 4: Accurate and understandable information

- Allergies remain prominent. Missing records do not establish no known allergies. Patient-reported allergy updates are separately labeled, and a report of no known allergies does not erase existing warnings.
- Active prescription orders are separated from historical prescriptions. Incomplete dose units are not guessed; the app retains source details and reminds patients to confirm medications.
- Medication terminology lookups use an explicit recorded RxNorm code, only on request. Related brands do not prove what was dispensed. A general MedlinePlus directory link is available.
- Conditions are grouped with source categories, recorded status and a small explicit label allowlist. This is not a validated clinical classification or significance algorithm. Original records and verification details remain available.
- Latest supported finalized, dated measurements with recorded units are grouped by date and separated into vital signs and labs. Conflicting latest values are flagged; separate BP components are not combined in the visit preview. Trends use dated comparable measurements; they are not treatment advice.
- Missing and unavailable information are distinguished. Procedure grouping hides recognized routine documentation from the clinical view without deleting it from the local export.
- Appointment presets (primary care, specialty, pharmacy and custom) select optional preview categories; identity and allergies remain visible. They are convenience defaults, not clinical recommendations.
- Temporary patient-entered additions and corrections, care contacts, pharmacy preferences and questions are separate from retrieved FHIR resources. They do not clinically verify or overwrite records. The preview is not a complete medical history and does not change the full FHIR export.

## Requirement 5: Responsible development

**Synthetic data:** The app is an educational prototype intended only for fictional sandbox patients. The public QR demonstration uses a separate fixed fictional dataset.

**Secret protection:** The source code contains a public client ID, not a confidential secret. The SDK handles authorization and session state in the browser; sign-out clears sessionStorage. Access tokens, authorization codes, credentials and demo management tokens must not be copied into repository files, screenshots, URLs shared with reviewers or recordings. The demo encryption key is generated at runtime, not embedded in source. A generated SMART Health Link contains access information and must be treated as sensitive even when its contents are fictional. Do not record or expose real credentials. A complete security audit has not been performed.

**Limitations:** The application does not write to the EHR, persist patient-entered data, reconcile duplicates across sources, or provide clinically validated decision support. Provider details and granted scopes may be incomplete or unavailable. Supported measurement types are limited. The local document is IPS-inspired, not formally validated. Preview selections and patient-entered notes are not included in exports. External services and sandbox availability affect operation. Production security, consent, access controls, retention, audit, sharing expiry/revocation and compliance need further design and validation before real-world use. See [ROADMAP.md](ROADMAP.md).

## Requirement 6: Kill the Clipboard feature

This requirement applies because the app is patient-facing and includes a portable summary and SMART Health Link/QR demonstration.

**Prepare for my visit:** Patients can review available data in a selected summary and add temporary notes rather than relying entirely on memory. The full local FHIR JSON download is generated from retrieved authorized resources; it is separate from the selected preview and may contain unselected or sensitive history. It is not uploaded by this feature.

**Fictional sharing demonstration:**

1. `fictionalShareData()` supplies a separate Demo Patient with hypertension, an active amlodipine 5 mg order and blood pressure 130/80 mmHg. Allergy and immunization information are unavailable.
2. `ipsBundle()` assembles a FHIR R4 document Bundle with Composition, Patient, Device author and section references. `checkSummaryBundle()` checks basic structure and links; this is not formal IPS validation.
3. `encryptDemoBundle()` encrypts the document in the browser using Web Crypto AES-GCM and a generated key, with a local decrypt check.
4. `createDemoHealthLink()` creates a link on the public teaching service at api.vaxx.link, uploads the encrypted document using the returned management token, and constructs a SMART Health Link and QR.
5. The recipient opens the link or scans the QR in a compatible viewer (viewer.tcpdev.org). Earlier sandbox testing successfully opened the fictional summary on a phone.

The intended benefit is reducing repeated intake paperwork and transcription of information already available electronically. The current demonstration does **not** upload the signed-in patient's record, customized preview or patient-entered notes. The recipient sees the fixed fictional summary. Anyone with the generated link may access it; expiration and revocation are not verified, and clearing the screen does not revoke a link. Never use the public demo service for real patient data. Secure selective sharing and reconciliation are future work.

## Acknowledgments and references

Based on the HL7 Break the Code starter application and SMART Health IT sandbox. AI-assisted development, with student-led clinical design and testing.

- [SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
- [FHIR R4](https://hl7.org/fhir/R4/)
- [SMART Health Links](https://hl7.org/fhir/uv/smart-health-cards-and-links/)
- [SMART Health IT](https://smarthealthit.org/)
- [Future development roadmap](ROADMAP.md)
