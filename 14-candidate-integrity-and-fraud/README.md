# 14 · Candidate integrity and fraud

Candidate fraud is real and growing: fake profiles, people paid to interview on someone else's behalf, deepfaked video, and AI feeding answers in real time. Remote hiring makes all of it easier. A fraudulent hire is also a security risk, because they may get access to systems and data.

But the opposite mistake is just as costly. Most recruiters say they've turned away real candidates because their applications "looked like AI", and teams that have been burned once tend to tighten every step for everyone. A detector that judges how a CV reads is a poor signal. Researchers at Stanford (Liang and colleagues, 2023) found that popular AI-text detectors wrongly flagged most essays written by non-native English speakers as AI-written, because plain, careful writing is what the detectors read as "AI". The study was about essays, not CVs, but the pattern is the point: the people most likely to be flagged are often real people writing in a second or third language.

This module catches fraud without punishing real people.

## The principles

1. **A warning sign means check, never reject.** One signal is a reason to dig further, not a verdict.
2. **Check identity where it matters, the same way for everyone.** Not on a hunch about wording.
3. **Don't check before you've shown interest.** Heavy checks at the very start drive away good passive candidates. Put identity checks right after mutual interest is established.
4. **Match the checks to the risk of the role.**
5. **Verify, don't confront.** If something seems off in an interview, turn it into a verification conversation, never an accusation.
6. **Recruiters can't be the only defence.** Fraud is a security issue, owned jointly with IT and Security.
7. **"Sounds like AI" is never a reason to reject anyone.**

Template: `templates/integrity-check.md`. Skill: `skills/candidate-integrity-check/`.

## Step 1: Find where it's happening

Look back at past candidates and hires:
- Which roles and which channels did suspicious candidates come through?
- Where did assessment performance and live interview performance disagree? Someone who aces a test but can't explain their thinking live may have had help, or may not be the person who took the test.
- Which roles give access to sensitive systems or data?

Risk is usually highest in fully remote technical roles (software engineering, IT, security) and roles with access to sensitive data, and it's spreading into fast-hired remote roles like customer support. Customer-facing roles see less, because the work is so interactive.

## Step 2: Set a risk level per role

- **High** (access to production systems, money or sensitive data): heavier identity checks, earlier, and an in-person final stage where doubt remains.
- **Medium:** standard checks after mutual interest; cameras on in interviews.
- **Lower** (entry-level, high-volume): look for automated patterns (bot applications, copy-paste answers) rather than heavy individual checks.

## Step 3: Deter it up front

- Tell candidates **they'll be identity-checked** and **interviews are recorded (with consent)**. Real candidates find this reassuring; it signals high standards. Fraudsters look for easier targets.
- Mention **in-person stages or onboarding** where they exist.
- Write **specific job descriptions** with one or two **company-specific application questions** (module 05). Generic job descriptions make it trivial to auto-generate a matching CV.

## Step 4: Check before the first interview

Look for these, and treat each one as a reason to check, never as proof:
- **Profiles that don't match:** dates or titles on the CV that differ from public profiles.
- **Very new profiles:** a professional profile created very recently, with senior experience and almost no history.
- **Location mismatches:** contact details or phone number that don't fit the claimed location.
- **Automated applying:** applications arriving within seconds of the job going live, or copying the job description word for word.
- **The same wording** showing up in several different applications.
- **Major claims with no public trace** anywhere.
- **Profile photos** that look generated or stock-like.

Check claims against a source the candidate didn't write: their public work, the employer's own site, a referee you find yourself. Re-reading the same profile in another tool, or re-running the same data provider, only agrees with itself. Record each important claim on the evidence card as claimed only, backed up or contradicted, and carry it forward to the next stage (`EVIDENCE-RULES.md`).

For anything medium or high risk, write down the **exact check** to run: a live video call with ID, a question only the real person could answer about their past work or employers, or a reference you find yourself.

## Step 5: During interviews

- **Cameras on** for all interviews; record with consent. If you use a fraud-detection feature, get separate consent for it and offer an alternative.
- **Check identity at more than one point** where it's lawful (for example, ID at the first screen, a name match, a profile match). What you're allowed to ask for differs by country.
- **Use conversational, unscripted interviews.** Static "tell me about a time when…" questions are easy for AI tools and stand-ins to beat. Prepare three or four follow-ups per question that move off the expected script (module 16).
- **Don't accept take-home work on its own as proof.** Ask candidates to present it live, defend their choices, critique it, or change it under a new constraint.
- **Train interviewers to notice** unnatural pauses, eyes constantly moving off-screen, overly polished answers after a delay, repeating the question to buy time, lips not matching speech, or avoiding the camera. Also train them on the positive signals: strong candidates ask good questions and talk through their thinking as they work.

**The candidate risk signals, in four groups:**

| Group | What to look for |
|---|---|
| Identity history | Accounts that look automated or mass-produced; a new profile with senior experience; a generated-looking photo |
| Interview behaviour | Delays followed by very polished answers; repeating the question before answering |
| Can they explain it? | Perfect work, but can't explain the trade-offs or decisions behind it |
| Physical presence | Avoids being on camera or claims constant technical problems; evasive when in-person stages come up |

## Step 6: If something seems wrong

1. **Switch to verification, calmly.** Ask the candidate to explain in more detail, walk through how they built something, adapt it to a new constraint, or describe their past employers and colleagues, within lawful questions.
2. **If you're still unconvinced, end the interview politely** without accusing them (for example, thank them for their time and say it isn't the right fit today).
3. **Record what you observed** and tag the candidate in your ATS according to your procedure.
4. **Ask for a second opinion.** Share the relevant clip with your internal security or identity experts before any final decision.
5. For high-risk roles where doubt remains, **require an in-person final stage.**

Don't add extra interview stages for everyone to compensate. Fix the specific step that was weak.

## Step 7: Write the procedure with IT and Security

Agree in writing: who's told when fraud is suspected, what evidence is kept, what happens at each outcome, and how detection results reach both TA and Security. Brief hiring managers that these checks protect their interview time: every hour they spend interviewing should be with a real, qualified person.

Treat any automated fraud flag as advice for a person to weigh, never an automatic rejection.

## Step 8: Don't overcorrect

- **Look at who your filters reject.** Take the last 50 people rejected as "looks like AI" or "suspicious". How many of them write in English as a second language? If that number worries you, the filter is doing a job you never gave it.
- **Fix the step that failed after a bad case,** rather than making every step harder for everyone.
- **Write down what AI use is fine** for candidates (for example, grammar help on a CV) and tell them before the process starts, not after (module 25).

## Tools that help here

- **Identity and fraud detection:** Persona, Socure, Clear, Tofu, Ribbon; fraud and integrity flags in interview-intelligence tools (BrightHire, Metaview) and some ATSs (Ashby, Greenhouse).
- **Recording and transcripts:** BrightHire, Metaview, Fathom, Zoom, Google Meet (with consent).
- **Background checks after the offer:** Checkr, HireRight, Sterling.

Check what's lawful to collect in each country before choosing tools.

## Before you move on

- [ ] Past fraud audited: roles, channels, test-versus-live gaps
- [ ] Risk level set for each role
- [ ] Candidates told about identity checks and recording
- [ ] Pre-interview checks defined, each with the exact follow-up check
- [ ] Cameras on; consent wording; checks at more than one point where lawful
- [ ] Interviewers trained on warning signs and strong-candidate signals
- [ ] "Verify, don't confront" script and ATS tag in place
- [ ] Written procedure agreed with IT and Security
- [ ] Rejected-as-suspicious list reviewed for bias
