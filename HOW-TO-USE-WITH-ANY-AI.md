# How to use this with any AI assistant

Everything here is plain text (Markdown), so it works with any assistant. Unzip the folder first.

## What's inside
- **Modules `00`–`29`:** the process, one stage per folder. Start with `00-start-here/README.md`.
- **`skills/`:** 63 ready-made AI instructions, one job each (for example `intake-to-role-brief`, `evidence-screener`, `debrief-decision-memo`). Each one is a `SKILL.md` file.
- **`templates/`:** 53 fill-in templates the skills write into.

## Claude
- **Claude Code:** copy the folders inside `skills/` into `.claude/skills/` in your project, or into `~/.claude/skills/` to use them everywhere. Claude picks the right skill from its description. You can also open this whole folder in Claude Code and ask questions about it.
- **Claude.ai (web or desktop):** zip one skill folder (for example `skills/intake-to-role-brief/`) and upload it under Customize → Skills. Or create a Project, paste a `SKILL.md` into the project instructions, and add the matching template as project knowledge.

## ChatGPT, Codex, Gemini, Grok, Copilot and others
- **Coding agents that read a folder (Codex, Gemini CLI, Cursor and similar):** open this folder as the workspace. The `AGENTS.md` file tells the agent how the folder is organised. Then ask, for example: "Use the intake-to-role-brief skill on these notes."
- **Chat assistants (ChatGPT, Gemini, Grok and others):** open the skill's `SKILL.md`, copy everything below the top block (the part between the `---` lines), and paste it as the first message or into custom instructions or a custom GPT/Gem. Then paste your inputs: notes, a role brief, scorecards.
- If the assistant can take files, attach the matching template from `templates/` so it fills in the right format.

## Ground rules
- Remove candidate names, contact details and CVs before pasting them into any AI tool, unless your company has approved that tool for candidate data.
- The skills draft and analyse. A person reviews, sends and decides.
- If a skill writes `[ASK: …]`, information is missing. Fill the gap rather than letting it guess.
- Nothing here is legal advice. Check the hiring and AI rules where you hire.
