---
name: handoff
description: Writes a handoff note so a fresh session (or a cheaper model) can continue your work without the old conversation. Pass a file path to save it, or paste it into a new session.
---

Write a handoff note for the work in this conversation. $ARGUMENTS

The reader is a new session that has none of this conversation and may be running a less capable model.
It can read the repository, but it cannot ask you anything. Everything it needs to continue correctly
has to be in the note, and anything it could get wrong should be stated outright.

If the arguments name a file path, save the note there. Otherwise print it in a code block so it can be
pasted into a new session.

Before writing, check the real state instead of relying on memory: `git status`, the current branch,
and whether the project's checks pass right now.

Use this structure and leave out any section that would be empty:

```
# Handoff: <task in a few words>

## Goal
What the user wants, in their terms, and what "done" looks like.

## State right now
- Branch, and whether there are uncommitted changes.
- What is finished and verified (say how it was verified).
- What is written but not verified.
- What is not started.
- Do the project's checks pass at this moment? Give the commands and results.

## Decisions already made
- <Decision>. Why: <reason>. Do not reopen these unless the user does.

## Things that were tried and did not work
- <Approach>: <why it failed>. This stops the next session from repeating it.

## Next steps
1. The exact next action: file, function, what to change, how to check it worked.
2. ...

## Watch out for
Traps specific to this task: files that must not be touched, behavior that looks wrong but is
intended, commands that are slow or destructive, anything the user was firm about.

## Where things are
The files that matter, one line each on what is in them.
```

Rules:

- Write the next steps so that no design decision is left to the reader. If a step needs a decision you
  cannot make, put it under a "Needs the user" heading instead.
- Quote the user's own words for requirements and preferences, since paraphrase drifts.
- State facts you checked as facts and things you believe as beliefs. Do not report anything as working
  unless you saw it work.
- Keep it under about 60 lines. A note that is too long gets skimmed, and the trap in line 140 is the
  one that gets missed.
