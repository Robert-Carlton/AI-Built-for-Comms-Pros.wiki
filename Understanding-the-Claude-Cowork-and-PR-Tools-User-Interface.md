# Understanding the Cowork Interface #
If you're coming from regular Claude chat — or from any other AI tool — Cowork looks familiar but works differently. This page explains the key interface elements so you know what you're looking at and what each part does before you run your first PR campaign.

The main areas of the user interface are highlighted in the image below.

![Claude and PR Tools User Interface](https://github.com/Robert-Carlton/AI-Built-for-Comms-Pros/blob/main/assets/PRToolsInterface.jpg)

## The Three Tabs
When you open Claude Desktop, you'll see three tabs at the top of the window:

* Chat — the standard back-and-forth Claude conversation, like the web version
* Cowork — the autonomous agent mode where this plugin lives
* Code — developer-focused coding agent; not relevant for PR work

Make sure you're in the Cowork tab before using any plugin commands. Commands typed in the Chat tab won't trigger the plugin.

## The Input Area
The input area is the text box at the bottom of the Cowork window. This is where you type commands, describe tasks, and have back-and-forth with Claude during a session.
Slash commands: Type / to see available commands from your installed plugins. Your PR Pitching commands will appear prefixed with pr-pitching: — for example, /pr-pitching:assess-news-value. Select the command or keep typing to filter.
The + button: To the left of the input box, the + button opens a menu for attaching files, accessing skills, connectors, and plugins. Use this when you need to upload press releases for /learn-style or attach a media list for /coverage-tracker.
@mentions: Type @ followed by a filename to pull a specific file directly into the conversation context without leaving the input area. Useful when you want Claude to reference a specific release draft or media list mid-session.
Sending: Press Enter to send, or Shift+Enter for a new line within your message.

** Interrupting Claude: If Claude is running and you need to stop or redirect it, click the Stop button that appears in the input area while it's working, or just type your correction and press Enter. Claude stops what it's doing and adjusts. **


## The Progress Window
When Claude is executing a multi-step task — researching journalists, drafting pitches, building a brief — you'll see a progress display in the main conversation area showing what it's doing in real time.
This is one of the most important things to understand about Cowork: it shows its work. You'll see Claude:

* Stating its plan before starting
* Calling web search to research journalists or competitive coverage
* Reading files you've uploaded or shared from your working folder
* Writing intermediate outputs before assembling the final deliverable
* Running quality checks on pitches before presenting them

You don't need to wait silently. If you see Claude heading in the wrong direction — researching the wrong beat, targeting the wrong geography, drafting for the wrong tier — **you can interrupt at any point**. Type your correction in the input area and Claude will stop and adjust.
Approvals: For tasks that involve writing files to your local folder, Claude will typically show you a plan and ask for approval before executing. Read these confirmations before approving — they tell you exactly what files will be created or changed.

## The Context Window
The context window is the amount of information Claude can hold in active memory during a single session. Think of it as Claude's working desk — everything on the desk is immediately accessible; anything not on the desk has to be retrieved.
What this means for PR campaigns:

Everything in the current session — your announcement details, the media list, the drafts, the org context from your skill files — is in the context window and fully accessible
Very long sessions (several hours of back-and-forth, large file uploads, extensive research) can fill the context window
When context fills up, Claude automatically compacts the conversation — it summarizes earlier parts of the session to free up space, then continues working. You'll see a notification when this happens. Important details are preserved; verbatim conversation history is compressed.
You can also type /compact at any time to trigger compaction manually if you notice responses slowing down or becoming less precise

**Practical tip: For a full campaign from news value assessment through coverage reporting, run it in a single session where possible. The plugin is designed for this — each command builds on what was established earlier in the session. Starting a new session mid-campaign means re-establishing context.**

## The Working Folder
The working folder is a local folder on your computer that you give Claude permission to read and write files in. This is how Claude saves deliverables — media lists, pitch drafts, style guides, campaign briefs — directly to your machine without you having to copy and paste anything.
Setting up a working folder:

Create a dedicated folder for your PR campaigns — for example, Documents/PR-Campaigns/ or a client-specific folder
In Cowork, look for the "Work in a Folder" option at the bottom of the interface
Click it and navigate to your chosen folder
Grant the read/write permissions when prompted

Once a working folder is set, Claude saves outputs there automatically. The /campaign-brief command, for example, saves the Word document directly to your working folder. The /learn-style command saves your extracted style guide and template there.
Folder structure the plugin creates:
your-working-folder/
├── style-guide-extracted.md       ← Generated by /learn-style
├── press-release-template.md      ← Generated by /learn-style
├── media-list-[date].md           ← Generated by /build-media-list
├── pitches-tier-a-[date].md       ← Generated by /draft-pitch
├── pitches-tier-b-[date].md
├── coverage-log-[date].md         ← Generated by /coverage-tracker
└── campaign-brief-[date].docx     ← Generated by /campaign-brief

**OneDrive / cloud sync users: If your working folder is inside an OneDrive, Dropbox, or iCloud synced directory, you may encounter file transfer errors when uploading files — particularly with the /learn-style command. Copy files to a local folder (e.g., C:\PR-Releases\) before uploading to avoid this. See Getting Started for more detail.**


## Folder Instructions
Separate from the working folder, Cowork lets you set folder-level instructions — persistent context that loads automatically whenever you work in a specific folder. This is different from the working folder itself; it's a set of notes Claude always has available when that folder is active.
For PR work, this is a good place to put:

* A one-paragraph reminder of your org's current priorities
* Campaign-specific context that shouldn't be in the global org-context skill
* Notes about specific journalists or ongoing relationships

To set folder instructions:

1. Select your working folder in Cowork
2. Click the Instructions option for that folder
3. Type your context and save

Claude updates these automatically during sessions if you ask it to — useful for capturing relationship notes or campaign outcomes after a campaign closes.

## Global Instructions
Global instructions load in every Cowork session, regardless of which folder you're working in. These are set in Settings → Cowork → Global Instructions.
For most PR plugin users, the pr-org-context skill file handles what global instructions would otherwise cover. But if there are preferences you want active in every session — response length, formatting preferences, how you want Claude to handle approvals — global instructions are where to set them.

## Sessions
Each Cowork session is an independent conversation. When you start a new session, Claude doesn't remember the previous one — it starts fresh with only what's in your skill files, folder instructions, and global instructions.
What persists between sessions:

Everything in your skill files (org context, style guide, quality standards)
Folder instructions
Global instructions
Files saved to your working folder

What doesn't persist:

The conversation itself
Anything you described verbally but didn't save to a file
Relationship context you noted mid-session but didn't write down

Practical implication: After each campaign, take 2 minutes to update your pr-org-context skill file with any new journalist relationships, updated boilerplate, or notes worth carrying forward. Files persist. Sessions don't.

## Usage and Limits
Cowork tasks use more of your Claude usage allocation than regular chat because multi-step agentic tasks are compute-intensive. A full PR campaign — assessment through coverage report — is a substantial session.
To get the most from your allocation:

1. Run a complete campaign in one session rather than starting and stopping
2. Use regular Claude chat for simple questions that don't need agentic execution
3. Batch related work — research several campaigns' competitive landscapes in one session rather than one at a time

If you hit usage limits mid-campaign, your working folder files are safe — everything Claude saved is on your machine. When your allocation resets, start a new session, reference the saved files, and continue from where you left off.