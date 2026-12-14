# Project 5: OpenEMR Clinic Workflow UI Tests (Playwright)

**Finished example:** [JonD-33/openemr-playwright-tests](https://github.com/JonD-33/openemr-playwright-tests)
**Difficulty:** hard · **Language:** TypeScript (Playwright) · **Steps:** 14

## What you're building

End-to-end browser tests that do a clinic's everyday work in **OpenEMR**, an open-source EHR:
log in, register a patient, find them, book an appointment, record vitals, charge the visit and
check the bill. They run in three browser engines and record screenshots, video and traces.

**New compared with earlier projects:** you're testing someone else's real application through
its screens. The agent can't see the app the way you can. Selectors break, pop-ups open slowly,
and a test that passes 89 times in 90 is still broken. Your eyes on the actual screen are the
most important gate here.

## Learn this first

- **The clinic workflow:** register → schedule → visit (vitals) → charge (fee sheet) →
  checkout. Click through it by hand in OpenEMR first. This is non-negotiable: you can't review
  a test of a screen you've never used.
- **Playwright basics:** `page`, locators (`getByRole`, `getByLabel`, `getByText`), auto-waiting,
  `expect(...).toBeVisible()`, fixtures, projects (browsers), traces.
- **Page Object Model:** one class per screen that knows its own selectors. Tests call
  workflow steps like `register(patient)`. When the UI changes, you fix one class.
- **iframes:** OpenEMR puts most screens inside iframes. Locators must target the right frame.
- **Flaky tests:** tests that sometimes pass and sometimes fail with no code change. Almost
  always a timing problem or shared state, rarely "the network".
- **Clinical bits you'll check:** BMI = weight (lb) ÷ height (in)² × 703, and its categories;
  preventive-care reminders (mammogram, Pap smear) by age and sex.

**Self-check:** in your own local OpenEMR, register a patient, book them an appointment, open
an encounter, enter vitals, add a charge on the fee sheet and check out. Note every pop-up.

---

## Step 1: Brief and local environment · Gate G1

**You do:**

- Brief: OpenEMR 7.0.3, local Docker copy only, the seven workflows (login, registration,
  search, reminders, scheduling, vitals, billing). Out of scope: insurance claims, prescriptions,
  labs, portal, reports, performance, accessibility.
- **Safety rule in the brief:** the tests create patients and a test fee code. Only ever run
  them against a local or demo system, never a live clinic.

**Ask the agent:**

```text
Write docker-compose.yml for OpenEMR 7.0.3 with MariaDB, on http://localhost:8300, with the
default admin/pass login and an empty database (no demo data). Pin exact image versions.
Explain each setting. Don't write tests yet.
```

**Your gate:**

- [ ] Run `docker compose up -d`, wait for the first install (3 to 5 minutes), log in by hand.
- [ ] `docker compose down -v` wipes the data cleanly, so every run can start fresh.

---

## Step 2: Test plan from your hand walkthrough · Gates G2, G3

**Ask the agent:**

```text
Here are my notes from clicking through the workflow by hand: <paste your notes>.
Draft docs/TEST_PLAN.md: objective, scope, approach (techniques used: end-to-end workflow,
equivalence partitioning for reminders, boundary/category for BMI, negative testing, error
guessing, cross-browser), design rules (page objects, independent tests, wait for the app
not the clock, one worker), and a test case table with IDs like LOG-01, REG-01, BILL-01.
Every expected result must be something I can see on screen. No code.
```

**Your gate:**

- [ ] Every expected result is visible on screen (a heading, a saved value, a message), not
      "the database is updated".
- [ ] Negative tests are there: wrong password, unknown user (same message, so the app doesn't
      reveal which users exist), missing required fields, no session.
- [ ] Clinical expectations are yours: work out the BMI for 110, 154, 185 and 220 lb at 68 in
      by hand, and check OpenEMR's reminder rules for a 41-year-old woman, a 41-year-old man and
      an 8-year-old girl.

---

## Step 3: Project skeleton and config · Gates G5, G6

**Ask the agent:**

```text
Set up a Playwright TypeScript project: package.json with npm scripts (test, test:chromium,
test:headed, report), playwright.config.ts with chromium, firefox and webkit projects, ONE
worker (OpenEMR allows one session per user), traces, screenshots and video kept on failure,
baseURL from OPENEMR_URL defaulting to http://localhost:8300. README commands must use
npm.cmd and npx.cmd because PowerShell blocks npm scripts.
```

**Your gate:**

- [ ] `workers: 1` and the reason is in a comment.
- [ ] `npm.cmd ci` and `npx.cmd playwright install` work on your Windows machine.

---

## Step 4: First page object and login tests · Gates G4, G5, G6

**Ask the agent:**

```text
Write pages/LoginPage.ts and pages/AppShell.ts, and a login fixture in tests/fixtures.ts that
logs in before each test and records every browser alert. Then tests/login.spec.ts for LOG-01
to LOG-05. Prefer getByRole and getByLabel over CSS selectors. No fixed sleeps.
Run in Chromium headed so I can watch.
```

**Your gate:**

- [ ] **Watch it run** (`npm.cmd run test:headed`). Does it do what a person would do?
- [ ] Selectors are user-facing (`getByRole('button', { name: 'Login' })`), not brittle
      paths like `div > div:nth-child(3)`.
- [ ] No `waitForTimeout(5000)`. If there is one, ask what it's waiting **for** and wait for
      that instead.

---

## Step 5: Registration, one page object at a time · Gates G4, G5, G6

**Ask the agent:**

```text
Write pages/NewPatientPage.ts, pages/PatientDashboard.ts and pages/dialogs.ts, and
data/patients.ts with made-up patients. Each test must register its OWN new patient with a
unique made-up name so tests never depend on each other. Then tests/patient-registration.spec.ts
for REG-01 to REG-05: register and check name, date of birth and age on the dashboard;
missing last name, first name, date of birth each refused with nothing saved; registering a
duplicate shows the existing patient in the duplicate pop-up.
```

**Your gate:**

- [ ] Age is checked against a value computed from the date of birth, not hard-coded (or it
      breaks on the patient's birthday).
- [ ] "Nothing saved" is really checked: search for the patient after the refused attempt.
- [ ] Run headed; watch the duplicate pop-up.

---

## Step 6: Search, reminders, scheduling · Gates G4, G6

One spec file per workflow, each reviewed and committed before the next. For reminders:

**Ask the agent:**

```text
Write tests/clinical-reminders.spec.ts for REM-01 to REM-03 from the test plan. Register a
41-year-old woman, a 41-year-old man and an 8-year-old girl, open each dashboard, and check
which reminders appear. Expected values are in the test plan; don't change them.
```

**Your gate:**

- [ ] Reminder expectations match what **you** confirmed in Step 2, not what the agent saw.
- [ ] Appointments use a random future slot, so tests don't collide on a database with earlier
      runs (the finished project keeps slots in `data/slots.ts`).

---

## Step 7: Vitals and BMI · Gates G4, G6

**Ask the agent:**

```text
Write pages/EncounterPage.ts and pages/VitalsForm.ts, then tests/vitals.spec.ts: record
weight, height, BP and pulse and check the metric values fill in and the visit summary and
dashboard show them (VIT-01); then 110, 185 and 220 lb at 68 in give BMI 17 Underweight,
28 Overweight and 33 Obesity I (VIT-02 to 04).
```

**Your gate:**

- [ ] The expected BMIs match your hand calculation.
- [ ] If you have database access in Docker, check one saved value there too (the finished
      project did, to be sure the screen wasn't rounding a wrong stored value).

---

## Step 8: Billing · Gates G4, G6

**Ask the agent:**

```text
Write pages/FeeCodesPage.ts, pages/FeeSheet.ts and pages/CheckoutPage.ts, and data/feeSchedule.ts
with ONE test fee code (ZZ001, $125.00) that the tests create if it's missing. Then
tests/billing.spec.ts: one unit charges $125.00 at checkout; two units charge $250.00; paying
$125.00 cash leaves total charges $125.00 and balance due $0.00 on the receipt.
```

**Your gate:**

- [ ] The test fee code is obviously a test code, created by the test, never a real CPT code
      priced by guesswork.
- [ ] Amounts come from the fee schedule × quantity, which you worked out.

---

## Step 9: Run the whole suite in all three browsers · Gate G6

```powershell
npm.cmd test
npm.cmd run report
```

**Your gate:**

- [ ] Open the HTML report. For any failure, open the **trace** (time-travel view of every
      step) and the video. Understand what happened before you ask the agent anything.
- [ ] WebKit and Firefox often fail where Chromium passes. That's what cross-browser testing
      is for. A browser-specific failure might be a real defect.

---

## Step 10: Chase flaky tests properly · Your decision

**Why:** the most valuable defect in the finished project (FND-005) came from a test that
failed about once in 90 runs. The lazy fix (add a retry, add a sleep) would have hidden it.

**Ask the agent:**

```text
Run tests/patient-registration.spec.ts 30 times in Chromium (--repeat-each=30). For each
failure, collect the trace and the error. Don't change any code or add retries. Tell me what
the failing runs have in common and what you think the cause is, with evidence from the traces.
```

**Your gate (you decide):**

- [ ] Is it the test (waiting for the wrong thing) or the app (a real race in OpenEMR)?
- [ ] If it's the app, reproduce it **by hand** if you can, and find the root cause with the
      agent's help (OpenEMR is open source; the agent can read its code).
- [ ] Only then decide how the test handles it. A retry is never the fix for a real app defect.

---

## Step 11: Record defects and lock them in · Your decision

For each confirmed defect (the [defect report template](../templates/defect-report.md) has the
fields and a severity guide):

**Ask the agent:**

```text
Draft a write-up for this defect in docs/TEST_RESULTS.md: severity, steps to reproduce by
hand, expected, actual, root cause if known, impact on clinic staff, and how the test handles
it. Then mark the test that shows it with test.fail() and a comment naming the defect ID.
```

**Your gate:**

- [ ] Follow the "steps to reproduce" yourself. They must work.
- [ ] Severity is yours. Ask: does it lose or corrupt patient data? Can it mislead staff? (In
      the finished project none lost data; FND-005, the intermittent broken pop-up, was rated
      Medium because a click can silently do nothing.)
- [ ] `test.fail()` means the test passes while the defect is there, and fails (as a signal)
      when OpenEMR fixes it. Make sure you understand this before accepting it.

---

## Step 12: Screenshots for the README · Gates G5, G6

**Ask the agent:**

```text
Write screenshots/readme.shots.ts as a separate Playwright project that walks one made-up
patient through the whole workflow and saves numbered screenshots to docs/screenshots/.
Add an npm script "screenshots".
```

**Your gate:**

- [ ] Look at every picture. Only made-up patients, a local empty system, nothing from a real
      clinic, no personal browser details.

---

## Step 13: CI · Gates G5, G6

**Ask the agent:**

```text
Add .github/workflows/tests.yml: start OpenEMR and MariaDB, wait until the login page
responds, install browsers, run all three projects, upload the HTML report and traces as
artifacts. Retries: 1 in CI only, and the report must still show any test that needed a retry.
```

**Your gate:**

- [ ] The wait for OpenEMR checks the login page, not a fixed `sleep 300`.
- [ ] A test that only passes on retry is visible as flaky in the report, not hidden.

---

## Step 14: Mutation check and publish · Gates G7, G8

UI tests are harder to mutate. Do it through the data instead:

**Ask the agent:**

```text
One at a time: change the fee code price to $120 in the setup only (tests still expect $125);
make the registration helper skip the date of birth; make the BMI test enter 68 cm instead of
68 in; point a page object's Save button at the wrong button. Run the affected spec, report
what fails, undo.
```

**Your gate:**

- [ ] Each change was caught by a clear assertion, not a timeout. (A timeout means the test
      noticed something was wrong but can't tell you what.)
- [ ] README numbers match the latest run: tests × browsers, pass count, defects.
- [ ] Publish checklist, push, watch CI.

---

## Common agent mistakes on this project

- Fixed sleeps instead of waiting for what the user sees.
- Brittle CSS selectors copied from the page source.
- Missing the iframe, then "fixing" it with longer timeouts.
- Tests that depend on the previous test's patient.
- Adding retries to make flaky tests "pass".
- Changing expected values to whatever the app showed.
- Running tests in parallel against an app that allows one session per user.

## What stays yours

- Clicking through the real workflow by hand first.
- Every clinical expected value (BMI, reminders, amounts).
- Watching tests run, and reading traces of every failure.
- Deciding test bug vs app defect, and the severity.
- Never pointing the suite at a live clinic.

## Try it yourself

- Add a prescription workflow (ePrescribing screen) with its own page object.
- Add an accessibility scan of each screen with `@axe-core/playwright` and triage the results.
- Run the suite against OpenEMR's newest release and compare: which defects are fixed?
