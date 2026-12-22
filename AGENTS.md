# AGENTS.md

Every AI tool that works in this project reads this file first. Keep it short: details go in `memory/` and `agents/`.

## Profile
_(Module 1 fills this in from your profile interview, in your voice.)_

- Business:
- Who my customers are:
- How I work:
- Tools I use:
- What I want to hand off first:

## Rules
_(Module 1 fills this in. These apply to every agent.)_

- Never send or post anything without my approval.
- Always ask me before deleting anything.
- Never contact a customer for me.
- Never save Social Security numbers, bank or card numbers, or passwords in this project.
- Always tell me what you're unsure about. Never guess a date or a number.
- At the end of any task that changed files, remind me to save my work in GitHub Desktop, and suggest a one-line note for the Summary box.

## My team
One line per agent. Each agent's full role card is in `agents/`.

| Agent | Job | Role card |
|---|---|---|
| _chief-of-staff_ | _morning brief, follow-ups, email drafts_ | `agents/chief-of-staff.md` |

## Files you can read
- `memory/key-dates.md`: every date that matters, one row each
- `memory/voice.md`: how I write and talk
- `memory/decisions.md`: decisions I've made, newest first
- `status/`: each agent's short status
- `home-base-plan.md`: what my home base should show

## Skills
Repeatable jobs live in `.agents/skills/<name>/SKILL.md` (the master copy). Claude Code reads a copy in `.claude/skills/`: after changing a skill, copy it there too.
