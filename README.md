# My AI team

A private project that holds what your AI tools know about you and your business: your profile, your rules, your agents and their jobs. It's plain files, so it works with Claude, ChatGPT or a self-hosted runner, and moves with you if you switch.

It lives at **Documents > GitHub > my-ai-team** on your computer and as a **private** project on github.com.

| File or folder | What it is |
|---|---|
| `AGENTS.md` | The main instructions file: your profile, your rules and your team. Every tool reads it first |
| `CLAUDE.md` | One line that points Claude Code to `AGENTS.md`. Leave it as is |
| `agents/` | One role card per agent: who it is, what it can and can't do |
| `.agents/skills/` | Jobs you repeat, saved once, like your morning brief (the master copy) |
| `.claude/skills/` | A copy of your skills for Claude Code. The course has a "Sync my skills" prompt |
| `memory/` | Your dates, your voice and your decisions |
| `status/` | One short status file per agent. Your home base reads these |
| `mcp/` | Notes on which apps (email, calendar, CRM) you connected, per tool. Never passwords |
| `prompts/` | Prompts you reuse |
| `examples/` | Emails and posts you like, for your writing agent |
| `home-base-plan.md` | Your plan for your home base (module 5) |
| `private/` | Anything that must stay on your computer, like a customer list. Only its README is saved to GitHub |
| `home/` | Your home base page (module 6). Never saved to GitHub, because it shows customer details |

## Can't see `.agents` or `.claude`?
Folders starting with a dot are hidden. On a Mac, press **Cmd + Shift + .** (period) in Finder to show them. On Windows, File Explorer > **View** > **Show** > **Hidden items**.

## The one habit: save your work
At the end of every work session, open **GitHub Desktop**, type a short note in **Summary**, click **Commit to main**, then **Push origin**. Your AI tool reminds you and suggests the note. Push origin is what sends it to github.com.

## What never goes in here
- Social Security numbers, bank or card numbers, passwords or login codes
- Full contracts, leases or customer lists (put dates and key terms in `memory/`, lists in `private/`)
- Anything a customer told you in confidence

This project is private. Anyone you add as a collaborator can read every file.
