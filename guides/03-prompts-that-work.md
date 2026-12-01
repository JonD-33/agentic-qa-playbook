# 3. Prompts that work

Good prompts for coding agents aren't clever. They're specific. A good one reads like a ticket
you'd hand a new colleague.

## The five parts of a step prompt

1. **Context:** what project, what's already done. ("Read `docs/RULES.md` and `tests/test_parser.py`.")
2. **The one task:** a single, small outcome.
3. **Limits:** what not to touch, what not to add, which version of the standard.
4. **Done means:** how you'll check it. Tests that pass, a file that exists, output that matches.
5. **Stop point:** when to stop and show you, instead of carrying on.

The [step prompt template](../templates/step-prompt.md) has these as blanks to fill in.

## Weak vs strong

**Weak:**

```text
Write tests for the HL7 validator.
```

**Strong:**

```text
Context: hl7validator/parser.py is done and tested. docs/RULES.md lists rule R-07:
PID-7 (date of birth) must be a valid HL7 DT value: YYYY, YYYYMM or YYYYMMDD.

Task: write pytest tests for R-07 only, in tests/test_rules.py.
Start each test from the clean ADT^A01 message in tests/helpers.py and change only PID-7.

Cover: a normal date, the leap day 20000229 (valid), 19990229 (invalid), 19850230 (invalid),
19851345 (invalid), the partial dates 1985 and 198504 (valid), and an empty value.

Limits: don't change the validator code. Don't add other rules.

Done means: the tests run and the invalid cases FAIL right now, because R-07 isn't written yet.

Stop and show me the test file and the pytest output before doing anything else.
```

The strong prompt gives the agent no room to invent scope, tells it where the expected values
come from, and puts a gate (G4) right in the request.

## Useful phrases

| Phrase | What it prevents |
|---|---|
| "Don't write code yet." | Jumping ahead of the plan |
| "List your assumptions." | Silent guesses |
| "Cite the section of the spec for each rule." | Invented rules |
| "If you're not sure, say so instead of guessing." | Confident wrong answers |
| "Change only `file.py`." | Scope creep, surprise refactors |
| "Don't change any existing test." | Tests bent to match broken code |
| "Stop and show me before ..." | Running past a gate |
| "Explain this to me like I'm new to it." | You approving what you don't understand |
| "What would make this test pass even if the code were wrong?" | Weak tests |

## When the agent gets it wrong

Be exact about what's wrong and stay on the same step:

```text
Two problems:
1. test_leap_day expects 20000229 to be invalid. 2000 is a leap year, so it's valid.
2. You changed the expected count in test_samples.py from 15 to 14. Put it back.
   If a sample now fails, tell me which one and why; don't change the test.
Fix only these two things and show me the diff.
```

Avoid "that's wrong, try again". The agent will try something different, not necessarily
something right.

## When to start a fresh session

Agents get worse as a conversation gets long: they forget early decisions and repeat mistakes.
Start a new session when:

- you finish a phase (for example parser done, rules next),
- the agent keeps making the same mistake after two corrections,
- it starts contradicting decisions you made earlier.

Before you do, ask it to update the [decision log](../templates/decision-log.md) so the new
session can pick up where this one left off.

Next: [Reviewing what the agent made](04-reviewing-agent-output.md)
