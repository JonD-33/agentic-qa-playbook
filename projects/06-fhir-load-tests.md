# Project 6: FHIR Load Tests (k6)

**Finished example:** [JonD-33/fhir-load-tests](https://github.com/JonD-33/fhir-load-tests)
**Difficulty:** medium-to-hard · **Language:** JavaScript (k6) · **Steps:** 12

## What you're building

Load and performance tests for a FHIR R4 server. Virtual users act out a simple clinic visit
(look a patient up, open their record, record a heart rate) while k6 measures how fast the
server answers and how often it fails. Four tests: smoke, load, stress and spike.

A companion to Project 2. That one checks the server gives the **right** answers; this one
checks it keeps giving them **quickly** when many people ask at once.

**New compared with earlier projects:** results are numbers with noise, not pass/fail facts;
a test can harm a server that isn't yours; and the most important decisions (what "fast
enough" means, what load is realistic) can't be looked up in a spec. Agents are good at writing
k6 scripts and poor at judging whether the numbers mean anything.

## Learn this first

- **The four test types:**

  | Test | Question it answers |
  |---|---|
  | Smoke | Does the journey work at all, with one user? |
  | Load | Is it fast enough on a normal busy day? |
  | Stress | Where does it start to struggle? |
  | Spike | Does it survive a sudden rush, and recover afterwards? |

- **k6 words:** virtual user (VU), iteration (one full journey), think time (`sleep` between
  steps), check (an assertion on one response), threshold (a pass/fail rule for the whole run).
- **Percentiles:** p(95) = 95% of requests were faster than this. Averages hide slow requests;
  percentiles don't.
- **Error rate:** share of requests that failed. Under load, errors matter more than speed.
- **Warm-up:** Java servers like HAPI get faster after the first few hundred requests.
- **Ethics and safety:** load testing a server you don't own is, at best, rude, and at worst
  looks like an attack. Heavy tests run only against your own local server.
- **Where to check facts:** the [k6 docs](https://grafana.com/docs/k6/latest/) (test types,
  thresholds, scenarios, executors).

**Self-check:** a load test reports p(95) = 14 ms and an average of 9 ms with 0% errors, from
k6 and the server on the same laptop. What does this tell you about production? (Very little
in absolute terms: no network delay, one machine. It's good for comparing one run with another.)

---

## Step 1: Brief and safety rule · Gate G1

**You do:**

- Target: HAPI FHIR `hapiproject/hapi:v9.0.0-1` in Docker, pinned (same as Project 2's CI).
- Journey: search patient by family name → read patient → create heart-rate Observation.
- Out of scope: authentication, production capacity planning, other resources.
- **Safety rule (write it in bold in the brief):** load, stress and spike tests refuse to run
  unless the target is local. Only the smoke test may touch a public server, and it cleans up.
- Windows: everything runs through Docker Desktop, so no k6 install is needed.

**Your gate:**

- [ ] The safety rule is enforced in code, not just written down (Step 4 checks this).

---

## Step 2: Decide the numbers · Gate G3 (yours, not the agent's)

**Why:** thresholds are the "spec" of a load test. Agents will propose numbers that sound
reasonable. Whether they're right for a clinic is your call.

**Ask the agent:**

```text
Propose thresholds and load profiles for smoke, load, stress and spike against a single local
FHIR server, for a clinic-style workload. For each number, explain the reasoning and where it
comes from (k6 guidance, common practice, or a guess). Mark the guesses. Don't write code.
```

**Your gate (you decide, then log):**

- [ ] Smoke: 1 user, a few visits, no errors, 95% under 1 s.
- [ ] Load: up to 10 users held 2 minutes; under 1% errors, 95% under 500 ms.
- [ ] Stress: steps of 10, 20, 40, 60 users; under 5% errors, 95% under 2 s.
- [ ] Spike: 2 users, jump to 50 for 30 s, back to 2; under 5% errors, 95% under 3 s.
- [ ] Think time of 1 s between steps (real people pause; without it each user is a robot
      hammering the server).
- [ ] You can explain each number in one sentence. If you can't, it's the agent's number, not yours.

---

## Step 3: Test plan · Gate G2

**Ask the agent:**

```text
Draft docs/TEST_PLAN.md from the brief and my thresholds: objective, environment, the clinic
journey with the request and checks for each step, the four tests with their profiles and pass
rules, test data (a seeded pool of synthetic patients per run, tagged and cleaned up), and
risks. Plain language for someone new to performance testing. No code.
```

**Your gate:**

- [ ] Each step of the journey has its own name tag, so results show search, read and create
      times separately (a slow create hides inside a fast average otherwise).
- [ ] Test data is created in `setup()` and removed in `teardown()`.

---

## Step 4: Shared config and the safety guard · Gates G4, G5, G6

**Ask the agent:**

```text
Write lib/config.js: BASE_URL from an environment variable, default http://localhost:8080/fhir;
FHIR JSON headers; an identifier system for everything we create; a requireLocalServer()
function that aborts the test unless the host is localhost, 127.0.0.1, hapi or
host.docker.internal; and a thresholds() helper that adds a p(95) rule per named step.
```

**Your gate (test the guard yourself, it matters most):**

- [ ] Run the load test with `BASE_URL` pointed at the public HAPI server. It must abort
      **before sending a single request**. Check k6's request count is 0.
- [ ] Read the host-parsing line. Could `http://localhost.evil.com` sneak past? Ask the agent.

---

## Step 5: The journey and data helpers · Gates G5, G6

**Ask the agent:**

```text
Write lib/data.js (builds synthetic patients and heart-rate Observations with LOINC 8867-4,
60 to 99 beats/min, fake names) and lib/fhir.js (the three journey steps, each with checks:
search returns 200, a searchset Bundle and at least one match; read returns 200 and the id
asked for; create returns 201 and an id). Tag each request with its step name.
```

**Your gate:**

- [ ] Checks look at the body, not only the status (a 200 with an empty Bundle is a failure
      for "look up a patient").
- [ ] Names are obviously fake; every record carries the run's identifier.

---

## Step 6: Smoke test · Gates G4, G6

**Ask the agent:**

```text
Write tests/smoke.js: setup creates 2 patients, 1 user runs 3 visits, teardown deletes
everything created. Add docker-compose.yml with the HAPI service and a k6 service
(grafana/k6, pinned) so I can run: docker compose run --rm k6 run /scripts/tests/smoke.js
```

**Your gate:**

- [ ] Run it yourself on Windows through Docker Desktop. Read the full k6 summary. Find
      http_req_failed, the p(95) per step and the checks rate.
- [ ] After the run, search the server for the run tag: nothing left.

---

## Step 7: Load test · Gates G4, G6

**Ask the agent:**

```text
Write tests/load.js from the test plan: requireLocalServer(), setup seeds 20 patients,
ramp to 10 users, hold 2 minutes, ramp down; thresholds from config. Save a JSON summary
to reports/.
```

**Your gate:**

- [ ] Run it. Does it pass? If a check fails, **don't let the agent loosen the threshold or
      the check.** Go to Step 8.

---

## Step 8: Investigate a surprising failure · Your decision

**Why:** in the finished project, the very first load run had 7% of searches come back empty,
with no server errors at all. That's the kind of result an agent might wave away ("transient")
or "fix" by retrying.

**Ask the agent:**

```text
35 of 505 patient searches returned an empty Bundle, all in the first minute, with no HTTP
errors. Don't change any code. Form hypotheses, then design a small manual experiment with
plain HTTP requests (no k6) that would confirm or rule out each one. Show me the steps first.
```

**Your gate (you run the experiment and decide):**

- [ ] Run the experiment yourself. In the finished project it showed HAPI **reuses identical
      search results for 60 seconds**: a search repeated within a minute returns the old result,
      even if patients were deleted or added in between. `Cache-Control: no-cache` or waiting
      61 seconds gives fresh results.
- [ ] Decide: bug, configuration, or test design? (Here: a configuration behaviour with a real
      clinical risk, a newly registered patient not showing up in a search for up to a minute.)
- [ ] Decide the test change: each run uses its own family name with the run tag, so a run
      never meets another run's cached search. The finding stays documented as **FND-001**.
- [ ] Write it up with reproducible steps, risk, and fix options.

---

## Step 9: Stress and spike · Gates G4, G6

**Ask the agent:**

```text
Write tests/stress.js (steps of 10, 20, 40, 60 users, each held a minute) and tests/spike.js
(1 minute at 2 users, jump to 50 in 10 seconds, hold 30 s, back to 2, then a 1 minute recovery
at 2 users) with requireLocalServer() and my thresholds.
```

**Your gate:**

- [ ] For stress, look at p(95) **per stage**, not only the overall number. The point is to
      see where response times start climbing.
- [ ] For spike, look at the minute **after** the spike. Did response times recover?
- [ ] If stress shows no strain at all (the finished project saw none at 60 users), say so
      honestly. It means the breaking point is higher; finding it needs a bigger profile. Don't
      claim a limit you didn't find.

---

## Step 10: Interpret the numbers honestly · Your decision

**Ask the agent:**

```text
Draft docs/TEST_RESULTS.md from the four JSON summaries: a table per test (peak users,
requests, error rate, p(95) overall and per step, pass/fail), then plain-language notes on
what the numbers do and don't show. Include the test environment (same machine, no network).
Don't round or estimate anything; use the summary values.
```

**Your gate:**

- [ ] Every number matches a JSON summary. Spot-check five.
- [ ] Limits are stated: one machine, no network delay, a small test database, default HAPI
      settings. These numbers compare runs; they aren't production capacity.
- [ ] Warm-up is explained (the first smoke run is slower than later tests).

---

## Step 11: CI, light tests only · Gates G5, G6

**Ask the agent:**

```text
Add .github/workflows/load-tests.yml: HAPI as a service container, wait for /metadata, then
run smoke and load on every push. Stress and spike only on manual trigger
(workflow_dispatch) with a choice input. Upload the JSON summaries as artifacts.
```

**Your gate:**

- [ ] Shared CI runners are noisy, so CI thresholds should be the same or looser than local,
      never tighter. Decide and log.
- [ ] Heavy tests don't run on every push.
- [ ] Trigger stress manually once from the Actions tab and watch it.

---

## Step 12: Prove the thresholds bite · Gates G7, G8

**Ask the agent:**

```text
One at a time: set the load test's p(95) threshold to 1 ms; make the create step send an
invalid Observation (missing code); point the search at a family name that doesn't exist;
remove think time. Run each, tell me which threshold or check fails and k6's exit code, undo.
```

**Your gate:**

- [ ] Each change turned the run red with a non-zero exit code (that's what fails CI).
- [ ] Removing think time is interesting: does it fail, or just show how much faster requests
      arrive? Write down what you learned.
- [ ] README numbers match TEST_RESULTS. Publish checklist, push, green CI.

---

## Common agent mistakes on this project

- No guard on the target, so a "quick test" hits a public server.
- No think time, so 10 "users" behave like 1,000.
- Reporting averages instead of percentiles.
- One overall threshold, hiding a slow step behind fast ones.
- Calling an unexplained failure "transient" and adding a retry.
- Loosening thresholds until the test passes.
- Presenting laptop numbers as production capacity.

## What stays yours

- Never load testing a server you don't own.
- What "fast enough" and "realistic load" mean.
- Investigating surprises instead of smoothing them over.
- How honestly the numbers are presented.

## Try it yourself

- Grow the stress profile until something breaks, and describe what breaks first.
- Change HAPI's `reuse_cached_search_results_millis` to 0, rerun, and compare speed vs freshness.
- Add an Appointment booking step and set its own threshold.
