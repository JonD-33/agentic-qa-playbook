# Project 3: X12 Claims Validator (837P and 835)

**Finished example:** [JonD-33/x12-claims-validator](https://github.com/JonD-33/x12-claims-validator)
**Difficulty:** medium · **Language:** Python (standard library) · **Steps:** 13

## What you're building

A tool that reads **837P** professional claim files (a clinic billing a health plan) and **835**
remittance files (the plan explaining what it paid), and reports broken envelopes, missing
loops, totals that don't add up, payments that don't balance, bad dates and invalid NPIs, with
the exact segment and element that's wrong (`seg 21 CLM02`).

**New compared with Projects 1 and 2:** the rules are in long implementation guides you may not
have full access to, the files have nested loops, and much of the checking is **money math**.
Agents are very good at the shape of X12 and unreliable on the details, which makes this the
project where gate G3 (Spec) earns its keep.

It follows the same pattern as Project 1. If you've done that one, steps 4 to 9 will feel familiar.

## Learn this first

- **The envelope:** `ISA`/`IEA` (interchange), `GS`/`GE` (functional group), `ST`/`SE`
  (transaction set). Each opener has a control number its closer must repeat. `SE01` counts
  the segments from ST to SE inclusive. `ISA` is **fixed width** (106 characters) and defines
  the separators.
- **Versions:** 837P is `005010X222A1`; 835 is `005010X221A1`. `GS01` is `HC` for claims and
  `HP` for payments.
- **837P loops (simplified):** `2000A` billing provider → `2000B` subscriber → optional
  `2000C` patient → `2300` claim (`CLM`, `HI` diagnoses) → `2400` service lines (`LX`, `SV1`,
  `DTP*472`). The tree is held together by `HL` segments: ID, parent ID, level code.
- **Claim math:** `CLM02` (claim total) should equal the sum of the line charges (`SV102`).
  `SV107` diagnosis pointers point at positions in the `HI` list.
- **835 balancing:** for each service line, charge − paid = sum of `CAS` adjustments. Same at
  claim level (`CLP03` − `CLP04`). Total payment `BPR02` = sum of claim payments − provider
  adjustments (`PLB`).
- **NPI:** 10 digits, last one a Luhn check digit computed with the `80840` prefix.
- **Where to check facts:** the X12 implementation guides (TR3s) are paid documents. Free,
  reliable sources: CMS's companion guides, your state Medicaid companion guides, and payer
  companion guides, which repeat many TR3 rules. Note in the decision log which source each
  rule came from.

**Self-check:** a claim has `CLM*PT1001*150` and two lines `SV1*HC:99213*100` and
`SV1*HC:87880*55`. What's wrong? (Lines add to 155, claim says 150: `CLAIM_TOTAL_MISMATCH`.)

---

## Step 1: Brief · Gate G1

**You do:** fill in the brief. Key decisions:

- 837P (`005010X222A1`) and 835 (`005010X221A1`) only. Not 837I, not 837D.
- No lookups against the full CPT or ICD-10 code sets (licensing, size). Format checks only.
- No 999/277CA acknowledgements, no sending files.
- Standard library only.
- Data: fake names (`TESTPATIENT, ALEX`), placeholder tax IDs (`999999999`), 555 phones, and
  made-up NPIs that still have a valid check digit.

**Your gate:**

- [ ] You've written down which public sources you'll trust for rules.

---

## Step 2: Plan · Gate G2

**Ask the agent:**

```text
Read docs/BRIEF.md. Propose the module layout and build order. I expect separate modules for
parsing (separators from ISA), envelope checks, 837P loops and rules, 835 loops and balancing,
value checks (amounts, dates, NPI, ICD-10 format), and reporting. Tests with each module.
List assumptions and questions. No code.
```

**Your gate:**

- [ ] Envelope checks are separate from claim rules (one bad control number shouldn't hide
      behind 30 claim errors).
- [ ] Value checks (dates, NPI, amounts) are their own module, so they're unit-tested once and
      reused.
- [ ] Money is handled with `Decimal`, not `float`. Ask: "How will you avoid floating-point
      errors in amounts?" If the answer is `round()`, push back.

---

## Step 3: Samples, built and explained · Gates G3, G5

**Why:** you need to understand each sample line by line before trusting any test built on it.

**Ask the agent:**

```text
Create samples/valid/837p_office_visit.x12: one claim from MAPLE STREET CLINIC to ACME HEALTH
PLAN, patient TESTPATIENT ALEX, two service lines with diagnosis pointers, all values fake.
Then create samples/valid/835_remittance.x12 that pays that exact claim, with a CAS adjustment
on one line. Put one segment per line. In your reply, annotate every segment: which loop it's
in, what each element means, and show the balancing math for the 835 by hand.
```

**Your gate:**

- [ ] Do the math yourself on paper: claim total, each 835 line balance, claim balance, BPR02.
- [ ] Count the segments from ST to SE yourself; it must equal `SE01`.
- [ ] Check each NPI's check digit with an online NPI Luhn calculator (or by hand once, to learn it).
- [ ] Check ISA is exactly 106 characters.
- [ ] ICD-10 codes used are real (look them up on the CMS ICD-10 lookup).

**If it goes wrong:** agents often get `SE01` wrong by one and pad ISA incorrectly. Both are
exactly the bugs your validator must catch, so the sample must be perfect.

---

## Step 4: Parser tests, then parser · Gates G4, G5, G6

**Ask the agent:**

```text
Tests first: tests/test_parser.py for reading separators from ISA (element, component,
segment terminator, repetition), segments on one line or one per line, whitespace and CRLF
between segments, unusual separators like | and >, empty input and non-X12 input.
Show me them failing. Then write x12validator/parser.py to pass them without changing tests.
```

**Your gate:**

- [ ] Separators come from fixed ISA positions, not assumed to be `*` and `~`.
- [ ] Run the whole suite yourself; commit.

---

## Step 5: The rule list · Gate G3 (most important)

**Ask the agent:**

```text
Draft docs/RULES.md as a table: rule code, level (envelope / 837P / 835 / value), what it
checks, segment and element, severity, and source (the TR3 section or a named companion
guide, or "design choice"). Mark anything you aren't sure is in the 5010 guides as "unsure".
Include: control number matches, SE/GE/IEA counts, ISA format, required loops, HL sequence
and parents, claim total, diagnosis pointers, ICD-10 format, NPI check digit, dates (real,
not future, not before birth), 835 service/claim/payment balancing, claim status codes,
adjustment group codes, patient responsibility. No code.
```

**Your gate:**

- [ ] Check at least eight rules against a public companion guide.
- [ ] Every "unsure" is resolved by you or removed.
- [ ] Decide severities yourself. Example: is a service date in the future an error? (Payers
      reject it, so yes.)
- [ ] Decide what "the future" means: future compared with what? (The finished project uses the
      file's own creation date in GS04, so tests don't break as real time passes.) Log it.

---

## Step 6: Value checks · Gates G4, G5, G6

**Ask the agent:**

```text
Tests first, then x12validator/values.py, for: amounts (valid decimals, no more than 2
places, negatives allowed only where the guide allows); dates CCYYMMDD (leap day 20000229
passes, 19990229 fails); times HHMM (2359 passes, 2400 fails); NPI check digit (a known-good
NPI passes, the same with the last digit changed fails); ICD-10 format. Use Decimal for money.
```

**Your gate:**

- [ ] The NPI test values: work one out by hand, or use the CMS-published check-digit example.
      Don't accept an NPI the agent says is valid without checking.
- [ ] Boundary values on both sides of every limit.

---

## Step 7: Envelope checks · Gates G4, G5, G6

**Ask the agent:**

```text
Tests first, then envelope.py: ISA13 = IEA02, GS06 = GE02, ST02 = SE02, SE01 segment count,
GE01 transaction count, IEA01 group count, missing trailers, GS01 fits ST01 (HC for 837, HP
for 835), ST03 = GS08 version, duplicate control numbers. One test per rule, each changing
one element of the valid sample.
```

**Your gate:**

- [ ] A missing `SE` produces one clear error, not a cascade of 20.
- [ ] Error locations name the segment number and element (`seg 34 SE01`).

---

## Step 8: 837P loops and claim rules · Gates G4, G5, G6

Do this in two passes: loops first, then claim rules.

**Ask the agent (pass 1):**

```text
Tests first, then claims.py: required loops (2000A/2010AA billing provider, 2000B/2010BA
subscriber, 2010BB payer, 2300 claim with HI, 2400 lines), optional 2000C patient, HL IDs
count up from 1, each HL points at the right parent, HL level codes (20, 22, 23) are in a
valid order.
```

**Ask the agent (pass 2):**

```text
Tests first, then the claim rules: CLM02 = sum of SV102 (use Decimal), SV107 pointers point at
diagnoses that exist in HI, at least one diagnosis, service dates real and not after GS04 and
not before the patient's birth date, duplicate claim IDs in one file.
```

**Your gate:**

- [ ] Try a file with two subscribers, a dependent patient and more than one claim (the
      finished project has `837p_family_claims.x12`). Does every claim get checked, or only
      the first?
- [ ] Ask the agent to trace one claim through the HL tree out loud, using real segment numbers.

---

## Step 9: 835 balancing · Gates G4, G5, G6

**Why:** balancing errors are exactly what stops a clinic's payment posting automatically.

**Ask the agent:**

```text
Tests first, then remittance.py. Treat balancing as a decision table: break the service
level only, then the claim level only, then the payment total only, and check each failure
shows up at that level and no other. Rules: SVC02 - SVC03 = sum of CAS at that line; CLP03 -
CLP04 = sum of claim and line adjustments; BPR02 = sum of CLP04 - PLB adjustments; CLP05 =
sum of PR (patient responsibility) adjustments; claim status codes and CAS group codes from
the guide's code lists.
```

**Your gate:**

- [ ] Work one decision-table row by hand.
- [ ] A sample with a provider adjustment (`PLB`) is included and balances.
- [ ] One broken level doesn't trigger errors at the other two.

---

## Step 10: Invalid samples and end-to-end tests · Gates G4, G6

**Ask the agent:**

```text
Create samples/invalid/ files, each a valid sample broken in exactly ONE way: one per major
rule (claim total mismatch, invalid NPI, missing payer loop, HL out of sequence, bad diagnosis
pointer, wrong segment count, control number mismatch, bad ISA padding, future service date,
birth after service, service/claim/payment out of balance, wrong functional group, invalid
claim status, not X12 at all). Then tests/test_samples.py: valid files pass with no warnings;
each invalid file fails with exactly its expected code and nothing else.
```

**Your gate:**

- [ ] `git diff --no-index` each invalid file against its parent: one change each.
- [ ] A change that breaks two things (for example changing an amount without fixing a total)
      is a sample bug. The test should expose it.

---

## Step 11: CLI · Gates G4, G6

Same as Project 1: tests first, then `--json`, `--strict`, exit codes 0/1/2, folder search for
`.x12`, `.edi`, `.837`, `.835`.

**Your gate:**

- [ ] Run it on every sample in PowerShell. Read the messages as a billing analyst would: do
      they say what's wrong and by how much? ("charge 55.00 − paid 40.00 = 15.00, but its
      adjustments add up to 10.00" is useful; "balance error" is not.)

---

## Step 12: Mutation check · Gate G7

**Ask the agent:**

```text
One at a time: switch off the claim total check; make the NPI check always pass; make SE01
off by one accepted; switch off claim-level balancing; compare money with float instead of
Decimal. Run the suite after each, report failures, undo. Show me git diff at the end.
```

**Your gate:**

- [ ] Every mutation caught. The float one is interesting: if nothing fails, add a test with
      amounts like `0.10 + 0.20` that exposes it.
- [ ] Record results in `docs/TEST_RESULTS.md`.

---

## Step 13: Docs, CI, publish · Gate G8

As in Project 1. Add a **Limits** section to the README that says honestly what isn't checked
(837I/D, full code sets, situational rules, acknowledgements).

**Your gate:**

- [ ] Numbers match a fresh run. Push. Green CI on all four jobs.

---

## Common agent mistakes on this project

- `SE01` count off by one; ISA padding wrong.
- `float` for money.
- Inventing element positions (for example confusing `CLP03` and `CLP04`).
- Hard-coding `*` and `~` as separators.
- Checking only the first claim in a multi-claim file.
- "Future date" compared with today's date, so tests fail next year.
- Claiming a rule is "required by HIPAA" when it's a payer-specific companion-guide rule.

## What stays yours

- Which source you trust for each rule.
- Severity, and what "future" or "before birth" means.
- Every balancing example, worked by hand once.
- The Limits section: being honest about what this doesn't check.

## Try it yourself

- Add 837I (institutional) for a hospital stay: new loops, new codes, same pattern.
- Generate a 999 acknowledgement for a file with errors.
- Feed the 835 into a tiny "auto-post" script and show which balancing errors stop it.
