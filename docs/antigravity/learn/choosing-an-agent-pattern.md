# Choosing an agent pattern

After learning the basics in [How AI agents work](/docs/learn/how-agents-work), match Antigravity’s setup to the job in front of you:

*   **Small, bounded task:** stay in a **single thread** (one regular chat).
*   **Connected change across several files:** choose **Orchestrator**.
*   **One tough, tangled problem:** run **`/boost`**.
*   **Separate pieces where helpers need to coordinate:** run **`/swarm`**.
*   **Repeatable checks or staged steps across many items:** run **`/run-workflow`**.

* * *

## The five patterns

### Single thread (one agent, one model)

![Single thread diagram showing one assistant and one model moving step by step from prompt through read, plan, edit, and check to done in one conversation](/assets/image/docs/learn/agent-pattern-single-v2.svg)

One assistant handles your task step by step in one chat. It’s the quickest option, uses the least quota (your plan’s usage allowance), and is the easiest to steer or undo.

Before adding extra agents, try turning up **reasoning depth** (letting the assistant spend extra time thinking before acting). See [Choose a model](/docs/models) and [`/effort`](/docs/cli/commands/effort) for options.

### Orchestrator (two models, one chat)

![Orchestrator diagram pairing a planner model with a faster model inside one conversation, handing off steps and looping back on tricky issues](/assets/image/docs/learn/agent-pattern-orchestrator-v2.svg)

**[Orchestrator](/docs/models#orchestrator)** stays in one chat, swapping between a stronger planner and a faster executor (a faster model that handles routine edits and checks) inside the same reply. Plain questions stay with the planner.

*   **Vs. one top model:** keeps strong planning while running faster and using less quota.
*   **Vs. one fast model:** hands back to the planner when something gets tricky or fails twice.
*   **Vs. `/boost`, `/swarm`, or `/run-workflow`:** no extra helpers to coordinate or wait on.

Check [Choose a model](/docs/models#orchestrator) for your plan’s models, or change them in **Settings** > **Models** > **Orchestrator Settings** or `/model` (fixed pair on [Gemini Enterprise](/docs/enterprise#supported-models-in-gemini-enterprise)).

![Orchestrator Settings in the Antigravity App showing planner and executor model menus](/assets/image/docs/models/orchestrator-settings-v3.png)

### Boost (`/boost`, depth on one problem)

![Boost diagram showing specialist check-and-improve rounds that build a fix, challenge it, and re-test before a final spot-check](/assets/image/docs/learn/agent-pattern-boost-v2.svg)

Use **[`/boost`](/docs/boost)** when one problem is deep rather than wide, like a slippery bug. Specialist helpers take turns trying a fix, poking holes in it, and re-running checks until it holds up.

### Swarm (`/swarm`, breadth across parts)

![Swarm diagram showing a coordinator, a shared task board, three parallel helpers working on separate slices, and a checker reviewing results](/assets/image/docs/learn/agent-pattern-swarm-v2.svg)

Use **[`/swarm`](/docs/swarm)** when work divides cleanly into separate pieces that still need to fit together. Your chat acts as coordinator, assigning helpers that each start fresh (avoiding [crowded chat memory](/docs/learn/context-and-tokens)) and post updates on one shared board using `@mentions`.

It usually adds a `@verifier` to check the work, and you can request separate file copies for parallel edits or pick another model per helper.

### Dynamic Workflows (`/run-workflow`, repeatable multi-step scripts)

![Dynamic Workflows diagram showing your prompt generating a Python script that runs agents in parallel or stages without a shared board, then collects consistent outputs into one combined result](/assets/image/docs/learn/agent-pattern-workflow.svg)

Use **[Dynamic Workflows (`/run-workflow`)](/docs/dynamic-workflows)** when you have a repeatable multi-step job, such as checking every file in a folder with the same checklist, running staged steps in order, or checking and retrying fixes.

You describe the steps in plain English, and Antigravity writes and runs a short Python script (using its built-in Python, so you don’t need to install Python or write code). The script runs agents in parallel or one stage at a time, collects a consistent answer from each one (such as a one-line pass/fail note per file), and summarizes the results in your main chat. Unlike `/swarm`, workflow agents follow a fixed track and report back to the script instead of talking to each other on a shared board. Unless your permissions already allow it, Antigravity shows you the script to approve before it runs, and you can save a script to run again later.

### Quick tie-breakers

*   **Orchestrator vs. `/boost`:** pick **Orchestrator** for steady multi-file work in one chat; pick **`/boost`** when one tough bug needs challenge-and-retry rounds.
*   **`/boost` vs. `/swarm`:** depth vs. breadth. Pick **`/boost`** when everything interacts tightly; pick **`/swarm`** when separate parts can move side by side.
*   **`/run-workflow` vs. `/swarm`:** fixed script vs. peer collaboration. Pick **`/run-workflow`** for repeatable steps or running the same check across many items without agents messaging each other; pick **`/swarm`** when helpers need a shared board to coordinate, agree on how pieces fit, or adapt as they go.

* * *

## Compare at a glance

Availability below lists the desktop **App**, terminal **CLI** (command-line interface), **IDE extensions** (for code editors), **Remote Agents** (cloud chats), and **Python SDK** (developer library):

| Pattern | How it works | Speed and quota | Availability |
| --- | --- | --- | --- |
| **Single thread** | 1 helper, 1 model | Lightest; scales with reasoning depth | All plans; App, CLI, IDE extensions |
| **[Orchestrator](/docs/models#orchestrator)** | Planner + fast executor, 1 chat | Faster than a top model alone | Eligible Pro, Ultra, Enterprise; App, CLI |
| **[`/boost`](/docs/boost)** | Build, challenge, check in turns | Slower; higher usage | Paid plans; App, CLI, IDE extensions |
| **[`/swarm`](/docs/swarm)** | Parallel helpers + shared board | Faster overall; idle helpers cost nothing | All plans (Preview); App, CLI, Remote Agents |
| **[Dynamic Workflows (`/run-workflow`)](/docs/dynamic-workflows)** | Python script runs parallel or staged agents; no shared board | Fast batch runs; can use lighter models per step | All plans; App, CLI, [Python SDK](/docs/sdk/workflows) (`agent.beta.run_workflow`) |

Admin settings manage `/swarm` on work accounts; check [Choose a model](/docs/models#orchestrator) for plan rules, or [Choosing a surface](/docs/learn/choosing-a-surface) for IDE extensions.

For a single focused side task (like quick research, browsing, or a custom role in [Extending Antigravity](/docs/learn/extending-antigravity)), [Subagents](/docs/subagents) handle the job in the background and report straight back. For multi-day projects, large migrations, or deep research that need an upfront scoping interview and milestone review gates, see [Teamwork (`/teamwork`)](/docs/teamwork) _(paid plans; App, CLI, IDE extensions)_.

* * *

## Match your task

| Task | Start with | Why |
| --- | --- | --- |
| Edit a doc or fix a small typo | **Single thread** | Bounded scope; no hand-offs needed. |
| Add a feature across linked files | **Orchestrator** | Planner guides; executor moves fast. |
| Hunt down a rare, tricky bug | **`/boost`** | Needs test-backed challenge rounds. |
| Build three interacting parts of a feature | **`/swarm`** | Helpers coordinate on a shared board and `@verifier` checks the result. |
| Check three causes of slow startup | **`/swarm`** (read-only) | Investigators share clues on the board so they don’t chase the same dead end. |
| Review every file in a folder with the same checklist | **`/run-workflow`** | Script runs agents in parallel and collects a consistent pass/fail note per file. |

* * *

## Plan before you add more agents

Settle open questions in one chat before adding extra agents. Run **[`/grill-me`](/docs/commands/grill-me)** and **[`/plan`](/docs/plan)** as separate steps. Start with `/grill-me` so Antigravity asks one question at a time:

```prompt
/grill-me Add a monthly spending summary to our budget tracker, and pause before editing so we can review a plan.
```

Once your answers are locked in, ask for a reviewable [plan](/docs/implementation-plan):

```prompt
/plan Turn our agreed decisions into a short plan with files to edit and checks to run.
```

For clear, longer work that shouldn’t stop early, add **[`/goal`](/docs/commands/goal)** (see [Permissions and unattended runs](/docs/learn/permissions-and-unattended-runs)).

* * *

## How to start

### Run Orchestrator

### Antigravity App

Open the model menu below the message box and pick **Orchestrator** (save defaults in **Settings** > **Models** > **Orchestrator Settings**).

Picking Orchestrator and choosing a planner from the model menu in the Antigravity App.

### Antigravity CLI

In your terminal (command-line window), run `/model` and choose **Orchestrator**. See [Choose a model](/docs/models#orchestrator) for shortcuts and options.

Opening /model in the Antigravity CLI, selecting Orchestrator, and choosing a planner model.

### Run Boost (`/boost`)

### Antigravity App

Type `/boost <task>` in the message box.

Handing a tricky bug to a specialist helper with /boost and re-checking the fix in the Antigravity App.

### Antigravity CLI

Type `/boost <task>` at the prompt. See [`/boost`](/docs/boost) for approval shortcuts.

Background specialist helpers fixing and verifying a tricky bug with /boost in the Antigravity CLI.

### Run Swarm (`/swarm`)

### Antigravity App

Type `/swarm <task>` and click **Open the Swarm UI** to follow **Board**, **Members**, and **Graph**.

Following /swarm updates across the Board and Graph tabs in the Antigravity App (sped up).

### Antigravity CLI

Type `/swarm <task>`, then run `/swarm board` to view the live board. See [`/swarm`](/docs/swarm) for shortcuts.

Starting /swarm in the Antigravity CLI and browsing the live board (members, posts, and selected message) with /swarm board.

### Run a dynamic workflow (`/run-workflow`)

### Antigravity App

Type `/run-workflow <task>` in the message box, approve the generated script if prompted, and expand the workflow step to follow each phase and agent card. See [Dynamic Workflows](/docs/dynamic-workflows) for model options and saving reusable scripts.

```prompt
/run-workflow Review every file in docs/ for broken links or missing summaries, and return a one-line pass/fail note per file.
```

Launching /run-workflow in the Antigravity App, approving the generated script, and following the Discover and Review phases (sped up).

### Antigravity CLI

Type `/run-workflow <task>` at the prompt, approve the generated script if prompted, and press Ctrl + O (or open `/tasks`) to inspect phases and agents. See [Dynamic Workflows](/docs/dynamic-workflows) for shortcuts and saving scripts.

```text
/run-workflow Review every file in docs/ for broken links or missing summaries, and return a one-line pass/fail note per file.
```

Launching /run-workflow in the Antigravity CLI, approving the script, and pressing Ctrl+O to expand phases and agents (sped up).

Stretch your quota

Start in a single thread on a lighter model like **Gemini 4 Hydrogen**, keep `/swarm` to two or three helpers, ask `/run-workflow` to use lighter models for bulk checks, and shrink long chats with [`/compact`](/docs/commands/compact). Check usage in **Settings**, [`/usage`](/docs/cli/commands/usage), and [Plans](/docs/plans).

* * *

## Common pitfalls

*   Don’t aim `/swarm` at edits in the same file; use **Orchestrator** or a single thread so helpers don’t collide.
*   Skip `/boost` for everyday writing or quick edits where there’s no test to run.
*   Clear up vague requests with `/grill-me` or `/plan` before adding extra helpers.
*   Give `/boost` and `@verifier` a concrete check, like a test or checklist.

* * *

## Next steps

[

Next in Learn

Working remotely

Work when your files or device are somewhere else.

](/docs/learn/working-remotely/)[

Build guide

Build a playable 3D browser world

See /swarm build a live 3D web app in parallel.

](/docs/learn/build-3d-browser-world/)[

Models

Choose a model

Compare models, reasoning depth, and Orchestrator pairings.

](/docs/models/)