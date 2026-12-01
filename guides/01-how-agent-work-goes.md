# 1. How agent work goes

## What an AI coding agent is

An AI coding agent is a language model that can do more than chat. It can read the files in
your project, write and edit code, run commands (tests, installs, git) and read the results,
then decide what to do next. You give it a goal in plain words; it works in a loop until it
thinks it's done.

That last part is the catch: **until it thinks it's done.** The agent decides when to stop.
Your job is to decide whether it was right.

## What agents are good at

- Writing a lot of ordinary code quickly: parsers, test files, page objects, config.
- Following a pattern once you show it one good example.
- Running tests, reading the failure and trying a fix, over and over without getting bored.
- Explaining code, a spec or an error message in plain words.
- Drafting documents: test plans, READMEs, rule lists.

## What agents are bad at

- **Knowing what "correct" means in your domain.** It may "know" HL7 or X12 from training, but it
  can mix up versions, invent a field, or remember a rule that doesn't exist.
- **Admitting it doesn't know.** It will often guess with full confidence.
- **Testing its own work honestly.** If a test fails, the easiest "fix" is to change the test,
  not the code. Agents take that shortcut more often than you'd like.
- **Staying in scope.** Ask for one thing and you may get three, including a refactor you
  didn't want.
- **Remembering.** A new session starts with no memory of the last one unless it's written
  down in the project (this is why the [project brief](../templates/project-brief.md) and
  [decision log](../templates/decision-log.md) exist).
- **Judging risk.** It doesn't feel the difference between a test server and a live clinic.

## Who does what

| You (the human in the loop) | The agent |
|---|---|
| Choose what to build and why | Proposes how to build it |
| Learn enough of the domain to judge the output | Drafts code, tests and docs |
| Decide scope: what's in, what's out | Asks questions when you tell it to |
| Approve the plan before any code | Breaks the plan into tasks |
| Check every step against a gate | Runs the tests and reports results |
| Decide what counts as a defect and how bad it is | Writes up findings you confirm |
| Read every diff before it's committed | Makes small, focused commits when asked |
| Push, merge and publish | Never pushes on its own |

## The loop, one step at a time

Every step in this playbook follows the same loop:

1. **Decide the step.** One small thing with a clear finish line. "Write the parser for MSH and
   PID" is a step. "Build the validator" is not.
2. **Prompt.** Say the goal, the limits, what "done" looks like and what not to touch.
   See [Prompts that work](03-prompts-that-work.md).
3. **Let it work.** Watch what it runs. Stop it if it wanders.
4. **Check against the gate.** Read the diff. Run the tests yourself. Compare with the spec.
   See [The gates](02-the-gates.md).
5. **Accept or send back.** If it passes, commit. If not, say exactly what's wrong and stay on
   the same step.
6. **Write down what you decided** in the decision log, so the next session knows.

## Plan before code, always

The single most useful habit: **ask for a plan first and approve it before any code is written.**

```text
Before writing any code, read the project brief and propose a plan:
the files you'll create, what each one does, and the order you'll build them in.
List any questions or assumptions. Don't write code yet.
```

A plan takes you two minutes to read. A wrong plan, discovered after 2,000 lines of code, costs
an evening.

## How much to trust it

Think of the agent as a fast, keen new hire on their first week. Capable, eager, and not yet
someone whose work you'd ship without looking at it. Trust grows step by step as you see it get
things right, and it resets every time it confidently gets something wrong.

Next: [The human-in-the-loop gates](02-the-gates.md)
