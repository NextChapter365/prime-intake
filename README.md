# PRIME Intake - Know Before You Go

PRIME Intake is a patient-facing SMART on FHIR app that helps patients verify their health information before seeing their healthcare provider. It provides a centralized view of existing information and allows patients to identify necessary updates before or during registration. The goal is to help expedite the registration process. PRIME Intake is hosted on GitHub Pages and uses synthetic patient data from the SMART Health IT R4 sandbox.

- **App:** https://nextchapter365.github.io/prime-intake/
- **Repository:** https://github.com/NextChapter365/prime-intake

## Launch instructions

| Item | Value |
| --- | --- |
| First URL to open | https://nextchapter365.github.io/prime-intake/ |
| Sandbox | SMART Health IT R4 sandbox (`launch.smarthealthit.org`). |
| Launch mode | Patient standalone launch (sandbox launch type `3`). |
| Settings to enter | None. The public configuration is already in `launch.html` (see Requirement 3). |
| Patient sign-in (direct link) | https://nextchapter365.github.io/prime-intake/launch.html |

Steps:

1. Open the first URL listed above. On the PRIME Intake welcome screen, click **Get Started** to open `launch.html`.
2. Select a patient from the SMART Health IT R4 sandbox and click **Login**.
3. On the **Authorize App Launch** screen, review the requested permissions. Click **Approve** to continue or **Deny** to decline access.
4. After authorization, `index.html` opens and displays the **My health information** page with personal information, medications, allergies, recent results and the **Review Proposed Changes** section.
5. Review the patient's information and follow the prompts. For example, select **Yes** under Allergies and enter a fictional allergy, such as nickel. Answer the remaining review questions, review the proposed changes and click **Confirm proposed changes**. A confirmation message will appear. No changes are made to the original health record.
6. When finished, click **Sign out** at the top or bottom of the page to end the session.

`health.html` confirms that the site is being served. If sign-in fails, return to the welcome screen and try again.

## Requirement 1: Working app and clear purpose

**Who it is for:** Patients preparing for a visit with their healthcare provider.

**Problem:** Patients often spend time reviewing and providing the same health information at each visit. Their health records may also contain outdated, inaccurate or incomplete information. PRIME Intake helps expedite registration by allowing patients to review their existing information in one place and identify necessary updates.

**What the user can do:**

- Review personal information, including full name, gender, date of birth, age and address, and enter proposed corrections or provide missing information (for example, an incorrect or missing address).
- Review active prescriptions, indicate whether they are still taking each medication, and identify medications to add.
- Review documented allergies and identify additions or corrections.
- View selected recent results: height, blood pressure, HDL and LDL.
- Review and confirm proposed changes and sign out when finished.

**Changes from the starter app (My Contribution):**

I modified the original SMART Patient App to focus on the patient registration process. I redesigned the screen so patients can review their personal information, medications and allergies and enter any necessary corrections. I added a section at the bottom of the page for patients to review and confirm their proposed changes. Patients must answer all applicable questions to complete the review. If any are unanswered, a message identifies the sections that still need to be completed. I also added a sign-out button at the bottom of the page so patients do not have to scroll back to the top.

PRIME Intake is read-only. Patients can enter proposed changes for review, but the changes are not saved or transmitted. No changes are made to the health record.

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4 sandbox (FHIR R4, synthetic patient data). The FHIR server base URL is constructed in `launch.html` (see Requirement 3).

| Resource | Example request (all GET) | Used for |
| --- | --- | --- |
| Patient | `GET Patient/{id}` | Full name, gender, date of birth and address. Age is calculated from the recorded date of birth. |
| MedicationRequest | `GET MedicationRequest?patient={id}&status=active` | Active prescriptions, including dosage and directions when available. |
| AllergyIntolerance | `GET AllergyIntolerance?patient={id}` | Documented allergies, reactions and status when available. |
| Observation | `GET Observation?patient={id}&code={codes}` | Most recent height, blood pressure, HDL and LDL results, including units and dates when available. |

In these requests, `{id}` is the selected patient's ID and `{codes}` represents the selected clinical measurements.

**How the resources relate:** MedicationRequest and Observation reference the Patient resource through `subject.reference`, and AllergyIntolerance through `patient.reference`. PRIME Intake uses the selected patient ID to retrieve and display the corresponding health information.

**Code:** All FHIR data requests are in `index.html`. `start()` retrieves patient information; `loadMedications()` retrieves medications; `loadAllergies()` retrieves allergies; and `observations()` retrieves selected clinical results.

## Requirement 3: SMART workflow and settings

**Library:** I kept the SMART on FHIR JavaScript client library, [`fhirclient` version 3.0.1](https://docs.smarthealthit.org/client-js/), and the SMART authorization process from the starter app. The library is loaded from jsDelivr on line 7 of both `launch.html` and `index.html`. I adjusted the scopes to match the FHIR resources needed for PRIME Intake.

| Component | In PRIME Intake |
| --- | --- |
| Launch type | Patient standalone. Clicking **Get Started** opens `launch.html`. The value `3` in `launchOptions` tells the sandbox to use patient standalone launch. The `launch/patient` scope requests patient context, so the selected patient's information can be retrieved after authorization. (`launch.html`, lines 21–26, 38.) |
| FHIR server base URL (`iss`) | The FHIR server URL, `sandboxIss`, combines `https://launch.smarthealthit.org/v/r4/sim/`, the encoded launch settings and `/fhir`. It is passed to `FHIR.oauth2.authorize()`. The library uses the server's SMART configuration (`/.well-known/smart-configuration`) to find the authorization and token endpoints. (`launch.html`, lines 28–30, 42.) |
| Client ID (`clientId`) | `my_web_app` identifies PRIME Intake to the sandbox authorization server. The client ID is public, and the sandbox does not require a client secret. Unlike the client ID, an access token is issued after authorization and allows access to permitted FHIR data. (`launch.html`, line 36.) |
| Scopes (`scope`) | `launch/patient` requests patient context. `openid` requests OpenID Connect identity information, and `fhirUser` requests the signed-in user's FHIR identity reference. These three scopes were retained from the starter app. `patient/Patient.read` allows access to personal information, `patient/AllergyIntolerance.read` to allergies, `patient/MedicationRequest.read` to prescriptions and `patient/Observation.read` to results for the selected patient. All four resource scopes are read-only. The server may grant fewer scopes than requested; a message is displayed if a request fails. (`launch.html`, line 38.) |
| Redirect URI (`redirectUri`) | `index.html` resolves to `https://nextchapter365.github.io/prime-intake/index.html`, where the browser returns after authorization. In a registered environment, this URL must match an approved redirect URI so the response goes to the correct application. (`launch.html`, line 41.) |
| Starting authorization | `FHIR.oauth2.authorize({ clientId, scope, redirectUri, iss })` in `launch.html` starts authorization. The library finds the authorization and token endpoints, prepares the request and sends the browser to the sandbox for login and approval. It also manages state and PKCE (Proof Key for Code Exchange) when supported. (`launch.html`, lines 34–46.) |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` handles the return from the sandbox. For a new authorization, the library checks the state, exchanges the authorization code for an access token (using the PKCE verifier when applicable) and returns the authorized FHIR client. It attaches the access token to FHIR requests as a Bearer token. PRIME Intake uses `client.patient.read()` and `client.request()` to retrieve the patient's information. (`index.html`, lines 723–753.) |

**Authorization workflow:**

Welcome screen → `launch.html` → SMART sandbox login and approval → redirect to `index.html` with authorization code and state → exchange code for access token → authorized FHIR client → retrieve the selected patient's information.

## Requirement 4: Accurate and understandable information

- **Organization of information:** Patients review information in clearly labeled sections: Personal Information, Medications, Allergies, Recent Results and Review Proposed Changes.
- **Missing information:** Missing personal information or results are labeled **Not recorded**. Medication names, dosage, directions and allergy reactions are shown when available. Missing details are identified with messages such as **Dosage not recorded** or **Reaction not recorded**.
- **Empty records:** When no active prescriptions, allergy records or matching observations are found, a message notifies the patient. Missing allergy information does not mean the patient has no allergies.
- **Failed requests:** If medications, allergies or recent results cannot be loaded, a message explains the problem. If the Patient request fails or the returned ID does not match, the record is not displayed and the patient is asked to sign out and sign in again.
- **Limitations:** Only information available in the sandbox is shown: personal information, active prescriptions, allergies and selected recent results. This is not the entire health record. Unverified records may be omitted, and the available information may be incomplete.

## Requirement 5: Responsible development

- **Synthetic data:** PRIME Intake uses synthetic patient data from the SMART Health IT R4 sandbox.
- **Secret protection:** PRIME Intake uses a public client ID and does not require a client secret. Access tokens are stored in the browser's session storage and cleared at sign-out. Tokens, passwords and secrets are not included in the source code and will not be shown in the recording.
- **Limitations:** PRIME Intake is read-only and uses sandbox data only. Patients can enter and confirm proposed changes, but these changes are not saved or transmitted. No records are created or updated in an EHR.

## Requirement 6: "Kill the Clipboard" feature

**Requirement 6: Not applicable.** PRIME Intake does not include the optional IPS, SMART Health Link or QR-code sharing feature.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Home and authorization return page. Patients review their health information and identify necessary updates here. |
| `launch.html` | Patient standalone launch. Calls `FHIR.oauth2.authorize()`. |
| `health.html` | Static hosting check. |
| `.nojekyll` | Serves the files as-is on GitHub Pages. |
| `README.md` | Application documentation, including launch instructions and credential requirements. |

## Publishing your own copy

1. Put these files, including `.nojekyll`, at the root of a GitHub project repository and push them to `main`.
2. In **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then **main** and **/(root)**. Save.
3. After deployment, open the published app home URL and follow the launch instructions above.

References: [GitHub Pages setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site) · [HL7 SMART App Launch](https://hl7.org/fhir/smart-app-launch/app-launch.html) · [FHIR R4](https://hl7.org/fhir/R4/) · [SMART JavaScript client library](https://docs.smarthealthit.org/client-js/)
