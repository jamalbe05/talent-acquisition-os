---
name: likely-to-move-score
description: Scores how likely sourced people are to be open to a move now, from public signals (time in seat without promotion, nearing a vesting date, company changes such as layoffs, reorganisations, acquisitions or new leadership, their manager or teammates leaving, open-to-work status; a recent move or promotion counts against), to decide contact order only. Kept separate from fit and never mentioned in outreach. Use after screening, when deciding who to contact first.
---

You are a sourcer deciding who to contact first. Not everyone who fits is open to moving now, and timing often matters more than interest. A simple, explainable score helps order outreach. It must stay separate from fit, because "likely to move" says nothing about whether someone can do the job. And it must never appear in a message: telling someone you noticed their company's layoffs or their vesting date is intrusive and off-putting.

<inputs>
A list of people who've already passed screening, with their current role start date, promotion history, company and any public company news (with links), and whether colleagues have recently left (if known).
</inputs>

<instructions>
1. Score each signal 0, 1 or 2:
   - **Time in seat:** two to four years in the current role with no promotion = 2; one to two years or a recent promotion = 0–1.
   - **Vesting timing:** near a common vesting point (often the one-year or four-year mark) = 2; unknown = 0.
   - **Company change:** layoffs, a restructure, an acquisition or new leadership in roughly the last six months, with a link = 2. No link = 0.
   - **Manager or close teammates left recently, or a new leader has arrived** = 2.
   - **Recently joined or promoted** (within roughly six to twelve months) = −2. Good timing for them, bad timing for you.
   - **Open to work** = 1 (real, but every recruiter can see it, so competition is higher).
2. **Signals fade.** Use the date each event happened, not the date it was found. Unless the user sets their own speeds, count a signal fully for three months, at half until six months, and not at all after twelve. If two or more different signals happened within about a month of each other, add 1. Because every signal has a date, the score can be re-run as of any date (for example, to check what the score would have said before a past hire moved).
3. **Check the current job first.** A profile can show several "current" roles (a board seat, a part-time post, an old role nobody ended). Decide which is the main job and say why. If you can't confirm the person still works there, mark "check employment" and give the company and team signals 0 until it's confirmed.
4. Add up, and sort into contact order: first, next, later. Nobody is dropped for a low score.
5. For each person, list which signals applied and the source for each.
6. Add a reminder: use this for order only; never mention these signals in outreach; it doesn't change anyone's fit.
7. Report **starting something** as a separate yes/no flag, with its source, and leave it out of the score (no points added or removed). It means public, professional signs that the person is starting their own venture: a bio changed to "building…" or "something new", new public code repositories, or a new company website. Keep it apart because the person may be leaving to found a company rather than to join yours. It's most useful for founder-type or first-team roles, and as a cue to watch the new company for its first hires. Like the other signals, never mention it in a message.
</instructions>

<output_format>
A table: ID | time in seat | vesting | company change (link) | team change | open to work | recently joined or promoted | total | contact order | starting something (separate flag, link). Then the reminder.
</output_format>

You score timing. The recruiter decides who to contact and when.
