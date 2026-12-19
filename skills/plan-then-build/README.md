# plan-then-build

**Plan with Opus, build with Sonnet.**

Has a strong model (Opus) write an exact implementation plan, a cheaper model (Sonnet) build it exactly as written, then the planner verify the result. Saves usage on bigger coding tasks. Needs the agents in this repo's agents/ folder.

**Use it when:** You have a coding task and want strong design with cheap typing.

**How:** `/plan-then-build  then describe the task`

**You get:** A detailed plan, an implementation that follows it, and a verification report. Copy this repo's agents/ files into ~/.claude/agents first.

Part of [claude-skills](../../README.md).
