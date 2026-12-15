# Autism-Informed SMART on FHIR Patient Results Dashboard

A patient-facing SMART on FHIR application that retrieves Patient and selected Observation resources and presents recent health measurements through an accessible, autism-informed dashboard. It includes an experimental SMART Health Link sharing feature for sharing a limited FHIR health summary.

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
3. After deployment, open `launch.html` and sign in as a patient. The app opens `index.html` and shows the summary sections. **Create health link** encrypts the summary, hosts it on the public [SHL demo API](https://api.vaxx.link), and shows a QR code you can scan right away.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://<owner>.github.io/<repo>/` |
| Health check | `https://<owner>.github.io/<repo>/health.html` |
| Patient sign-in | `https://<owner>.github.io/<repo>/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the summary resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## Requirement 1: Working App and Clear Purpose



## Requirement 2: FHIR Data Retrieval and Use



## Requirement 3: SMART Workflow and Settings



## Requirement 4: Accurate and Understandable Information



## Requirement 5: Responsible Development

-**Synthetic Data:** 

-**Secret Protection:** 

-**Limitations:** 

## Requirement 6: Patient-Facing "Kill the Clipboard" Feature

Patient-facing software

## References

