# 5. Keeping patient data out

Everything in this playbook uses **synthetic data**: made-up patients, messages and claims.
That's not only a nice-to-have. It's what makes it safe to use an AI agent at all.

## The rule

**Never put real patient information into a prompt, a file the agent can read, a test, a
screenshot or a repo.** Not a little bit, not "just to test the parser", not de-identified by
hand.

Real data includes anything from a real person's record: names, dates of birth, MRNs, addresses,
phone numbers, insurance IDs, claim numbers, lab values tied to a person, and screenshots from
a live EHR. HIPAA lists 18 kinds of identifiers; treat all of them as off limits.

Why so strict:

- Whatever you paste into a prompt is sent to the agent's provider. Unless your organisation has
  a signed agreement covering that tool, that's a disclosure.
- Agents copy what they see. A real name in one sample file ends up in five tests and a README.
- Hand de-identification misses things: free-text notes, dates, rare conditions.

The same goes for work systems. Don't point an agent at your employer's systems, logs, tickets or
internal documents unless your employer has approved that tool for that use.

## Where synthetic data comes from

| Need | Source |
|---|---|
| Whole patient histories | [Synthea](https://github.com/synthetichealth/synthea), open-source synthetic patient generator |
| FHIR resources | Synthea's FHIR output, or build them in code with obviously fake values |
| HL7 v2 and X12 samples | Write them yourself (or have the agent draft them) from the spec, with fake values |
| A working EHR | A local Docker copy of OpenEMR with an empty database |
| A FHIR server | A local HAPI FHIR server in Docker |

## Make fake data look fake

Pick values nobody could mistake for a real person:

- Names like `Testpatient`, `Sample`, `Alex Example`.
- Phone numbers in the `555-01xx` range (reserved for fiction).
- Tax IDs like `999999999`; facility names like `GENHOSP`.
- Identifier systems under your own namespace (`urn:yourname:project`).

Ask the agent to follow these rules in the project brief, then check every sample file at
gate G5.

## Shared public test servers

Some projects can run against public test servers (for example the public HAPI FHIR server).
These are shared with the whole internet:

- Only send synthetic data.
- Tag everything you create with a per-run ID so you can find and delete it.
- Clean up after every test run.
- Never run load, stress or spike tests against a server you don't own.

## A quick check before every commit

```powershell
git diff --cached | Select-String -Pattern "SSN|\d{3}-\d{2}-\d{4}|password|token|C:\\Users"
```

Nothing should come back. If something does, look at it before you commit.

Next: [Git and GitHub with an agent](06-git-with-an-agent.md)
