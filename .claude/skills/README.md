# Copy for Claude Code

Claude Code reads skills from `.claude/skills/`; ChatGPT/Codex, Gemini CLI and OpenClaw read `.agents/skills/`. **`.agents/skills/` is the master copy.** After you change a skill, tell your AI tool: "Sync my skills: copy every folder in .agents/skills into .claude/skills, replacing old copies, and tell me what changed." (Plain copies, not shortcuts, so it works on Mac and Windows.)
