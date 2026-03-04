<html>
<body>
<!--StartFragment--><html><head></head><body>&lt;!--
  ALL 10 GITHUB WIKI PAGES
  Each page is separated by a divider line showing the filename.
  Copy each section into its own GitHub Wiki page using that filename.
--&gt;
<!-- ============================================================ -->
<!-- PAGE 8: Customizing-for-Your-Organization.md                 -->
<!-- ============================================================ -->

# Customizing for Your Organization

The plugin is designed to be customized. Every skill file and command file is plain markdown — readable and editable without any technical background. Here's what to change and how.

---

## Priority 1 — Org Context (Do This First)

`skills/pr-org-context/SKILL.md` is the single most important file to customize. It tells Claude everything it needs to know about your organization that can't be researched publicly.

Open it in any text editor and fill in:

### Boilerplate
```markdown
## Standard Boilerplate

### Full version (standalone releases):
About [Organization]: [Your full 4-5 sentence boilerplate here.]

### Short version (co-announcements):
[2-sentence version for when sharing space with a partner boilerplate.]
```

### Spokespeople
```markdown
| Name | Title | Availability | Expertise Areas | Notes |
|------|-------|-------------|-----------------|-------|
| Jane Smith | CEO | Business hours, 48hr notice | Strategy, growth, culture | Prefers briefings before interviews |
| John Lee | COO | By request | Operations, safety, infrastructure | Not available for crisis media |
```

### Key Messages
```markdown
1. [Your first standing key message]
2. [Your second standing key message]
3. [Your third standing key message]
```

### Sensitive Topics
```markdown
- [Topic] — Reason: [Why this requires review before pitching]
- Pending litigation — Reason: Legal review required before any media comment
```

### Brand Voice
```markdown
**Tone:** [e.g., Authoritative but accessible. We explain complex topics plainly without talking down to our audience.]
**Avoid:** [e.g., Jargon, buzzwords, superlatives we can't defend]
**Preferred terminology:** [e.g., "riders" not "passengers," "system" not "network"]
```

---

## Priority 2 — Style Guide (Do This Second)

Run `/pr-pitching:learn-style` with 5–10 historical releases. Review the generated `examples/style-guide-extracted.md` carefully — mark any rules you want to change with `[MANUALLY EDITED]` so future re-runs don't overwrite your decisions.

The template file (`examples/press-release-template.md`) can also be edited directly. It's the starting point for every new release draft.

---

## Adjusting Skill Standards

Any standard in any skill file can be adjusted. Common customizations:

**Changing pitch length targets:**
Open `skills/pr-pitch-analysis/SKILL.md` and update the length table in the Pitch Length section.

**Adjusting follow-up timing:**
Open `skills/pr-outreach-execution/SKILL.md` and update the timing guidance.

**Adding industry-specific newsworthiness criteria:**
Open `commands/assess-news-value.md` and add criteria after the existing 14.

**Adjusting journalist scoring thresholds:**
Open `skills/pr-journalist-scoring/SKILL.md` and update the scoring descriptions.

---

## Adding Campaign-Specific Key Messages

For individual campaigns, you can add messages directly in your Cowork session without editing the skill file:

> "For this campaign, our key messages are: [1], [2], [3]. Apply these throughout the campaign workflow."

Claude will carry these forward through the session. For standing messages that apply to all campaigns, add them to `pr-org-context/SKILL.md` permanently.

---

## Keeping the Plugin Current

**After major campaigns:** Update the warm relationships section of `pr-org-context` with any new journalist relationships developed.

**After style evolution:** Re-run `/learn-style` when your organization's press release format has changed significantly.

**After personnel changes:** Update spokespeople in `pr-org-context` when executives change or media availability shifts.

**After boilerplate updates:** Update the boilerplate section immediately — stale boilerplate in a live release is embarrassing and potentially inaccurate.

---

## A Note on Editing Skill Files

Skill files are markdown. There's no compilation step, no restart required. Edit the file, save it, and the next session picks up the change automatically.

The only thing to be careful about: don't delete section headers or restructure the files significantly. Claude uses the structure to navigate the content. You can add to any section freely — just don't remove the framework.


s for scoring and analysis |