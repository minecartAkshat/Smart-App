# Autism-Informed Patient Results Dashboard

A patient-facing SMART on FHIR application that retrieves Patient and selected Observation resources and presents recent health measurements through an accessible, autism-informed dashboard. It includes an experimental SMART Health Link sharing feature for sharing a limited FHIR health summary.

-**App:** https://minecartAkshat.github.io/Smart-App/launch.html

-**Repository:** https://minecartAkshat.github.io/Smart-App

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
| First URL to open | https://minecartAkshat.github.io/Smart-App/launch.html |
| Sandbox | SMART Health IT R4 Sandbox (https://launch.smarthealthit.org/). No launch setup needed, as launch.html contains sandbox settings.|
| Launch Mode | Patient Standalone Launch (sandbox launch type 3) |
| Settings to Enter | None. All configuration is public and available in launch.html (See Requirement 3).|

Steps:

1. Open the link above (launch.html). `launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/).
2. On **Patient Login**, choose any patient and select *Login*. The sandbox will accept any password for demo purposes.
3. On **Authorize App Launch**, review requested permissions and select *Approve*.
4. The browser redirects to index.html, which displays the patient dashboard titled "My Health Record". **Success:** the page displays Patient Information (including name, age, gender, and date of birth), most recent results (blood pressure, height, and HDL/LDL cholesterol), and link for sharing health information.
6. At the bottom of the record, select Create QR Code to generate QR code for summary of patient (scan via phone).

## Requirement 1: Working App and Clear Purpose

**Intended Users:** Patients (especially those with an autism diagnosis or evaluation) who want a clearer view of selected health measurements and laboratory results and caregivers (with appropriate patient-authorized access) who help patients understand and organize their health information.

**Problem:** Patients often have to access their health information through multiple portals and EHR systems. When information is scattered across organizations, finding specific results and sharing records can be difficult.

**Changes from starter app:** This application is a results-first dashboard instead of a full patient portal, helping to focus on specific measurements and results in one organized dashboard. This autism-informed dashboard will emphasize predictable layouts, clear labels, plain language, and visible explanations for unavailable information; this dashboard will provide an interface that offers clarity and predictability while leaving room for different information and accessibility preferences.

## Requirement 2: FHIR Data Retrieval and Use

**Sandbox:** https://launch.smarthealthit.org/v/r4/sim/___/fhir (FHIR R4, synthetic data).

| Resource | Purpose |
| --- | --- |
| Patient | Retrieves patient identity and available demographics. |
| Observation | Retrieves selected measurements and laboratory results. |


## Requirement 3: SMART Workflow and Settings

Library: fhirclient.js 3.0.1, qrcodejs 1.0.0 loaded from jsdelivr.

| Component | In This App |
| --- | --- |
| Launch Type | Standalone patient launch (Type 3, encoded in launchOptions list). Started by user opening launch.html. launch/patient requests patient context for a standalone launch through authorized SMART session. |
| FHIR server base URL | sandboxIss, built as https://launch.smarthealthit.org/v/r4/sim/{encoded launchOptions}/fhir. authorize() reads {iss}/.well-known/smart-configuration to find authorization and token endpoints. |
| Client ID | my_web_app : identifies application to authorization server. App is a public client with no client secret, so authorization code flow is protected by PKCE. |
| Scope | openid fhirUser returns ID token naming signed-in user. patient/Patient.read and patient/Observation.read allow reading these resources for the user (patient). All resources are read-only. |
| Redirect URI | index.html, redirected by authorization server with authorization code. It must match app's registered redirect so codes are only delivered on this app. |
| Starting Authorization | launch.html calls FHIR.oauth2.authorize({ clientId , scope , redirectUri , iss }). Library performs discovery, creates PKCE code_verifier and code_challenge and state value, saves these values in sessionStorage, and redirects browser to authorization endpoint. |
| Completing Authorization | index.html calls FHIR.oauth2.ready(). It checks state, sends authorization code and code_verifier to token endpoint, receives access token, and returns a client. Every client.request() then sends Authorization: Bearer {access token} to FHIR server. |

## Requirement 4: Accurate and Understandable Information

* Available patient information is displayed (at the top of the page) so the patient can understand that their information is being displayed. Only fields returned by the Patient resource are displayed; absent fields should not return invented values.
* App marks an important difference between available information, missing information, and technical errors.
* App emphasizes predictability (consistent layout), clarity (clear labels).

## Requirement 5: Responsible Development

-**Synthetic Data:** app only connects with the SMART Health IT sandbox, whose patients are synthetic. No real patient data is involved with this application.

-**Secret Protection:** repository contains no passwords, tokens, or client secrets. The app is a public client with no secrets. Access token only exists in the browser tab's sessionStorage, which is never written to repository or exported files and is cleared upon signing out.

-**Limitations:** currently only retrieves Patient and certain Observation resources; does not currently provide proxy or caregiver authorization; does not provide clinical decision support, diagnosis, or treatment recommendations; accessibility goals will require further implementation and usability evaluation.

## Requirement 6: Patient-Facing "Kill the Clipboard" Feature

Patient-facing software to share and organize patient health results, which includes an experimental SMART Health Link and QR code for sharing health information. 

## References

