# Review checklist (gate G5)

Run through this before accepting any change from the agent.

## What changed

- [ ] `git status`: only the files I expected changed. No surprise deletes or new config.
- [ ] `git diff --stat`: the size makes sense for what I asked.
- [ ] Nothing under `.github/` changed unless I asked.

## Tests

- [ ] No existing test was removed, skipped, marked `xfail` or loosened.
- [ ] No expected value was changed to match the output.
- [ ] Each new test would fail if the code were wrong. (Ask: what bug would this catch?)
- [ ] Expected values come from the spec or my own working out.
- [ ] One behaviour per test; the name says what it checks.
- [ ] Not mocking the thing under test.

## Code

- [ ] Does only what I asked. No unasked refactors.
- [ ] Field names, positions, codes and rules match the spec (spot-check at least two).
- [ ] No swallowed errors (`except: pass`, silent defaults).
- [ ] No hard-coded personal paths, secrets or tokens.
- [ ] No new dependency without my OK.
- [ ] I understand every line, or I asked and the explanation made sense.

## Data

- [ ] All data is obviously synthetic.
- [ ] Nothing that looks like a real name, date of birth, MRN, SSN or address.

## Run it (gate G6)

- [ ] I ran the full test suite myself and it passed.
- [ ] The test count matches what the agent reported.
- [ ] I tried the tool on at least one real input and the output made sense.

## Record

- [ ] Committed with a clear message.
- [ ] Anything I decided is in the decision log.
