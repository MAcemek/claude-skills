---
name: root-cause
description: Debugging that finds the real cause before changing any code. Use when something is broken and the cause is not proven yet: a failing test, a crash, wrong output, a flaky result, or 'it worked yesterday'.
---

# Root cause

Most wasted debugging time comes from one habit: changing code before knowing why it fails. A guess
that happens to make the symptom go away leaves the bug in place and adds a second one on top. This
skill is the discipline of proving the cause first.

## 1. Reproduce it

Get the failure to happen on demand, with one command, before reading any code. If you cannot reproduce
it, you cannot know when it is fixed.

- Write down the exact command, input and environment, and the exact output.
- Make it small: the single failing test, the shortest input, the fewest steps.
- If it is flaky, run it enough times to learn the failure rate. That number is your measure of
  progress later.

If it truly cannot be reproduced, say so and switch to gathering evidence (logs, the reporter's exact
steps) instead of patching what might be wrong.

## 2. Read what it actually says

Read the whole error, the whole stack trace and the surrounding log lines, top to bottom. The answer is
in the output more often than not, and skimming to the first familiar word is how wrong theories start.
Note the first error, not the last one: later errors are usually fallout.

## 3. Narrow it down

Find where correct turns into incorrect. Pick whichever cut is cheapest:

- **By time:** it used to work. Find the last good commit and bisect (`git bisect` or by hand). This
  needs no understanding of the code and is often the fastest route.
- **By input:** shrink the failing input until removing anything more makes it pass.
- **By layer:** check the value at the boundaries between parts. Where is it right going in and wrong
  coming out?
- **By difference:** it works there and fails here. List every difference (versions, OS, config, data,
  timing) and remove them one at a time.

## 4. One theory, one prediction, one test

State the theory in a sentence: "X is null here because Y returns early when Z." Then state what you
would see if it is true and what you would see if it is false, and go look. Add a log line, a
breakpoint or an assertion; observe, do not reason your way to certainty.

One theory at a time. If you change three things and it starts working, you do not know which one
mattered, and two of them are now unexplained edits in the codebase.

If three theories in a row are wrong, stop. One of your assumptions is false. List what you have been
treating as true without checking (the code that runs is the code you are reading, the test exercises
the path you think, the config is the one loaded, the build is fresh) and check each.

## 5. Fix the cause

You are ready to fix when you can explain the whole chain: this input, this line, this wrong value,
this symptom. Then:

- Fix it where it goes wrong, not where it shows up. A null check at the crash site, a retry around a
  race, or a widened timeout usually hides the problem and moves it.
- Write a test that fails before the fix and passes after. Run it both ways. A test that never failed
  proves nothing.
- Look for the same mistake elsewhere. Bugs come from a wrong belief, and the belief was probably
  applied more than once.
- Keep the diff to the fix. Remove every debug line you added.

## What not to do

- Do not change or delete a failing test to get green, unless you have shown the test itself is wrong.
- Do not swallow the error (`catch {}`, a default value, a skipped check).
- Do not call it fixed because the symptom stopped once. Rerun the original reproduction, and for a
  flaky bug rerun it as many times as it took to establish the failure rate.

## Report

```
Symptom: what failed, and the command that reproduces it.
Cause: the chain from input to symptom, with file and line.
Evidence: what you observed that proves it (not what you reasoned).
Fix: what changed and why it addresses the cause.
Proof: the test that failed before and passes now; the checks you ran, with results.
Also checked: other places with the same pattern, and what you found.
Not verified: anything you could not confirm.
```

If you did not find the cause, say that, and report what you ruled out. A clear "not found, here is
what it is not" is worth more than a confident wrong fix.
