# 25 · AI governance and compliance

AI is now part of almost every hiring process: sourcing, screening, scheduling, note-taking, interviewing. Using it isn't what sets teams apart any more. What sets them apart is how clearly they decide what it's used for, where a person's judgement still sits, and whether they can explain any decision it touched.

Candidates feel this too. Many say employers' AI rules aren't clear, many were never told up front that AI would be involved in evaluating them, and a meaningful share have walked away from a process because of an AI interview. Most don't want *less* AI. They want to know the deal first.

This module sets the rules, keeps people genuinely in charge of decisions, and keeps you within the law.

**This isn't legal advice.** Laws on AI in hiring are changing quickly. Check the current rules for every location you hire in with qualified counsel.

## What you'll produce

1. An **AI use policy for hiring**: the rule for each stage, what you use AI for, who decides, what you keep and candidates' rights.
2. **Real human review** of any tool that screens or scores people.
3. A **compliance map** for the places you hire.
4. A **data routine**: what you collect, how long you keep it and who can see it.

Templates: `templates/ai-use-policy.md`, `templates/ai-tool-review.md`. Skills: `skills/ai-use-policy-writer/`, `skills/ai-tool-pilot-plan/`.

## Step 1: Write the AI rule for every stage

If candidates have to guess the rules, the same person can look slow (if they guessed "no AI" and you expected it) or like a cheat (if they guessed "yes" and you didn't). Write one rule per stage, put it in the invitation or preparation guide, and repeat it at the start of each interview. It takes twenty seconds.

| Stage | A sensible default | What you're looking for |
|---|---|---|
| Application / CV | Yes, for tidying wording; start from their own draft | Their actual experience, in their own words |
| Screening call | No | How they talk about their own work |
| Take-home or work sample | Up to you; if allowed, ask them to say what they used and where | If allowed, how they guided and checked it |
| Live interview / challenge | No AI; looking things up in documentation is fine | How they reason before a tool suggests an answer |
| AI review exercise | They review AI-written work; they don't generate it | Whether they catch what's wrong |
| Final conversation | No | Judgement, trade-offs, how they work with others |

Make the scorecard match the rule: **never mark someone down for using AI where it was allowed.** Every interviewer should know and agree with the rule.

## Step 2: Say how *you* use AI

Tell candidates what you use AI for (for example drafting job descriptions, preparing questions, transcribing interviews with permission, tidying notes, sourcing) and what it doesn't do. If any tool screens, ranks or scores candidates, say so: what it looks at, what role it plays, and that a person makes the final decision. If that ever changes, tell candidates before it happens.

Also write down internally:
- **Approved uses** of AI in hiring, and approved tools.
- **What only people decide:** every advance, reject and hire decision.
- **Data rules for AI tools:** what candidate data may go into which tools, especially custom assistants built by the team. Strip identifying details before any general-purpose AI tool reads candidate information; narrow lists inside your ATS before sending anything to an outside model.

## Step 3: Make human review real

A person clicking "approve" after the AI has already decided isn't oversight. It's a signature. A University of Washington study (Wilson and colleagues, 2025) found that when people screened candidates alongside a biased AI's suggestions, they tended to copy its preferences, and with a strongly biased AI they followed its picks most of the time. The participants weren't trained recruiters, but the lesson for any review step is clear.

Two tests (the UK data regulator's guidance puts them well):
1. **Can you see the evidence behind the result?** The reviewer sees the candidate's actual answers and work, plus information the tool didn't consider, not just a score on a dashboard. Could you show, for any candidate, what they did, how it was scored, by whom and on what basis, clearly enough to answer a rejected candidate who asked for their data?
2. **Can the reviewer disagree with the tool, and do they?** The reviewer must have the authority, judgement and competence to change the outcome **before** it's applied.

In practice:
- **The person scores first, then sees the tool's score.** Where they disagree, that candidate gets a closer look.
- **Review every candidate, including low scorers.** If reviewers look closely at the strongest and only glance at the rest before rejecting them, those rejections are effectively automated.
- **Count overrides.** If reviewers almost never disagree with the tool, you don't have oversight; you have an expensive rubber stamp.
- **Try this:** take the last 20 candidates a tool scored, hide the scores, have a reviewer score them from scratch, and compare. Talk through every mismatch.
- Setting up or configuring a tool months ago doesn't count as human involvement in today's decision.

## Step 4: Keep the evidence

For every hiring decision: notes taken during interviews (not from memory afterwards); the candidate's work; a scorecard with a reason for every score; any tool's output and whether a person overrode it; and who made the decision. Set a retention period for each location, then delete on schedule.

## Step 5: Give candidates rights

Tell candidates they can:
- ask which tools are used at each step and what they do;
- ask for a person to review any decision;
- ask for feedback on their interview;
and give them a named contact to do it.

## Step 6: Know the rules where you hire

The landscape changes fast. Examples to check (as of late 2026):
- **European Union:** the EU AI Act treats AI used in recruitment and selection as high-risk. Its high-risk obligations, including for employers that use such tools, apply from **2 December 2027** after the Digital Omnibus changed the date. Transparency duties and the GDPR's rules on automated decisions already apply.
- **United Kingdom:** the Data (Use and Access) Act 2025 allows more automated decision-making, but only with protections, such as being able to contest a decision and have a person look at it. The Information Commissioner's Office has published guidance on AI in recruitment ("Recruitment rewired").
- **New York City:** Local Law 144 bans using an automated employment decision tool unless it has had an **independent bias audit within the past year**, a summary is published, and candidates get **notice at least ten business days** before it's used.
- **Colorado:** a revised law on automated decision-making in consequential decisions, including employment, takes effect on 1 January 2027, with notice requirements.
- **California:** rules on automated decision systems in employment, under its civil rights and privacy regulators.
- **Illinois:** rules on AI-analysed video interviews and on AI in employment decisions.
- **Pay transparency:** pay ranges are required in job ads in a growing number of places, and some places ban asking about current or past pay (module 05).

Also check: consent for recording interviews, what identity checks you may run (module 14), and data retention and deletion rules.

## Step 7: Choosing and trialling tools

Before buying or switching on any AI tool that touches candidates:
1. **Pick one bottleneck** and one number to improve, with a baseline measured before any demo.
2. **Ask the vendor:** what does it look at, and what doesn't it? Do you charge per invitation or per completed use? Which model runs it, and what changes when it's upgraded? What bias testing have you done, on what data, and can we see it? What do you provide for audits, notices, records and human review under the laws where we hire?
3. **Run a 30-day trial** with a recruiter checking every output, correcting it and watching for bias.
4. **Only then let it run more freely,** and keep checking.
5. **Report the number against the baseline** at day 30, and again three to four quarters later.
6. **Be able to switch it off.** Know how to pause any tool quickly if something goes wrong.

## Step 8: Check fairness

- Track pass rates at each stage by group, where the law allows you to collect that data, and by source and company size where it doesn't.
- Look at who your filters reject (module 14), especially anyone rejected for "sounding like AI".
- Sample people just below each cut-off and see whether they should have gone through.
- Keep a set of labelled test profiles (module 07) and re-check any tool or rule change against it before using it.
- Version your screening rules, so you can always say which rules produced which result.

## Step 9: Review it every quarter

AI tools change every few months. A rule reviewed every quarter is better than a rule nobody wrote down. Review the policy, the tools in use, override rates, fairness checks and candidate feedback each quarter.

## Test an AI tool on known answers before it goes live

Before an AI screening or matching tool touches live candidates, write down what its outputs mean and what happens when it finds no evidence. Run it on 20 or more past candidates whose correct result people already agreed, and set the agreement you need (for example 8 in 10) before the test. Set the day-30 pass or fail lines before the trial starts (`ai-tool-pilot-plan`). Remember that most AI matching measures word similarity, not ability (`EVIDENCE-RULES.md`).

## Tools that help here

- **Bias audits:** independent auditors who specialise in hiring tools; your vendor's audit reports (read them critically).
- **Recording and evidence:** your ATS plus interview-intelligence tools, with consent.
- **Policy drafting:** the `ai-use-policy-writer` skill; the `ai-tool-pilot-plan` skill for trials.

## Before you move on

- [ ] AI rule for every stage, in invites and repeated at each interview; scorecards match it
- [ ] How you use AI explained to candidates; approved uses and data rules written internally
- [ ] Human review passes both tests: evidence visible, reviewer can and does disagree
- [ ] Person scores first; every candidate reviewed; overrides counted
- [ ] Evidence kept per decision; retention periods set
- [ ] Candidate rights published with a named contact
- [ ] Compliance map for every location, checked with counsel
- [ ] New tools trialled for 30 days against one baseline, with an off switch
- [ ] Fairness checks and quarterly policy review in the calendar
