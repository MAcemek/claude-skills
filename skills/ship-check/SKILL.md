---
name: ship-check
description: Verifies that a code change is really finished before anyone says it is. Use before reporting a task done, before a commit or PR, after a helper agent says it finished, or when you ask 'is this actually done?'
---

# Ship check

"Done" is a claim, and this is how to make it true before making it. The failure this prevents is the
common one: the code was written, it looks right, and the report says it works, but nobody ran it.

Do the steps in order. Each catches something the others miss.

## 1. Restate the request

Write down, in a line or two, what was asked for and what "working" would look like to the person who
asked. Check the original wording, not your memory of it. It is easy to finish a slightly different
task than the one requested.

## 2. Read the whole diff

Run `git status` and `git diff` (include staged and untracked files) and read every line as if someone
else wrote it. A summary of the change, your own included, describes what was intended; the diff is
what happened.

Look for:

- **Missing:** each part of the request with no corresponding change.
- **Extra:** changes nobody asked for. Refactors, renames, reformatting, "while I was here" edits, new
  dependencies. Take them out or flag them; they are where surprises come from.
- **Leftovers:** debug prints, commented-out code, TODOs you added, temporary files, unused imports and
  variables, test `.only` or `.skip`.
- **Tests that were changed to pass.** An edited or deleted assertion needs a reason that holds up.
- **Secrets and local paths** that should not be committed.

## 3. Run the project's checks

Find out what "done" means in this project: look for a "done when" line in `CLAUDE.md`, then the CI
workflow, then the scripts in `package.json` or the equivalent. Run all of them, typically typecheck,
lint, tests and build, and read the output instead of trusting the exit line.

If a check fails, find out whether it failed before the change too (stash or check the base branch).
A failure you caused is yours to fix. A failure that was already there gets reported, not hidden.

## 4. Use the thing

Passing tests show the code does what the tests say, not what the user wanted. Exercise the change the
way it will actually be used:

- A UI change: open it in the browser, click through it, try it narrow and wide.
- A CLI or API change: run the real command or request and read the real output.
- A bug fix: rerun the original reproduction and watch it not happen.
- A library change: call it from a small script.

Then push on it a little: empty input, the largest realistic input, the wrong type, the second click,
the slow network. Try the case next to the one that was asked about.

## 5. Report honestly

State what you did and saw. Use this shape:

```
Asked for: the request, restated.
Changed: files and the gist, in a few lines.
Checks run: each command and its result (e.g. "npm test: 450 passed").
Tried by hand: what you did and what happened.
Not verified: anything you could not run or see, and why.
Open issues: failures, pre-existing problems, anything out of scope you noticed.
```

Rules for the report:

- Never write "should work". Either you saw it work and can say how, or it is under "Not verified".
- A failing check is reported with its output, even when you think it is unrelated.
- If a step was skipped, say so. A short honest report beats a long confident one.
- Do not commit or push as part of this unless the user asked.

## When checking someone else's work

When a subagent or another model says it finished, its message is a lead, not evidence. Start at step 2
with the actual diff and run everything yourself.
