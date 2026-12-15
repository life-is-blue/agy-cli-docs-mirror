# Permissions and unattended runs

[Verification and guardrails](/docs/learn/verification-and-guardrails) covers everyday safety habits. Once you’ve picked a [surface](/docs/learn/choosing-a-surface) and an [agent pattern](/docs/learn/choosing-an-agent-pattern), two questions set your comfort level:

1.  **How much can Antigravity do without asking?**
2.  **Will you be watching while it runs?**

* * *

## How much can Antigravity do without asking?

Three controls stack from broadest to strictest:

1.  **Starting preset or mode:** sets whether Antigravity edits files, runs commands, or uses tools on its own or asks first.
2.  **[Sandbox](/docs/sandbox) (a fenced-off space for commands):** keeps terminal commands (text instructions on your computer) inside your project folder with no unapproved web access.
3.  **Rules and [hooks](/docs/hooks) (automatic overrides and checks):** custom rules always win (**Deny** > **Ask** > **Allow**), and hooks run extra checks automatically before or after an action.

### Pick a starting level

Compare permission levels in the desktop **Antigravity App** and terminal **Antigravity CLI** (command-line interface):

| Situation | Antigravity App | Antigravity CLI | What to expect |
| --- | --- | --- | --- |
| **Sensitive files** | **Request Review** | `default` | Asks before sensitive actions; add `Deny` rules for off-limits items. |
| **Everyday work** | **Request Review** _(App default)_ | `default` + `--sandbox` _(or `accept-edits`)_ | App runs sandboxed commands automatically when available and asks outside it; CLI confines commands to the sandbox but still asks before running them unless `toolPermission` is set to `proceed-in-sandbox` (`default` also asks before file edits). |
| **Faster supervised work** _(personal accounts)_ | **Auto** | `auto` _(CLI default where available)_ | Safe actions run automatically; risky ones pause to ask. |
| **Trusted, isolated spaces only** | **Turbo** | `--dangerously-skip-permissions` | Turns off the sandbox and skips most approval prompts; explicit `Deny` rules and sensitive browser prompts still apply. |

Note

If your computer doesn’t support the sandbox, both the App and CLI play it safe and ask before commands (`auto` stays hidden in the CLI). Work and enterprise accounts don’t have **Auto** yet; see [Permissions](/docs/permissions) and [Gemini Enterprise](/docs/enterprise#autonomous-tool-permissions-and-human-in-the-loop-controls).

### Change permission levels quickly

### Antigravity App

Pick a global preset in **Settings** > **General** > **Global Permissions** > **Permission preset**, override per project in **Settings** > **Projects**, or switch from the permissions menu in the message box. See [Permissions](/docs/permissions).

![Local Permissions picker open above the Antigravity App message box showing Request Review checked alongside Default, Auto, and Turbo](/assets/image/docs/learn/permissions-picker-learn.png)

_Shown prior to `v2.39.0`; newer releases merge the sandboxed **Default** preset into **Request Review**._

### Antigravity CLI

Press Shift + Tab to cycle through `default`, `accept-edits` (auto-approves file edits), `auto`, and `plan` (outlines a plan before editing). You can also pass `--mode` or `--sandbox` for one run, or edit rules with [`/permissions`](/docs/cli/commands/permissions). See [Choose an execution mode](/docs/cli/modes).

![Antigravity CLI in auto mode showing the auto status bar label and Shift+Tab mode hint](/assets/image/docs/learn/cli-modes-auto-learn.png)

Need automated guardrails beyond allow/deny? See [Extending Antigravity](/docs/learn/extending-antigravity) and [Hooks](/docs/hooks).

* * *

## Will you be watching while it runs?

To check on a live chat from another device, use [Working remotely](/docs/learn/working-remotely). Otherwise, match the run mode to your schedule:

| Run mode | How long it lasts | Surfaces | Unapproved actions | Best for |
| --- | --- | --- | --- | --- |
| **Regular chat** | While you chat | App, CLI, IDE extensions (code editors) | Pauses and asks | Everyday writing, coding, questions. |
| **[`/goal`](/docs/commands/goal)** | Until Antigravity verifies the goal is done | App, CLI, IDE extensions | Pauses and asks | Bigger tasks with clear finish lines. |
| **[`/schedule`](/docs/commands/schedule)** | One-time timer or repeating schedule while chat stays open | App, CLI, IDE extensions | Current chat rules | Same-day reminders and check-ins. |
| **[`/automation`](/docs/commands/automation)** | Survives App restarts; fresh chat each run | App | Blocked automatically | Daily digests and weekly reports. |
| **[`agy -p`](/docs/cli/headless)** | One-shot terminal run (no interactive chat); runs once, exits | CLI | Blocked automatically | Scripts and automated checks. |

Neither `/automation` nor `agy -p` stalls waiting for a click; anything unapproved is blocked automatically (`agy -p` logs blocked actions to error output and still exits cleanly with `0`, so scripts should check its output). Embedding Antigravity in Python? Use [Python SDK (developer library) policies](/docs/sdk/policies).

### Quick examples

#### In-chat check-in (`/schedule`)

### Antigravity App

```prompt
/schedule every weekday at 9am, check meeting-notes for new files and list open action items with owners
```

Ask Antigravity anytime to list or cancel it.

Setting a weekday 9am /schedule timer in the Antigravity App while the message box stays ready.

### Antigravity CLI

Inside an interactive `agy` terminal session, `/schedule` uses the same command and stays active while that terminal session remains open:

```prompt
/schedule every weekday at 9am, check meeting-notes for new files and list open action items with owners
```

Active schedules show up in the task count at the bottom of the screen and in `/tasks`, where you can press Enter for details or k to stop one (or ask Antigravity to cancel it).

Setting a weekday 9am /schedule timer in the Antigravity CLI and viewing it in /tasks.

#### Background task (`/automation`)

### Antigravity App

```prompt
/automation every Monday at 9am Pacific time, check my open pull requests and list any with failing checks
```

Pick how often it runs, your timezone, and an optional test run. New jobs start **Paused** in the **Automations** tab so you can review saved permissions first.

Setting up and turning on a recurring job in the Antigravity App Automations tab.

### Antigravity CLI

`/automation` is App-only. In the CLI, use [`/schedule`](/docs/commands/schedule) during an open chat, or trigger [`agy -p`](/docs/cli/headless) from your system scheduler.

#### One-shot terminal run (`agy -p`)

### Antigravity App

One-shot `-p` mode is CLI-only. In the App, use [`/schedule`](/docs/commands/schedule) or [`/automation`](/docs/commands/automation).

### Antigravity CLI

Put your prompt right after `-p`:

```bash
agy -p "Check README.md for broken relative file links and list any mismatches." \
  --sandbox \
  --output-format json \
  --print-timeout 10m
```

See [Headless mode](/docs/cli/headless) for output formats and scripting options.

Running a sandboxed one-shot agy -p command that prints a machine-readable result for scripts and exits cleanly.

* * *

## Keep unattended runs safe

*   Keep the sandbox on so commands stay inside your project folder without unapproved internet access.
*   Approve only the specific actions a task needs, and inspect a paused automation’s permissions before enabling it.
*   Pass `--print-timeout` (plus a specific mode and model) in `agy -p` scripts, since there’s no default timeout.
*   Sign in once interactively with `agy` before scripting, and check error output for blocked actions (`agy -p` still exits `0` when an action is blocked).
*   Save **Turbo** and `--dangerously-skip-permissions` (the CLI equivalent of Turbo) for isolated, trusted spaces only. Both turn off the sandbox, though explicit `Deny` rules and sensitive browser steps like file uploads still apply.

* * *

## Next steps

[

Next in Learn

Getting started with Knowledge Work

Set up the Knowledge Work layout, connect local folders and Google Workspace, and review drafts safely.

](/docs/learn/knowledge-work/)[

Reference

Permissions

Full allow/ask/deny rules, priority order, and App and CLI settings.

](/docs/permissions/)[

Scheduling

Automation command (/automation)

Persistent background jobs with scoped permissions.

](/docs/commands/automation/)[

CLI automation

Headless mode

Options, output formats, and script patterns for agy -p.

](/docs/cli/headless/)