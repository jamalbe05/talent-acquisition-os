# 10 · Sourcing and search

Sourced candidates are some of the best hires you'll make, and the people you most want are usually the ones nobody else is messaging. Most recruiters run the same search string, read page one of the same results and message the same "open to work" profiles. Those people get ten messages a week and answer none.

This module is about finding everyone else: people the platforms rank low, people who barely use LinkedIn, and people who show their skill through their work rather than their profile.

## What you'll produce

1. **Search strings** for each platform you use, built from the role brief.
2. A list of people found through **evidence of their work**, not just their titles.
3. **Enriched profiles** with links you're confident belong to the same person.

Templates: `templates/search-plan.md`. Skills: `skills/search-string-builder/`, `skills/public-work-finder/`, `skills/talent-signal-sourcing/`.

## Step 1: Use the words people actually use

Open the profiles of five people already doing this job well and copy their exact words: titles, skills and domain terms. Group them:

| Titles | Skills | Domain |
|---|---|---|
| e.g. Customer Success Manager, Account Manager, Client Partner, Renewals Manager | e.g. renewals, churn, expansion, QBRs | e.g. B2B SaaS, fintech |

## Step 2: Build clean search strings

**The rules that matter most:**
- **Titles go in one OR group. The single must-have skill goes in AND. Domain words go in another OR group.** For example: `("customer success manager" OR "account manager" OR "client partner") AND renewals AND (SaaS OR software)`.
- **AND at most three requirement groups.** Each extra AND removes everyone who simply never wrote that word on their profile.
- **Leave nice-to-haves out of the string.** ANDing a nice-to-have silently deletes people who have it but didn't mention it.
- **Fold seniority into the titles** ("senior customer success manager") rather than ANDing "senior" on its own.
- **Use NOT only for noise you've actually seen** in the results, never to rescue a vague search. NOT can remove the very person you wanted.
- **Quote every phrase and put operators in capitals.** Check that brackets and quotes are balanced. An unbalanced string fails silently.
- **Change one thing at a time,** then read the first 20 results before changing anything else.

**Fixing a string that returns the wrong people:**

| Problem | Fix |
|---|---|
| Results full of recruiters | Exclude them: `NOT (recruiter OR sourcer OR "talent acquisition")` |
| No results at all | Drop one AND term, retype the quotation marks, and put AND, OR and NOT in capitals |
| Lots of loosely related people | Make your single essential skill an AND term |
| Wrong level of seniority | Filter by title, or use intitle: on Google |
| Getting job adverts, not people | Limit Google to profile pages with site:linkedin.com/in |

**Platform differences:**
- **LinkedIn search bar:** quotes, brackets, AND, OR, NOT in capitals. No wildcards. Plus and minus aren't officially supported; use NOT.
- **LinkedIn Recruiter:** the "must have / can have / doesn't have" boxes are AND, OR and NOT under friendlier names. Boolean works in titles, companies, skills, schools and industries.
- **Google X-ray:** `site:linkedin.com/in` followed by your terms. No space after `site:`. A space already means AND. Exclude with a minus sign. Keep strings to around 32 words or fewer, because Google ignores the rest.
- **GitHub user search:** qualifiers like `location:`, `language:`, `followers:`. GitHub caps the number of operators and the length of a query, so lower the follower threshold before adding NOTs.
- **Job boards and résumé databases (Indeed, Dice and others):** most support AND, OR and NOT; test grouped strings, because support for brackets varies.
- **Your ATS:** varies by vendor. Test before relying on it.

**Search without the title too.** Run at least two searches by skill and domain only, with no title at all. Some of the best people have odd titles that no title search will find.

### Plain-English search tools
AI sourcing tools that take a plain-English brief work differently from Boolean. In Boolean, a person who never wrote a word is removed. In a good ranking tool, they just drop below the people who clearly match. That's often better for rare profiles. Either way, give the tool the role in one line from your brief and check the first results against your must-haves.

## Step 3: Search where people show their work

Profiles say what people claim. Public work shows what they've done. Search the places your target people leave evidence:

1. **Your silver medalists:** last year's finalists, already in your ATS (module 11).
2. **People who left on good terms** (module 11).
3. **Code:** GitHub (by location, language and followers), GitLab, Stack Overflow.
4. **Talks:** conference speaker lists and session catalogues.
5. **Writing:** blogs, Medium, Substack, dev.to, industry publications and newsletters.
6. **Design work:** Dribbble, Behance, personal portfolios.
7. **Research and invention:** Google Scholar, arXiv, patent databases.
8. **Data and machine learning:** Kaggle leaderboards, Hugging Face.
9. **Recognition:** award winners and judges, "top voices" and rising-star lists, podcast guests.
10. **Teams in transition:** companies with recent layoffs, reorganisations or acquisitions (module 09).

Also try:
- **Lookalikes:** give an AI tool three to five of your strongest profiles and ask what they have in common (career paths, companies, communities, the content they create), and where else people like them can be found.
- **Network overlaps:** great people know other great people. Look at which communities, conferences, newsletters and podcasts your strongest profiles share.
- **Engagement, not just followers:** find the most respected voices in the field and look at who actively comments on and discusses their work. Active, thoughtful commenters are more likely to be practitioners than people who just follow.
- **Company team pages, case studies and credits:** agencies and studios often credit the people who did the work.

## Step 4: Enrich carefully

Enrichment means adding a person's other profiles, website and contact details to what you've found. The most important rule: **only link a profile when you have positive evidence it's the same person.**

Good evidence:
- the profile is linked from their own bio or website;
- the profile links back to one you've already confirmed;
- the same full name **and** details that line up (the same employer, the same city, the same speaker bio).

A similar username or a common name on its own isn't evidence. If two people could plausibly own a profile, leave it blank. A wrong link is worse than no link. Never construct or guess a URL or an email address to fill a gap.

Keep enrichment separate from judgement: collect the facts first, then assess the person (module 13).

## Step 5: Know who's likely to move

Not everyone who fits will move now. These signals suggest someone may be open to it:
- two to four years in their current seat with no promotion;
- close to a vesting date (often at the one-year mark or the four-year mark);
- their company has had layoffs, a restructure, an acquisition or a change of leadership;
- the manager or teammates they worked closely with have moved on;
- the person above them was promoted or left, or a new leader has arrived and is reshaping the team;
- an "open to work" flag (genuine, but visible to every other recruiter too).

Some signals point the other way. Someone who **joined or was promoted in roughly the last six to twelve months** is usually less likely to move, however good a fit they are. Move them down the list rather than off it.

Recent events count for more than old ones, and two signals together count for more than one.

Use these only to decide who to contact first. Keep them separate from whether the person fits the role, and **never mention them in a message**.

Keep one signal apart from the rest: **starting something**. A bio changed to "building…" or "something new", new public code repositories, or a new company website often appear before anything changes on LinkedIn. Record it as a separate flag, not a reason to move someone up the list. The person may be leaving to found their own company, not to join yours. It's most useful for founder-type roles and first-team hires, and it's a cue to watch the new company: if it gets going, it will soon need its first hires. Use only public, professional information, and like the other signals, never mention it in a message.

## Prompts that help

Keep candidate names, contact details and CVs out of general-purpose AI tools. Use the brief and people's public work.

- **Search plan:** "From this role brief, write: a one-line brief, the four or five must-haves written as evidence, eight title variants with skill synonyms, one LinkedIn Boolean string, two skill-only searches without a title, and three Google X-ray strings under 32 words each."
- **Research one person's public work:** "Here is a candidate's public work [paste a talk abstract, README or article]. What's the most impressive specific thing they built or solved, and why is it relevant to this role [one-line brief]? Maximum 50 words."
- **Sourcing ideas:** "List specific places to find strong [role] people: awards and their judges, conference speaker lists, podcasts, newsletters, communities and open-source projects. For each: the source, how strong a signal it is, and how hard it would be to collect the names automatically."

## Map a target team

When a feeder company matters, map the team: the leader, the people doing the work, reporting lines marked as stated or inferred, and real referral paths through your colleagues. Every name needs a link and evidence they work there now. Skill: `skills/target-team-map/`.

Before searching, check the role brief for which must-haves a search tool can filter on. The rest will be missing from every result list and has to be screened (module 06).

## Tools that help here

- **Search:** LinkedIn Recruiter, Sales Navigator, Google, GitHub, SeekOut, Juicebox, Gem.
- **Boolean help:** Boolean builders in most sourcing tools; the `search-string-builder` skill.
- **Enrichment:** Clay, Apollo, People Data Labs, Hunter, ContactOut; or an AI tool with web search for small, careful batches.
- **Public work:** GitHub, Sessionize, Google Scholar, Kaggle, Hugging Face, Dribbble, Behance, podcast directories.
- **Founders and brand-new companies:** founder-detection tools investors use (Evertrace, Harmonic); public company registers (for example UK Companies House, US state business filings, UAE trade licence registers).
- **Research grants:** NIH RePORTER, NSF Award Search, EU CORDIS, UKRI Gateway to Research.

Respect each platform's terms of use. Don't scrape sites that forbid it, and don't log in with automated tools where that's not allowed.

## Before you move on

- [ ] Search words taken from five strong incumbents
- [ ] Strings with titles in OR, one must-have skill in AND, at most three AND groups
- [ ] At least two skill-only searches with no title
- [ ] Results checked 20 at a time, one change at a time
- [ ] Public-work sources searched for this role
- [ ] Enriched links only where there's positive evidence of the same person
- [ ] Likely-to-move signals recorded separately from fit
