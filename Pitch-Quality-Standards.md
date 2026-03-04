<html>
<body>


<!-- ============================================================ -->
<!-- PAGE 7: Pitch-Quality-Standards.md                           -->
<!-- ============================================================ -->

# Pitch Quality Standards

The plugin enforces specific quality standards on every pitch it generates. These aren't style preferences — they're rules derived from what actually works with journalists. Here's what's enforced and why.

---

## The Subject Line

**Rule: Under 60 characters. Specific, not clever.**

The subject line has one job: get the journalist to open the email. Clever subject lines fail because journalists receive 200+ pitches a week and have no patience for anything that doesn't immediately signal relevance. Specific subject lines work because they answer the journalist's implicit question — "is this for me?" — before they've even clicked.

**What the plugin blocks:**
- Subject lines over 70 characters (flags over 60)
- Phrases: "press release," "for immediate release," "exciting," "revolutionary," "game-changing," "just checking in," "following up," "important announcement," "exclusive opportunity," "breaking news"
- Subject lines starting with Re: or Fw:

**What works:** `[Org] ridership hits 10-year high, up 22% YoY` beats `Exciting news from [Org]!` every single time.

---

## The Opening Line

**Rule: Lead with the news hook. Never lead with company background.**

The first sentence of a pitch is the most important sentence. If a journalist reads nothing else, they read the first sentence. It must contain the news — not context, not pleasantries, not company history.

**What the plugin blocks:**
- Openers: "My name is...," "I hope this email finds you well," "I wanted to reach out," "I am writing to...," "Please find attached," "I hope you're doing well"
- Company intro language in the first 50 words: "was founded in," "is a leading provider," "is proud to announce," "is pleased to announce"

**What works:** Open with the news. The journalist can look up your boilerplate. They can't get the news anywhere else.

---

## Pitch Length

**Rule: Shorter than you think. Never over 350 words.**

| Tier | Target Length |
|---|---|
| Tier A | 200–300 words |
| Tier B | 100–175 words |
| Tier C | 75–125 words |

Longer pitches signal that the sender didn't do the work of figuring out what's most important. Journalists read pitches at speed. If the case for the story isn't made in the first 150 words, it probably isn't getting made.

---

## The Ask

**Rule: Every pitch must end with a specific, actionable ask.**

A pitch without an ask is an announcement, not a pitch. The journalist needs to know exactly what you want them to do.

Acceptable asks:
- Request for a call or interview at specific times
- Offer of an exclusive or early access
- Invitation to a briefing or event
- Request for a response or comment

"Let me know if you have questions" is not an ask. It's a shrug.

---

## Personalization

**Rule: Tier A pitches must reference the journalist's specific recent work.**

Generic pitches — where the journalist's name is the only personalization — are deleted. Tier A targets get pitches that demonstrate you've actually read their work. This means referencing a specific article, noting an angle they've covered before, or acknowledging a beat shift.

The plugin researches recent coverage for Tier A contacts as part of the media list build, and uses those notes when drafting pitches.

---

## The Pitch Quality Score

Every pitch is evaluated on five dimensions before you see it:

| Dimension | Ratings |
|---|---|
| Hook quality | Strong / Moderate / Weak |
| Personalization signal | Present / Generic / Missing |
| USP clarity | Clear / Vague / Missing |
| Tone | Professional / Too Formal / Too Casual / Marketing-Speak |
| Newsworthiness signal | Strong / Moderate / Weak |

Overall score: 1–10. Pitches scoring below 7 are revised before delivery. The verdict system:

- **9–10:** Ready to send
- **7–8:** Send after minor revisions
- **5–6:** Needs revision — structural issues
- **1–4:** Significant rework needed

---

## Follow-Up Standards

**Rule: Maximum 2 follow-ups. First at day 2–3, second at day 4–5.**

Following up more than twice crosses the line from persistent to annoying. Journalists remember who crosses that line. The plugin will not draft a third follow-up.

Follow-ups must add something — a new angle, a new data point, a time-sensitive hook. "Just checking in" is never acceptable as a follow-up opener.


