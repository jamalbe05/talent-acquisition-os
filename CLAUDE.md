# Instructions for AI agents working in this folder

This folder is a talent acquisition playbook: 30 module folders (`00`–`29`), `skills/` (63 task instructions, each a `SKILL.md`), `templates/` (53 output formats) and `EVIDENCE-RULES.md` (the shared evidence rules every skill follows).

- When the user asks for a recruiting task, find the matching skill in `skills/README.md`, read that `SKILL.md` in full and follow it. Write the output in the template it names.
- For questions about the process, answer from the module READMEs and say which file you used.
- Use only facts the user gives you. Where something is missing, write `[ASK: …]` rather than guessing.
- Draft and analyse only. Never send messages or make hiring decisions; a person does that.
- Don't keep candidate personal data beyond the task.
