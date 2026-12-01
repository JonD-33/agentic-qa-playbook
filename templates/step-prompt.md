# Step prompt

Copy, fill in, send. Delete any line you don't need.

```text
Context:
  Read <files>. <What's already done and tested.>

Task (one thing):
  <The single outcome for this step.>

Source of truth:
  <The spec section, rule ID or hand-worked example the expected values come from.>

Limits:
  Change only <files>.
  Don't change existing tests. Don't add dependencies.
  <Anything else that's out of scope.>

Done means:
  <The exact check: these tests exist and fail / pass; this command prints this output.>

Stop point:
  Stop and show me <the diff / the test output / your plan> before going further.
  If anything is unclear, ask instead of guessing.
```

## Examples of a good "Task" line

- Write tests for rule R-07 (PID-7 date of birth) only.
- Make the R-07 tests pass without changing any test.
- Draft `docs/TEST_PLAN.md` from the rule list. Don't touch code.
- Explain why `test_spike_recovers` failed, using the k6 output. Don't change anything yet.

## Examples of a bad "Task" line

- Build the validator. (too big)
- Add tests. (for what? which values?)
- Fix the failing test. (invites changing the test instead of the code)
