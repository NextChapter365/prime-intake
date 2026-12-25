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
3. After deployment, open the App home (welcome screen) URL below and click **Get Started**, which opens `launch.html`. The SMART Health IT R4 sandbox displays a list of patients available for testing. Select a patient and click **Login**. This will take you to the Authorize App Launch screen, where the patient can approve or deny access. Click **Approve** to continue. The app opens `index.html` and displays the patient's existing health information for review and verification. Review the information and follow the prompts to identify any necessary updates. When finished, click **Sign Out** at either the top or bottom of the page to end the session.

| Page | Default GitHub Pages URL |
| --- | --- |
| App home (welcome screen) | https://nextchapter365.github.io/prime-intake/|
| Health check  | https://nextchapter365.github.io/prime-intake/health.html|
| Patient sign-in | https://nextchapter365.github.io/prime-intake/launch.html|

These URLs assume a project site with the default domain. A repository named `<owner>.github.io` publishes at `https://<owner>.github.io/`, with the file paths directly under that root. [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Patient sign-in

`launch.html` starts a standalone launch at the [SMART Health IT R4 sandbox](https://launch.smarthealthit.org/). The scope includes `patient/Patient.read` plus the following FHIR resources (AllergyIntolerance, MedicationRequest, Observation). After the patient approves access, `index.html` retrieves and displays the patient's existing health information for review and verification.  The `FHIR.oauth2.ready()` function in `index.html` provides the FHIR client used to retrieve patient information. [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html)

## My Contribution

I modified the original SMART Patient App to focus on the patient registration process. I redesigned the user interface to allow patients to review their demographic information, medications, and allergies and identify necessary updates before seeing their healthcare provider. In addition, I added a section at the bottom of the screen that allows patients to review their proposed changes and confirm the information before completing the intake process. Finally, I added a sign-out button at the bottom of the application so patients can end their session without having to scroll back to the top of the page. 
PRIME Intake is a read-only application and does not make changes to the patient's existing health record.
