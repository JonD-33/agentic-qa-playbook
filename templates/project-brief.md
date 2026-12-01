# Project brief

Give this page to the agent at the start of every session ("Read docs/BRIEF.md first").
Keep it in the repo, for example as `docs/BRIEF.md`, and update it when you decide something new.

## Goal (one sentence)

> Example: A Python command-line tool that checks HL7 v2.5.1 ADT, ORM and ORU messages and
> reports each problem with the exact field that's wrong.

## Standard and version

> Example: HL7 v2.5.1. Message types ADT^A01, A03, A04, A08, ORM^O01, ORU^R01 only.

## In scope

-
-

## Out of scope (the agent must not add these)

-
-

## Tech choices

> Language and version, test framework, allowed libraries.
> Example: Python 3.10+, standard library only at runtime, pytest and pytest-cov for tests.

## Platforms

> Example: Must run on Windows PowerShell and Linux. Commands in the README use PowerShell.

## Data rules

- Synthetic data only. No real patient information anywhere.
- Fake values: names like `Testpatient`, phones `555-01xx`, facility `GENHOSP`.
- (Add project-specific rules.)

## How we work

- Plan first. No code until the plan is approved.
- One small step at a time. Stop at the end of each step and show the diff and test output.
- Tests before code. Expected values come from the spec, not from running the code.
- Never change or weaken an existing test without asking.
- Never push to GitHub. Never add a dependency without asking.
- If you're unsure about a rule in the standard, say so; don't guess.

## Definition of done (whole project)

- [ ] Every rule in `docs/RULES.md` has at least one test.
- [ ] All tests pass on Windows and Linux in CI.
- [ ] Mutation check done and recorded.
- [ ] README, TEST_PLAN and TEST_RESULTS match a fresh run.
