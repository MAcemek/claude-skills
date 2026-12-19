---
name: implement-feature
description: Hands an already-planned feature to Sonnet helper agents to code, then independently verifies their work. Use when the design is decided and you want it built cheaply. Needs the agents in this repo's agents/ folder.
---

Implement the following, delegating the actual coding to subagents and verifying their work yourself afterward: $ARGUMENTS

This command assumes the planning/design judgment is already spent — either because a design doc or approved plan file already exists for this work, or you (the invoking model) do that thinking yourself right now before delegating anything. If this project has its own review/design commands or a documented feature playbook (check for a `docs/PLAYBOOK.md` or similar), follow its conventions; otherwise use your own judgment for what a complete spec looks like. Do not skip straight to spawning subagents on a vague task — a subagent can only be as good as the spec it's handed.

## Step 0 — Confirm you're the planner, not the implementer

You should be running as the strongest available tier for this command to make sense: review/design/verification on the strongest tier, faithful implementation-from-spec on a mid tier. If you're not sure what model you're running as, say so — this pattern only pays for itself when the planning/reviewing model is meaningfully stronger than the implementing one.

## Step 1 — Get or produce a complete spec

If a design doc or plan file already exists for this work, read it in full. Otherwise produce one now, inline, before delegating anything:
- Data schemas or types for anything new/changed
- Trust boundaries: what gets validated/recomputed where, and by what
- The dependency-ordered implementation stages — each one completable and independently verifiable
- The explicit scope fence: what subagents must NOT touch or add beyond what's specified
- The verification plan: what proves each stage actually works

A subagent that has to make a judgment call the spec should have already made is a spec failure, not a subagent failure.

## Step 2 — Delegate each stage to a Sonnet subagent

For each implementation stage from Step 1, spawn one `Agent` call with `model: "sonnet"`. Independent stages go in parallel (single message, multiple tool calls); stages with a real dependency run sequentially, later ones referencing what earlier ones actually produced (file paths, exported symbols), not what the plan assumed they'd produce.

Each subagent's prompt must be self-contained: the relevant schema/trust-boundary/error-handling sections from Step 1, exact file paths to touch, and the specific slice of the scope fence that applies to it. Do not make a subagent re-derive design decisions — hand them the decision.

## Step 3 — Verify independently, don't trust the summary

A subagent's final report describes what it intended to do, not necessarily what it did. After each stage (or batch of parallel stages) completes:

1. Read the actual diff (`git diff` / the changed files) — not just the subagent's prose summary.
2. Run this project's typecheck/lint/build commands yourself after each stage, not just at the end.
3. Check the change against the Step 1 scope fence — flag anything built that wasn't specified, and anything specified that's missing.
4. Once all stages are in: run the full test suite, and if the change is observable in a browser, drive it there rather than trusting that tests alone prove it.

## Step 4 — Report

A stage-by-stage pass/fail, any deviation from the Step 1 spec (and whether you fixed it yourself or sent a stage back), and the final verification results. If the user has an established preference for committing/pushing verified work without a confirmation stop, follow it; otherwise surface that the work is verified and ready, and let the user decide.
