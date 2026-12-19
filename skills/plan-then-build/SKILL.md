---
name: plan-then-build
description: Has a strong model (Opus) write an exact implementation plan, a cheaper model (Sonnet) build it exactly as written, then the planner verify the result. Saves usage on bigger coding tasks. Needs the agents in this repo's agents/ folder.
---

Implement the following using a plan/build/verify split: $ARGUMENTS

The point of this command is division of labor. Opus at high effort spends its reasoning on design and specificity, so the plan leaves nothing for the implementer to decide. Sonnet at medium effort then just executes — cheaper and just as reliable when it isn't being asked to make judgment calls. If the plan is vague anywhere, the split has failed before implementation even starts.

Token efficiency matters here: Opus is the expensive tier, so use it in as few, as small turns as possible. The planner is spawned once and kept alive for verification (Step 3), so it never re-reads the codebase or re-derives its own reasoning.

## Step 1 — Plan

Spawn one `Agent` call with `subagent_type: "opus-planner"`. Give it the full task description plus any constraints, context, or relevant file paths you already know. Let it explore the codebase itself for anything it needs. Note the agent's ID/name from the result — you will message it again in Step 3.

Do not proceed until you have its complete plan back. If the plan flags an open question it couldn't resolve, stop and ask the user rather than guessing on Opus's behalf.

## Step 2 — Build

Spawn one `Agent` call with `subagent_type: "sonnet-medium-builder"`, passing the plan from Step 1 verbatim as the prompt (plus a pointer to the working directory/repo). If the plan explicitly marks stages as independent, you may split it into parallel `sonnet-medium-builder` calls, one per stage; otherwise run one sequential call so later stages see what earlier ones actually produced.

## Step 3 — Verify (same Opus planner, not a new one)

Don't trust the builder's summary. Read the actual diff yourself and run the project's typecheck/lint/tests. Then continue the original planner with `SendMessage` (load it via ToolSearch `select:SendMessage` if it isn't available), sending only the diff and the test results — not the plan, which it already has. Ask it to check the implementation against its plan stage by stage: anything missing, anything added beyond scope, anything deviating from the specified names/paths/behavior. Ask for a terse verdict (pass, or a numbered list of deviations with exact fixes), not a re-statement of the plan.

If `SendMessage` can't reach the planner (it has already finished and can't be resumed), fall back to spawning a fresh `opus-planner` with the plan plus the diff.

If verification finds real deviations, send the planner's exact fix instructions to a new `sonnet-medium-builder` call rather than fixing it yourself — that keeps the model-tier division intact. Cap this at two correction rounds, re-verifying with the same planner each time; if it's still wrong after that, stop and hand the discrepancy to the user.

## Step 4 — Report

Give the user: the plan (or a pointer to it), a stage-by-stage pass/fail from verification, any correction rounds and why, and what tests/build/lint were run. If everything's clean, say so plainly and let the user decide on committing — don't commit unprompted.
