# 6. Git and GitHub with an agent

Git is your safety net. With an agent writing code quickly, you want lots of small save points
so any bad step can be undone in one command.

## Set-up, once per project

```powershell
git init
git config user.name  "Your Name"
git config user.email "your-github-noreply-address"
```

Use your GitHub "noreply" address (GitHub Settings > Emails) if you don't want your personal
email in public commit history. Check what the agent's environment uses as the author before
the first commit: `git log -1 --format="%an <%ae>"`.

## The working pattern

1. **Commit after every passed gate.** One step, one commit, a message that says what changed.
2. **Commit yourself, or tell the agent exactly when to.** "Commit with the message 'Add PID-7
   date rule and tests'" is fine. "Commit whenever you like" is not.
3. **Never let the agent push.** Pushing publishes. That's gate G8, and it's yours.
4. **Use a branch for anything risky** (a refactor, a new dependency) so `main` stays good:

   ```powershell
   git switch -c try-new-parser
   # ... agent works ...
   git switch main               # throw it away by just not merging
   git merge try-new-parser      # or keep it, after review
   ```

## Undoing a bad step

| Situation | Command |
|---|---|
| Throw away all uncommitted changes | `git restore .` |
| Throw away changes to one file | `git restore path\to\file.py` |
| Undo the last commit but keep the changes to look at | `git reset --soft HEAD~1` |
| See what a past commit changed | `git show <commit-id>` |

Undoing is cheap. Use it whenever a step went sideways rather than asking the agent to patch
on top of a mess.

## Commit messages

Short, in the present tense, saying what the change does:

```text
Add 835 claim balance rule (CLP03 + adjustments = CLP04)
Fix leap-year check for PID-7
Document FND-001: HAPI reuses search results for 60 seconds
```

## GitHub Actions (CI)

Every project here runs its tests on GitHub Actions on every push. Agents write workflow files
well, but check:

- It runs the same command you run locally.
- It tests the platforms you care about (Windows and Linux, at least two Python versions).
- Nothing in it uses secrets you didn't add on purpose.
- Heavy jobs (load tests, long browser runs) don't run on every push unless you mean them to.

After you push, open the **Actions** tab and watch the first run. A green tick there is the
last gate.

## Publishing checklist

Before the first push of a public repo:

- [ ] README numbers match a fresh test run.
- [ ] No real data, secrets or private paths (see [guide 5](05-keeping-patient-data-out.md)).
- [ ] Commit author is the name you want public.
- [ ] LICENSE file present.
- [ ] `.gitignore` covers `.venv`, `node_modules`, reports and test output.
- [ ] You've read every file at least once.
