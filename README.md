# claude-skills

A small collection of skills for Claude Code. A skill is a folder with instructions that Claude follows when you ask for a certain kind of task. Everything lives in the [`skills/`](skills) folder, one folder per skill, each with its own README.

## The skills

| Skill | What it does | Command |
| --- | --- | --- |
| [`ace-test`](skills/ace-test) | Study for a test | /ace-test |
| [`essay-critic`](skills/essay-critic) | Get blunt essay feedback | /essay-critic |
| [`research-critic`](skills/research-critic) | Find the holes in your research | /research-critic |
| [`client-site-starter`](skills/client-site-starter) | Start a client website | /client-site-starter |
| [`prospect-check-and-pitch`](skills/prospect-check-and-pitch) | Find out if a business needs a site | /prospect-check-and-pitch |
| [`site-launch-and-handoff`](skills/site-launch-and-handoff) | Check a site before launch | /site-launch-and-handoff |
| [`site-critic`](skills/site-critic) | Get a second opinion on a site | /site-critic |
| [`root-cause`](skills/root-cause) | Debug properly | /root-cause |
| [`ship-check`](skills/ship-check) | Check that work is really done | /ship-check |
| [`handoff`](skills/handoff) | Hand work to a new session | /handoff |
| [`plan-then-build`](skills/plan-then-build) | Plan with Opus, build with Sonnet | /plan-then-build |
| [`implement-feature`](skills/implement-feature) | Build a planned feature cheaply | /implement-feature |
| [`skill-safety-check`](skills/skill-safety-check) | Is this skill safe to install? | /skill-safety-check |

**For students:** ace-test, essay-critic, research-critic. **For freelance web work:** client-site-starter, prospect-check-and-pitch, site-launch-and-handoff, site-critic. **For coding:** root-cause, ship-check, handoff, plan-then-build, implement-feature. **For safety:** skill-safety-check.

## Install

Copy the skill folders you want into your skills folder, then restart Claude Code.

```powershell
git clone https://github.com/MAcemek/claude-skills
Copy-Item -Recurse claude-skills\skills\* $HOME\.claude\skills\
```

For `plan-then-build` and `implement-feature`, also copy the helper agents:

```powershell
Copy-Item claude-skills\agents\* $HOME\.claude\agents\
```

Then type the skill's command (for example `/ace-test`) in Claude Code.

## Good to know

- Skills run on your own Claude usage. The ones that start helper agents (site-critic, plan-then-build, implement-feature) use more.
- prospect-check-and-pitch only drafts a message. It never sends anything.
- skill-safety-check is based on NVIDIA's SkillSpector (Apache-2.0). See its folder for details.
- Skills are plain text. Read a SKILL.md before you install it, as you should with anyone's skills.

MIT licensed, except skill-safety-check (see its folder).
