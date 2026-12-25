# Extending Antigravity

Antigravity already reads and edits files, searches the web, runs commands, and browses pages out of the box.

After picking where to work in [Choosing a surface](/docs/learn/choosing-a-surface), add only the simplest extra layer your task needs. New to AI agents? See [How AI agents work](/docs/learn/how-agents-work).

* * *

## Ways to extend Antigravity

Start near the top and move down only when a simpler option isn’t enough.

![Diagram showing ways to extend Antigravity: built-in tools at the top, above an optional plugin bundle holding skills, external connections via MCP, interactive panels via MCP Apps, and local background helpers via sidecars, with a footer noting that rules, hooks, and custom agents can also be bundled in plugins](/assets/image/docs/learn/extension-map-v2.svg)

| Way to extend | What it does in plain English | When to reach for it |
| --- | --- | --- |
| **Built-in tools** | Read files, edit text, search the web, or run commands (plus [Python SDK](/docs/sdk/tools) functions). | Everyday work. |
| **[Skills](/docs/skills)** | Saved step-by-step instructions, with optional templates or scripts. | Repeatable tasks. Plain text files that are fast to write or capture and loaded only when needed. |
| **[External connections (MCP)](/docs/mcp)** | A standard way (Model Context Protocol) to connect outside apps. | Live access to another app. |
| **[Interactive panels (MCP Apps)](/docs/mcp-apps)** | A clickable screen paired with MCP (Antigravity App only). | Plain text isn’t enough. |
| **[Background helpers (sidecars)](/docs/sidecars)** | Custom background code running beside the App (off until enabled). | Watching events or custom schedules. |
| **[Plugins](/docs/plugins)** | One shareable package bundling customizations together. | Reuse or share a setup. |

Four companions also work alongside the stack:

*   **[Rules](/docs/rules)** set always-on habits, like tone or naming ([Prompting and instructions](/docs/learn/prompting)).
*   **[Hooks](/docs/hooks)** run automatic checks before or after an action so guardrails always fire ([Verification and guardrails](/docs/learn/verification-and-guardrails)).
*   **[Custom agents](/docs/subagents)** are specialist roles with their own instructions and allowed tools ([Choosing an agent pattern](/docs/learn/choosing-an-agent-pattern)).
*   **[Custom themes](/docs/themes)** package custom UI color palettes and wallpapers for Antigravity App or terminal color schemes for Antigravity CLI.

When you want to author your own server or shareable bundle from scratch, see [Build MCP servers](/docs/build-mcp-servers) and [Build plugins](/docs/build-plugins).

* * *

## One workflow, every extension type

Picture a team that writes release notes, reviews them in Google Docs, checks readiness visually, and kicks off automatic audits in the background.

1.  **Writing checklist (skill).** Save the team’s outline, checklist, and link checker in one skill (see an [example `SKILL.md`](/docs/skills#manifest-format-skillmd)). Ask Antigravity to draft release notes, and it loads the skill and follows those steps automatically.
2.  **Google Docs connection (MCP).** Add the official [**Google Docs plugin**](/docs/marketplace/?plugin=gdocs#browse-marketplace-plugins) from the Marketplace (one of several [Google Workspace plugins](/docs/marketplace/?shelf=google-workspace#browse-marketplace-plugins)) to read comments and edit shared drafts with no copy-pasting.
3.  **Visual review panel (MCP App).** In the Antigravity App, open a clickable checklist right beside the draft ([see MCP App examples](/docs/mcp-apps#where-mcp-apps-appear)). Teammates in the CLI (command-line interface) or a code editor still get plain text.
4.  **Background trigger (automation or sidecar).** Use built-in `/automation` in the App for a simple Monday reminder to audit stale pages (see [`/automation` example prompts](/docs/commands/automation#example-prompts)), or run a sidecar when you need custom background code that watches a folder or external event and starts a fresh review chat automatically ([example sidecar config](/docs/sidecars#automations)).

Built-in tools edit the files, a [rule](/docs/rules#activation-modes) keeps wording consistent, a [hook](/docs/hooks#schema-and-file-format) blocks edits to archived folders, and a [custom agent](/docs/subagents#example-markdown-custom-agent-code-auditormd) runs a final accuracy pass. Finally, bundle those pieces into one shareable plugin ([example plugin layout](/docs/build-plugins#directory-structure)) so writers install them in one step. Built-in tools are already included, and local plugins can also include a sidecar, kept off until enabled (sidecars aren’t distributed in Marketplace bundles).

For exact file paths or troubleshooting, see [MCP](/docs/mcp) and [Customization discovery](/docs/customization-discovery#if-a-customization-doesnt-load).

* * *

## Choosing between similar options

### Skill vs. external connection (MCP)

Try a **skill** first when you just need repeatable steps. Antigravity only reads a skill’s short summary until your prompt matches it (or you run `/<skill-name>` directly), so extra skills don’t slow things down or clutter the chat.

Skills are plain text files built on the [open Agent Skills standard](https://agentskills.io/home) (browse real examples in [Google’s Agent Skills on GitHub](https://github.com/google/skills/tree/main/plugins/cloud/google-cloud-developer)), so they’re easy to read and share. If you already have a signed-in command-line tool, a skill can guide Antigravity through it with no extra MCP setup.

Pick an **MCP connection** (often called an MCP server) when you need:

*   Live access to an app without a good command-line tool (like Google Docs, Notion, Linear, or a database).
*   Built-in sign-in prompts instead of manual login or API-key setup.
*   Cloud-hosted [Remote Agents](/docs/remote-agents) to reach an outside service ([Working remotely](/docs/learn/working-remotely)).
*   An interactive panel (MCP App).

They pair well too: MCP opens the door to an app (see an [example MCP walkthrough](/docs/mcp#example-connect-firebase)), and a skill teaches Antigravity how you use it. In the [Python SDK](/docs/sdk/overview), you can combine custom [Python tools](/docs/sdk/tools) and [MCP connections](/docs/sdk/mcp) the same way.

### Build skills that improve over time with `/learn`

You don’t need to write skills by hand. Walk Antigravity through a task once, or correct a mistake along the way, and run [`/learn`](/docs/commands/learn) (works in the Antigravity App, CLI, and IDE extensions). Antigravity reviews what worked, drafts a reusable skill (or rule), and shows you a proposal to [review and approve](/docs/commands/learn#review-and-approve-the-proposal) before saving anything.

Skills also get better every time you refine them. The next time you catch a new edge case or tweak how you want the job done, run `/learn` again. Instead of creating a duplicate file, `/learn` updates your existing skill in place so your instructions stay current and get sharper with use.

Save skills in your project folder when you want to share them with teammates, or in your personal folder to reuse them across surfaces (see [where `/learn` saves knowledge](/docs/commands/learn#where-learn-saves-knowledge)).

### Interactive panel (MCP App) vs. one-off visual vs. background helper

*   **[MCP Apps](/docs/mcp-apps)** show a reusable clickable screen inside the Antigravity App: in chat, in the side panel, full page, or as a file viewer. Other surfaces show plain text.
*   **[`/generative_ui`](/docs/commands/generative-ui)** builds a one-off chart, diagram, or prototype for a single chat in the Antigravity App, with no MCP connection.
*   **[Sidecars](/docs/sidecars)** run custom background code quietly beside the App. Unlike MCP, which waits until you ask, a sidecar wakes up on a custom schedule or external event and can start a new chat.

An example interactive panel right inside the Antigravity App: inline in chat, in the side panel, full page, and as a custom file viewer.

Quick timer or repeating task?

Use [`/schedule`](/docs/commands/schedule) for a timer inside your **current chat**. Use [`/automation`](/docs/commands/automation) in the App for a built-in repeating schedule that opens a fresh chat, or add a [sidecar](/docs/sidecars) for custom event-driven background code. Check [Permissions and unattended runs](/docs/learn/permissions-and-unattended-runs) first.

### Plugin: just the shipping box

A **[plugin](/docs/plugins)** isn’t a new tool running on your computer. It’s simply a folder that bundles skills, MCP connections (including any MCP App panels), custom agents, rules, and hooks together under one version. Local plugins can also include sidecars, which stay off until you turn them on.

Start in one project folder. When you’re ready to share your setup on GitHub or the [Marketplace](/docs/marketplace), follow [Build plugins](/docs/build-plugins) to package your own plugin. Plugins installed in the App update and sync to the CLI automatically.

Submit a plugin to the Marketplace

Want to publish a plugin for other Antigravity users? Follow the [validation and publishing checklist](/docs/build-plugins#validating-and-publishing-plugins), then submit your plugin using the [Antigravity Marketplace partner intake form](https://forms.gle/2EX5RFYPoJe1UgxR9).

* * *

## Fastest way to start

*   **Capture or refine a skill with `/learn`** right after walking Antigravity through a repeatable task. Approve the draft before anything is saved, and run `/learn` again whenever you catch a new edge case.
*   **Browse and discover skills** in **Plugins** > **Installed** (App), **Customizations** (editor side panel), or with `/skills` in the CLI. Explore installable skills in the [Marketplace](/docs/marketplace#browse-marketplace-plugins) (App, CLI `/plugin`, or web), or see [Agent skills](/docs/skills) to save your own.
*   **Install a plugin** from the Marketplace in the App, with `/plugin` in the CLI, or by running `agy plugin install <name>`. See [Build with Google](/docs/build-with-google) for Google-maintained picks.
*   **Coming from another AI tool?** Import an existing setup from [Claude Code](/docs/migration/claude-code), [Codex](/docs/migration/codex), [Cursor](/docs/migration/cursor), or [Gemini CLI](/docs/cli/gcli-migration) without modifying your original files.

Try capturing a skill right after a task you want to repeat:

```prompt
/learn Turn our release-notes checklist into a reusable skill.
```

Want guided help writing your own? Run [`/agy-customizations`](/docs/commands/agy-customizations) in chat, or [`/mcp-app-development`](/docs/commands/mcp-app-development) in the App to build an interactive panel.

* * *

## Next steps

[

Next in Learn

Choosing an agent pattern

Decide between one chat and Orchestrator, /boost, /swarm, or /run-workflow.

](/docs/learn/choosing-an-agent-pattern/)[

Plugins

Marketplace

Browse and install curated Google and partner plugins.

](/docs/marketplace/)[

Reference

Model Context Protocol (MCP)

Full setup details for connections, sign-in, and troubleshooting.

](/docs/mcp/)