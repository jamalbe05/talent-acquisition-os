# 00 · Start here

This module is the practical "how do I begin" guide. The repo's front page explains what the system is. This page explains how to bring it into a real team without stopping everything else.

## Pick your starting point

Answer these honestly and start with the first "no":

1. **Do hiring managers sign off a written brief before sourcing starts?** If not, start with `06-intake-and-role-brief` and `07-hiring-manager-calibration`. Most other problems trace back to this.
2. **Does every interviewer for a role ask the same questions and score against the same written guide?** If not, go to `16-structured-interviews-and-assessments` and `18-debrief-and-decision`.
3. **Do candidates hear back, with a reason, within a few days of every decision?** If not, go to `20-candidate-experience`.
4. **Can you say how last quarter's hires are performing now?** If not, go to `23-quality-of-hire-and-ta-metrics`.
5. **Is TA in the room when the hiring plan is made?** If not, go to `02-workforce-and-capacity-planning` and `03-ta-budget-and-business-case`.
6. **Do you know what your AI tools are deciding, and can a person overrule them?** If not, go to `25-ai-governance-and-compliance`.

## A first 90 days

**Days 1–30: get the basics written down.**
- Fill in the company hiring bar (`01`) with the leadership team. It takes an afternoon.
- Run the next two intakes with the intake guide and get the briefs signed (`06`).
- Calibrate one role with seven profiles (`07`).
- Pick one weekly rhythm for every open role: a Friday check (`08`).

**Days 31–60: make assessment consistent.**
- Build the interview loop for your two busiest role types (`16`).
- Brief and calibrate the interviewers (`17`).
- Start silent scoring and pre-booked decision meetings (`18`).
- Fix rejections: reply-by dates, human rejections after interviews (`20`).

**Days 61–90: connect hiring to results.**
- Start the 30/90/180-day checks on everyone hired since day one (`23`).
- Bring a workforce view and a cost-of-delay number into the next planning cycle (`02`, `03`).
- Write the AI use rules for each hiring stage (`25`).

Change one thing at a time and write down what happened. Without that, nobody can tell what's working.

## Using the Claude skills

Each folder in `skills/` is a ready-made skill. Each skill's `SKILL.md` tells Claude what job to do, what it needs from you and what to give back.

**In Claude (web or desktop):**
1. Turn on code execution and file creation in Settings.
2. Put the skill folder (for example `intake-to-role-brief/`, with its `SKILL.md` inside) into a zip file.
3. Upload it under Customize → Skills.
4. In a chat, ask for it by name: "Use intake-to-role-brief on this transcript and JD."

**In a Claude Project:** paste the contents of `SKILL.md` into the project instructions, and add your company hiring bar and role context files as project knowledge.

**In Claude Code:** copy the folders into `.claude/skills/` in your project.

**Ground rules for every skill:**
- **Don't paste candidate names, contact details or full CVs** into a general-purpose AI tool. Strip identifying details first, or use a tool your company has approved for candidate data. Candidates' privacy, and the law where you hire, come first.
- The skills draft and analyse. A person reviews, sends and decides.
- If a skill writes `[ASK: …]`, it's telling you something is missing. Fill the gap; don't let it guess.

## Words used in this repo

- **Must-have:** a requirement the hiring manager would reject a strong candidate without. Four or five at most, written as evidence.
- **Evidence:** something a person has done that can be checked and talked through in detail. The opposite of a label or a proxy.
- **Proxy / weak signal:** a stand-in for ability (years, degrees, brand names, tool names) that shrinks the market without predicting success.
- **Unknown:** we haven't found evidence either way yet. Not the same as "no".
- **Calibration:** checking that two people (or a person and a tool) mean the same thing by the same words or scores.
- **Test set:** profiles the hiring manager has labelled, used to check whether screening agrees with them.
- **Lasting skills:** the one or two capabilities that matter most for a role, tracked from interview to 180 days after the hire.
- **Role context file:** the one file per role that every other document reads from.
- **Quality of hire:** whether the people we hire do the work we hired them for, measured over time.
