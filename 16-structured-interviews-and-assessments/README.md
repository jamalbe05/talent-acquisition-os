# 16 · Structured interviews and assessments

Unstructured interviews, the friendly "let's see how we get on" kind, are one of the weakest ways to predict job performance. Structured interviews are one of the strongest. A large review of hiring methods (Sackett, Zhang, Berry and Lievens, 2022, in the *Journal of Applied Psychology*) put structured interviews at the top, with unstructured ones predicting far less well.

Structure doesn't make interviews cold. It means every candidate gets the same questions, every answer is judged against the same written standard, and the decision is made on evidence rather than on who the panel liked. It's also faster: when everyone knows what a good answer sounds like, there's very little left to argue about afterwards.

## What you'll produce

1. An **interview plan**: stages, who runs each, and which must-haves each stage owns.
2. A **question bank**: one main question per requirement, with follow-ups and strong and weak answers.
3. A **scorecard** with a clear description of each score.
4. **Work samples** that look like the real job.

Templates: `templates/interview-plan.md`, `templates/scorecard.md`. Skills: `skills/interview-loop-builder/`, `skills/non-leading-question-bank/`, `skills/interview-rubric-builder/`, `skills/depth-probe-ladder/`, `skills/planted-mistake-task/`.

## Step 1: Every question traces back to a requirement

This is the rule everything else follows: **every question maps to one written requirement, and every must-have is tested once, properly, somewhere in the process.** Nothing is tested twice; nothing is missed.

Before writing questions, look at the team the person is joining: what strengths it already has, what's missing and what it will need next. You're not trying to build a team of identical CVs. You're testing whether this person adds the missing capability. Note which requirements must already be present and which can be taught, so interviewers don't mark people down for things you'll train.

It also protects you. If a hiring decision is ever questioned, internally or legally, you can show what you agreed you needed, how you tested it, and what evidence you scored.

## Step 2: Design the stages

- **Four stages or fewer,** unless there's a strong reason. Research on large interview datasets (for example Google's analysis of its own hiring) suggests a handful of well-run interviews predict about as well as many more. Extra rounds mostly add calendar time, and if your process has eight steps, at least two are probably testing the same thing.
- **Give every stage one job.** Assign every requirement to the single stage that checks it. Where two stages check the same thing, combine or cut one.
- **Cap the candidate's total time.** Candidate time is a cost the process spends, so spend it carefully. Keep take-home work to about two hours unless your hiring bar allows more, and the whole process to a few hours.
- **Say in the plan where paths differ by seniority** (for example, no system-design round for mid-level roles) rather than improvising later.

A typical shape:
1. **Screening call** (module 15): openers, evidence on the unknowns, practical details.
2. **Hiring manager interview:** the core must-haves for the role.
3. **Work sample or working session:** the closest legal and practical version of the real job.
4. **Final conversation:** ways of working, team, the candidate's questions, closing.

## Step 3: Write questions that don't give the answer away

A leading question hands the candidate the answer. "We value ownership here; tell me about a time you took ownership" gets a story about ownership from everyone who wants the job. You've measured their ability to tell what you want to hear.

**Six rules:**
1. **Never restate the requirement in the question.** Not "How do you handle ambiguity?" but "Tell me about a piece of work where the goal changed halfway through. What did you do next?"
2. **Keep tools, industries and domains in the scoring guide, not in the question.** Not "Tell me about your Kubernetes experience" but "Walk me through the hardest piece of work you've owned in the last year. What kept going wrong, and how did you fix it?" The tool belongs in the strong-answer guide.
3. **Test traits through situations, never self-assessment.** Not "Would you describe yourself as adaptable?" but "Tell me about a way of working you used to rely on that you've since dropped. What made you change?"
4. **Prefer real past examples to hypotheticals.** The past actually happened and survives follow-up. Use a scenario question only where there's no clean past example, and keep it to one or two per process.
5. **One question, one target.** The follow-up digs deeper into the same requirement. It never rescues a struggling candidate with an easier version. Silence after a weak answer is information.
6. **Nothing legally risky:** no questions about age, family or marital status, pregnancy or plans for children, health or disability, religion, or nationality beyond the right to work. If a manager has a real business need behind one of these (such as travel), state the requirement plainly instead of probing personal circumstances.

**Never use:** "Would you say you are…", "How important is X to you?", "Tell me about your experience with [tool]", yes/no questions ("Do you have…", "Have you ever…"), several questions stacked into one, telegraphing preambles ("We really value X here, so…"), vague culture-fit questions with no requirement behind them, and brain teasers unrelated to the work.

## Step 4: Go deeper on every answer

Smooth answers are easy to prepare, especially with AI. Genuine experience reveals itself when you dig past the first answer into details only someone who was there would know. Use five follow-ups, adapted to each question:
1. **Your part:** "Which bits were yours, and which were other people's?"
2. **The detail:** "Take me through it step by step. Which tools, which figures?"
3. **When it went wrong:** "What didn't work, and what was your first move?"
4. **The choices:** "What did you rule out, and why?"
5. **Looking back:** "If you did it again tomorrow, what would change?"

People who did the work can keep going with detail for a long time. People who didn't run out quickly.

**Warning signs:** "we" everywhere and "I" nowhere; impressive numbers they can't explain how they measured; a neat story with nothing that went wrong and no hard choices; answering a slightly different question; not being able to go one level deeper on their own example.

**Judge depth, not style.** AI-text detectors are unreliable, and a well-written answer isn't proof of cheating. Missing detail is the signal.

Also prepare three or four follow-ups per question that move off the expected script. It's the best defence against scripted or AI-fed answers (module 14).

## Step 5: Write the scoring guide before the first candidate

For every question, write down before anyone is interviewed:
- **What a strong answer contains,** in observable terms. "Communicates well" isn't allowed. "Explains the technical decision in terms a non-specialist could follow, without being asked to simplify" is.
- **What a weak answer sounds like,** including the ones that sound good: the polished answer with no specifics, or the team's achievement presented as their own.
- **At the right level:** what's strong for a mid-level person may be weak for a senior one. Say which level the guide expects.
- **The warning signs from your past mis-hires** (company hiring bar, question 10).

**Use a 1 to 5 scale, with a written description of at least 1, 3 and 5** for every requirement. A scale without descriptions is a mood ring, and 1 to 4 scales push too many scores onto the line between 2 and 3. If you weight requirements, make the weights add to 100% and agree them before interviews start. Name **one dealbreaker**: an answer that fails the candidate whatever else happens.

Use **the same scoring guide for every candidate.** Never change it mid-process for one person.

## Step 6: Make the work sample look like the job

- **Mirror the real work.** A real (cleaned-up) problem from the backlog beats a puzzle. The team's real funnel data beats an invented case.
- **Use it late,** for finalists or people the team would seriously consider, and **keep it fictional** where it touches live products or customers, so it's not unpaid consulting.
- **Write a short brief:** the scenario, audience, objective, assumptions, constraints, expected time, format, who'll be there, how it will be judged, and when they'll hear back.
- **Cap the time** and say so.
- **Answer their questions.** Let candidates ask for clarification, like they would at work.
- **Score the thinking, not the polish:** framing the problem, reasoning and trade-offs, relevance to the role, measurement, communication, adapting when assumptions change, judgement, and treating questions as a dialogue.
- **Have them present and defend it live** rather than accepting take-home work on its own (module 14).

### Testing how people work with AI
Most work now involves AI, so decide the rule for each stage and test the skill that actually matters: **knowing when the AI is wrong.**
- Include at least one task where AI is allowed or expected, and score **how they direct it, check it and own the result**, not how they prompt.
- Include **a short part with no AI at all,** so you see the person's own thinking before any tool influences it.
- **Give them AI-written work with real mistakes planted in it** and ask: "Would you ship this? What would you check first?" Strong candidates notice quickly when a result can't be right and check that each fix actually changes it. Weaker ones go through the work line by line without ever looking at whether the answer makes sense.
- **Start from a symptom, not a system.** "Our biggest customer says their invoices have been wrong for two months. Here's their email. What do you do?" Strong candidates ask who's affected and what the logs say before jumping to a fix. Score the clarifying questions; that's most of the job now.
- **Offer options and ask them to choose:** present three possible approaches, the sort an AI tool might propose, and ask which fits this team and why.
- **If a current AI model can solve your exercise easily, you're measuring the model.** Test every task against one before using it.
- **Ask about judgement, not tools.** Asking which tools someone uses reveals very little. Asking how they'd spot that an AI answer is wrong reveals a lot.

**A scorecard for AI-era judgement:**

| Criterion | Weak | Strong |
|---|---|---|
| Framing the problem | Starts listing fixes straight away | Asks who's affected, what the data says and what "done" means |
| Checking | Trusts output that looks plausible | Runs it, compares with an expected result, tests edge cases |
| Trade-offs | Goes with whatever option comes first | Picks the option that suits this team's limits, and names what they sacrificed |
| Understanding | Can't explain the parts AI wrote | Can say what each part does and where it's most likely to fail |
| Judgement about AI | Hands everything to AI | Knows which parts they'd keep for themselves, and can say why |

## Step 7: What's changed by function

Use these as **evidence to look for**, never as filters:
- **Engineering:** ships end to end; works across the stack; frames the problem before building; reviews AI-generated code critically; stays accountable after release.
- **Sales and go-to-market:** builds and improves the system rather than just running it; reads their own numbers; deep in one area and fluent in the others; can show how their approach has changed.
- **Design:** taste and judgement; works at engineering pace and enables rather than blocks; prototypes first; owns what gets built.

Questions that work across functions:
- "Pick a normal week now and a normal week a year ago. What's different about how you get your work done, and what have you stopped doing altogether?" (Strong: specific changes, including something they've stopped. Weak: vague tool names and nothing that has actually changed.)
- "Tell me about a problem you had to solve when the person who usually helps wasn't available. What did you try, in what order?"
- "Tell me about something broken outside your own job that you decided to fix. Why you, and what happened?"

## Step 8: Run the interview well

- **Interviewer slots booked** before the role opens (module 08).
- **A welcome that nobody scores:** agenda first, then an easy question. Same for everyone.
- **Tell them the AI rule** for this stage at the start.
- **Score each answer from 1 to 5 during the interview,** with a short note, while it's fresh. Memories fade and get rewritten by the debrief.
- **Let a tool take notes** (with consent) so you can look at the person. Nobody feels heard by someone who's typing.
- **Leave ten minutes for their questions,** not as a formality.
- **Spend the last five minutes selling the role,** using the role pitch (module 04).
- **Submit scores before seeing anyone else's** (module 18).

## Tools that help here

- **Interview plans and scorecards:** Ashby, Greenhouse, Lever, Workday.
- **Recording, notes and interview intelligence:** BrightHire, Metaview, Fathom (with consent).
- **Work samples and coding:** CoderPad, HackerRank, Codility, or a shared document with a real (cleaned-up) task.
- **Building the bank and guides:** the skills listed above, in a Claude Project with your role brief and company hiring bar.

## Before you move on

- [ ] Every must-have mapped to exactly one stage; no overlaps, no gaps
- [ ] Four stages or fewer; total candidate time capped
- [ ] One main question per requirement, checked against the six rules
- [ ] Follow-up ladder and off-script follow-ups for every question
- [ ] Strong and weak answers written for every question, at the right level
- [ ] 1–5 scale with written descriptions; weights and one dealbreaker agreed
- [ ] Work sample mirrors the job, is capped, and is defended live
- [ ] AI rule per stage; one AI-free segment; a checking task with planted mistakes
- [ ] Every task tested against a current AI model
