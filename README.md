# Autism-Informed Patient Results Dashboard

A patient-facing SMART on FHIR application that retrieves Patient and selected Observation resources from a FHIR R4 server and presents the information through a clear, organized, and sharable dashboard. The app focuses on recent health measurements and lab results (retrieved through SMART on FHIR authorization) and includes an experimental SMART Health Link feature for sharing a limited FHIR health summary through QR Code.

- **App:** https://minecartAkshat.github.io/Smart-App/launch.html

- **Repository:** https://github.com/minecartAkshat/Smart-App

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Receives the authorization redirect, retrieves FHIR resources, displays the results dashboard, and provides the sharing interface. |
| `launch.html` | Starts the SMART on FHIR standalone authorization flow. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Provides a basic static hosting check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Project documentation and setup instructions. |

## Publish and verify your own copy

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Launch Instructions

| Feature | Description |
| --- | --- |
| First URL to open | `https://minecartAkshat.github.io/Smart-App/launch.html` |
| Sandbox | SMART Health IT R4 Sandbox (`https://launch.smarthealthit.org/`). No launch setup needed, as `launch.html` contains sandbox settings.|
| Launch Mode | Patient Standalone Launch (sandbox launch type 3, encoded in `launchOptions`). |
| Manual Configuration Required | None. All configuration is public and available in `launch.html` (See Requirement 3).|

Steps:

1. Open the [link](https://minecartAkshat.github.io/Smart-App/launch.html). `launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/).
2. Connect to sandbox (app automatically constructs FHIR endpoint using encoded launchOptions configuration and redirects browser to sandbox).
3. On **Patient Login**, select a test patient and select *Login*. The sandbox will accept any password for demo purposes.
4. On **Authorize App Launch**, review requested permissions and select *Approve*. Requested permissions allow app to obtain patient context and read Patient and Observation resources.
5. The browser redirects to `index.html`, which displays the patient dashboard titled "My Health Record". App restores authorized session and retrieves patient information.
6. Review dashboard to confirm patient information and available recent result.
   * **Success:** the page displays Patient Information (including name, age, gender, and date of birth), most recent results cards (blood pressure, height, and HDL/LDL cholesterol), About Your Results (explanation of information coming from patient record and unavailable information indicated as "Not Recorded"), and link for sharing health information.
7. (*Optional*) At the bottom of the record, select *Create QR Code* to generate QR code for encrypted summary of patient and sharable link (scan via phone).

## Requirement 1: Working App and Clear Purpose

**Intended Users:** Patients (especially those with an autism diagnosis or evaluation) who want a clearer view of selected health measurements and laboratory results. Caregivers (with appropriate patient-authorized access) who help patients understand and organize their health information.

**Problem:** Patients often have to access their health information through multiple portals and EHR systems. When information is scattered across organizations, finding specific results and sharing records can be difficult.

**Changes from starter app:** This application is a results-first dashboard instead of a full patient portal, helping to focus on specific measurements and results in one organized dashboard. This autism-informed dashboard will emphasize predictable layouts, clear labels, plain language, and visible explanations for unavailable information; this dashboard will provide an interface that offers clarity and predictability while leaving room for different information and accessibility preferences.

## Requirement 2: FHIR Data Retrieval and Use

**Sandbox:** `https://launch.smarthealthit.org/v/r4/sim/___/fhir` (FHIR R4, synthetic data).

| Resource | Requests | Purpose |
| --- | --- | --- |
| Patient | `Patient/{patientId}` | Retrieves patient identity and available demographics. |
| Observation | `Observation?patient={patientId}&code={codes}&_count=100` | Retrieves selected measurements and laboratory results. |

**How These Resources Relate:** the app uses returned resources as follows:
* Retrieves Patient resource to establish identity displayed on dashboard.
* Searches for supported Observation codes for patient.
* Follows FHIR Bundle's `next` links to retrieve additional pages for paginated results.
* Identifies matching observations by LOINC codes.
* Selects latest matching observation using available effective or issued date information.
* Extracts `valueQuantity` values and available units for display.
* Formats available observation dates for result cards.

## Requirement 3: SMART Workflow and Settings

Library: `fhirclient.js 3.0.1` loaded from jsdelivr.

| Component | In This App |
| --- | --- |
| Launch Type | Standalone patient launch (Type 3, encoded in `launchOptions` list). Started by user opening `launch.html`. `launch/patient` requests patient context for a standalone launch through authorized SMART session. |
| FHIR server base URL | `sandboxIss`, built as `https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir`. authorize() reads `{iss}/.well-known/smart-configuration` to find authorization and token endpoints. |
| Client ID | `my_web_app` : identifies application to authorization server. App is a public client with no client secret, so authorization code flow is protected by PKCE. |
| Scope | `openid fhirUser` returns ID token naming signed-in user. `patient/Patient.read` and `patient/Observation.read` allow reading these resources for the user (patient). All resources are read-only. |
| Redirect URI | `index.html`, redirected by authorization server with authorization code. It must match app's registered redirect so codes are only delivered on this app. |
| Starting Authorization | launch.html calls `FHIR.oauth2.authorize({ clientId , scope , redirectUri , iss })`. Library performs discovery, creates PKCE `code_verifier` and `code_challenge` and `state` value, saves these values in `sessionStorage`, and redirects browser to authorization endpoint. |
| Completing Authorization | `index.html` calls `FHIR.oauth2.ready()`. It checks `state`, sends authorization code and `code_verifier` to token endpoint, receives access token, and returns a client. Every `client.request()` then sends `Authorization: Bearer {access token}` to FHIR server. |

## Requirement 4: Accurate and Understandable Information

* Available patient information is displayed (at the top of the page) so the patient can understand whose information is being displayed. Only fields returned by the Patient resource are displayed; absent fields should not return invented values.
* App marks an important difference between available information, missing information, and technical errors.
* Result cards display consistent results (height, blood pressure, and HDL/LDL cholesterol) with consistent format (recorded value, available unit, and recorded date).
* "About Your Results" explains how missing values are displayed as "Not Recorded".
* **Limitations:** app does not interpret missing value as normal result; app does not apply clinical reference ranges or label results as normal or abnormal.

## Requirement 5: Responsible Development

- **Synthetic Data:** app only connects with the SMART Health IT sandbox, whose patients are synthetic for testing and development purposes. No real patient data is involved with this application or unverified public services.

- **Secret Protection:** repository contains no passwords, tokens, or client secrets. The app is a public browser-based client with no secrets. Access token only exists in the browser tab's sessionStorage, which is never written to repository or exported files and is cleared upon signing out. HTTPS used for deployed authorization and data exchange.

- **Limitations:** currently only retrieves Patient and certain Observation resources; does not currently provide proxy or caregiver authorization; does not provide clinical decision support, diagnosis, or treatment recommendations; accessibility goals will require further implementation and usability evaluation.

## Requirement 6: Patient-Facing "Kill the Clipboard" Feature

Application includes patient-facing digital sharing feature (through its experimental SMART Health Link and QR code).

1. App retrieves authorized Patient and Observation resources.
2. App creates limited FHIR document Bundle in browser.
3. Bundle contains Composition, Patient resource, and available supported Observation resources.
4. App generates random encryption key.
5. App encrypts document using JSON Web Encryption.
6. App uploads encrypted content to external SMART Health Link hosting service.
7. App create SMART Health Link payload and displays QR code and sharable viewer link.

Current implementation references `api.vaxx.link` (creates sharing location and hosts encrypted content) and `viewer.tcpdev.org` (provides viewer workflow used by generated QR code and link), both external dependencies.
Generated document is a limited patient health summary.

## Future Development

1. Validate SMART authorization and FHIR retrieval against additional compatible R4 servers.
2. Test SMART Health Link interoperability with independent receiving applications.
3. Add plain-language explanations for supported measurements and lab results.
4. Explore adjustable text size, contrast, reduced motion, and configurable explanation detail.
5. Add historical result view and filtering by category and date.
6. Gather usability feedback from autistic adults, caregivers, and healthcare professionals.

## References

[SMART App Launch](https://hl7.org/fhir/smart-app-launch/)
[HL7 FHIR R4](https://hl7.org/fhir/R4/)
[SMART Health IT Sandbox](https://launch.smarthealthit.org/)
