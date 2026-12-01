# Project 1: HL7 v2 Message Validator

**Finished example:** [JonD-33/hl7-message-validator](https://github.com/JonD-33/hl7-message-validator)
**Difficulty:** starter · **Language:** Python (standard library) · **Steps:** 12

## What you're building

A command-line tool that reads HL7 v2 hospital messages (admit, discharge, lab order, lab
result) and reports every problem with the exact field that's wrong, like `PID-7` or
`OBX[2]-5`. Plus a test suite that proves each rule works.

**Why it's a good first project with an agent:** the input is plain text, there's no server to
set up, and every rule is small and testable on its own. It's the cleanest place to practise
the loop: rule, test, code, check.

## Learn this first

You can't judge the agent's work without these. Spend an hour here before Step 1.

- **Message structure:** segments (lines) like `MSH`, `PID`, `PV1`, `OBR`, `OBX`; fields split by
  `|`, components by `^`, repetitions by `~`. Segments end with a carriage return `\r`.
- **MSH is special:** `MSH-1` is the `|` itself, so field numbers in MSH are off by one from a
  naive split. Agents get this wrong often.
- **Message types:** `ADT^A01` admit, `ADT^A03` discharge, `ADT^A04` register outpatient,
  `ADT^A08` update, `ORM^O01` order, `ORU^R01` result.
- **Data types:** `DT` date (`YYYY`, `YYYYMM`, `YYYYMMDD`), `TS` timestamp, `NM` number.
- **Code tables:** for example PID-8 sex (`F`, `M`, `O`, `U`, `A`, `N`), PV1-2 patient class
  (`I` inpatient, `O` outpatient, `E` emergency ...), OBX-11 result status (`F` final, `C`
  corrected, `P` preliminary ...).
- **Where to check facts:** the HL7 v2.5.1 standard (free with an HL7 account) or a reputable
  field reference such as Caristix's HL7 definition pages.

**Self-check:** can you read this line and say what each part means?

```text
OBX|1|NM|2345-7^Glucose^LN||182|mg/dL|70-99|H|||F
```

(Set ID 1, numeric value, LOINC code 2345-7 glucose, value 182 mg/dL, normal range 70-99,
flag High, status Final.) If you can, you're ready.

---

## Step 1: Write the brief · Gate G1 Scope

**Why this step:** the agent will build whatever you describe, and more. The brief is where
you say what "this project" is and isn't.

**You do (no agent yet):** copy [the project brief template](../templates/project-brief.md) to
`docs/BRIEF.md` and fill it in. Decide:

- Version: HL7 v2.5.1.
- Message types: the six above, no others.
- Runtime: Python 3.10+, standard library only (easy to install, nothing to audit).
- Out of scope: MLLP networking, ACK messages, escape sequences, Z-segments.

**Your gate:**

- [ ] Goal fits in one sentence.
- [ ] Out-of-scope list has at least four items.
- [ ] Version is named exactly.

---

## Step 2: Get a plan · Gate G2 Plan

**Ask the agent:**

```text
Read docs/BRIEF.md. Propose a plan for this project: the folders and files, what each one
does, and the order you'd build them in. Tests should come before or with each piece of code.
List every assumption you're making and any questions. Don't write any code yet.
```

**The agent should** propose something like: `parser.py` (split into segments and fields),
`rules.py` (tables of required segments and fields per message type), `validator.py` (run rules,
build a report), `cli.py` (command line), `samples/valid` and `samples/invalid`, and a `tests/`
folder with one file per layer.

**Your gate:**

- [ ] Parser comes first, then rules, then CLI. (Rules can't be tested before parsing works.)
- [ ] Rules are kept as data (tables) separate from the code that runs them. Easier to review.
- [ ] Nothing out of scope (no MLLP, no database, no web UI).
- [ ] Its questions are answered in the brief, or added to the [decision log](../templates/decision-log.md).

**If it goes wrong:** if the plan is one giant `validator.py`, ask it to split parsing from
rules from reporting and explain why each split helps testing.

---

## Step 3: Make the sample messages · Gate G3 Spec + G5

**Why this step:** samples are your test fixtures and your demo. Getting them right now saves
confusion later.

**Ask the agent:**

```text
Create five valid synthetic HL7 v2.5.1 messages in samples/valid/:
ADT^A01 admit, ADT^A03 discharge, ADT^A04 outpatient registration, ORM^O01 lab order,
ORU^R01 lab result with three OBX results using real LOINC codes (glucose, creatinine,
potassium). Use obviously fake data: patient Testpatient^Alex, facility GENHOSP, MRN 100234.
End segments with \r. For each file, write a short comment in your reply explaining every
segment and field you filled in. Don't write any code.
```

**The agent should** produce five small files and a field-by-field explanation.

**Your gate:**

- [ ] Read every line of every file. Use your self-check skills from "Learn this first".
- [ ] MSH-9 message type matches the file name and the segments present.
- [ ] LOINC codes are real: look up each one on [loinc.org](https://loinc.org) yourself.
- [ ] Units and reference ranges are plausible (glucose 70-99 mg/dL, not 70-99 mmol/L).
- [ ] Every value is obviously fake.
- [ ] Add a `.gitattributes` line `*.hl7 -text` so git doesn't change the `\r` line endings.

**If it goes wrong:** agents often invent LOINC codes that look real. Any code you can't find on
loinc.org gets replaced.

---

## Step 4: Parser tests first · Gate G4 Test-first

**Ask the agent:**

```text
Write pytest tests for a parser in hl7validator/parser.py (don't write the parser yet).
Cover: \r, \n and \r\n line endings; MSH field numbering (MSH-1 is the field separator,
MSH-2 is the encoding characters, MSH-9 is message type); components with ^; repetitions
with ~; custom separators read from MSH; a UTF-8 BOM at the start; empty input; input that
doesn't start with MSH. Put a comment on each test saying what it checks.
Run them and show me they fail because the parser doesn't exist.
```

**Your gate:**

- [ ] There's a specific test that `MSH-9` returns `ADT^A01` and not the field next to it.
      (Off-by-one in MSH is the classic bug.)
- [ ] Expected values are obvious from the input, not copied from a run.
- [ ] They fail with "module not found" or similar, not a syntax error in the test.

---

## Step 5: Write the parser · Gates G5, G6

**Ask the agent:**

```text
Write hl7validator/parser.py so the tests in tests/test_parser.py pass.
Don't change any test. Standard library only. Show me the diff and the test output.
```

**Your gate:**

- [ ] `git diff` shows only `parser.py` (and maybe `__init__.py`) changed.
- [ ] Run `.venv\Scripts\python.exe -m pytest tests\test_parser.py -v` yourself.
- [ ] Ask it to walk you through how `MSH-9` is found, line by line.
- [ ] Commit: `Add HL7 parser with tests`.

**If it goes wrong:** if a test still fails and the agent proposes changing the test, say no
and ask why the code doesn't meet it.

---

## Step 6: The rule list · Gate G3 Spec (the most important gate)

**Why this step:** every rule you check must come from the standard, not from the agent's
memory. This is where invented rules get caught.

**Ask the agent:**

```text
Draft docs/RULES.md: a table of every rule the validator will check. Columns: rule code
(like MISSING_SEGMENT or INVALID_DATATYPE), what it checks, the field(s), severity (error or
warning), and the source: the HL7 v2.5.1 chapter and table, or "design choice" if it's not
from the standard. Include required segments per message type, required fields, data types,
code tables (PID-8, PV1-2, OBX-11), and clinical safety rules like an inpatient with no bed
(PV1-2 = I with no PV1-3) or a final result with no value. If you're not sure a rule is in
the standard, mark it "unsure". Don't write code.
```

**Your gate:**

- [ ] Pick at least five rules and check them against the standard yourself.
- [ ] Every "unsure" is either confirmed by you or removed.
- [ ] Every "design choice" is one you agree with. Example: is an unknown HL7 version an error
      or a warning? (The finished project makes it a warning, because real feeds send 2.3 and 2.4.)
- [ ] Code tables match the standard exactly (a missing or extra code is a real bug).
- [ ] Record each design choice in the decision log.

**If it goes wrong:** if the agent cites a table number you can't find, ask it to quote the
text. If it can't, the rule goes.

---

## Step 7: Rule tests, one rule at a time · Gate G4

Repeat steps 7 and 8 for each group of rules (required segments, required fields, data types,
code tables, clinical rules). Don't do them all at once.

**Ask the agent (example for dates):**

```text
Write tests in tests/test_rules.py for INVALID_DATATYPE on PID-7 only.
Start each test from the clean ADT^A01 in tests/helpers.py and change only PID-7.
Cases: 19850412 valid; 20000229 valid (leap year); 19990229 invalid; 19850230 invalid;
19851345 invalid; 1985 valid; 198504 valid; "abc" invalid.
Each invalid test must check the code is INVALID_DATATYPE AND the location is PID-7.
Run them and show me which fail.
```

**Your gate:**

- [ ] "One test, one change" pattern: each test changes a single field of a clean message, so
      a failure points at one rule.
- [ ] Tests check the **location** too, not only that "something failed".
- [ ] Boundary values are there: day 28/29/30/31, month 12/13, leap years.

---

## Step 8: Make the rule tests pass · Gates G5, G6

**Ask the agent:**

```text
Implement the PID-7 date check in rules.py / validator.py so the new tests pass.
Don't change any test. Run the whole suite, not just the new tests.
```

**Your gate:**

- [ ] Whole suite passes, not only the new tests.
- [ ] The date check uses a real calendar check (Python's `datetime`), not a hand-rolled
      "day <= 31" that lets 30 February through.
- [ ] Commit after each rule group.

---

## Step 9: End-to-end sample tests and invalid samples · Gate G4, G6

**Ask the agent:**

```text
Create samples/invalid/: ten messages, each a copy of a valid sample broken in exactly ONE
way (bad birth date, missing PID, invalid sex code, inpatient without bed, final result with
no value, non-numeric NM result, segments out of order, missing control ID, discharge without
time, not HL7 at all). Then write tests/test_samples.py: every valid sample passes with no
warnings; every invalid sample fails with exactly its expected code and nothing else.
```

**Your gate:**

- [ ] Diff each invalid sample against its valid parent (`git diff --no-index`). Exactly one
      change each.
- [ ] "Nothing else" is really tested: an invalid sample that triggers a second, unexpected
      error must fail the test.

---

## Step 10: The command line · Gates G4, G6

**Ask the agent:**

```text
Write tests first, then cli.py. Behaviour: python -m hl7validator <files or folders>;
--json for machine-readable output; --strict makes warnings count as failures.
Exit codes: 0 all passed, 1 at least one failed, 2 no files or a file couldn't be read.
```

**Your gate:**

- [ ] Run it yourself on Windows PowerShell on both sample folders. Read the output as if
      you were an interface analyst: is it clear what's wrong and where?
- [ ] Check the exit code: `$LASTEXITCODE` after each run.

---

## Step 11: Prove the tests can fail · Gate G7

**Ask the agent:**

```text
Do a mutation check. One at a time: (1) turn off the OBX result checks, (2) turn off the
version check, (3) make the date check accept day 30 in February, (4) make PID-8 accept any
code. After each, run the suite and tell me how many tests fail, then undo the change.
Show me git diff at the end so I can see everything is undone.
```

**Your gate:**

- [ ] Every mutation made at least one test fail.
- [ ] If one survived, add the missing test (back to Step 7) and run that mutation again.
- [ ] `git diff` is empty at the end.
- [ ] Record the results in `docs/TEST_RESULTS.md`.

---

## Step 12: Docs, CI and publish · Gates G8

**Ask the agent:**

```text
Draft README.md, docs/TEST_PLAN.md and docs/TEST_RESULTS.md from the current code and a
fresh test run with coverage. Add .github/workflows/tests.yml: Windows and Ubuntu, Python
3.10 and 3.13, run pytest with coverage. README commands should be Windows PowerShell and
call .venv\Scripts\python.exe directly. Don't invent any numbers: every number must come
from the run you just did.
```

**Your gate:**

- [ ] Run the tests and coverage yourself; every number in the README matches.
- [ ] The "why it matters" section is something you'd say in your own words.
- [ ] Publishing checklist in [guide 6](../guides/06-git-with-an-agent.md).
- [ ] Push, then watch the first Actions run go green on all four jobs.

---

## Common agent mistakes on this project

- MSH field numbering off by one.
- Invented LOINC codes or code-table values.
- Date checks that accept 30 February.
- Tests that only check "is not valid" without checking which rule or field.
- Treating `\n` as the only segment ending (real messages use `\r`).
- Adding MLLP or a web UI nobody asked for.

## What stays yours

- Which rules matter and how serious each one is (error vs warning).
- Whether a rule is truly in the standard.
- What the output should look like for the person reading it.
- Every number you publish.

## Try it yourself

- Add `ADT^A02` (transfer) support: brief update, rules, samples, tests, mutation check.
- Add a rule that an `ORU` result's OBX-14 time isn't before the order time in OBR-7.
- Ask a fresh agent session to review the whole repo critically; decide which findings to act on.
