# Draft a launch brief from messy files

Available on: Antigravity App

Turn a messy folder of interview notes, support numbers, a draft PDF agenda, and a leadership checklist into a clean one-page **Q3 Launch Readiness Brief** in about 10 to 15 minutes. Everything happens inside the desktop **Antigravity App** using ordinary folders and plain English, with a safe fictional practice folder so you never have to test on confidential work files.

Brightleaf Q3 Launch Readiness Brief walkthrough: open the downloadable sample folder in Knowledge Work layout, draft a cited one-page brief from four messy files, apply inline comments, export and inspect the finished PDF for team review, and save your standing rules with /learn. The video has sound.

Availability and prerequisites

The **Knowledge Work** layout is available on personal Google Accounts in an up-to-date **Antigravity App** (`v2.30.0+`). Business and Gemini Enterprise accounts use the **Software Engineering** layout and run the exact same assistant, so every step below works there too. Need help setting up the layout first? Start with [Getting started with Knowledge Work](/docs/learn/knowledge-work/) or [Interface Layout](/docs/settings#interface-layout).

Step 4 covers both a connected **Google Workspace** path (**Google Docs** and **Gmail** plugins) and a built-in export path that needs no plugins.

* * *

## Before you start

| Requirement | Details |
| --- | --- |
| **Format** | Downloadable ZIP practice folder + 4 guided steps (plus 1 optional step) |
| **Time** | 10 to 15 minutes |
| **Antigravity surface** | [Antigravity App](/download) (latest version recommended) |
| **Practice files** | [brightleaf-q3-packet.zip](/assets/docs/learn/brightleaf-q3-packet.zip) (45 KB, 4 fictional files for a sample launch review, nothing confidential) |
| **Plugins** | Optional:  
**Option A (Google Workspace)**: Add the [Google Docs](/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) and [Gmail](/docs/marketplace/?plugin=gmail#browse-marketplace-plugins) plugins from **Plugins** > **Marketplace** in the left sidebar (labeled **Customizations** in the Software Engineering layout).  
**Option B (No plugins)**: Use built-in PDF export in Step 4. |

## What you’ll make

By the end of this walkthrough, you will have:

*   A one-page **Q3 Launch Readiness Brief** synthesized from four mismatched source files in an [artifact](/docs/artifacts) (a clean draft pane beside your chat) while your originals stay untouched.
*   Targeted revisions applied with inline artifact comments instead of rewriting prompts from scratch.
*   A review-ready handoff for teammates, either as a formatted Google Doc paired with a Gmail draft or as a print-ready PDF paired with a copy-ready review email.
*   An optional saved writing rule (`/learn`) or recurring weekly check-in (`/automation`) you can reuse on future projects.

Here is what sits inside `brightleaf-q3-packet`:

| File | What’s inside |
| --- | --- |
| `customer-interviews.txt` | Messy notes from five customer calls with rough shorthand and two conflicting onboarding quotes. |
| `q3-feedback-and-budget.csv` (spreadsheet) | Support ticket counts by theme (354 total tickets), fix effort estimates, and Q3 channel budgets (including Paid Social $13,000 over cap). |
| `q3-launch-agenda.pdf` | A one-page draft operations agenda with tentative dates, two missing `TBD` owners, and three open questions. |
| `exec-review-checklist.docx` | Leadership’s four-part template for quarterly readouts. |

* * *

## Walk through it step by step

### Step 1: Open the sample folder in Knowledge Work layout

Download [brightleaf-q3-packet.zip](/assets/docs/learn/brightleaf-q3-packet.zip) and unpack it into a regular folder (on macOS, double-click the ZIP; on Windows, right-click and choose **Extract All…** into a folder such as `Documents\brightleaf-q3-packet`).

Open the desktop **Antigravity App** in the **Knowledge Work** layout (see [Getting started with Knowledge Work](/docs/learn/knowledge-work/) for setup), then connect your unpacked folder as a project:

1.  Open the project menu at the bottom of the Home message box and choose **New Project**.
2.  Click **Add Folder** and select the unzipped `brightleaf-q3-packet` folder.
3.  Click **Create** (see [Projects](/docs/projects)).

Antigravity opens a new chat linked to `brightleaf-q3-packet`, shown in the project menu at the bottom of the message box, so it can read all four files directly without manual uploads. To bring in an extra file anytime, drag it into the message box or click **Add Context** (**+**).

### Step 2: Turn messy notes and numbers into a first draft

Ask Antigravity to synthesize all four files into an artifact so the brief opens in a separate draft pane beside your chat while your original files stay untouched.

Make sure `brightleaf-q3-packet` is selected in the project menu at the bottom of the message box. Click **Open in App** on the prompt below (or click **Copy prompt** and paste it into the message box). **Open in App** fills the message box without sending, so confirm `brightleaf-q3-packet` is selected and press Enter:

```prompt
Read all four files in this folder (customer-interviews.txt, q3-feedback-and-budget.csv, q3-launch-agenda.pdf, and exec-review-checklist.docx). Draft a one-page Q3 Launch Readiness Brief as an artifact so my original files stay untouched.
- Follow the four-section structure in exec-review-checklist.docx.
- Summarize the top three customer themes with exact ticket counts from the spreadsheet (q3-feedback-and-budget.csv).
- Flag the over-budget channel and the open questions from the agenda.
- Write in plain English for a VP of Product who has five minutes before a meeting.
In parentheses, note which file each number or quote came from, and list any assumptions or missing details at the end so I can verify quickly.
```

![Antigravity App in Knowledge Work layout showing the completed Step 2 draft beside q3-launch-agenda.pdf open in the built-in PDF viewer and all four brightleaf-q3-packet files in the Folders tree](/assets/image/docs/learn/kw-step1-pdf-folders.png)

Once Antigravity finishes drafting, the **Overview** panel appears beside your chat with your brief under **Artifacts**, your source files under **Documents**, and a **Files** link that opens all four practice files in the side-panel **Folders** tree (on a smaller screen, click **Toggle Overview Panel** at the top right of the chat).

You can inspect any source file alongside your chat and draft anytime: click `q3-launch-agenda.pdf` under **Overview** > **Documents** (or select it from the **Folders** tree) to open it in the built-in PDF viewer, where you can highlight any line and click **Quote** to ask about a specific passage.

Before moving on, skim your draft brief against four quick checks:

| Section | What to look for |
| --- | --- |
| **Decision and structure** | All four sections from `exec-review-checklist.docx` are present and easy to scan in under two minutes. |
| **Numbers and budget flag** | Top three customer themes cite exact ticket counts from `q3-feedback-and-budget.csv` (Mobile onboarding friction at 142, Billing and plan confusion at 98, and Team and household sharing at 78), and **Paid Social** is flagged as $13,000 over its $35,000 cap ($48,000 planned). |
| **Sources and assumptions** | Every number and customer quote (including the conflicting onboarding views from Priya N. and Sam K.) notes which of the four files it came from, and assumptions or gaps are listed at the end. |
| **Open questions and owners** | Both missing `TBD` owners (Aug 27 closed beta kickoff and Sep 8 support updates) and all three open schedule questions from `q3-launch-agenda.pdf` are flagged instead of guessed. |

### Step 3: Review and tighten with inline artifact comments

Instead of pasting excerpts back into chat to explain what needs changing, mark up the artifact directly:

1.  Open your **Q3 Launch Readiness Brief** artifact from **Overview** > **Artifacts** if it is not already open beside your chat.
2.  Highlight the over-budget **Paid Social** bullet under budget risks, click **Comment** in the selection popup, type `Move the Paid Social $13,000 over-cap warning right under the decision summary, and turn the top three customer themes into a compact 3-row table with Theme, Ticket Count, and Effort.`, and click **Add Comment**. (You can queue as many inline comments as you like across different lines before sending a follow-up.)
3.  Send a short follow-up in the message box: `Apply my comment and keep the full brief under 400 words.`

![Q3 Launch Readiness Brief artifact open in the Knowledge Work side panel with the over-budget channel risk highlighted and an inline Comment box open ready to click Add Comment](/assets/image/docs/learn/kw-artifact-comment.png)

Antigravity reads your queued feedback and updates the artifact in place. To ask about a single sentence in a chat reply instead, highlight it and click **Quote** (see [Mentions and quoting](/docs/at-mentions)).

### Step 4: Package and share for team review

Move the finished brief into the format your team actually reviews using either path below. If you are updating an existing shared team Google Doc instead of creating a new one, follow [Edit shared Google Docs safely with teammates](/docs/learn/knowledge-work/#edit-shared-google-docs-safely-with-teammates).

#### Option A: Share with Google Docs and Gmail plugins

If you have not added the [Google Docs](/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) and [Gmail](/docs/marketplace/?plugin=gmail#browse-marketplace-plugins) plugins yet, install them from **Plugins** > **Marketplace** in the left sidebar (or browse all [Google Workspace plugins](/docs/marketplace/?shelf=google-workspace#browse-marketplace-plugins)), then return to your conversation. Each Google Workspace plugin connects in your browser the first time you use it.

Copy this follow-up and paste it into your current conversation:

```text
Create a new Google Doc titled "Brightleaf Q3 Launch Readiness Brief (Draft for Review)" from our finished artifact, keeping the headings and summary table intact. Then create a Gmail draft (do not send it) for my launch review group with a three-bullet summary, two specific questions for reviewers, and the link to the new Google Doc.
```

Under **Request Review**, Antigravity pauses with plain-language approval cards above the message box before creating the Google Doc and saving the Gmail draft. Approve each card, then check the draft in Gmail, add your real recipients, and send it yourself.

#### Option B: Share with no plugins installed (built-in export)

To package the same review handoff with built-in artifact controls, do the following:

1.  At the top right of the artifact header in the side panel, click **More actions** (**⋮**).
    
2.  Choose **Export as PDF** to open the print dialog with your headings and table intact, then choose **Save as PDF** (you can also use **Export Artifact** for a local copy or **Copy** to paste the text elsewhere).
    
3.  Copy this follow-up and paste it into your current conversation to write a matching cover note:
    
    ```text
    Draft a short review email I can copy and paste into my email client. Include a three-bullet summary of the Q3 Launch Readiness Brief, two questions for the operations and marketing leads, and a placeholder line where I will attach the PDF. Put the email in a new artifact.
    ```
    

![Artifact header More actions menu open on the Q3 Launch Readiness Brief showing Copy, Export Artifact, and Export as PDF](/assets/image/docs/learn/kw-artifact-export-menu.png)

Once the email artifact appears, click **More actions** (**⋮**) > **Copy** to paste it straight into your email app.

### Step 5: Save your preferences or set a weekly check-in (optional)

Once a workflow clicks, turn it into a reusable shortcut with built-in slash commands (see [Helpful slash commands for knowledge work](/docs/learn/knowledge-work/#helpful-slash-commands-for-knowledge-work)).

#### Save your role’s standards and safety rules once with `/learn`

Click **Open in App** or **Copy prompt** to save your brief format and file-safety habits with [`/learn`](/docs/commands/learn):

```prompt
/learn Always draft executive briefs as an artifact first before touching shared Google Docs, never overwrite my original files or templates (save a new copy instead), lead with the decision needed, and create Gmail drafts instead of sending emails directly.
```

![Rule proposal artifact produced by /learn open in the Knowledge Work side panel awaiting approval before saving](/assets/image/docs/learn/kw-learn-proposal.png)

Antigravity opens a short rule proposal in the artifact panel and waits for your approval before saving anything.

#### Automate a weekly folder check-in with `/automation`

If your team drops fresh notes into a project folder every week, click **Open in App** or **Copy prompt** to set up a recurring Monday check-in:

```prompt
/automation every Monday at 9am, check the brightleaf-q3-packet folder for new files, summarize what changed since last week, and save a Gmail draft for my review without sending it
```

If you skipped the Gmail plugin in Step 4, replace `save a Gmail draft for my review without sending it` with `write a new summary artifact`.

Setting up and turning on a recurring job in the Antigravity App Automations tab.

Antigravity walks you through confirming the schedule and timezone, offers a quick test run to scope permissions, and saves the job under **Paused** in the **Automations** tab until you switch it on. During unattended runs, unapproved actions are blocked automatically and Gmail messages never send on their own. See [Permissions and unattended runs](/docs/learn/permissions-and-unattended-runs/) and [Automation command (`/automation`)](/docs/commands/automation) for details.

* * *

## Why this workflow works

*   Drafting inside an artifact with inline source citations keeps original folders and templates untouched while letting you verify every number in seconds.
*   Leaving inline comments directly on the draft fixes exact paragraphs or tables in one pass instead of burying revisions in a long chat thread.
*   Splitting drafting from sending keeps a human check in front of every external share, whether you export a PDF, create a Google Doc, or save a Gmail draft.

* * *

## Make it yours

Copy and paste either of the first two follow-ups into your active `brightleaf-q3-packet` conversation. For the third prompt, create a new project pointing to a real folder on your computer first:

### Turn the brief into a slide deck outline (quick tweak)

```text
Turn our Q3 Launch Readiness Brief into a 6-slide executive review deck outline as a new artifact. Give each slide one takeaway headline, three short bullets, speaker notes, and exact numbers pulled from q3-feedback-and-budget.csv.
```

If you connect the [Google Slides](/docs/marketplace/?plugin=gslides#browse-marketplace-plugins) plugin from **Plugins** > **Marketplace**, you can follow up and ask Antigravity to build the slides directly in Google Slides.

### Stress-test risks and stakeholder questions (quick tweak)

```text
Act as a skeptical finance lead and operations manager reviewing our Q3 Launch Readiness Brief. List the five toughest questions they are likely to ask about the over-budget channel, missing owners, and timeline, along with short answers grounded only in our four folder files. Flag any question that our current files cannot answer yet.
```

### Run the same workflow on your own project folder (your own files)

Create a new project pointing to a real folder of meeting notes, customer feedback, or vendor quotes, then click **Open in App** or **Copy prompt** and replace the bracketed placeholders before sending:

```prompt
Read the files in this folder and draft a one-page <document type, such as project update or vendor comparison> as an artifact without editing my original files. Tailor it for <audience>, highlight the top three takeaways with supporting numbers or quotes, and list open questions or missing owners at the end.
```

* * *

## Troubleshooting

| Symptom | What is happening and how to fix it |
| --- | --- |
| The side-panel file tree says **Workspace** instead of **Folders**, or **Interface Layout** is missing in Settings | The **Knowledge Work** layout is available on personal Google Accounts (`v2.30.0+`). Business and Gemini Enterprise accounts use the **Software Engineering** layout. Every step in this walkthrough works the same way; use **Workspace** wherever this guide says **Folders**. |
| Chat rejects a large ZIP archive or a batch of files | Chat attachments have size and file-count limits. Unzip the archive into a regular local folder (using a short path such as `Documents\ProjectName` on Windows to avoid filename-length limits) and connect it from the project menu at the bottom of the Home message box (**New Project** > **Add Folder**). |
| Your new message sits under **Queued Messages** and Antigravity is not replying | Look above the message box for an open approval card waiting for your answer, then approve, decline, or skip it. If a prompt shows an unfamiliar technical name or asks to read a sensitive configuration or password file you did not expect, decline it and ask Antigravity to explain what it needs first. |
| A Google Workspace plugin asks you to sign in again, or sign-in stalls | Each Google Workspace plugin connects separately from your main Antigravity sign-in. Open **Plugins** > **Installed** to check or reconnect the plugin, or switch straight to **Option B** (built-in PDF export) so your work is not blocked. |
| **Export as PDF** is not in the artifact **More actions** (**⋮**) menu | **Export as PDF** appears on text artifacts such as briefs, plans, and outlines. For images or other formats, use **Export Artifact** or **Copy**. |
| A large run takes too long, heads in the wrong direction, stops with an error, or produces a file that will not open | Click the red square stop button (**Cancel**) in the message box anytime to pause and redirect in smaller steps (on large real-world packets, ask for a short outline and assumptions list first). Check **Overview** > **Artifacts** or **Overview** > **Files** for your last saved draft. If you asked for a local Word (`.docx`) or Excel (`.xlsx`) file instead of a PDF or Google Doc, open it yourself to verify layout and numbers before sharing. |
| Antigravity looks in the wrong folder or skips one of your files | Check the active project name in the project menu at the bottom of the message box. To point at a specific file on the next turn, click **Add Context** (**+**) (or type `@`) and pick its name directly (see [Mentions and quoting](/docs/at-mentions)). |

* * *

## Next steps

[

Knowledge Work

Getting started with Knowledge Work

Set up the Knowledge Work layout, connect everyday tools, and follow safe habits for editing shared Google Docs with teammates.

](/docs/learn/knowledge-work/)[

Workflows

Permissions and unattended runs

Choose what Antigravity can do without asking and review permissions before enabling recurring /automation jobs.

](/docs/learn/permissions-and-unattended-runs/)[

Workflows

Extending Antigravity

Turn repeatable routines into saved skills, connect Marketplace plugins, and share setups with your team.

](/docs/learn/extending-antigravity/)