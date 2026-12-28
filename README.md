# HeartCheck & Share

A patient-facing SMART on FHIR app. It shows a patient whether their heart health is improving (blood pressure, HDL, LDL over time), how they are doing with their medicines, and lets them share a chosen summary with a doctor by QR code (IPS + SMART Health Link).

- **App:** https://fatimakhalid33.github.io/FHIR6543/launch.html
- **Repository:** https://github.com/fatimakhalid33/FHIR6543

## Launch instructions

1. Open **https://fatimakhalid33.github.io/FHIR6543/launch.html**
2. You are sent to the **SMART Health IT R4 sandbox** (launch.smarthealthit.org). No settings to enter: the launch type and server are set in `launch.html`.
3. Launch mode: **standalone patient launch** (patient-portal style).
4. On the sandbox login page, choose a patient. Recommended: **Abdul Koepp** (has blood pressure, HDL, LDL, medicines, conditions and an allergy).
5. Approve the requested access.
6. The browser returns to `index.html`.

**A successful launch shows:** the patient's name and date of birth, "My heart health over time" with blood pressure / HDL / LDL charts, "How I'm doing with my medicines", "My medicines", Conditions, Allergies, and "Share with my doctor".

## Requirement 1: Working app and clear purpose

- **Who it is for:** a patient managing heart health (blood pressure, cholesterol, heart medicines).
- **Problem:** records hold hundreds of results; a patient cannot easily see whether things are improving or share the relevant parts with a new doctor without re-writing them on a form.
- **What the user can do:** see BP, HDL and LDL trends (latest value, change since first result, chart, full table); see medication adherence per medicine with an "On track / Worth discussing" label; see each medicine once with its status; choose which sections to share; create a QR code / SMART Health Link.
- **Beyond the starter app:** heart trend charts, adherence grouping, de-duplicated medicine list, all result pages loaded instead of the starter's 20-item cap, targeted LOINC searches, visible load errors, and a choose-what-to-share IPS.

## Requirement 2: FHIR data retrieval and use

- **Sandbox:** SMART Health IT R4 sandbox (`https://launch.smarthealthit.org/v/r4/sim/.../fhir`).
- **Requests** (all in `loadRecord()` in `index.html`, all for the signed-in patient only):
  - `client.patient.read()`: Patient
  - `Condition?patient={id}`
  - `AllergyIntolerance?patient={id}`
  - `MedicationRequest?patient={id}`
  - `Immunization?patient={id}`
  - `Observation?patient={id}&code=` BP/HDL/LDL LOINC codes (heart trends)
  - `Observation?patient={id}`: medication adherence and other results
- **How they relate:** all resources reference the same Patient through `subject`/`patient`. Heart results are Observations: BP panel 85354-9 with systolic 8480-6 and diastolic 8462-4 as components; HDL 2085-9; LDL 13457-7 (calculated) or 18262-6 / 2089-1 (measured). US Core fixes the BP codes but for labs only requires LOINC, so the app accepts each valid LDL code. Adherence results are Observations whose text starts "Medication adherence".
- `searchAll()` follows `next` links so results are not cut off.

## Requirement 3: SMART workflow and settings

Library: **fhirclient.js 3.0.1** (SMART Health IT).

| Item | In this app |
|---|---|
| Launch type | **Standalone patient launch** (launch option `3` in `launch.html`). The app starts itself; the patient is chosen at sign-in, giving patient context. |
| FHIR server (iss) | `sandboxIss` in `launch.html`: the SMART Health IT R4 sandbox. fhirclient reads the server's `/.well-known/smart-configuration` to find the authorize and token endpoints. |
| Client ID | `my_web_app`: a public identifier for the app. It is not a secret. There is no client secret (a browser app cannot keep one). It is not an access token. |
| Scopes | `launch/patient` (pick a patient), `openid fhirUser` (who signed in), `patient/Patient.read`, `patient/AllergyIntolerance.read`, `patient/Condition.read`, `patient/MedicationRequest.read`, `patient/Immunization.read`, `patient/Observation.read` (read-only, this patient only). The server or user may grant fewer scopes than requested. |
| Redirect URI | `index.html` (fhirclient makes it the full GitHub Pages URL). It must match the app's registered redirect so the authorization code is only sent back to this app. |
| Starting authorization | `FHIR.oauth2.authorize({...})` in `launch.html` redirects the browser to the sandbox's authorization server. |
| Completing authorization | `FHIR.oauth2.ready()` in `index.html` receives the authorization code on the redirect, exchanges it (with PKCE) for an access token, and returns a client with the patient ID. Every FHIR request then sends the token. |

Flow: launch.html → authorize (redirect) → patient signs in and approves → redirect back to index.html with a code → `ready()` exchanges code for access token + patient context → FHIR requests with the token.

## Requirement 4: Accurate and understandable information

- Plain-language headings, dates written out, BP always in mmHg, the change since the first result, and full result tables under each chart.
- "On track" (80%+) is labelled as a prompt for a conversation with the care team, not medical advice. No target ranges are claimed; the user is told to ask their care team.
- Missing data: when nothing is returned, the app says "Not recorded for this patient" or "No allergies recorded". It does **not** say "no known allergies". If a request fails, an error message is shown on screen instead of an empty list.
- In the shared IPS, an empty required section is marked **unavailable**, and a section the patient unticks is marked **withheld**, so a doctor can tell "not shared" or "not available" apart from "none".

## Requirement 5: Responsible development

- **Synthetic data:** only synthetic sandbox patients (SMART Health IT sandbox). No real patient data.
- **Secrets:** no client secret, passwords, or tokens are in the repository. The access token is held by fhirclient in the browser session only. The SMART Health Link encryption key is generated fresh for each share and exists only inside the link.
- **Limitations:** read-only; works against the sandbox only; adherence depends on adherence Observations being present; a maximum of 10 pages per search; LDL found only under the LOINC codes listed; no personal target ranges; SMART Health Links use the **public demo server** (api.vaxx.link), so not for real data; links do not expire and cannot be revoked from the app.

## Requirement 6: "Kill the Clipboard" feature

- **What is shared:** the patient chooses sections: conditions, allergies, medicines, blood pressure & cholesterol, medication adherence, other results, immunizations. Name and date of birth are always included.
- **How it works:** the app builds an **International Patient Summary** (FHIR `Bundle` of type `document` with a `Composition`), encrypts it (JWE, A256GCM, key generated in the browser), uploads it to the SMART Health Link demo server, and creates a `shlink:/` link and QR code. The recipient scans the QR code or opens the link in the SMART Health Links viewer (viewer.tcpdev.org) to see the summary.
- **Reduces re-entry:** the patient does not re-write medicines, allergies or conditions on an intake form; the doctor receives structured FHIR data.
- **Works now:** section choice, IPS, encryption, upload, link, QR, viewer. **Planned:** passcode and expiry, revoking a link, a non-public server.
