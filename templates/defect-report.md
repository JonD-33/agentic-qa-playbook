# Defect report

One entry per confirmed defect, for example in `docs/TEST_RESULTS.md`. The agent can draft it;
you confirm every field before it goes in. (See step 11 of the
[OpenEMR walkthrough](../projects/05-openemr-playwright-tests.md).)

```text
ID:          FND-<number>
Title:       <What goes wrong, in one line a non-tester would understand.>
Found by:    <Test file and test name, or "manual">
Environment: <App version, browser, OS, test data set>

Severity:    <Critical / High / Medium / Low>   (decided by: me)
Why:         <One line: what could happen to a patient, to staff or to the data.>

Steps to reproduce (by hand):
  1. <...>
  2. <...>
  3. <...>

Expected:    <What should happen, and where that comes from (spec, requirement, common sense).>
Actual:      <What happened. Exact message or value.>
How often:   <Every time / N out of M runs>

Evidence:    <Screenshot, log line or trace file name.>
Root cause:  <If known. Mark it "guess" if it is one.>
Test status: <e.g. marked test.fail() with a comment naming this ID>
```

## Your gate before you accept it

- [ ] I followed the steps by hand and saw the defect myself.
- [ ] It's an app defect, not a test bug or a flaky environment.
- [ ] Severity and "Why" are my call, not the agent's.
- [ ] "Expected" points to a real source, not to what the agent assumed.
- [ ] Nothing in it looks like real patient data (names, dates of birth, MRNs).

## Severity guide

| Severity | Ask yourself |
|---|---|
| Critical | Could it lose, corrupt or mix up patient data, or show it to the wrong person? |
| High | Could it mislead staff into a wrong action, with no workaround? |
| Medium | Does a task fail or silently do nothing, but staff can notice and work around it? |
| Low | Cosmetic, or a small annoyance that doesn't change what anyone does. |
