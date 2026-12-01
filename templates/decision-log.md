# Decision log

Keep this in the repo (for example `docs/DECISIONS.md`). The agent forgets between sessions;
this file doesn't. Ask the agent to read it at the start of every session, and to add an entry
whenever you decide something.

| Date | Decision | Why | Decided by |
|---|---|---|---|
| 2026-01-10 | Standard library only at runtime | Easy install on Windows, nothing to audit | Me |
| 2026-01-10 | Unknown HL7 versions are a warning, not an error | Real feeds send 2.3 and 2.4; don't block them | Me |
| 2026-01-12 | Agent suggested pydantic for models; declined | Out of scope, adds a dependency | Me |

## Open questions

Things neither you nor the agent could settle yet. Don't let the agent build on these.

- Example: Does PV1-3 need to be present for ADT^A04 outpatient registration? Check the guide.
