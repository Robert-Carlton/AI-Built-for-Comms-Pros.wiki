<html>
<body>


# Roadmap

The plugin is actively maintained and developed. Here's what's being considered for future versions — and where you can weigh in.

---

## Recently Added (v3.0)

- **Expanded newsworthiness framework** — 14 criteria replacing the original 6, including Prominence, Currency, Consequence, Actionability, Visual Potential, Exclusivity, Audience Relevance, and Source Credibility
- **Expanded contact taxonomy** — media lists now include influencers, podcasters, newsletter authors, industry analysts, bloggers, and community moderators alongside traditional journalists
- **Influencer scoring framework** — engagement rate over follower count, topic authenticity checks, platform-specific guidance
- **Style extraction expanded to 13 dimensions** — added Readability Profile, Sentiment and Tone Profile, and Vocabulary Metrics
- **File error handling** — Phase 0 in `/learn-style` now gracefully handles OneDrive and cloud sync file transfer failures
- **Full spec compliance** — restructured to official Claude Cowork plugin architecture with YAML frontmatter on all skills

---

## Under Consideration

### Embargo Management Command
A dedicated `/manage-embargo` command that tracks embargo terms, journalist acceptance confirmations, and release timing — with a pre-release checklist to verify all embargoed contacts have confirmed before the announcement goes live.

### Pitch Personalization Research
Enhanced Tier A pitch drafting that uses web search to pull the journalist's 3 most recent relevant articles at pitch time, not just at list build time — so personalization reflects their most current work.

### Coverage Alert Integration
Integration with RSS or Google Alerts to flag when coverage lands, pulling it automatically into the coverage tracker rather than requiring manual logging.

### Agency / Multi-Client Mode
An extension of `pr-org-context` that supports multiple client profiles — switch between clients within a session without re-configuring the plugin.

### Crisis Communications Module
A separate workflow optimized for reactive communications: holding statements, spokesperson preparation, rapid media monitoring, and post-crisis narrative building. Different enough from planned campaign PR to warrant its own command set.

### Localization Support
Region-specific PR conventions built into the pitch drafting and media list skills — initially covering UK, EU, and Australia/NZ markets where press release norms differ meaningfully from North American standards.

### Newsletter Outreach Specialization
Dedicated guidance for pitching newsletter authors, who have different preferences and processes than traditional journalists — including format preferences, exclusivity norms, and timing considerations specific to newsletter publishing cycles.

---

## What Won't Be Added

**A media database.** The plugin is a workflow engine, not a contact database. Cision, MuckRack, and similar tools do that job. The plugin works best alongside them, not in competition with them.

**Automated sending.** The plugin drafts and prepares. Humans send. That's intentional — outreach decisions should always have a human in the loop.

**Social media posting.** PR pitching and social media management are different disciplines with different tools. Out of scope.

---

## How to Request Features

Open an issue on the [[GitHub repository Issues page](https://github.com/Robert-Carlton/AI-Built-for-Comms-Pros/issues) with:
- What you're trying to do
- What the plugin currently does (or doesn't do) in that situation
- What you'd want instead

Feature requests from active comms practitioners are prioritized. The plugin is built for people doing real PR work — that feedback shapes what gets built next.

---

## Version History

| Version | What Changed |
|---|---|
| 4.0.0 | Added privacy policy, updated manifest |
| 3.0.0 | Full spec compliance, expanded criteria, expanded contact types, 13-dimension style extraction |
| 2.0.0 | Claude-native architecture, removed Python dependencies, added `/learn-style` command |
| 1.0.0 | Initial release — 10 skills, 10 commands, Python scripts for scoring and analysis |