# 2. The human-in-the-loop gates

A **gate** is a checkpoint the agent can't pass on its own. You check something, decide, and
only then does work move on. Every project in this playbook uses the same eight gates. The
project walkthroughs tell you which gate each step ends at.

| Gate | When | The question you answer |
|---|---|---|
| G1 Scope | Before anything | Do I know exactly what's in and out? |
| G2 Plan | Before any code | Is this plan sensible, small enough, and in the right order? |
| G3 Spec | Before writing rules or tests | Is every rule backed by a real source, not the agent's memory? |
| G4 Test-first | Before the code that makes tests pass | Do these tests describe the right behaviour, and do they fail now? |
| G5 Diff review | Before every commit | Do I understand every line, and did it only change what I asked? |
| G6 Run it yourself | Before calling a step done | Does it work on my machine, with my own eyes? |
| G7 Can the tests fail? | Once a feature is done | If I break the code on purpose, do the tests catch it? |
| G8 Publish | Before push or merge | Is it honest, safe and clean enough for anyone to read? |

## G1 Scope

**You decide:** what the project does, which standard and version, what's out of scope.

**Check:**

- You can state the goal in one sentence.
- You've written an **out of scope** list. Agents expand scope; this list is how you push back.
- You've named the exact version of the standard (HL7 v2.5.1, X12 005010X222A1, FHIR R4).

**Done when:** the [project brief](../templates/project-brief.md) is filled in.

## G2 Plan

**The agent does:** proposes files, structure and build order. No code yet.

**Check:**

- Each step is small enough to review in 15 minutes or less.
- Tests come before or alongside code, not "at the end".
- Nothing out of scope sneaked in.
- It asked questions where the brief was unclear. If it asked none, ask it what it assumed.

**Done when:** you've replied "approved" or sent back a corrected plan.

## G3 Spec

**The agent does:** lists the rules it plans to check, each with the source it came from.

**Check:**

- Every rule names a source: a section of the standard, an implementation guide, a vendor doc,
  or "my own judgement" (which you then decide on).
- Spot-check at least three rules against the real source yourself.
- Anything the agent can't source goes on a "check later" list, not into the code.

**Done when:** you have a rule list (for example `docs/RULES.md`) you'd defend to a colleague.

**Why it matters:** this is where agents do the most damage in healthcare work. A made-up
rule turns into a test, the test passes, and now a wrong rule looks proven.

## G4 Test-first

**The agent does:** writes the tests for the next piece before the code that makes them pass.

**Check:**

- Each test name says the behaviour in plain words (`test_birth_date_feb_30_is_rejected`).
- The expected values come from the spec or your own working out, not from running the code.
- Run them: **they should fail** now, for the right reason (missing function, wrong result),
  not because of a typo or import error.

**Done when:** you've seen the new tests fail for the right reason.

## G5 Diff review

**The agent does:** makes the change and shows you the diff (`git diff`).

**Check:** use the [review checklist](../templates/review-checklist.md). The short version:

- Only the files you expected changed.
- No test was weakened, skipped, or had its expected value changed to match the output.
- No real-looking patient data, no secrets, no hard-coded paths from someone's machine.
- You understand every line. If you don't, ask the agent to explain it, then decide.

**Done when:** you could explain this change to a friend, line by line, without notes.

## G6 Run it yourself

**You do:** run the tests and the tool on your own machine. Don't take the agent's word for
"all tests pass".

**Check:**

- The full test suite passes, not only the new tests.
- The tool does what a user would expect on a real input (a sample file, a live test server).
- Output and error messages make sense to a person.

**Done when:** you've seen it work, not been told it works.

## G7 Can the tests fail?

A test suite that never fails is worthless. This gate proves yours can.

**The agent does (or you do):** breaks the code on purpose, one change at a time. For example,
turn off one rule, flip a `<` to `<=`, return a hard-coded value. This is called a
**mutation check**.

**Check:**

- Every deliberate bug makes at least one test fail.
- If a bug survives, a test is missing. Add it, then try the bug again.
- Undo every deliberate bug (`git diff` should be empty afterwards).

**Done when:** you've recorded which bugs you planted and which tests caught them.

## G8 Publish

**You do:** the final read before anything goes public.

**Check:**

- README claims match reality: test counts, results, what's supported. Run the numbers again.
- Every finding is written so someone else could reproduce it.
- No real data, no secrets, no tokens, no private file paths (search for them).
- Commit author is the name you want public.
- CI is green on GitHub, not only on your machine.

**Done when:** you push, and you watch the first CI run go green.

Next: [Prompts that work](03-prompts-that-work.md)
