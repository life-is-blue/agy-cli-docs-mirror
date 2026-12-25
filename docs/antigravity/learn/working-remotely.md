# Working remotely

Available on: Antigravity App, Antigravity Mobile, Antigravity CLI, Web

Antigravity has three cross-machine options with similar names. Ignore the word “remote” and ask two questions: **where are you typing?** and **where should Antigravity do the work?**

Picking an app for your own computer first? See [Choosing a surface](/docs/learn/choosing-a-surface).

![Diagram comparing Connect over SSH, Remote Control, and Remote Agents by where you type, where Antigravity works, and what happens if your computer sleeps](/assets/image/docs/learn/remote-modes-map-v2.svg)

* * *

## Which one should you pick?

*   **[Connect over SSH](/docs/ssh)** (SSH is a secure link to another computer): your files live on a remote Linux server, and you want to open them from the App on your laptop.
*   **[Remote Control](/docs/remote-control):** your files and tools live on your own computer, and you want to check in or approve steps from your phone or another browser.
*   **[Remote Agents](/docs/remote-agents):** you want Antigravity to run in Google’s cloud using GitHub, Google Drive, or uploaded files so your laptop can stay off.
*   **[Browser web UI (`agy --hub`)](/docs/cli/hub/):** you want Antigravity’s visual workspace in a local browser directly from Antigravity CLI on a headless Linux server, WSL, or devbox over `ssh -L`, with no cloud relay or desktop app install.

Both **Remote Control** and **Remote Agents** work in the native **[Antigravity Mobile](/docs/mobile/overview/)** apps (see [mobile eligibility](/docs/mobile/overview/#eligibility)) and in any browser at [antigravity.google.com](https://antigravity.google.com). Use the device switcher to jump between cloud chats and your connected computers, with native push notifications, biometric host unlock, and adaptive foldable, tablet, and iPad split views on mobile (or add the web dashboard to your home screen).

* * *

## Key limits to check

| What to check | [Connect over SSH](/docs/ssh) | [Remote Control](/docs/remote-control) | [Remote Agents](/docs/remote-agents) |
| --- | --- | --- | --- |
| **Who can use it** | Personal and business plans; requires a 64-bit Linux server. | Same Google Account on both devices (subject to plan and org policy). | All personal Google Account plans (including Free and Google AI Plus), plus eligible [Gemini Team plans](/docs/teams) and [Google Workspace pay-as-you-go](/docs/workspace#pay-as-you-go-eligibility) when enabled by an administrator (off by default; not Gemini Enterprise). See [availability](/docs/remote-agents#availability). |
| **If your computer sleeps** | Keeps running on the server and reconnects automatically. | Phone or viewer can sleep; your main computer must stay awake. | Keeps running in the cloud while you’re offline. |
| **Files and local tools** | Remote server’s folders, tools, and [customizations](/docs/learn/extending-antigravity). | Your computer’s files, unsaved edits, and local tools. | GitHub repositories, Google Drive, or uploads, plus repository or uploaded rules and skills. No local-only folders or tools. |
| **Built-in browser** | Not built in (links open locally; `/browser` can attach to Chrome on the server). | Uses your computer’s browser setup (including live view and takeover on mobile). | Runs inside the cloud environment (live view on desktop web and mobile). |

Check each linked guide above for full operating system requirements, minimum versions, voice support, and unsupported CLI (terminal app) commands.

* * *

## Fastest way to start

### Connect over SSH

### Antigravity App

In the sidebar (requires **Software Engineering** layout), click **Create New Project** > **SSH Host…**, enter your server details, and sign in. See [Connect over SSH](/docs/ssh) for setup help.

### Antigravity CLI

The remote App window is App-only. From a terminal (command-line window), install the CLI on the server, connect with `ssh`, and run `agy`:

```bash
ssh user@host
agy
```

See [signing in over SSH](/docs/install?tab=cli#remote-ssh-oauth-flow) and [Voice dictation over SSH](/docs/cli/commands/voice) for sign-in and mic tips.

### Remote Control

### Antigravity App

Open **Settings** > **Environments**, turn on **Enable Remote Control**, and pick your computer at [antigravity.google.com](https://antigravity.google.com). See [Remote Control](/docs/remote-control) for troubleshooting.

### Antigravity CLI

Run `/remote-control` inside a live `agy` chat and open the printed link in your browser (`/remote-control off` disconnects). For an always-on computer, run `agy remote-control start`. See [Remote Control](/docs/remote-control?tab=cli).

Turning on Remote Control in the Antigravity CLI and continuing in a browser.

### Remote Agents

### Antigravity App

In the message box project menu, click **New Project** > **Remote**, attach GitHub repositories, Google Drive files, or uploads, and start chatting (or open [antigravity.google.com](https://antigravity.google.com) with no install). See [Remote Agents](/docs/remote-agents) for limits and plugins.

![Create Project dialog in the Antigravity App with the Remote tab selected and the Add Resource button](/assets/image/docs/remote-agents/app-create-remote-project.png)

### Antigravity CLI

Run `agy --remote-agent` to start a cloud chat, `/projects` to attach files, and `agy --remote-agent -c` to resume your last chat. See [Remote Agents](/docs/remote-agents?tab=cli) for versions and unsupported commands.

![Antigravity CLI Projects connection menu showing Google Drive, GitHub, and Upload Files](/assets/image/docs/remote-agents/cli-projects-connections.png)

Leaving work (or a [multi-agent run](/docs/learn/choosing-an-agent-pattern)) going while you step away? Next, set safe boundaries in [Permissions and unattended runs](/docs/learn/permissions-and-unattended-runs).

* * *

## Next steps

[

Next in Learn

Permissions and unattended runs

Set what Antigravity can do while you're away.

](/docs/learn/permissions-and-unattended-runs/)[

Features

Connect over SSH

Open a Linux server in the Antigravity App.

](/docs/ssh/)[

Features

Remote Control

View your awake computer from any browser.

](/docs/remote-control/)[

Features

Remote Agents

Run cloud chats with GitHub, Drive, or uploads.

](/docs/remote-agents/)