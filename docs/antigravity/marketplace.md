# Marketplace

Available on: Antigravity App, Antigravity Mobile, Antigravity CLI, Web, IDE extensions (VS Code, Visual Studio, Eclipse), Antigravity IDE

The Marketplace lets you discover, install, and manage curated Google and partner [plugins](/docs/plugins) that extend your agent with reusable [skills](/docs/skills), [MCP servers](/docs/mcp), [rules](/docs/rules), [lifecycle hooks](/docs/hooks), and [subagents](/docs/subagents). Jump straight to the [plugin catalog](#browse-marketplace-plugins) below to open any plugin directly in the Antigravity App or copy its CLI install command.

Note

**Cross-surface synchronization**: Plugins installed in the **Antigravity App** are automatically updated and displayed in the **Antigravity CLI**’s **Installed** tab.

## Antigravity App

### Browse and install plugins

Open **Plugins > Marketplace** (labeled **Customizations** in earlier 2.x releases) directly in the Antigravity App, or follow the steps below:

[Open Marketplace in Antigravity](antigravity://customizations/marketplaces "Open Customizations > Marketplace in the Antigravity App")[Browse plugin catalog](#browse-marketplace-plugins)

To browse and install Marketplace plugins manually in the Antigravity App:

1.  In the left sidebar, click the **Plugins** tab (below **Automations**):
    
    ![The left sidebar of the Antigravity App with Plugins selected below New Conversation and Automations](/assets/image/docs/plugins/customization-tab.png)
    
2.  Click the **Marketplace** tab to view available plugins:
    
    ![The Marketplace tab of the Plugins page in the Antigravity App, with a search box, the featured Notion plugin with Add and Details buttons, and the Google Workspace plugins](/assets/image/docs/plugins/marketplace-plugins.png)
    
3.  Click any plugin card to inspect its details and bundled capabilities:
    
    ![The Dart and Flutter plugin detail view in the Antigravity App, with an Add button, starter prompts, Overview, Skills, MCP, Agents, and Rules tabs, and the plugin's README](/assets/image/docs/plugins/plugin-card.png)
    
4.  Click **Add** to install the plugin. You can also click **+** next to a plugin in the **Marketplace** list to install it without opening its details.
    

### Configure plugin credentials (API keys and OAuth)

Some plugins connect to external services that require authentication before their MCP tools can run:

*   **API tokens and configuration variables**: If a plugin requires an API key, token, or workspace URL, toggling the plugin on in **Plugins > Installed** opens a setup dialog prompting for each variable (with a direct link to generate or look up your token).
*   **OAuth sign-in**: If a plugin uses OAuth 2.0, Antigravity opens your browser to complete sign-in when the plugin’s tools connect. Plugins waiting for authentication show a **Sign in required** badge under **Plugins > Installed**—open the plugin’s detail page to sign in or manage connected accounts.

### Manage installed plugins

To inspect, toggle, or uninstall existing plugins:

1.  On the **Plugins** page, click the **Installed** tab:
    
    ![The Installed tab of the Plugins page in the Antigravity App, with five installed plugins, two of them marked Sign in required, above the Skills & Rules list](/assets/image/docs/plugins/installed-plugins.png)
    
2.  Click the **⋮** menu beside any installed plugin (or open the plugin card) to enable, disable, or configure it. If a disabled plugin requires setup—such as MCP configuration variables or a [sidecar permission review](/docs/sidecars#review-and-enable-a-plugin)—Antigravity prompts you before enabling it.
    
3.  Select **Uninstall** from the **⋮** menu (or on the plugin detail page) to remove a plugin.
    

Any plugins you install in the Antigravity App automatically sync and appear in the Antigravity CLI’s **Installed** tab.

### Open plugins with deep links

The Antigravity App handles `antigravity://` Marketplace links so you can open the catalog or a specific plugin’s detail page in a single click when signed in:

*   **Marketplace home**: `antigravity://customizations/marketplaces`
*   **Google plugin**: `antigravity://plugin/<plugin-name>` (or `antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/<plugin-name>`)
*   **Partner plugin**: `antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/<plugin-name>` (or `antigravity://plugin/<plugin-name>?marketplace=antigravity-plugins-partners`)

If a link names a plugin ID that isn’t found in the catalog, the Antigravity App opens the **Marketplace** browse tab instead. If you publish plugins and want to embed an **Open in Antigravity** link in your documentation or README, see [Share deep links to your plugin](/docs/build-plugins#share-deep-links-to-your-plugin).

## Antigravity Mobile

### Browse and connect plugins on Android and iOS

Open **Settings > Manage plugins** (Android) or **Settings > Plugins** (iOS and iPadOS) inside **Antigravity Mobile** to discover Marketplace integrations—such as **Google Workspace**, **GitHub**, **Build with Google**, **Linear**, **Notion**, and **Sentry**—and manage connections for **Remote** (**Remote plugins** / **Remote Plugins**) or any paired Remote Control computer:

![Antigravity Mobile Plugins screen on iOS and Android in dark mode showing Browse and Installed tabs with Google Workspace and Build with Google integrations](/assets/image/docs/mobile-plugins-dec6.jpg)

1.  Open the **Plugins** view, select **Remote** or a paired Remote Control computer (when connected), and switch between **Browse** and **Installed**. _(On **Remote**, OAuth Marketplace plugins require a personal Google Account, and **Google Cloud: Antigravity Apps** requires Google AI Pro or Google AI Ultra; see [Remote Agents availability](/docs/remote-agents#availability).)_
2.  Tap any plugin to view its status (**Connected**, **Installed**, or **Needs reconnect**), enable or disable it, or tap **Connect** to authorize via the system browser sheet (Chrome Custom Tabs on Android; `ASWebAuthenticationSession` on iOS) or API-key / HTTP Basic credentials when required.
3.  Invoke installed plugin skills directly from the mobile composer using `/`.

On **iOS and iPadOS**, `antigravity://plugin/<plugin-name>` (and `antigravity://plugins/<plugin-name>`) and `antigravity://customizations/marketplaces/...` links also open the matching plugin detail view directly (or fall back to **Browse** if the ID is not found).

For details on local plugin directories and custom MCP servers, use the **Antigravity App** or **Antigravity CLI** tabs.

## Antigravity CLI

### Open the plugin manager in the CLI

In the Antigravity CLI, open the interactive plugin manager using the `/plugin` slash command (or its alias `/plugins`):

```text
/plugin
```

Press Tab to switch between the **Installed** tab and the **Discover** tab.

* * *

### Discover tab

Use the **Discover** tab to browse the Marketplace catalog and install new plugins:

*   **Search plugins**: Start typing to search and filter for specific plugins.
*   **Install from a local directory**: Highlight **Install from local directory** and press Enter to provide a local filesystem path for plugin installation.
*   **View plugin details**: Highlight a plugin and press Enter to expand its details view. The details view displays the following information:
    *   Description
    *   Included components (MCP servers, skills, rules, agents, and more)
    *   Marketplace name
    *   Version
*   **Install or uninstall**: Press Ctrl + S on an uninstalled plugin to install it, or press Ctrl + S on an installed plugin to uninstall it.

The following example shows the **Discover** tab with the details of a selected plugin expanded:

![The Discover tab of the CLI plugin manager listing Marketplace plugins with their descriptions, the Install from local directory option at the top, and the details of the selected flutter plugin expanded](/assets/image/docs/plugins/plugin-discover-tab.png)

#### After installation

Once a plugin is installed, the interface updates as follows:

*   **Discover tab**: A green dot (`●`) appears beside the plugin name indicating its installed status.
*   **Installed tab**: The plugin name appears in the **Installed** tab list.

### Installed tab

Use the **Installed** tab to inspect and manage the plugins you have installed:

*   **Search installed plugins**: Start typing to filter your installed plugins.
*   **Enable or disable**: Press Space on an installed plugin to toggle it between enabled and disabled. If the plugin declares required MCP credentials (`variables`), pressing Space opens an interactive prompt to fill in those values before enabling the plugin.
*   **View plugin details**: Press Enter on an installed plugin to expand its details view. The details view displays the following information:
    *   Description
    *   Skills (if applicable)
    *   MCP servers (if applicable)
    *   Rules (if applicable)
    *   Agents (if applicable)
    *   Marketplace name
    *   Local installation path
    *   Version
*   **Uninstall**: Press Ctrl + S on an installed plugin to uninstall it.

#### Keyboard shortcuts

The following keyboard shortcuts are available in the plugin manager:

| Key | Tab | Action |
| --- | --- | --- |
| Tab | Both | Switch between the **Installed** tab and **Discover** tab. |
| Any key | Both | Search and filter plugins in the active tab. |
| Enter | Both | Expand plugin details (or select **Install from local directory** in **Discover**). |
| Ctrl + S | Both | Install an uninstalled plugin, or uninstall an installed plugin. |
| Space | **Installed** | Toggle enable or disable on an installed plugin. |

* * *

### Inline `/plugin` commands

In addition to the interactive panel, `/plugin` supports inline commands to `install`, `uninstall`, `enable`, `disable`, and `list` plugins directly from the prompt without opening the plugin manager UI:

*   **Install from a Marketplace catalog or local directory**: Specify `<plugin-name>@<marketplace-name>` using `antigravity-plugins-official` for Google plugins or `antigravity-plugins-partners` for partner plugins, or pass a local path:
    
    ```text
    /plugin install firebase@antigravity-plugins-official
    /plugin install stripe@antigravity-plugins-partners
    /plugin install <local-path>
    ```
    
    For example, running `/plugin install firebase@antigravity-plugins-official` outputs:
    
    ```text
    Successfully installed plugin "firebase" from "antigravity-plugins-official".
    ```
    
*   **Manage and list plugins inline**: Run the following commands:
    
    ```text
    /plugin uninstall <plugin-name>
    /plugin enable <plugin-name>
    /plugin disable <plugin-name>
    /plugin list
    ```
    

* * *

### Install from your shell (`agy plugin`)

Outside an interactive TUI session, you can install and manage plugins directly from your shell using `agy plugin`:

*   **Install from the Marketplace**: Once signed in to `agy`, install Google plugins from `antigravity-plugins-official` (or pass a bare `<plugin-name>`, which defaults to `antigravity-plugins-official`) and partner plugins from `antigravity-plugins-partners`:
    
    ```bash
    # Google plugins (bare name defaults to antigravity-plugins-official)
    agy plugin install firebase
    agy plugin install firebase@antigravity-plugins-official
    
    # Partner plugins
    agy plugin install stripe@antigravity-plugins-partners
    ```
    
    Running `agy plugin install firebase` outputs:
    
    ```text
    Installed plugin "firebase" from antigravity-plugins-official
    ```
    
*   **Install from a GitHub link**: Clone and stage a plugin directly from a GitHub repository URL:
    
    ```bash
    agy plugin install https://github.com/<owner>/<repo>
    ```
    
*   **Install from a local directory**: Stage a local plugin folder into your profile:
    
    ```bash
    agy plugin install </path/to/local/plugin>
    ```
    
*   **List installed plugins**: Run `agy plugin list` for a human-readable summary of installed plugins and their component counts, or pass `--json` to output a JSON array with installation paths and component names:
    
    ```bash
    agy plugin list
    agy plugin list --json
    ```
    
*   **Enable, disable, or uninstall plugins**:
    
    ```bash
    agy plugin enable <plugin-name>
    agy plugin disable <plugin-name>
    agy plugin uninstall <plugin-name>
    ```

* * *

## Browse Marketplace plugins

Filter curated Google (`antigravity-plugins-official`) and partner (`antigravity-plugins-partners`) plugins by publisher, shelf, or keyword. Click **Open in Antigravity** on any card to open its detail page in the Antigravity App (if the app isn’t installed yet, the button offers a direct download link), or click **Copy CLI** to copy its `agy plugin install` command.

![](https://www.gstatic.com/images/branding/productlogos/chrome/v7/192px.svg)

### Chrome DevTools

Google

Build with Google

Reliable automation, in-depth debugging, and performance analysis in Chrome using Chrome DevTools and Puppeteer

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/chrome-devtools-plugin "Open Chrome DevTools in the Antigravity App")

[Guide](/docs/build-with-google/#chrome-devtools "View in Build with Google")

![](https://www.gstatic.com/images/branding/productlogos/flutter/v6/192px.svg)

### Dart and Flutter

Google

Build with Google

Official plugin for Dart and Flutter that installs Flutter/Dart Skills, Rules, Custom Agents, and Dart MCP server for building natively compiled, visually stunning applications for mobile, web, des…

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/flutter "Open Dart and Flutter in the Antigravity App")

[Guide](/docs/build-with-google/#dart-and-flutter "View in Build with Google")

![](https://www.gstatic.com/images/branding/productlogos/firebase/v9/192px.svg)

### Firebase

Google

Build with Google

Prototype, build & run modern apps that users love with Firebase's backend, AI, and operational infrastructure.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/firebase "Open Firebase in the Antigravity App")

[Guide](/docs/build-with-google/#firebase-bundle "View in Build with Google")

![](https://www.gstatic.com/images/branding/productlogos/gemini_2026/v1/web-96dp/logo_gemini_2026_color_2x_web_96dp.png)

### Gemini API

Google

Build with Google

Build applications and shell workflows with the Gemini Interactions API, Decisions API, Live API, Embeddings and File Search RAG, Genie 4 interactive worlds, and Gemini API CLI, including text, ima…

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gemini-api "Open Gemini API in the Antigravity App")

[Guide](/docs/build-with-google/#gemini-api "View in Build with Google")

![](https://www.gstatic.com/images/branding/productlogos/docs_2026/v2/web/192px.svg)

### Google Docs

Google

Google Workspace

Read, draft, and edit docs.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/gdocs "Open Google Docs in the Antigravity App")

![](/assets/image/blog/marketplace-logos/science.svg)

### Science Overview

Google

Science

Antigravity for science highlights, and an overview of the main science plugins.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/science-overview "Open Science Overview in the Antigravity App")

[Guide](/docs/build-with-google/#science "View in Build with Google")

![](https://www.gstatic.com/antigravity/plugins-partners/datadog/assets/logo.png?v=7bf6bcac5c85)

### Datadog

Partner

Developer Tools

Use Datadog directly in Antigravity through a preconfigured Datadog MCP server. Query logs, metrics, traces, dashboards, and more through natural conversation.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/datadog "Open Datadog in the Antigravity App")

[Docs](https://github.com/datadog-labs/antigravity-plugin "Docs / repository")

![](https://www.gstatic.com/antigravity/plugins-partners/figma/Figma_Icon_Full-color_.svg?v=de6902d8745a)

### Figma

Partner

Design, Creative & Media

Turn Figma designs into production code, map components with Code Connect, and create or edit Figma files in Antigravity.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/figma "Open Figma in the Antigravity App")

[Docs](https://github.com/figma/mcp-server-guide "Docs / repository")

![](https://www.gstatic.com/antigravity/plugins-partners/linear/assets/logo.svg?v=c39ac980c40c)

### Linear

Partner

Productivity & Project Management

The product development system for teams and agents. Manage issues, projects, and documents across your Linear workspace from Antigravity.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/linear "Open Linear in the Antigravity App")

[Docs](https://linear.app/docs/mcp "Docs / repository")

![](https://www.gstatic.com/antigravity/plugins-partners/notion/logo.svg?v=76d090749b28)

### Notion

Partner

Productivity & Project Management

Connect Antigravity to your Notion workspace with the Notion MCP server, plus skills for research, documentation, meeting prep, specs, trackers, and project updates.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/notion "Open Notion in the Antigravity App")

[Docs](https://developers.notion.com/docs/notion-mcp "Docs / repository")

![](https://www.gstatic.com/antigravity/plugins-partners/stripe/assets/logo.svg?v=e0002d0b4bd9)

### Stripe

Partner

Business

Accept payments and grow your business.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/stripe "Open Stripe in the Antigravity App")

[Docs](https://docs.stripe.com/mcp "Docs / repository")

![](/assets/image/blog/marketplace-logos/vercel.svg)

### Vercel

Partner

Cloud Hosting & Deployment

Build and deploy web apps and AI agents on Vercel with skills for Next.js, AI SDK, and cloud services, plus the official Vercel MCP server.

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/vercel-plugin "Open Vercel in the Antigravity App")

[Docs](https://github.com/vercel/vercel-plugin#readme "Docs / repository")

* * *

## Using installed plugins

Once a plugin is installed and enabled, its bundled capabilities are available in your workspace automatically:

| Component | How to use it in your workflow |
| --- | --- |
| **Starter prompts** | In the Antigravity App (**Plugins > Installed**), open a plugin’s detail view and click any **suggested prompt chip** to start a guided task immediately. |
| **[Skills](/docs/skills)** | Ask for a task in natural language—Antigravity loads relevant plugin skills on demand using progressive disclosure—or invoke a skill explicitly in chat with `/<skill-name>`. |
| **[MCP servers](/docs/mcp)** | Ask the agent to query or act on the connected service (such as Jira, Figma, Datadog, Stripe, or Firebase). Bundled MCP tools (namespaced as `<plugin-name>_<server-name>`) are available automatically while the plugin is enabled. |
| **[Custom agents & subagents](/docs/subagents)** | The main agent delegates specialized tasks (such as security reviews or accessibility audits) to bundled subagents automatically. You can also run a plugin’s custom agent directly as your primary session agent via the agent selector in the App, `/agents` in the CLI, or `agy --agent <agent-name>` from your terminal (run `agy agents` to list all available agents). |
| **[Rules](/docs/rules) & [Hooks](/docs/hooks)** | Run automatically in the background while the plugin is enabled—enforcing coding conventions, SDK standards, and pre- or post-tool policy checks without manual invocation. |

* * *

## Next steps

Explore related documentation and guides:

*   **[Plugins](/docs/plugins)**: Learn how to configure, use, and manage installed plugins across the Antigravity App, Antigravity CLI, and Antigravity IDE.
*   **[Build plugins](/docs/build-plugins)**: Author `plugin.json` manifests, bundle skills, MCP servers, custom agents, rules, and hooks, and validate your plugin locally with `agy plugin validate`.
*   **[Get your plugin in the marketplace](https://forms.gle/2EX5RFYPoJe1UgxR9)**: Fill out this interest form to submit your validated plugin to the Antigravity Marketplace.
*   **[Build with Google](/docs/build-with-google)**: Explore curated Google plugins for Firebase, Android, Flutter, Chrome DevTools, BigQuery, and more.
*   **[CLI reference](/docs/cli/reference)**: View all slash commands and keyboard shortcuts in the Antigravity CLI.