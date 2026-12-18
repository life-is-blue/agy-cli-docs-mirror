# Build an interactive quarterly review hub

Available on: Antigravity App

Build a clickable 4-tab **Quarterly Review Hub** directly in the Antigravity App side panel using the official Google Workspace plugins in [Marketplace](/docs/marketplace), [`/generative_ui`](/docs/commands/generative-ui), and [`/learn`](/docs/commands/learn). The workflow pulls metrics from Google Sheets, context from Google Drive (`@drive`), and leadership questions from Gmail, flags off-track metrics with cell-level citations, lets teammates filter customer quotes live, and stages an unsent pre-read draft in Gmail.

Interactive Quarterly Review Hub walkthrough: see how a spreadsheet, update docs, and an email thread flow into a 4-tab Q4 review hub (with auto-generated sample files if you want to try it first), set up Knowledge Work layout and Google Workspace plugins, run @drive with /generative\_ui, inspect verified source traces and filter Customer Voice quotes by ARR impact, save formatting rules with /learn, and stage an unsent Gmail pre-read draft. The video has sound.

Availability and prerequisites

*   **Interactive widgets (`/generative_ui`)**: Available in the **Antigravity App** only. The Antigravity CLI does not render interactive widgets, though you can ask it to save the same self-contained HTML file and open it in a browser.
*   **Recommended App version**: **Antigravity App `v2.39.0+`** (covers the [Knowledge Work layout](/docs/settings#interface-layout) on personal Google Accounts, `@drive` mentions from `v2.31.0+` consumer or `v2.32.0+` business, trusted Google Workspace plugins from `v2.38.0+`, and the **Request Review** permission preset from `v2.39.0+`). The workflow also works in the **Software Engineering** layout.
*   **Google Workspace plugins**: Install **Google Drive**, **Google Sheets**, and **Gmail** from **Plugins > Marketplace** (labeled **Customizations** in earlier 2.x layouts). If you want to try the guide before connecting live work files, the starter prompt generates a realistic fictional Q4 2026 sample packet locally.
*   **Model & quota profile**: Runs cleanly on **Gemini 4 Hydrogen (`Medium`)** across all plans (Free, Google AI Plus, Google AI Pro, Google AI Ultra, and Gemini Enterprise), or **Gemini 4 Neon (`Medium`)** and [**Orchestrator**](/docs/models#orchestrator) on eligible plans.

* * *

## Before you start

| Requirement | Details |
| --- | --- |
| **Format** | Single starter prompt + `/learn` formatting rule + unsent Gmail pre-read draft |
| **Antigravity surface** | [Antigravity App](/download) (`v2.39.0+` recommended). CLI users can generate a standalone HTML file instead of a side-panel widget. |
| **Local tools** | None. No terminal commands, local database, or external charting library required. |
| **MCP or plugins** | Official **Google Drive**, **Google Sheets**, and **Gmail** plugins (one-click install from **Plugins > Marketplace**), or let the starter prompt generate realistic sample files automatically. |

## What you’ll practice

*   **[Prompting and instructions](/docs/learn/prompting)**: Naming exact source files, threshold rules (flagging misses over 5% in red), inline SVG chart constraints, and a safe auto-generated sample fallback upfront.
*   **[Context windows and tokens](/docs/learn/context-and-tokens)**: Reading structured Sheet cells, Drive docs, and Gmail threads straight from plugins with `@drive` instead of pasting raw tables into chat.
*   **[How AI agents work](/docs/learn/how-agents-work)**: Pairing plugin tool calls with sandboxed `/generative_ui` output and turning one-off feedback into a reusable Rule using `/learn`.
*   **[Verification and guardrails](/docs/learn/verification-and-guardrails)**: Attaching exact spreadsheet cell references to every KPI and staging outbound Gmail messages as unsent drafts under **Request Review**.

* * *

## Build it step by step

To build and customize your Quarterly Review Hub from a fresh folder, follow these steps:

1.  **Choose Knowledge Work layout and add the Google Workspace plugins:**
    
    **Antigravity App:**
    
    Open **Settings > General > Interface Layout** and pick **Knowledge Work** (available on personal Google Accounts; **Software Engineering** works too). Check that **Permission preset** is set to **Request Review** so outbound email actions stay gated on your approval.
    
    ![Antigravity App General settings showing Interface Layout set to Knowledge Work and Permission preset set to Request Review](/assets/image/docs/learn/interface-layout-knowledge-work.png)
    
    Next, open **Plugins > Marketplace** (labeled **Customizations** in earlier 2.x layouts), scroll to the **Google Workspace** shelf, and add [Google Drive](/docs/marketplace/?plugin=gdrive#browse-marketplace-plugins), [Google Sheets](/docs/marketplace/?plugin=gsheets#browse-marketplace-plugins), and [Gmail](/docs/marketplace/?plugin=gmail#browse-marketplace-plugins). Complete the browser OAuth sign-in when prompted.
    
    **Antigravity CLI:**
    
    Manage the same Google Workspace plugins from your synced **Installed** tab or Marketplace inside `agy`. Because `/generative_ui` renders interactive side-panel widgets only in the Antigravity App, use the CLI path only when you want a standalone `.html` file to open in your browser.
    
2.  **Create a fresh folder and run the starter prompt.** Make sure the new folder is your active project first:
    
    **Antigravity App:**
    
    Click **New Project** in the left sidebar, choose **Add Folder**, create an empty `quarterly-review-hub` folder, and click **Create** (see [Projects](/docs/projects)). No terminal is required.
    
    **Antigravity CLI:**
    
    Create the folder in your terminal and launch `agy` inside it:
    
    ```bash
    mkdir quarterly-review-hub && cd quarterly-review-hub
    agy
    ```
    
    Click **Open in App** on the card below, or click **Copy prompt** and paste it into the message box. Swap `"Fieldnote Q4 2026 Review"` and `"Q4 Review prep"` for your own folder and thread names (click **Add Context** (**+**) > **Drive** or type `@drive:` to pick your Drive folder or files directly instead of typing literal `@drive` text), or keep them as written to generate a realistic fictional Q4 2026 sample packet locally:
    
    ```prompt
    Read my @drive folder "Fieldnote Q4 2026 Review" (KPI Tracker Sheet, Product Updates Doc, and Q1 Draft Priorities Doc) plus my Gmail thread "Q4 Review prep". If those files are not in my Drive or Gmail yet, generate a realistic fictional Q4 2026 sample packet locally first so I can test the workflow right away. Verify every Q4 metric against its exact source cell, flag any metric more than 5% off target in red, cluster customer feedback quotes by theme and ARR impact, and use /generative_ui to build a standalone interactive 4-tab Quarterly Review Hub (Executive Summary with clickable source citations, Metrics Explorer with region filters and inline SVG charts, Customer Voice with clickable theme bars, and Q1 Priorities with a preview of an unsent Gmail pre-read draft).
    ```
    
    | Hub tab | What Antigravity builds |
    | --- | --- |
    | **Executive Summary** | Six KPI scorecards with red flags on misses over 5% and a clickable **Verified Source Trace** tying each number to its Sheet cell, Drive doc, and Gmail quote. |
    | **Metrics Explorer** | Region filters and inline SVG trend charts with dashed target lines that run cleanly inside the sandbox with no external charting scripts. |
    | **Customer Voice** | Theme bars ranked by ARR and pipeline impact; clicking any bar filters verbatim customer quotes with exact Sheet row citations. |
    | **Q1 Priorities & Draft** | Filterable Accelerate, Keep, and Pause board plus a collapsible preview of an unsent Gmail pre-read draft. |
    
3.  **Explore the interactive hub in the side panel.** Click the generated artifact card in the conversation to open your **Quarterly Review Hub** at full height in the side panel (CLI users: open the saved `.html` file in a browser).
    
    ![Quarterly Review Hub Executive Summary tab showing six Q4 2026 KPI cards with 7-Day Self-Serve Onboarding at 56.2% selected and its Verified Source Trace citing Google Sheets KPI Summary cell D4, a Drive doc note, and a Gmail prep thread quote](/assets/image/docs/learn/build-interactive-quarterly-review-summary.webp)
    
    Check each interactive flow:
    
    *   Click any KPI scorecard (such as **7-Day Self-Serve Onboarding** at `56.2%`) to inspect its Sheet cell, Drive update note, and Gmail reply in **Verified Source Trace**.
    *   Open **Metrics Explorer**, switch metrics (for example **7-Day Onboarding (%)** against the `64.0%` dashed target line), and filter by region.
    *   Open **Customer Voice** and click a theme bar such as **Onboarding Friction** to filter matching verbatim quotes and ARR impact with Sheet row citations.
    
    ![Quarterly Review Hub Customer Voice tab with the Onboarding Friction theme bar selected, filtering four verbatim customer quotes totaling $184K ARR with exact Customer Feedback Log row citations](/assets/image/docs/learn/build-interactive-quarterly-review-voice.webp)
    
4.  **Save your team’s review style with `/learn`.** Send one short formatting change in the same conversation:
    
    ```text
    Put Net Revenue Retention first, keep executive summaries to 4 bullets max, and always flag misses over 5% in red.
    ```
    
    Once Antigravity updates the hub, save those preferences for future conversations with the [`/learn`](/docs/commands/learn) shortcut:
    
    *   Click the message box at the bottom of the chat (**Ask anything, @ to mention, / for actions**) and type `/learn`.
    *   Select **learn** from the menu that pops up (or press Enter to insert it into the message box), then press Enter again to send it like a regular message.
    
    ![Antigravity App in Knowledge Work layout showing /learn typed into the bottom message box with the highlighted learn shortcut row open above it after sending the Step 4 formatting request](/assets/image/docs/learn/build-interactive-quarterly-review-learn-menu.webp)
    
    Antigravity creates a **Learning Proposal** without changing any settings yet. Click **Learning Proposal** to review the suggested rule in the side panel, then click **Proceed** to save it so Antigravity uses the same review style next quarter.
    
    ![Antigravity App showing the sent learn message, the Learning Proposal card with a Proceed button, and the proposed Quarterly Review Style rules open in the right side panel](/assets/image/docs/learn/build-interactive-quarterly-review-learn-proposal.webp)
    
5.  **Stage a safe Gmail pre-read draft.** Ask Antigravity in the same conversation to save an unsent draft:
    
    ```text
    Save a concise pre-read email as a draft in Gmail summarizing the top 3 Q1 decisions from our Q4 hub. Do not send it.
    ```
    
    Approve the draft action if prompted under **Request Review**, then inspect or edit the message inside your Gmail **Drafts** folder before sending. If you are trying the guide with the auto-generated sample packet and have not connected the Gmail plugin yet, ask Antigravity to write the pre-read as a copy-ready Markdown artifact instead.
    
6.  **Export an offline copy of the hub.** To share or archive a standalone copy of the hub, click **More actions** (`⋮`) at the top of the artifact panel and select **Export Artifact** (the exported HTML file does not include the Antigravity App’s theme colors, so it can look different when opened in a browser).
    

* * *

## Why Google Workspace plugins, `/generative_ui`, and `/learn` fit this build

*   **Auditable numbers instead of stale copy-paste**: Quarterly reviews mix spreadsheet totals, engineering update docs, and late email questions. Reading Google Sheets, Drive (`@drive`), and Gmail straight from official plugins keeps every headline figure tied to its original cell or message.
*   **Interactive triage beats a wall of prose**: Rendering the readout with `/generative_ui` opens a light- and dark-theme-aware app right beside your chat thread. Reviewers click straight into an off-track KPI or customer theme instead of scrolling past static Markdown tables.
*   **One preference pass sticks across quarters**: Running `/learn` right after adjusting metric order, red-flag thresholds, and bullet limits turns a one-off edit into a standing team Rule instead of repeating the same prompt next quarter.

* * *

## Why this prompt works

Three details in the starter prompt keep the hub reliable on the first turn:

*   **Inline SVG charts for the widget sandbox**: Because `/generative_ui` widgets run isolated with no external JavaScript charting CDNs, asking for inline SVG charts avoids blank canvases and matches your active theme cleanly.
*   **Auto-generated sample fallback**: Telling Antigravity to generate a fictional Q4 2026 packet when the Drive folder or email thread is missing lets anyone run and test the entire workflow before granting access to live files.
*   **Unsent-draft guardrail**: Asking explicitly for an unsent Gmail draft pairs with the **Request Review** permission preset so stakeholder email always waits for a human check.

* * *

## Make it yours

Once your hub is open, paste any follow-up prompt below into the same conversation, or click **Open in App** while that project is active:

### What-if next-quarter forecast slider (quick tweak)

```prompt
Update the Metrics Explorer tab in my Quarterly Review Hub to add two interactive sliders for next quarter's customer retention rate and new deal volume, and recalculate the projected Q1 revenue bar live as I drag them.
```

### Six-slide leadership deck in Google Slides (quick tweak)

```prompt
Using the Google Slides plugin, turn this Quarterly Review Hub into a clean 6-slide leadership presentation with speaker notes covering executive summary, off-track KPIs, customer voice themes, and the 3 Q1 decisions.
```

### Weekly Monday pulse check with /automation (intermediate)

```prompt
Use /automation every Monday at 9am to check my @drive KPI Tracker Sheet and update a short weekly pulse summary highlighting any metric that drifted more than 5% from target.
```

* * *

## Troubleshooting

*   **Interactive widget does not appear in the CLI**: `/generative_ui` renders only in the Antigravity App. Ask Antigravity CLI to write the hub as a standalone `q4-quarterly-review-hub.html` file and open it in your browser, or open the project in the Antigravity App.
*   **Numbers look stale after someone edits the Sheet**: `/generative_ui` widgets are point-in-time snapshots. Ask Antigravity in the conversation to re-read your `@drive` Sheet and refresh the widget whenever source data changes.
*   **No `Plugins` label in the left sidebar**: Earlier 2.x releases label that entry **Customizations**. Open **Customizations > Marketplace** to install the same Google Workspace plugins.
*   **Google Drive folder or Gmail thread not found**: Confirm you finished the browser OAuth prompt for all three plugins and check the exact folder or subject spelling. To test right away with no live files, let the starter prompt automatically generate a realistic fictional Q4 2026 sample packet locally.
*   **Want the weekly pulse to persist across restarts**: Use [`/automation`](/docs/commands/automation) (as shown in the third remix) for recurring background runs instead of `/schedule`, which only runs inside an active session.

* * *

## Next steps

[

Feature guide

Generative UI (/generative\_ui)

See how inline and side-panel interactive widgets work, including sandboxing, theming, and export options.

](/docs/commands/generative-ui/)[

Extensions

Plugin Marketplace

Browse and install official Google Workspace and partner plugins across Antigravity.

](/docs/marketplace/)[

Feature guide

Learn command (/learn)

Turn recurring feedback and team formatting preferences into saved Rules automatically.

](/docs/commands/learn/)[

Workflows

Automations (/automation)

Run recurring background checks that persist across sessions and app restarts.

](/docs/commands/automation/)