# Agentic QA Playbook

A step-by-step guide to building healthcare test projects **with an AI coding agent**, while a
person stays in charge of every decision.

It walks through six projects, from a FHIR API test suite to an X12 claims validator. For each
one it breaks the work into small steps and says, at every step:

- **what you ask the agent to do** (with an example prompt),
- **what you check or decide** before you let it go on,
- **how you know the output is right** (a test result, a spec, a number you can verify yourself).

A passion project about a question I find fun: if agents can write most of the code, what does
good testing look like, and where does the human still matter most?

## The idea in one picture

```text
   You                         Agent                         You
 ┌──────────┐   prompt    ┌────────────────┐   output   ┌────────────────┐
 │ decide   │ ──────────▶ │ plan / write / │ ─────────▶ │ check against  │
 │ the step │             │ run / explain  │            │ the gate       │
 └──────────┘             └────────────────┘            └───────┬────────┘
      ▲                                                         │
      │                  pass: next step                        │
      └─────────────────────────────────────────────────────────┤
                         fail: say what's wrong, same step      │
                         ◀──────────────────────────────────────┘
```

The agent is fast and tireless. It is also confidently wrong now and then, and it can't know
what "right" means for a hospital unless you tell it. So every step ends at a **gate**: a check
only you sign off on.

## Start here

Read the guides in order. They're short, and every project guide leans on them.

| # | Guide | What it covers |
|---|---|---|
| 1 | [How agent work goes](guides/01-how-agent-work-goes.md) | The loop, what agents are good and bad at, your job vs the agent's |
| 2 | [The human-in-the-loop gates](guides/02-the-gates.md) | The eight checkpoints used in every project |
| 3 | [Prompts that work](guides/03-prompts-that-work.md) | How to ask for one small, checkable thing at a time |
| 4 | [Reviewing what the agent made](guides/04-reviewing-agent-output.md) | Reading diffs, spotting fake tests, checking against the spec |
| 5 | [Keeping patient data out](guides/05-keeping-patient-data-out.md) | Synthetic data only, what never goes in a prompt |
| 6 | [Git and GitHub with an agent](guides/06-git-with-an-agent.md) | Branches, small commits, nothing pushed without you |

## The six projects

Ordered from easiest to hardest. Each guide is a full walkthrough you can follow from an empty
folder to a finished repo with CI.

| # | Project | What it tests | Main skills | Guide |
|---|---|---|---|---|
| 1 | [hl7-message-validator](https://github.com/JonD-33/hl7-message-validator) | HL7 v2 hospital messages (ADT, ORM, ORU) | Parsing, rule tables, boundary values | [walkthrough](projects/01-hl7-message-validator.md) |
| 2 | [fhir-api-test-suite](https://github.com/JonD-33/fhir-api-test-suite) | A FHIR R4 server's REST API | API testing, fixtures, clean-up | [walkthrough](projects/02-fhir-api-test-suite.md) |
| 3 | [x12-claims-validator](https://github.com/JonD-33/x12-claims-validator) | 837P claims and 835 payments | Specs, money math, envelopes | [walkthrough](projects/03-x12-claims-validator.md) |
| 4 | [synthea-patient-data-pipeline](https://github.com/JonD-33/synthea-patient-data-pipeline) | Data cleaning and a readmission rate | Data quality, known answers, SQL cross-check | [walkthrough](projects/04-synthea-patient-data-pipeline.md) |
| 5 | [openemr-playwright-tests](https://github.com/JonD-33/openemr-playwright-tests) | A real EHR's screens, end to end | UI automation, page objects, flaky tests | [walkthrough](projects/05-openemr-playwright-tests.md) |
| 6 | [fhir-load-tests](https://github.com/JonD-33/fhir-load-tests) | How a FHIR server holds up under load | Performance testing, k6, safe targets | [walkthrough](projects/06-fhir-load-tests.md) |

## How each walkthrough is laid out

Every project guide has the same parts, so you always know where you are:

1. **What you're building** and why it matters in healthcare.
2. **Learn this first:** the domain knowledge you need to judge the agent's work. You can't
   review what you don't understand, so this part is not optional.
3. **The steps.** Each one has the same five boxes:
   - **Why this step**
   - **Ask the agent** (an example prompt)
   - **The agent should** (what a good answer looks like)
   - **Your gate** (what you check or decide before moving on)
   - **If it goes wrong** (the usual failure and how to steer)
4. **Common agent mistakes** on this kind of project.
5. **What stays yours:** the decisions an agent should never make for you.
6. **Try it yourself:** extensions to practise the loop on your own.

## Templates

Copy these into a new project and fill them in:

- [Project brief](templates/project-brief.md): the one page you give the agent at the start.
- [Step prompt](templates/step-prompt.md): the shape of a good single-step request.
- [Review checklist](templates/review-checklist.md): what to look at before you accept a change.
- [Decision log](templates/decision-log.md): where you record what you decided and why.
- [Defect report](templates/defect-report.md): how to write up a bug you found, with a severity guide.

## Ground rules used throughout

- **Synthetic data only.** No real patient information goes into a prompt, a file or a test.
- **Small steps.** One thing at a time, each one checked before the next.
- **Tests are evidence, not decoration.** A test that can't fail proves nothing.
- **Nothing leaves your machine without you.** You read the diff, you run it, you push.
- **Tool-neutral.** "The agent" means any AI coding agent that can read files, write code and
  run commands. The steps work the same whichever one you use.

## License

MIT
