# Choosing a surface

Antigravity meets you where you already work: a desktop app, native mobile apps, a browser, a terminal, your code editor, or Python code. You don’t have to pick just one forever, since the Antigravity App, Antigravity Mobile, Antigravity Web, Antigravity CLI (command-line interface in your terminal), and IDE extensions (for code editors like VS Code) share the same assistant and sign-in.

For a filterable feature matrix, see [Choose your Antigravity](/docs/overview).

* * *

## Start here: which one should you pick?

| If you want to… | Start with | Why it fits |
| --- | --- | --- |
| Build code, review drafts, PDFs, or web pages visually, multitask, or schedule jobs | **Antigravity App** | Desktop workspace, no command line needed, plus a **Knowledge Work** layout on personal Google Accounts. |
| Start, monitor, review, and approve runs away from your desk | **[Antigravity Mobile](/docs/mobile/overview/)** (or **[Antigravity Web](/docs/remote-agents/)**) | Native Android, iOS, and iPadOS apps (plus browser access) for cloud agents and [paired computers](/docs/learn/working-remotely/). |
| Work in a terminal, use remote servers, or automate steps in scripts | **Antigravity CLI** (`agy`) | Keyboard-friendly and easy to run as a single command. |
| Stay inside your current code editor while editing and debugging | **IDE extensions** | Adds a chat panel and inline edit previews beside your files. |
| Let your software call Antigravity, or run offline on local models | **Python SDK** (developer library, `google-antigravity`) | Runs the assistant from code with custom functions or offline models. |

* * *

## How the surfaces fit together

The **Antigravity App**, **Antigravity CLI**, and **IDE extensions** are three front doors to the **same assistant** on your computer. For coding, use the App when you want to delegate multi-file builds and review plans or change previews visually across parallel chats; use an IDE extension when you’re editing and debugging hands-on right beside your cursor. You can mix them on the same project too: kick off a draft in the App, tweak a detail in your editor, and run a repeatable check from the terminal.

The **Python SDK** flips that around: _your own program_ calls the assistant behind the scenes instead of you chatting directly.

### Antigravity App

The standalone desktop window gives you space to guide tasks visually and run several chats at once, with files, web pages, PDFs, notebooks, and change previews in a side panel. App-only extras include scheduled **Automations**, [MCP Apps](/docs/mcp-apps) (interactive panels linked to outside apps), and remote Linux folders over SSH (a secure remote connection).

![Antigravity App showing a conversation on the left, an Implementation Plan artifact in the side panel on the right, and an inline review comment queued in the message box](/assets/image/docs/learn/app-artifact-comment.png)

**Best when:** You want a visual workspace for writing, research, coding, or running parallel tasks. Go deeper in [Feature overview](/docs/features).

#### Interface layouts

On personal Google Accounts, you can switch layouts during setup or in **Settings** > **General** > **Interface Layout**:

*   **Software Engineering:** Shows code previews, terminals, and developer tools.
*   **Knowledge Work:** Hides coding controls to focus on chats, documents, and folders.

Both use the same assistant, models, skills, and permissions. Business and Gemini Enterprise accounts always use **Software Engineering**. For a guided Day-1 ramp in the Knowledge Work workspace, see [Getting started with Knowledge Work](/docs/learn/knowledge-work), or check [Interface layout settings](/docs/settings#interface-layout) for the full panel breakdown.

![Settings > General > Interface Layout in the Antigravity App with Knowledge Work highlighted alongside Software Engineering](/assets/image/docs/learn/interface-layout-knowledge-work.png)

### Antigravity CLI

The CLI (`agy`) runs the same assistant inside your terminal. Besides back-and-forth chat, its [headless mode](/docs/cli/headless) (`agy -p`) answers one prompt without opening a chat window, making it easy to drop into scripts ([Permissions and unattended runs](/docs/learn/permissions-and-unattended-runs)).

![Antigravity CLI in a terminal window summarizing a file and running a slash command](/assets/image/docs/fork/fork-cli-video-poster.png)

**Best when:** You live in the terminal, work over SSH, or want single-command runs in scripts. Go deeper in [CLI settings and tips](/docs/cli/using) and [CLI commands](/docs/cli/reference).

### IDE extensions (and other editors)

[IDE extensions](/docs/ide/extensions) add chat and inline edit previews to Visual Studio Code, Visual Studio, JetBrains IDEs, Zed, Xcode, Eclipse, and Android Studio. Other code editors can also connect through the open [Agent Client Protocol](https://agentclientprotocol.com) (ACP), a standard bridge between editors and AI assistants; see [Other editors](/docs/ide/extensions/acp) for setup.

![Visual Studio Code showing green inline edit previews in src/format.js on the left beside the Google Antigravity extension side panel explaining the changes on the right](/assets/image/docs/learn/vscode-extension-side-panel.png)

**Best when:** You’re actively editing or debugging and want help right beside your code. Go deeper in [IDE extensions](/docs/ide/extensions).

### Python SDK

The [Google Antigravity SDK](/docs/sdk/overview) (`google-antigravity`) embeds the assistant inside your own Python apps. Wire in custom functions, code-based approval rules, external tools, or offline [local models](/docs/sdk/local-models) like LiteRT and Ollama with no API key (a developer access key). For a managed cloud API instead, see the [Gemini API Antigravity Agent docs](https://ai.google.dev/gemini-api/docs/antigravity-agent).

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig

async def main() -> None:
    # Uses your GEMINI_API_KEY by default; see Local models for offline use
    async with Agent(LocalAgentConfig()) as agent:
        response = await agent.chat("Summarize README.md in three bullets.")
        print(await response.text())

asyncio.run(main())
```

**Best when:** Your own software calls the assistant, enforces approval rules in code, or runs offline. Go deeper in [Antigravity SDK overview](/docs/sdk/overview).

* * *

## What carries over when you switch

![Diagram comparing what carries over automatically across the Antigravity App, CLI, and IDE extensions versus what stays CLI-only or is configured separately in Python SDK code](/assets/image/docs/learn/surfaces-shared-vs-separate-v2.svg)

*   **What’s shared:** Your sign-in carries across the App, CLI, and IDE extensions. All three also read the same project instructions and customization folders (`.agents/` and `~/.gemini/config/`), including skills and App-installed plugins.
*   **What stays CLI-only:** Terminal preferences, keyboard shortcuts, and extra CLI skill folders stay in the CLI.
*   **How the Python SDK is different:** Your code sets its own instructions, tools, permissions, and API key (or local model), with optional reuse of shared skills.

See [Customization discovery](/docs/customization-discovery) for folder paths and [Permissions and unattended runs](/docs/learn/permissions-and-unattended-runs) for how permissions work across surfaces.

Where you type vs. where the work runs

Surfaces only set where you type and view work. See [Working remotely](/docs/learn/working-remotely) to run on another machine or in the cloud, and [Choosing an agent pattern](/docs/learn/choosing-an-agent-pattern) for multi-agent work.

* * *

## Fastest way to try one

*   **Antigravity App:** Install from [Quickstart](/docs/getting-started) and sign in. Personal accounts can switch layouts in **Settings** > **General** > **Interface Layout**.
*   **Antigravity CLI:** Follow [CLI Quickstart](/docs/getting-started?tab=cli), run `agy`, or try `agy -p "Summarize this project"`.
*   **IDE extensions and other editors:** Pick your editor in [IDE extensions](/docs/ide/extensions), or follow [Other editors](/docs/ide/extensions/acp).
*   **Python SDK:** Run `pip install google-antigravity`, set `GEMINI_API_KEY`, and open [Antigravity SDK overview](/docs/sdk/overview), or see [Local models](/docs/sdk/local-models) to run offline.

For enterprise SSO (single sign-on) or API key setup, see [Authenticate](/docs/install).

* * *

## Next steps

[

Next in Learn

Extending Antigravity

Choose between skills, external connections (MCP), interactive panels, background helpers, and plugins.

](/docs/learn/extending-antigravity/)[

Antigravity

Feature overview

Compare shared App and CLI features alongside surface-specific extras.

](/docs/features/)[

SDK

Antigravity SDK overview

Install the Python library and run your first agent in code.

](/docs/sdk/overview/)[

Build guide

Build a playable 3D browser world

Try these workflows end to end in the Antigravity App or CLI.

](/docs/learn/build-3d-browser-world/)