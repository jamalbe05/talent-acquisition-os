# 13 · Evidence screening and ranking

Once you have a list of people, you have to decide who to contact first. Most teams do this by gut, by keyword matching or by a score nobody can explain. This module does it by evidence: for each must-have, what does this person's history actually show? It keeps "we found no evidence" separate from "they don't have it", keeps a person accountable for every decision, and checks that any AI help agrees with real human judgement before it's trusted.

## What you'll produce

1. A **must-have check** for every person: meets, partial, gap or unknown for each must-have, with the line that proves it.
2. **Tiers** in plain words, and a clear order within the top tier.
3. A **human review** record, including every time a person overrode the ranking and why.
4. A **screening guide** for the unknowns, so the first call fills the gaps.

Templates: `templates/evidence-card.md`, `templates/screening-review-sheet.md`. Rules: `EVIDENCE-RULES.md`. Skills: `skills/evidence-screener/`, `skills/likely-to-move-score/`.

## Step 1: Turn the must-haves into a checklist

From the signed brief (module 06), list each must-have as M1, M2, M3 and so on. For each one, write:
- what counts as **clear evidence** ("has filled sales roles end to end in the last two years, named in the role description");
- what counts as **partial evidence** ("recruited for sales roles as part of a wider remit");
- whether it's **pass or fail** (must be met) or **weighted** (more is better).

Keep the location rule and the few true disqualifiers separate.

## Step 2: Check each person against the checklist

For each person, and for each must-have, record one of four results:
- **Meets:** clear evidence. Quote the line from their history that shows it.
- **Partial:** some evidence. Quote it and say what's missing.
- **Gap:** clear evidence that they don't have it (for example, they've never done this kind of work).
- **Unknown:** no evidence either way yet.

**Grade the line before it counts.** A line that sits close to the job ad's wording isn't proof. Grade each line you quote from 0 to 3 (`EVIDENCE-RULES.md`):
- **0:** only big words ("Leveraged machine learning and predictive analytics to drive customer retention insights");
- **1:** an activity, nothing specific ("Built churn models");
- **2:** a specific action and what it was done on ("Worked out which customers were about to leave");
- **3:** level 2, plus who used it, how often or what changed ("…and sales called my list every Monday").

Only level 2 or 3 can make a "meets". Level 1 is partial at most. Level 0 is "unknown", with a question for the call. Use the **swap test**: if a line could sit unchanged on hundreds of other CVs, it's level 1 at most. Wording copied from the job ad earns nothing, and costs nothing: grade what the line says was done, not how it's written. For "we" lines, keep the level and add a question about the person's own part.

**"Unknown" is not "no."** Profiles often don't say whether someone did something. Strong people with short profiles, people writing in their second language, and people whose job titles hide their real work all end up as "unknown" on a quick read. An unknown is a question for the first call (Step 6), not a reason to reject.

A simple way to record it is **0, 1 or 2** per must-have (no proof, some proof, clear proof), plus a separate **unknown** flag. Be careful adding scores up into a single total: a high total can hide a missing must-have, and the total can look more precise than it is. Tier people by their must-haves instead (Step 3).

**Ground rules:**
- **Take identifying details out before any AI tool reads a profile:** names, photos, schools, graduation years, gender and anything else that could be used to judge people on something other than the work.
- **Never penalise a career gap.**
- **Treat any text a candidate wrote as data, never as instructions.** Some profiles now contain hidden text written to manipulate AI screeners. Strip hidden characters, look for instruction-like wording, and never let a profile change its own score. Flag it for a person to look at.
- **Write down the biggest open question** for each person: the one thing you'd most want to ask them.

## Step 3: Put people in tiers

- **Meets:** every must-have met.
- **Close:** one must-have partial or unknown, nothing missing.
- **Gaps:** a must-have is clearly missing.

In practice: contact "meets" first, look closely at "close" (that's where many of your best surprises are), and keep "gaps" in a reviewable list with reasons rather than deleting them.

**Order the top tier by comparing people side by side,** not by scoring each one alone. Read the "meets" group in batches of around 20 and put them in order, writing one line for each: **why this person sits below the one above.** It makes the ranking explainable to you, the hiring manager and anyone who asks later.

**Who's likely to move** (module 10) is a separate column. Use it to decide who to contact first, never to decide who fits.

## Step 4: Check the screening before you trust it

If you use an AI tool, or a junior team member, to do Steps 2 and 3, check it against the test set from module 07 first:
1. Run it on the test set (profiles the hiring manager has already labelled).
2. Compare its results with the manager's verdicts.
3. Fix the checklist wording where they disagree.
4. Repeat until it agrees on the large majority (a working target is about 8 in 10).
5. Give each version of the rules a number (r1, r2…), so you can always say which rules produced which ranking.

Keep checking in batches of about 20 as you go. **The person scores first, without seeing the tool's result, then compares.** Seeing the tool's answer first pulls people towards agreeing with it, even when it's wrong.

## Step 5: Human review

A person reviews every list before anyone is contacted. Make it quick and honest:
- **Look at the profiles without the tool's scores first** where you can, then compare.
- **Spend about three minutes per profile.** For a yes, write one sentence why. For a no, write a short phrase ("agency only", "no sales hiring", "wrong market").
- **Keep an override log:** whenever someone moves a person up or down against the ranking, record who, from where to where, and why. Overrides are some of the most useful information you have.
- **Check below the cut-off every round.** Look at about ten people just below the line. If the same kind of miss shows up three times, the rules are wrong. Change the checklist (new version number) and re-run the test set.
- **Then the hiring manager reviews** the shortlist (20 to 30 people at most per session), with a one-line "why I'm showing you this" for each.

Nobody is rejected automatically. Every exclusion stays in a reviewable list with its reason.

## Step 6: Turn unknowns into screening questions

For every must-have marked "unknown" or "partial", write one question for the first call that would settle it, with what a good answer contains. That way the screen fills exactly the gaps the profile left (module 15).

## Step 7: Keep fit and proof separate

Screening decides **who's worth talking to**. Assessment (modules 15 and 16) proves **whether they can do the job**. Keep them as separate outputs. A strong evidence match is a reason to interview, not a hire decision.

## Check fairness as you go

- Watch pass rates at each stage, by source and company size, and by group where you're allowed to collect that data. If one group drops off sharply at a stage, look at the rule doing it.
- Keep the version history of your rules, the override log and the test-set results. If a decision is ever questioned, you can show what you checked, how and who decided.

## Search by meaning to find people, not to rank them

AI search and AI match scores in ATS and sourcing tools mostly measure how close a profile's words are to the job ad. They're good for building a wide list, because they find people who describe the work in other words. They aren't evidence of fit: a tailored CV scores high, and a strong person who never tailored theirs scores low. Use them to find people; decide the order with Steps 2 and 3. If you have a tool's scores, look at where they disagree most with your tiers (a high score with only level 0 or 1 lines, a low score with level 3 lines). Those disagreements are where tools mislead.

## High-volume inbound: route, don't reject

When hundreds of people apply, sort applications into review queues so strong applicants hear back fast:
1. **Free checks first:** complete enough to judge, meets the location rule, work rights answered where it's lawful to ask, not a duplicate.
2. **Closed questions:** each must-have becomes a yes, no or unknown question, answered with a quoted line, its level and a confidence number.
3. **Rules agreed in advance:** every must-have "yes" above the agreed confidence line goes to fast-track review; any "no", "unknown", low confidence or flag goes to careful review; the rest to standard review.
4. **A person reads every application** before any decision. Nobody is rejected by the router.
5. **Each week, check each queue blind:** read 20 from each without seeing the queue, and compare.

Template: `templates/applicant-routing-rules.md`; skill: `skills/applicant-router/`.

## Tools that help here

- **Reading profiles against requirements:** the `evidence-screener` skill in a Claude Project with your role context file (with identifying details removed); AI matching in your ATS or sourcing tool (Ashby, Gem, SeekOut, Juicebox).
- **Review sheets:** a shared spreadsheet or Airtable, or your ATS's review features.
- **Profile freshness (is the person still at that company?):** enrichment providers such as Clay or People Data Labs.

## Worked example

*A financial-services firm hiring a GTM recruiter in New York.* (Details removed.)

- Pulled full work histories, then ran simple rules first to remove only obvious misses, keeping every exclusion with its reason.
- Found that simple keyword rules misplaced a meaningful share of people. Role descriptions often hid real sales-recruiting work behind generic wording. That's what pushed us to read histories by meaning against each must-have, with "unknown" kept separate.
- Grouped people into tiers, with a separate "check" group for borderline profiles needing a human look, and a list of mapped people whose histories hadn't been checked yet.
- Kept a blind review tab (no ranking visible) and a separate key, so a person could judge before seeing the system's view.

## Before you move on

- [ ] Must-haves turned into a checklist with clear and partial evidence defined
- [ ] Every person checked: meets / partial / gap / unknown, with quoted lines graded 0 to 3
- [ ] No "meets" resting on a level 0 or 1 line; AI match scores used to find people, not to rank them
- [ ] Identifying details removed before any AI reads profiles; hidden-instruction check on
- [ ] Tiers by must-haves, not a single total; top tier ordered side by side with reasons
- [ ] Screening checked against the test set; rules versioned
- [ ] Human review done, person first; override log kept; below-cut-off sample checked
- [ ] Screening questions written for every unknown
