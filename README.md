# PRIME Intake - Know Before You Go

PRIME Intake is a patient-facing SMART on FHIR app deployed through GitHub Pages. The patient signs in against the SMART Health IT R4 sandbox. PRIME Intake helps patients verify their health information before seeing their healthcare provider. The app provides a centralized view of existing information and allows patients to identify necessary updates before or during registration. This helps expedite the registration process.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | App home and OAuth redirect target. Displays PRIME Intake and allows patients to review their existing health information and identify necessary updates. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting smoke check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Publishing instructions and how to sign in. |

## Publish and verify

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open `launch.html`. The SMART Health IT R4 sandbox displays a list of patients available for testing. Select a patient and approve access. The app opens `index.html` and displays the patient's existing health information for review and verification.

| Page | Default GitHub Pages URL |
| --- | --- |
| App, after sign-in | `https://nextchapter365.github.io/prime-intake/' |
| Health check  | 'https://nextchapter365.github.io/prime-intake/health.html`|
| Patient sign-in | `https://nextchapter365.github.io/prime-intake/launch.html` |

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the following FHIR resources (AllergyIntolerance, Condition, MedicationRequest, Immunization, Observation). The sandbox does not implement `Patient/$summary`, so `index.html` assembles the [International Patient Summary](https://hl7.org/fhir/uv/ips/) in the browser. **Create health link** encrypts that document and hosts it on the public [SHL demo API](https://api.vaxx.link), then builds a [SMART Health Link](https://hl7.org/fhir/uv/smart-health-cards-and-links/links-specification.html) you can scan in the [viewer](https://viewer.tcpdev.org/). [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)
