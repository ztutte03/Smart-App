# My Health Story

My Health Story helps patients share their whole health story with everyone who cares for them, from a new doctor to a team of specialists. It takes a holistic approach: health is more than a list of diagnoses, so it brings together the medical record, daily life, family history and the patient's own words. The patient can share it with a QR code. It is a patient-facing SMART on FHIR app that uses made-up patients only.

- App: https://ztutte03.github.io/Smart-App/
- Code: https://github.com/ztutte03/Smart-App

## How to launch the app

You do not need an account, a client ID, or any settings. The app already points to the sandbox.

- Sandbox: SMART Health IT, FHIR R4 (https://launch.smarthealthit.org)
- Launch mode: standalone launch, signing in as a patient

**Quick way, with the demo patient Bret Abdul Hayes**

1. Open [Sign in as Bret Abdul Hayes](https://ztutte03.github.io/Smart-App/launch.html?iss=https%3A%2F%2Flaunch.smarthealthit.org%2Fv%2Fr4%2Fsim%2FWzMsIjJhODllZTQwLTYwNmYtNGRmMi05ZTc3LTgwYWViMTMwNGY0ZiIsIiIsIkFVVE8iLDEsMCwwLCIiLCIiLCIiLCIiLCIiLCIiLCIiLDAsMSwiIl0%2Ffhir). This link tells the sandbox which patient to use, so it skips the login page.
2. Click **Approve** on the sandbox page.
3. You should see "My Health Story" with Bret Abdul Hayes's name, conditions, medications and results.

**With the sandbox login page**

1. Open https://ztutte03.github.io/Smart-App/ and click **Sign in**.
2. Choose a patient from the list, such as **Mr. Bret Abdul Hayes**. The list also has a "Bret Abdul Hayes" without the "Mr.", which is a different test record. Leave the password as it is. It is a demo page that accepts any password.
3. Click **Login**, then **Approve**.
4. You should see "My Health Story" with that patient's name and record.

**What to try next**

1. **My Journal:** save a check-in, and mark a medication as "Stopped".
2. **Overview:** the stopped medication has moved to "Recent health changes".
3. **Timeline:** use the filter buttons, or add a medication change.
4. **Family:** add a relative and a health condition.
5. **Share:** choose what to include, click **Create QR code and link**, then **See what my doctor will see**.

The sandbox is public, so other people can change or delete its patients. If one does not load, choose another.

## Requirement 1: Working app and clear purpose

**Who it is for:** patients, especially those who see several specialists or are meeting a new doctor.

**Why a holistic approach:** a heart specialist, a family doctor and a physiotherapist may each see only one part of a person. Sleep, stress, housing, work, family history and support at home affect health too. Patients should have a team working together to help them, and a team works better when everyone can see the whole person.

**The problem:** patients have to retell their story at every clinic, and each specialist may be missing what the others know. The record also misses things only the patient knows, such as a medication they stopped, their family history, or what is going on at home.

**What the patient can do:**

- **Overview:** see an up-to-date profile with allergies, current conditions, current medications, recent results and recent changes.
- **Timeline:** follow visits, diagnoses, procedures, vaccines and medications by date, with filters.
- **My Journal:** rate sleep, stress and energy, note what affected their health, track anything they like, and say which medications they still take.
- **Family:** add family health history.
- **Share:** give their care team the parts they choose, by QR code, link or download. The same link works for everyone on the team.

**What I added to the starter app:** the starter app showed lists from the record and made a QR code from all of them. I added the tabs and plain-language Overview, the Timeline, the medication check, the journal and trackers, family history, item-by-item sharing choices, the Stop sharing button, and the doctor's page (`doctor.html`).

## Requirement 2: FHIR data retrieval and use

**Sandbox:** SMART Health IT R4, at https://launch.smarthealthit.org.

**FHIR resources the app reads:**

- **Patient:** name, gender and birth date
- **AllergyIntolerance:** allergies, reactions and risk
- **Condition:** current conditions, past diagnoses, and social factors such as housing or work
- **MedicationRequest:** prescriptions
- **Observation:** height, weight, blood pressure, HDL, LDL and smoking status, found by their LOINC codes
- **Encounter:** visits
- **Procedure:** procedures
- **Immunization:** vaccines

**The code, in `index.html`:**

- `loadRecord()` reads the patient first, then starts the other requests.
- `loadAll()` asks for one type of resource. It always adds the signed-in patient's ID, which comes from the authorized client and is never typed into the code.
- `loadObservations()` asks only for the LOINC codes the app needs.
- Functions such as `showAllergies()` and `showResults()` turn the answers into what the patient sees.

**How the resources relate:** every resource points back to the same Patient. Some also point to each other. For example, a prescription can point to the Condition it treats, and the Timeline uses that to show what a medication was for.

The app only reads from the medical record. It never changes it.

## Requirement 3: SMART workflow and settings

**Library:** `fhirclient` 3.0.1, the SMART on FHIR JavaScript library.

**Launch type:** standalone. The patient starts from this app, not from inside a hospital system. The server address comes from `launch.html`, and the sandbox lets the patient say who they are during sign-in.

**FHIR server base URL (`iss`):** the sandbox's R4 address, built in `launch.html`. The library adds `/.well-known/smart-configuration` to it to find out where to send the patient to sign in and where to get a token.

**Client ID:** `my_web_app`. It only says which app is asking, so it can be public. It is not a client secret, which would prove the app's identity and must stay hidden. It is not an access token either, which is the temporary pass that allows reading data. This sandbox accepts any client ID. A real server would make me register the app first.

**Scopes (what the app asks permission for):**

- `launch/patient`: the sandbox tells the app which patient was chosen.
- `openid` and `fhirUser`: identify the person who signed in. They came with the starter app, and this app does not use them yet.
- `patient/Patient.read`: name, gender and birth date.
- `patient/AllergyIntolerance.read`: allergies.
- `patient/Condition.read`: conditions and social factors.
- `patient/MedicationRequest.read`: prescriptions.
- `patient/Immunization.read`: vaccines.
- `patient/Observation.read`: results.
- `patient/Encounter.read`: visits in the Timeline.
- `patient/Procedure.read`: procedures in the Timeline.

A server can grant fewer scopes than the app asked for. If one is refused, only that section says it could not load, and the rest still works.

**Redirect URI:** `index.html`, which becomes https://ztutte03.github.io/Smart-App/index.html. The browser comes back here after sign-in. On a real server it must match the registered address exactly, so that a sign-in code cannot be sent to someone else's site.

**Starting authorization:** `FHIR.oauth2.authorize()` in `launch.html` sends the browser to the sandbox's sign-in page with the settings above.

**Completing authorization:** `FHIR.oauth2.ready()` in `index.html` handles the return. It swaps the code for an access token and gives the app a client that is ready to make requests.

**The whole path, step by step:**

1. The patient opens `launch.html`, and `authorize()` sends them to the sandbox.
2. The patient signs in and clicks Approve.
3. The sandbox sends the browser back to `index.html` with a short-lived authorization code in the address.
4. `ready()` sends that code to the sandbox and gets an access token and the patient's ID. The library also uses PKCE, a one-time proof that the same browser started and finished the sign-in.
5. Every FHIR request carries the access token, and asks only for that patient.

## Requirement 4: Accurate and understandable information

- The app uses plain words, and shows dates and units beside results.
- Missing information says "Not recorded". An empty allergy list adds "This does not mean there are no allergies."
- If a request fails, that section says it could not load, so it is not mistaken for an empty record. The Timeline says when it is not complete.
- What the patient typed is always labelled as theirs, apart from the medical record.
- A prescription does not prove that someone takes a medication, so the app asks. If the patient says they stopped, the app also says that the record still lists it as current.
- The doctor's page says that the patient chose what to include, so it may not be the complete record.

**Limits of what is shown:**

- The app shows only some test results, not all of them.
- It shows what the sandbox has, which can be old or incomplete.
- It does not give medical advice or check whether medications are safe together.

## Requirement 5: Responsible development

**Synthetic data:** the app uses only made-up patients from the SMART Health IT sandbox. It should not be used with real health information.

**Secrets:** there are no passwords, client secrets or access tokens in this repository. The app is a public client, so it has no secret to hide. The access token stays in the browser's session storage, and signing out clears it.

**Limitations:**

- Journal entries, family history and medication answers are kept in the patient's browser. They are not encrypted, they stay after signing out, and they do not move to another device. On a shared computer, someone else could see them.
- Records about abuse by a partner are never shown, because someone else could be looking at the screen. The filter uses a list of codes, so it may not catch every record.
- The app has been tested only with this sandbox, not with a real health system.
- AI tools helped write the code.

## Requirement 6: Kill the Clipboard

**What it shares:** only what the patient ticks: allergies, conditions, medications, results, vaccines, social factors, family history and journal. The journal starts unticked because it can be personal. The patient's home address, phone number and health card or other ID numbers are left out.

**How it works:**

1. `buildSummary()` puts the ticked items into one FHIR document, laid out like an International Patient Summary (IPS).
2. `createHealthLink()` makes a new random key and encrypts the document in the browser.
3. The encrypted file goes to a public demo server (https://api.vaxx.link). The server never gets the key, so it cannot read the file.
4. The file's address and the key go into a SMART Health Link, shown as a QR code. The key comes after the `#` in the link, and browsers do not send that part to a server.

**What the doctor sees:** the link opens `doctor.html`, which unlocks the file in the doctor's browser. No sign-in is needed. The doctor can read it, print it, save it as a PDF, or download the FHIR file. The link also opens in other SMART Health Link viewers, such as https://viewer.tcpdev.org.

**How it reduces repeated paperwork:** the patient does not have to rewrite their allergies, medications and history on a clipboard, and the clinic does not have to type it all in again.

**What works now:** choosing items, the QR code, the link, the download, the doctor's page, an expiry after 7 days, and Stop sharing.

**What is planned:**

- Sending the information straight into the clinic's record system. For now the doctor downloads the file, and importing it depends on their system.
- A separate link for each person on the care team, so a specialist can get a different version. For now, making a new link turns the old one off.
- A passcode for the link. For now, anyone who has the link can open it until it expires.
- A secure server instead of the public demo server.

## Files

- `launch.html`: starts the sign-in.
- `index.html`: finishes the sign-in and shows the app.
- `doctor.html`: the page a doctor sees after scanning the QR code.
- `health.html`: a simple check that the website is online.
