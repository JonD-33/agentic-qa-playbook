# Project 4: Synthea Patient Data Pipeline

**Finished example:** [JonD-33/synthea-patient-data-pipeline](https://github.com/JonD-33/synthea-patient-data-pipeline)
**Difficulty:** medium · **Language:** Python (pandas, SQLite) · **Steps:** 13

## What you're building

A pipeline that takes raw synthetic patient records, cleans them, checks their quality, and
reports the numbers a hospital quality team watches: **30-day readmission rate**, length of
stay, emergency visits and chronic disease rates. Every rule is tested, and the headline rate is
calculated twice, in pandas and in SQL, to prove it's right.

**New compared with earlier projects:** there's no spec that tells you the right answer. The
"rules" are **definitions you choose**, and the risk is a number that looks plausible and is
wrong. An agent will happily produce a confident 19.4% from a buggy join. This project is about
building enough independent evidence that you'd stand behind a number.

## Learn this first

- **Numerator and denominator.** Every rate is a fraction. Most rate bugs are in who's on the
  bottom, not the top.
- **30-day readmission:** a hospital discharge followed by another hospital admission within
  30 days. Medicare's version (the CMS Hospital-Wide Readmission measure) leaves out
  **planned** readmissions such as scheduled chemotherapy, and adjusts for how sick patients
  are. Read the CMS measure overview so you know what you're simplifying.
- **Data quality problems:** duplicates, impossible dates, orphan rows (a visit for a patient
  who isn't in the patient list), overlapping stays (a ward-to-ICU transfer recorded as two
  encounters).
- **Direct identifiers:** names, SSNs, addresses. Even in synthetic data, practise stripping
  them first.
- **pandas basics:** reading CSVs, `merge`, `groupby`, date handling. You need to read the
  agent's pandas well enough to spot a wrong join.
- **Synthea:** generates realistic fake patients. Its CSV columns are documented on the Synthea
  GitHub wiki ("CSV File Data Dictionary").

**Self-check:** a patient is discharged 1 March and admitted again 31 March. Readmitted within
30 days? (Day 30 if 1 March is day 0: yes, if your definition says "day 0 to day 30". Your
definition has to say.)

---

## Step 1: Brief and data · Gate G1

**You do:**

- Generate data with Synthea yourself (Java required), with fixed seeds so it's repeatable:
  `java -jar synthea-with-dependencies.jar -s 42 -cs 42 -p 1000 ... --exporter.csv.export=true`.
- Keep only the tables you need (patients, encounters, conditions), gzipped.
- Write `data/README.md`: build, command, seeds, date generated, rows per file.
- Brief: measures to report, out of scope (risk adjustment, the CMS planned-readmission
  algorithm, other Synthea tables), runtime (Python 3.10+, pandas, matplotlib).

**Your gate:**

- [ ] Someone else could regenerate exactly the same data from your README.
- [ ] Repo stays small (gzipped, only the needed tables).

---

## Step 2: Write the definitions before any code · Gate G3 (most important)

**Why:** in a data project, the definitions are the spec. If they're vague, the agent fills the
gaps with guesses, and every guess changes the number.

**Ask the agent:**

```text
Draft docs/METRICS.md. For each measure (30-day readmission, length of stay, emergency visits
per 1,000 in the last 12 months, type 2 diabetes and hypertension prevalence in living adults),
state exactly: the data end date, the measurement period, the denominator rule by rule, the
numerator, how day counts work (is discharge day 0 or 1?), how overlapping stays are handled,
who is excluded and why. Where our definition differs from the CMS measure, say how. List any
choice you're unsure about as a question for me. No code.
```

**Your gate (you decide each one, then log it):**

- [ ] Discharge date is day 0; a readmission is day 0 to day 30.
- [ ] Overlapping or touching inpatient encounters are one stay.
- [ ] Adults only (18 or older on the discharge date).
- [ ] Patients who die in hospital are left out of the denominator.
- [ ] Only discharges with a full 30 days of follow-up before the data end date count.
- [ ] Confidence interval method named (the finished project uses Wilson).
- [ ] You could compute the rate by hand for five made-up patients using only this document.

---

## Step 3: Plan · Gate G2

**Ask the agent:**

```text
Read docs/BRIEF.md and docs/METRICS.md. Propose a pipeline with separate stages: load (read
every column as text first), clean (with a log of every change), quality checks (must pass
before any rate is reported), metrics, an independent SQL cross-check of the readmission
rate, and a report with charts. Also a module that plants known problems in a copy of the
data for testing. Say what each stage's input and output is. No code.
```

**Your gate:**

- [ ] Loading as text first is in the plan (pandas silently converts types otherwise: IDs with
      leading zeros, dates, "NA" strings).
- [ ] Cleaning writes a log. Nothing is dropped silently.
- [ ] The SQL cross-check shares **no code** with the pandas version. That's what makes it
      independent.

---

## Step 4: Cleaning rules, one test each · Gates G4, G5, G6

**Ask the agent:**

```text
Draft the cleaning rules as a test table first (tests/test_clean.py), one test per rule, each
with a tiny hand-made DataFrame holding one good row and one bad row: identifier columns
removed and logged; headers lower-cased and values trimmed; exact duplicate rows; same ID with
conflicting values; blank or impossible birth date (31 Feb); birth date in the future; death
before birth; gender variants (male, " f ") standardised, X or blank set to missing not guessed;
encounter for an unknown patient; encounter that ends before it starts; unknown encounter class.
Plus one test that rows removed equals rows logged as removed. Show them failing.
```

**Then:** "Write `pipeline/clean.py` to pass these without changing any test."

**Your gate:**

- [ ] Each test's tiny DataFrame is small enough to read in a glance.
- [ ] "Set to missing, not guessed": an agent may map `X` to `M` or `F`. That's inventing data.
- [ ] Run the suite yourself, commit.

---

## Step 5: Known-answer testing with planted problems · Gates G4, G6

**Why:** unit tests prove each rule on tiny data. This proves the cleaner on realistic data,
by planting problems you know about and checking it finds exactly those.

**Ask the agent:**

```text
Write pipeline/messy.py: copy the raw data and plant a fixed, seeded set of problems (some of
each kind the cleaner handles), and write down exactly how many of each it planted. Then write
tests/test_known_answer.py: run the cleaner on the messy copy and check it reports exactly the
planted counts rule by rule, plus any rows that become orphans when their patient is removed,
and nothing else.
```

**Your gate:**

- [ ] The planting is seeded (same problems every run).
- [ ] "Exactly", not "at least". A cleaner that removes too much is as wrong as one that
      removes too little.
- [ ] Orphans are handled: removing a patient makes that patient's encounters orphans; the test
      must count those separately.

---

## Step 6: Data quality checks · Gates G4, G6

**Ask the agent:**

```text
Write pipeline/quality.py with checks that must pass on cleaned data before any rate is
reported: unique patient IDs, no encounters for unknown patients, no stop before start,
no future dates, no identifier columns, gender only M/F/missing, and so on. Each check has a
test that feeds it data breaking only that check. The pipeline exits with code 1 if any check
fails.
```

**Your gate:**

- [ ] Run the pipeline on deliberately bad data: does it stop with a clear message?

---

## Step 7: Readmission boundary tests · Gate G4 (you write the expected answers)

**Why:** this is the headline number. The boundary tests are worth writing with the agent
line by line.

**Ask the agent:**

```text
Write tests/test_readmission.py with hand-made patients and encounters for each boundary in
METRICS.md: next admission on day 1, day 30, day 31; discharged in the morning and back the
same evening (day 0); ward to ICU transfer (overlapping) is one stay; back-to-back encounters
are one stay; patient turning 18 on discharge day counts; 17-year-old doesn't; patient who
dies in hospital is excluded; last discharge with exactly 30 days of follow-up counts, 29
doesn't. For each, write the expected numerator and denominator in a comment, worked out from
METRICS.md. Don't write the metric code yet.
```

**Your gate:**

- [ ] Check every expected value against METRICS.md yourself. This is where you, not the
      agent, decide what's right.
- [ ] They fail now.

---

## Step 8: Metrics code · Gates G5, G6

**Ask the agent:**

```text
Write pipeline/metrics.py so the readmission tests pass, then add length of stay, emergency
visits per 1,000 and prevalence, with tests for each. Don't change any test.
```

**Your gate:**

- [ ] Read the merge and groupby lines carefully. Ask: "What happens to a patient with no
      encounters? With two stays on the same day?"
- [ ] Run on the real data. Are the numbers plausible? (A length of stay of 120 means hours,
      not days.) Write plausible ranges into a test (`tests/test_real_data.py`).

---

## Step 9: Independent SQL cross-check · Gates G4, G6

**Ask the agent:**

```text
Write pipeline/sql_check.py: load the cleaned tables into SQLite in memory and calculate the
readmission rate in SQL only, from METRICS.md, sharing no code with metrics.py. Add tests that
both versions agree on every hand-made case in test_readmission.py and on the full data.
```

**Your gate:**

- [ ] Open `sql_check.py` and confirm it doesn't import from `metrics.py`.
- [ ] If they disagree, **don't let the agent "fix" one to match the other.** Find out which is
      wrong, using a hand-made case. Both could be.

---

## Step 10: Read the result like an analyst · Your decision

**Ask the agent:**

```text
Break the readmission rate down by age group and by the reason for the index stay. Which
groups drive the rate? Explain anything surprising. Don't change the definitions.
```

**Your gate:**

- [ ] In the finished project, 31 of 32 readmissions followed lung cancer treatment stays,
      which Synthea simulates as repeated admissions. The CMS measure would exclude these as
      planned. You decide how to report it: the finished project shows the headline rate and
      a second rate leaving out cancer stays, and explains the gap (FND-002).
- [ ] An agent may want to "fix" this by changing the definition. That's your call, not its.

---

## Step 11: Findings from your own rules · Your decision

The first cleaning rule removed "Death Certification" visits dated after death as impossible.
Synthea records them 2 to 14 days after death, and they're legitimate paperwork.

**Ask the agent:**

```text
List every encounter type that occurs after a patient's death date in the raw data, with
counts and how many days after death. Don't change anything.
```

**Your gate:**

- [ ] Decide whether each is a data error or real. Change the rule if needed, add a test that
      locks the decision in, and record it as a finding (FND-001 in the finished project).

---

## Step 12: Mutation check · Gate G7

**Ask the agent:**

```text
Plant these bugs one at a time, run the suite, report what fails, undo: 30-day window uses <
instead of <=; back-to-back encounters split into two stays; 18-year-olds left out; deaths in
hospital not excluded; exact duplicates not counted separately; death certification visits
removed; "male" not recognised as a gender; the same off-by-one (< instead of <=) in the SQL
version.
```

**Your gate:**

- [ ] All caught. If one isn't, it's a missing boundary test. Add it.

---

## Step 13: Report, CI and publish · Gate G8

**Ask the agent:**

```text
Write pipeline/report.py to produce reports/summary.md and charts. Add CI that runs the tests
on Windows and Linux AND re-runs the pipeline and fails if the committed report differs from
the fresh one. Draft README.md and docs/TEST_RESULTS.md from a fresh run.
```

**Your gate:**

- [ ] Every number in the README appears in `reports/summary.md` from a fresh run.
- [ ] The "report can't go stale" CI check works: change a number in the report by hand, push
      to a branch, watch CI fail.
- [ ] The README says clearly what the measure is **not** (not risk-adjusted, planned
      readmissions not excluded).

---

## Common agent mistakes on this project

- Letting pandas guess types (IDs lose leading zeros, dates become strings or vice versa).
- Joins that duplicate rows (one patient, many conditions) and inflate counts.
- Off-by-one on the 30-day window.
- Counting transfers as readmissions.
- Guessing missing values instead of leaving them missing.
- "Fixing" a disagreement between two calculations by copying one into the other.
- Changing a definition to make a surprising number go away.

## What stays yours

- Every definition in METRICS.md.
- Every expected value in the boundary tests.
- Whether a surprising number is a bug, a data quirk, or the truth.
- How the number is presented, including its limits.

## Try it yourself

- Add a no-show rate: what data would you need that Synthea doesn't have?
- Implement a simple version of the CMS planned-readmission exclusion and compare.
- Run the pipeline on a 10,000-patient Synthea population and check it still finishes.
