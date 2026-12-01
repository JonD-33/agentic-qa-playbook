# 4. Reviewing what the agent made

Reviewing is the main job of the human in the loop. This guide is about **how** to review, so
it doesn't turn into scrolling and nodding.

## Read the diff, not the chat

The agent's summary ("I added tests for R-07 and fixed a small bug in the parser") is its
opinion. The diff is what actually happened.

```powershell
git status          # which files changed?
git diff            # what changed in them?
git diff --stat     # how big is the change?
```

Red flags in `git status`: files you didn't ask about, deleted files, new config files,
anything under `.github/`.

## The five things to look for in tests

Agent-written tests fail in predictable ways. Check every new test for these:

### 1. The test can't fail

```python
def test_validate_returns_report():
    report = validate(MESSAGE)
    assert report is not None      # true for any report, right or wrong
```

Ask: *if the code were wrong, would this still pass?* If yes, it's not a test.

### 2. The expected value came from the code

```python
assert claim_total == 147.50   # where did 147.50 come from?
```

If the agent ran the code and copied the answer into the test, the test only proves the code
does what it does. Expected values must come from the spec or from your own working out.
Ask the agent: "Show me how 147.50 is worked out from the sample, by hand."

### 3. The test was bent to pass

Look for changed expected values, new `skip` or `xfail` markers, loosened assertions
(`==` became `in`, exact counts became `>=`), or a widened tolerance. Any of these needs a
reason you agree with.

### 4. Too much mocking

If a test replaces the thing it's meant to test with a fake, it tests the fake. Mocking the
network in a unit test is fine. Mocking the validator inside a validator test is not.

### 5. The test tests too much at once

One test that checks fifteen things fails with a message that tells you nothing. One behaviour
per test, with a name that says it.

## The five things to look for in code

1. **Scope:** only what you asked for. Unasked refactors get sent back, even good ones.
2. **Invented facts:** code tables, field positions, segment names. Check them against the spec.
3. **Silent failure:** `except Exception: pass`, defaults that hide missing data, `try` blocks
   that swallow errors. In healthcare data, a silent failure is the worst kind.
4. **Hard-coded paths and secrets:** `C:\Users\...`, `/home/...`, tokens, passwords that
   aren't clearly test values.
5. **Dependencies:** a new library needs a reason. Look it up yourself before you accept it.

## Ask it to explain

If you don't understand a line, don't approve it. Ask:

```text
Explain what lines 40 to 62 of x12validator/claims.py do, step by step,
using the 837p_office_visit.x12 sample as the example.
```

If the explanation doesn't match what the code does, you've found a bug.

## Run it yourself (gate G6)

```powershell
.venv\Scripts\python.exe -m pytest -v
```

Read the output. Count the tests. Compare the number with what the agent said and what the
README says. They should all match.

## Second opinion

For a bigger change, open a **fresh** agent session and ask it to review the diff without
telling it who wrote it:

```text
Review this diff for bugs, weak tests and anything that doesn't match docs/RULES.md.
Be critical. List problems only, most serious first.
```

A fresh session hasn't talked itself into the code, so it often spots what the first one
missed. You still make the call.

Next: [Keeping patient data out](05-keeping-patient-data-out.md)
