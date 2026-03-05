<html>
<body>

<!-- ============================================================ -->
<!-- PAGE 3: Getting-Started.md                                   -->
<!-- ============================================================ -->

You can be running your first campaign within 20 minutes of installation. Here's the fastest path.

---

## Step 1 — Install the Plugin

1. Download or clone the [AI-Built-for-Comms-Pros](https://github.com/Robert-Carlton/AI-Built-for-Comms-Pros) repository. In the right column, you'll see **RELEASES**, and **Initial Stable Release**. Click to download the file **PR-tools.zip** to your PC.  Save it in a directory.
2. Open **Claude Desktop** and switch to the **Cowork** tab
3. Click **Customize** in the left sidebar
4. Click **Browse Plugins** → **Upload Custom Plugin**
5. Point it at the `pr-tools.zip' file and it will install into Claude Desktop.

Once installed, slash commands are available by typing `/` in the Cowork input. Skills activate automatically based on context — you don't need to reference them explicitly.

---

## Step 2 — Customize Your Org Context (Important to get maximum value out of the plugin.)

Before running anything, open `skills/pr-org-context/SKILL.md` in a text editor and fill in your organization's details:

- **Boilerplate** — your approved "About [Org]" paragraph, full and short versions
- **Spokespeople** — names, titles, availability, and topic scope
- **Key messages** — standing messages that should inform all communications
- **Media contacts** — primary and backup press contact information
- **Warm relationships** — journalists you've worked with before
- **Sensitive topics** — anything requiring legal or executive review before pitching
- **Brand voice** — tone, preferred terminology, words to avoid

This is the most important customization step. The more specific this file is, the less you need to explain in every session.

---

## Step 3 — Load Your Writing Style (Highly Recommended)

Run `/pr-pitching:learn-style` and upload 5–10 historical press releases in any format — Word, PDF, or plain text.

Claude reads every file directly, analyzes your style across 13 dimensions, and produces two files:
- A human-reviewable **style guide** with explicit rules and examples
- A **fill-in-the-blanks template** that matches your actual format

Review both files before production use. Mark any corrections `[MANUALLY EDITED]` — future re-runs won't overwrite those sections.

> **Windows / OneDrive users:** If you get a file transfer error, copy your releases to a local folder first (e.g., `C:\releases\`) before uploading. OneDrive cloud-placeholder files can't be linked into Cowork sessions directly.

---

## Step 4 — Run Your First Assessment

```
/pr-pitching:assess-news-value
```

Paste your announcement description. You'll get a scored assessment across 14 newsworthiness criteria, an overall rating, your strongest angle, and specific recommendations. If the news value is weak, the plugin tells you what would strengthen it before you invest in writing or outreach.



