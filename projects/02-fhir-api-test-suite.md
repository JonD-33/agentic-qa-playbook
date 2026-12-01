# Project 2: FHIR API Test Suite

**Finished example:** [JonD-33/fhir-api-test-suite](https://github.com/JonD-33/fhir-api-test-suite)
**Difficulty:** starter-to-medium · **Language:** Python (pytest, requests) · **Steps:** 12

## What you're building

Automated API tests for a FHIR R4 server. The tests create, read, update, search and delete
synthetic Patients, Observations and Appointments, and check that the server rejects data that
breaks the FHIR rules. Runs against the public HAPI FHIR test server or your own local one.

**New compared with Project 1:** a live server you don't control, network failures, data
that must be cleaned up, and the difference between a **server bug** and a **configuration
finding**.

## Learn this first

- **REST basics:** `GET` read, `POST` create, `PUT` update, `DELETE` delete. Status codes
  `200`, `201` Created, `400` Bad Request, `404` Not Found, `409` Conflict, `410` Gone,
  `422` Unprocessable.
- **FHIR resources:** a `Patient`, an `Observation` (a measurement, like heart rate), an
  `Appointment`. Each has an `id` and `meta.versionId`.
- **Bundles:** a search returns a `Bundle` of type `searchset`, with `entry` items and `link`
  items for paging.
- **References:** an Observation points at its patient with `"subject": {"reference": "Patient/123"}`.
- **Versioning:** an update makes version 2; `/Patient/123/_history/1` still returns version 1.
- **`$validate`:** asks the server to check a resource without saving it.
- **Codes:** LOINC `8867-4` is heart rate; UCUM `/min` is its unit.
- **Where to check facts:** [hl7.org/fhir/R4](https://hl7.org/fhir/R4/), especially the
  RESTful API page and each resource's page. The CapabilityStatement at `/metadata` says what a
  given server supports.

**Self-check:** in Postman or your browser, open `https://hapi.fhir.org/baseR4/metadata`.
Find `fhirVersion` and the list of resources. Then try `https://hapi.fhir.org/baseR4/Patient?_count=2`
and point to the Bundle's `type`, `entry` and `link`.

---

## Step 1: Write the brief · Gate G1

**You do:** fill in [the brief](../templates/project-brief.md). Decisions to make:

- FHIR R4 only. Resources: Patient, Observation, Appointment.
- Default server: public HAPI (`https://hapi.fhir.org/baseR4`), overridable with an environment
  variable `FHIR_BASE_URL`.
- Out of scope: authentication and SMART on FHIR, load testing (that's Project 6), bulk export,
  US Core profiles.
- **Data rules:** synthetic only, tagged per run, deleted after every test. This is a shared
  public server.

**Your gate:**

- [ ] The data rules are explicit. A test suite that leaves junk on a public server is rude
      and makes later runs flaky.

---

## Step 2: Get a test plan before a code plan · Gate G2

**Why:** for a test project, the plan is the list of test cases. Review that before any code.

**Ask the agent:**

```text
Read docs/BRIEF.md. Draft docs/TEST_PLAN.md: objective, scope, approach, environment, and a
table of test cases with ID, test, expected result and type (smoke, CRUD, search, validation,
negative). For each expected result, cite the FHIR R4 spec page it comes from. Name the test
design technique behind each group (equivalence partitioning, boundary values, state
transition, error guessing). Don't write code.
```

**Your gate:**

- [ ] Every expected status code is backed by the spec. Example: reading a deleted resource
      should give `410 Gone` (FHIR RESTful API, "read"), not `404`.
- [ ] There are negative tests, not only happy paths: invalid gender code, impossible date
      (`1985-13-45`), wrong type (`"active": "yes"`), broken JSON, reference to a patient
      that doesn't exist.
- [ ] There's a referential-integrity case: deleting a Patient who still has Observations.
      Decide what you expect (HAPI's default is `409 Conflict`) and why.
- [ ] You could hand this plan to another tester and they'd understand it.

---

## Step 3: Design the safety net (fixtures) · Gate G2, G5

**Why this step:** clean-up and isolation are what make the suite safe on a shared server.
Get them right before writing tests.

**Ask the agent:**

```text
Propose (don't write yet) the pytest fixtures in tests/conftest.py:
- a client for FHIR_BASE_URL that stops the whole run with a clear message if /metadata
  isn't reachable;
- a short random run tag per session;
- a cleanup fixture that records every resource a test creates and deletes them after the
  test, children before parents, even if the test fails.
Explain how a search in one run can never match records from another run.
```

**Your gate:**

- [ ] Deletion order is reversed (Observations before their Patient), or the deletes hit 409.
- [ ] Clean-up runs on failure too (a `yield` fixture does this).
- [ ] Every created resource carries an identifier under your own system
      (for example `urn:yourname:fhir-api-test-suite`) plus the run tag, so searches only
      ever match this run.
- [ ] Then: "Write it." Review the diff. Commit.

---

## Step 4: A thin client and data builders · Gates G4, G5

**Ask the agent:**

```text
Write fhir_client/client.py: a thin wrapper around requests with read, create, update,
delete, search, history and validate. Return the raw response; don't raise on 4xx, because
tests need to check error codes. Write fhir_client/builders.py with functions that build a
synthetic Patient, a heart-rate Observation (LOINC 8867-4, unit /min, UCUM system) and an
Appointment. Fake values only: Alex Testpatient, phone 555-0100.
```

**Your gate:**

- [ ] Client doesn't hide errors: a `400` comes back as a response, not an exception.
- [ ] Content type is `application/fhir+json`.
- [ ] Builders produce valid FHIR: paste one into the server's `$validate` yourself, or
      into the [official validator](https://validator.fhir.org).

---

## Step 5: Smoke tests · Gates G4, G6

**Ask the agent:**

```text
Write tests/test_capability.py with three smoke tests: /metadata returns 200 and a
CapabilityStatement with a FHIR JSON content type; fhirVersion starts with 4.0; Patient,
Observation and Appointment support read, create, update, delete and search. Mark them
@pytest.mark.smoke. Run them against the public server and show me the output.
```

**Your gate:**

- [ ] You run `pytest -m smoke -v` yourself and see them pass.
- [ ] Point them at a wrong URL on purpose (`$env:FHIR_BASE_URL = "http://localhost:9"`).
      The run should stop with a clear message, not 26 confusing failures.

---

## Step 6: CRUD tests · Gates G4, G5, G6

**Ask the agent:**

```text
Write tests/test_patient_crud.py from TC-04 to TC-07 in the test plan: create returns 201
with an id, versionId 1 and a Location header; read returns exactly what was sent (name,
gender, birth date, identifier); update gives versionId 2 and version 1 is still readable
with the old phone; delete then read gives 410. Use the cleanup fixture for everything.
```

**Your gate:**

- [ ] "Read returns what was sent" compares each field, not just "status is 200".
- [ ] The history test reads version 1 and checks the **old** value is there.
- [ ] After a run, search the server for your run tag. Nothing left behind.

---

## Step 7: Clinical resources and integrity · Gates G4, G6

**Ask the agent:**

```text
Write tests/test_clinical_resources.py: create a heart-rate Observation for a new patient
and check subject, code, value and unit are stored; book an Appointment then cancel it
(booked -> cancelled); try to delete a Patient who still has an Observation and expect 409
with the Patient still readable afterwards.
```

**Your gate:**

- [ ] You understand why the integrity test matters: a deleted patient whose results stay
      behind is a real clinical risk ("orphaned" results).
- [ ] The Appointment test checks the status actually changed on the server (read it back).

---

## Step 8: Search tests · Gates G4, G6

**Ask the agent:**

```text
Write tests/test_search.py: search by identifier returns a searchset Bundle with exactly that
patient; search by family name plus birthdate finds the patient; a search for a name nobody
has returns an empty Bundle (not an error); paging with _count=1 gives a next link; searching
Observations by subject returns only that patient's results. Every search must include this
run's tag so it can't match anyone else's data.
```

**Your gate:**

- [ ] "Exactly one match" is checked with `== 1`, not `>= 1`.
- [ ] Run the suite twice in a row. Second run must also pass (proves isolation).

**If it goes wrong:** searches on HAPI can return stale results for a short time
(Project 6 found HAPI reuses identical searches for 60 seconds). If a search test fails right
after a create, make each search unique to the run rather than adding `sleep()`.

---

## Step 9: Validation and negative tests · Gates G4, G6

**Ask the agent:**

```text
Write tests/test_validation.py and tests/test_negative.py from the test plan:
$validate accepts a good Patient; the server rejects gender "robot", birthDate "1985-13-45",
active "yes", and an Observation pointing at a Patient that doesn't exist; unknown ids give
404, unknown resource types are rejected, broken JSON gives 400, and a body type that doesn't
match the URL is rejected. Accept any 4xx where the spec allows more than one code, and say
in a comment which codes the spec allows.
```

**Your gate:**

- [ ] Where a test accepts "any 4xx", the comment cites the spec, so it isn't just loose.
- [ ] Run them. If one fails, **don't let the agent change the expectation yet.** Go to Step 10.

---

## Step 10: Triage a failure: bug, configuration or wrong test? · Your decision

**Why this step:** this is the core skill of a tester, and the agent can't own it.

In the finished project one test failed: the server stored an Observation with **no `status`**,
even though FHIR R4 says `status` is required.

**Ask the agent:**

```text
test_observation_without_status_rejected fails: the server returned 201. Don't change
anything. Explain: what does FHIR R4 say about Observation.status (quote the spec)? Why might
HAPI accept it? Is this a server bug, a configuration choice, or a wrong test? What setting
would change it?
```

**Your gate (you decide):**

- [ ] Read the spec yourself: Observation.status has cardinality `1..1`.
- [ ] Confirm the agent's explanation: HAPI doesn't validate on write by default; a request
      validating interceptor turns it on.
- [ ] Decide how to record it. The finished project keeps the test, marks it
      `xfail` with the reason, and writes it up as **FND-001, a configuration finding** in
      `docs/TEST_RESULTS.md`. The test stays visible; it'll start passing (and be flagged)
      if the server's configuration changes.
- [ ] Write the finding so another person could reproduce it: steps, expected, actual, cause,
      severity.

**If it goes wrong:** the agent's first instinct may be to "fix" the test to expect 201.
That would hide a real data-quality risk. Say no.

---

## Step 11: Local server and CI · Gates G5, G6

**Ask the agent:**

```text
Add docker-compose.yml that runs hapiproject/hapi:v9.0.0-1 on port 8080. Add
.github/workflows/tests.yml that starts the same image as a service container, waits for
/metadata, runs the full suite against it and saves a JUnit report as an artifact.
```

**Your gate:**

- [ ] Start it on your machine with Docker Desktop, point `FHIR_BASE_URL` at
      `http://localhost:8080/fhir`, run the suite. Same results as the public server?
- [ ] CI uses a pinned image version, not `latest` (so results don't change under you).

---

## Step 12: Docs and publish · Gates G7, G8

**Ask the agent:**

```text
Mutation check: one at a time, break the client so (1) update doesn't send the new phone,
(2) cleanup skips deletes, (3) search drops the identifier filter. Run the suite each time,
report which tests fail, then undo. Then draft README.md and docs/TEST_RESULTS.md from a fresh
run. Every number must come from that run.
```

**Your gate:**

- [ ] Each mutation was caught. (Mutation 2 may only show as leftover data. Search for your
      run tag; consider a test that checks clean-up.)
- [ ] README test counts match the run.
- [ ] Publishing checklist, push, green CI.

---

## Common agent mistakes on this project

- Expecting `404` after delete instead of FHIR's `410 Gone`.
- Tests that pass on an empty server but fail when other people's data is there.
- No clean-up, or clean-up in the wrong order.
- Using `sleep()` to "fix" flaky searches.
- Changing a failing expectation to match the server, instead of asking why.
- Retrying failed requests silently, which hides real errors.

## What stays yours

- What counts as correct behaviour (from the spec).
- Bug vs configuration vs wrong test.
- Severity of each finding and how it's worded.
- Being a good citizen on a shared server.

## Try it yourself

- Add tests for `Condition` or `MedicationRequest`.
- Turn on HAPI's request validating interceptor in your local server and see FND-001 close.
- Add one US Core profile check and decide how to handle servers that don't support it.
