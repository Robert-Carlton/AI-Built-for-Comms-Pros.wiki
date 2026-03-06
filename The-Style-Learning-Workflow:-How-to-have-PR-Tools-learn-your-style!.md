<html>
<body>


<!-- ============================================================ -->
<!-- PAGE 5: The-Style-Learning-Workflow.md                       -->
<!-- ============================================================ -->

# PR Tools Tips for Style Learning



> Did you know PR Tools can actually learn your writing and formatting style? Well, it can! And this can drive consistency across releases and campaigns.
>* Cool trick #1:  Do you work with multiple clients as an independant consultant or agency? PR Tools can create a comprehensive style template for each.
>* Cool trick #2:  You just won a new client, but they have years of press releases in their archive. Let's PR Tool's style learning capabilities learn from the archive and provide you insights! Just add a few of their past releases and presto! 
>* Cool trick #3: You run a large communications department with teams spread geographically or across business units, so enforcing consistency is hit-or-miss! Let PR Tool's style learning capabilities help you create a consistent style guide for your teams! 

One of the most distinctive features of the plugin is its ability to learn your organization's writing style from historical press releases — and apply it automatically to every future draft.



---

## Why Style Extraction Matters

Generic press releases look generic. Journalists and editors can spot a template from the first sentence. Your organization has a voice — a specific way of structuring leads, attributing quotes, presenting data, and closing with boilerplate — that's been refined over years. That voice is an asset.

The style extraction workflow captures that voice explicitly, so every draft Claude produces sounds like it came from your communications team — not from a language model.

---

## What Gets Extracted

The plugin analyzes your releases across 13 dimensions:

**1. Headline patterns** — length, case style, voice, what leads the headline, recurring constructions and avoidances

**2. Header block** — FOR IMMEDIATE RELEASE format, date placement, dateline style, separator conventions

**3. Lead paragraph** — length, what appears in sentence 1 vs. 2, where the org name first appears, lead verb patterns

**4. Body structure** — paragraph count, paragraph length, where the first quote appears, subhead usage, bullet point usage

**5. Data and statistics** — rounding conventions, percentage format, dollar format, comparison period language, source attribution

**6. Quote style** — attribution verb preference (said/noted/stated), attribution placement, quote length, whether quotes contain data or are kept to perspective

**7. Vocabulary and tone** — formality level, jargon frequency, org-specific terminology, words that recur and words that never appear

**8. Boilerplate** — exact boilerplate text reproduced verbatim, header format, short vs. full version patterns

**9. Contact block** — fields included, format and order, placement relative to boilerplate

**10. Special cases** — patterns that differ by announcement type, style evolution over time

**11. Readability profile** — estimated grade level, average sentence length, active vs. passive voice ratio

**12. Sentiment and tone profile** — overall polarity, emotional register, hedging language frequency, superlative usage

**13. Vocabulary metrics** — average word length estimate, technical density, recurring vocabulary fingerprint, preferred sentence openers

---

## How to Run It

```
/pr-pitching:learn-style
```

Then upload 5–10 historical press releases. Any format works — Word (.docx), PDF, plain text (.txt), or Google Docs exports.

> **Windows / OneDrive users:** Copy files to a local folder before uploading. Cloud-placeholder files can cause transfer errors.

Claude processes all files simultaneously — not one at a time — and weights patterns that appear in 3+ releases as "established style." Patterns from only one release are flagged as possible anomalies for human review.

---

## What You Get

Two files are generated and saved in your `examples/` folder:

**`style-guide-extracted.md`**
An explicit, human-readable style guide with rules, examples pulled from your source releases, and confidence levels. Includes a Quick Reference Checklist — the 10–15 most important rules in condensed form for rapid pre-submission checks.

**`press-release-template.md`**
A fill-in-the-blanks template that matches your actual format — your header block, your dateline style, your quote attribution format, your boilerplate. Every placeholder is clearly marked with guidance on what goes there.

---

## Reviewing the Output

**Always review the style guide before using it in production.** Claude extracts patterns accurately but can't know which ones you want to keep and which reflect old habits you'd rather change.

When you edit the style guide:
- Mark any manually changed rules with `[MANUALLY EDITED]`
- Future re-runs of `/learn-style` will preserve those sections
- Version the guide with a date at the top so you know when it was last run

---

## Sample Style Guide Excerpt

Here's what a section of an extracted style guide looks like:

```markdown
## 6. Quote Style
**Attribution verb:** "noted" is used in 6 of 7 releases. "said" appears once.
  → Use "noted" as the default attribution verb.

**Attribution placement:** End of quote in all releases.
  → Format: "[Quote text]," noted [First Name] [Last Name], [Title], [Organization].

**Quote length:** 35–65 words across the corpus.
  → Target 40–55 words. Quotes shorter than 30 words feel thin; over 70 feel unedited.

**Quote content:** Quotes are kept to perspective and reaction — data is never placed
  inside quotes. Numbers appear in the body copy; quotes provide human context.
  → Never put statistics in quotes. Keep quotes to "what this means" not "what happened."
```

---

## When to Re-Run

- When 5+ new releases have been added to your library
- When your style has intentionally evolved (new boilerplate, new leadership voice)
- When onboarding a new team member who will be drafting releases

Re-running is safe — `[MANUALLY EDITED]` sections are always preserved.


