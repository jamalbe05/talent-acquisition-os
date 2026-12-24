# Evidence rules

These rules run through the screening, sourcing, outreach and planning skills. Read this page once; the skills point back to it.

Several rules are adapted from Clay's free, MIT-licensed skills library, rewritten for hiring. Credit and licence: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## 1. How strong is a CV line? Levels 0 to 3

Most AI matching in hiring tools measures how close a CV's words are to the job ad's words. That's useful for finding people, but it says nothing about whether someone can do the work. Now that many CVs are written with AI and tailored to each ad, a CV can match closely with little behind it, while a strong person who never tailored their CV gets missed.

So before a line counts as evidence, grade what it shows the person actually did.

| Level | What the line has | Example (a data scientist who needs to predict customer churn) |
|---|---|---|
| **0** | Only big words. Nothing you could see happen. | "Leveraged machine learning and predictive analytics to drive customer retention insights" |
| **1** | An activity, but nothing specific. | "Built churn models" |
| **2** | A specific action and what it was done on. | "Worked out which customers were about to leave" |
| **3** | Level 2, plus who used it, how often, or what changed. | "Worked out which customers were about to leave, and sales called my list every Monday" |

The level 0 line uses more of the job ad's words, so a similarity score can rank it above the level 3 line. The level 3 line is the one you'd call first.

How to use the levels:
- **Only level 2 or 3 can prove a must-have.** Level 1 is partial at most. Level 0 is "unknown": it becomes a screening question, never a rejection.
- **Swap test.** Could this line sit, unchanged, on hundreds of other CVs for this kind of role? If yes, it's level 0 or 1, whatever words it uses.
- **Copying the job ad's words earns nothing either way.** Mirrored wording isn't evidence, and it isn't a warning sign. Grade what the line says was done.
- **Grade the work, not the writing.** Someone writing in a second language, or who never learned to "sell" a CV, may describe level 3 work in level 1 words. That's why a weak line is a question, not a no.
- **"We" lines.** Keep the level, but mark the person's own part as unknown and ask about it ("What did you personally do, versus the team?").
- **Numbers are claims until someone can explain them.** "Cut churn 30%" is level 3 on paper. Whether it holds up is a question for the screening call or a reference.

## 2. Meaning search finds people; it doesn't rank them

Searching by meaning (embeddings, "AI search" in an ATS or sourcing tool) is good at building a wide list, because it finds people who describe the work in different words. Use it for that. Then decide the order by grading the lines against the written must-haves (module 13). Never use a similarity score as the fit decision.

To help both the search and the reading, the role brief lists **plain descriptions of the result** for each must-have: how someone who does the work would describe it, not how a job ad would (module 06).

## 3. One evidence record per candidate

Evidence should build up from stage to stage, not start again at each one. The evidence card (`templates/evidence-card.md`) carries one row per important claim:

| Claim (their words) | Level | Checked against an independent source? | Screening call | Interview or work sample | Reference | Status |
|---|---|---|---|---|---|---|

- **Independent** means a source the candidate didn't write: their public work, the employer's own site or announcements, a referee. Re-reading the same profile in another tool isn't a check. Agreement with yourself isn't evidence.
- **Status** is one of: claimed only, backed up, or contradicted.
- **A contradiction leads to a question, never a rejection.** Dates can be wrong for innocent reasons.
- A background check proves a job existed. It doesn't prove what the person did there. References should test contribution: what they personally did, and what changed because of it.

## 4. Twelve habits that make any skill more reliable

| Habit | What it means in hiring | Skills that use it |
|---|---|---|
| **Every signal has a date and a source** | "Was promoted", "the company had layoffs": when, and where does it say so? Old news found today isn't new. | `likely-to-move-score`, `feeder-company-mapper`, `talent-pool-rediscovery`, `first-touch-writer` |
| **Confirm it's the right person or company first** | Same names, old jobs, two "current" jobs on one profile. Check before you score or write. | `evidence-screener`, `candidate-integrity-check`, `first-touch-writer` |
| **Free checks first** | Read the CV, their public work and the careers page before paying for data. Stop when you know enough. | sourcing and market-mapping skills |
| **The AI drafts the words; written rules decide** | Whether a candidate meets a must-have is decided against the written definitions. The AI quotes and explains. | `evidence-screener`, `debrief-decision-memo` |
| **A clear "hold" result** | "Not enough evidence yet, here's what to find" is a valid answer. A polished guess isn't. | `first-touch-writer`, `evidence-screener` |
| **Set the pass or fail line before results come in** | Agree at kickoff what would make you fix, pause or escalate a search. A line chosen after seeing the numbers is an excuse, not a rule. | `search-kill-or-keep`, `ai-tool-pilot-plan` |
| **The weakest check decides** | A list that's fully verified but 40% the wrong people is a bad list. Don't average a failure away. | outreach and list skills |
| **Remove-the-signal and swap tests** | If a message still works with the person's detail taken out, or sent to someone else, it's generic. Hold it. | `first-touch-writer`, `follow-up-sequencer` |
| **Signals fade** | Interest from three months ago counts for less than this week's. Each kind of signal fades at its own speed. | `likely-to-move-score`, `talent-pool-rediscovery` |
| **Keep fit, warmth and timing separate** | Fit: could they do the job? Warmth: do they know us? Timing: is something changing for them now? Group people on all three; never blend them into one number. | `talent-pool-rediscovery`, `likely-to-move-score` |
| **Interview the user; don't invent defaults** | Thresholds, weights and criteria come from the hiring manager or TA lead. If a borrowed starting point is used, say so. | intake, calibration, scoring skills |
| **Test the rules on known answers** | Before trusting a screen or score, run it on past candidates whose outcome you know. Strong hires should come out on top. | `evidence-screener`, `quality-of-hire-tracker` |

Timing signals decide who to contact first. They never appear in a message.
