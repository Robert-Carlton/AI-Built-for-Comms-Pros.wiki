<html>
<body>

<!-- ============================================================ -->
<!-- PAGE 4: The-10-Commands.md                                   -->
<!-- ============================================================ -->

# Details about each tool, called "commands" in a Claude Desktop plugin,  and how to use them.



> PR Tools Commands are where the work gets done! Each command is triggered by you to ask PR Tools to complete a task. Learning how to use PR Tools commands is critical to getting the most out of PR Tools, and BEST of all, they are easy to activate...just type them or select one from the menu! Details about what each command does is shown below along with any outputs you should expect. 



All commands are triggered by typing `/` in the Claude Cowork input. Your plugin commands appear prefixed with `pr-pitching:`.

---

## `/pr-pitching:assess-news-value`

**What it does:** Evaluates your announcement against 14 professional newsworthiness criteria and produces a scored assessment with recommendations.

**When to use it:** First step of every campaign, before writing anything.

**What you provide:** A brief description of the announcement, or a draft press release if one exists.

**What you get:**
- Score (High / Medium / Low) for each of the 14 criteria with one-sentence rationale
- Overall rating: Strong / Moderate / Weak
- The single strongest angle for pitching
- Specific suggestions for improving weak criteria
- Red flags that could undercut coverage even if the story is good

**The 14 criteria:** Timeliness, Magnitude, Novelty, Proximity, Human Interest, Conflict, Prominence, Currency, Consequence, Actionability, Visual Potential, Exclusivity, Audience Relevance, Source Credibility.

---

## `/pr-pitching:competitive-scan`

**What it does:** Researches comparable announcements, identifies your unique position, and produces a competitive brief.

**When to use it:** After news value assessment, before drafting the release or pitches.

**What you provide:** The announcement topic, your organization name, and any known competitors or comparable announcements.

**What you get:**
- Overview of how similar announcements have been covered
- Gaps in existing coverage your announcement can fill
- Defensible differentiators — what makes your story different
- Recommended positioning angle based on the competitive landscape

---

## `/pr-pitching:review-release`

**What it does:** Audits an existing press release against structural standards and key messages, or drafts one from scratch.

**When to use it:** Before finalizing any press release for distribution.

**What you provide:** The press release draft, or the announcement details if drafting from scratch.

**What you get:**
- 9-element structural checklist with pass/fail for each element
- Key message audit — which messages landed, which are missing
- Specific red flags flagged and explained (buried lead, unverified superlatives, passive voice overuse, missing data attribution)
- Prioritized revision recommendations
- If drafting: a complete release applying your org's extracted style guide

---

## `/pr-pitching:build-media-list`

**What it does:** Researches and builds a tiered, scored contact list across journalists, influencers, podcasters, newsletter authors, analysts, and community moderators.

**When to use it:** After positioning is set and the release is near-final.

**What you provide:** Announcement topic, target audience profile, geographic scope, preferred coverage types, any known priority contacts.

**What you get:**
- Recommended contact type mix for this announcement
- Full contact table organized by Tier A / B / C with relevance scores (1–5)
- Type-specific scoring rationale for each contact
- Tier A deep-dives with personalized approach notes
- Coverage gap flags where strong fits couldn't be found

> Contacts scoring below 3 are flagged "Do Not Pitch" — pitching them wastes relationship capital.

---

## `/pr-pitching:draft-pitch`

**What it does:** Writes personalized pitch emails by tier and beat, with built-in quality checking.

**When to use it:** Once the media list is set and approved.

**What you provide:** The media list (or a specific journalist/tier), the release, and any personalization notes.

**What you get:**
- Tier A: Fully personalized pitches referencing the journalist's recent work
- Tier B: Tailored pitches with relevant angle called out
- Tier C: Adapted template suitable for broader distribution
- Auto quality score (1–10) and verdict on every pitch — failing pitches are revised before you see them

**Length targets:** Tier A 200–300 words, Tier B 100–175 words, Tier C 75–125 words.

---

## `/pr-pitching:subject-lines`

**What it does:** Generates and scores multiple subject line options for a specific pitch.

**When to use it:** After drafting pitches, before sending.

**What you provide:** The pitch content and journalist/outlet context.

**What you get:**
- 3–5 subject line options, each scored against professional criteria
- Character count and analysis for each
- Explanation of tradeoffs between options
- Recommendation with rationale

**The rules enforced:** Under 60 characters. No "press release," "exciting," "revolutionary," "game-changing," or similar forbidden phrases. No Re: or Fw: prefixes. Specific over clever, always.

---

## `/pr-pitching:follow-up`

**What it does:** Drafts follow-up emails for journalists who haven't responded, with correct timing and tone.

**When to use it:** Day 2–3 after initial outreach for the first follow-up; day 4–5 for the second.

**What you provide:** The original pitch, the journalist, and which follow-up number this is (1 or 2).

**What you get:**
- Follow-up email that adds new information or a different angle — not a restatement of the original pitch
- Tone calibrated to maintain relationship capital, not pressure
- Hard stop at 2 follow-ups — the plugin will not draft a third

---

## `/pr-pitching:coverage-tracker`

**What it does:** Processes campaign coverage and produces a quantified outcomes report.

**When to use it:** As coverage comes in, and again at campaign close for the full report.

**What you provide:** A list of coverage items — outlet, headline, story type, tone, estimated reach — paste or upload as a file.

**What you get:**
- Total placements by tier and platform
- Estimated total reach
- Tone breakdown (positive / neutral / mixed / negative) with rates
- Message penetration analysis if key messages were provided
- Top 5 placements by reach
- Amplification priority recommendations
- Executive-ready narrative summary for leadership reporting
- Honest assessment — if the campaign underperformed, the report says so

---

## `/pr-pitching:campaign-brief`

**What it does:** Compiles all campaign work into a structured Word document deliverable.

**When to use it:** Before a campaign launches (planning brief) or after it closes (results brief).

**What you provide:** The campaign context and which sections to include.

**What you get:**
- 10-section Word document: news value assessment, competitive positioning, release summary, media strategy, outreach plan, coverage results, message penetration, recommendations, and appendices
- Formatted for client delivery or executive presentation
- Downloadable .docx file

---

## `/pr-pitching:learn-style`

**What it does:** Analyzes historical press releases and generates a custom style guide and template.

**When to use it:** During initial setup, and again when your style has evolved significantly.

**What you provide:** 5–10 historical press releases in any format — Word, PDF, plain text.

**What you get:**
- Style guide extracted across 13 dimensions including readability, sentiment, and vocabulary metrics
- Fill-in-the-blanks template matching your actual format
- Extraction notes flagging inconsistencies for human review


See [The Style Learning Workflow: How to have PR Tools learn your style!](https://github.com/Robert-Carlton/AI-Built-for-Comms-Pros/wiki/The-Style-Learning-Workflow:-How-to-have-PR-Tools-learn-your-style!) for full details.