# Model Context Protocol (MCP)

Available on: Antigravity App, Antigravity CLI, IDE extensions (VS Code, Visual Studio, Eclipse, JetBrains, Android Studio, Zed, Xcode), Antigravity IDE

## What is MCP?

The [Model Context Protocol (MCP)](https://modelcontextprotocol.io) is an open standard that connects Antigravity directly to local tools, databases, and remote APIs so the agent can query live context and run actions beyond your workspace. Use MCP to inspect database schemas (such as Supabase, Cloud SQL, or AlloyDB), pull deployment logs (such as Netlify or Heroku), create issues or search docs (such as Linear, Notion, and GitHub), or render interactive UIs with [MCP Apps](/docs/mcp-apps) in the Antigravity App (non-UI surfaces like Antigravity CLI receive plain-text tool output).

## Connect your first MCP server

Choose your Antigravity surface to install a pre-configured server or connect a custom one:

### Antigravity App

#### Install from the catalog

1.  Open **Plugins** > **Installed**, scroll to **MCP Servers**, and click **Add MCP Server** (**+**).
2.  Search for a server and click **Add**.

#### Add a custom remote server

1.  Under **MCP Servers**, click **Add MCP Server** (**+**) and then click **\+ Custom** next to the search field.
2.  Enter the server’s `https://` endpoint in **Server URL** and click **Continue**.
3.  Confirm the **Name** (saved as the server ID in `~/.gemini/config/mcp_config.json`) and configure optional OAuth or headers.
4.  Click **Add**. If the server requires OAuth, click **Authenticate** next to it and follow [Authenticate a server](#authenticate-a-server).

Optional settings in the **Add custom MCP server** dialog:

*   **OAuth client:** Leave on **Automatic** for most servers (supports Dynamic Client Registration, Client ID Metadata Documents, and servers without OAuth). Choose **Your own OAuth client** only to enter a custom **Client ID** and optional **Client secret** with `https://antigravity.google/oauth-callback` registered as the redirect URI.
*   **Other options:** Click **\+ Add extra header** to attach custom HTTP headers such as an API key or bearer token.

![The Add custom MCP server dialog in the Antigravity App showing Server URL, Name, OAuth client set to Automatic, and Add extra header](/assets/image/docs/tools/mcp-add-custom-server.png)

To add local `stdio` servers or edit JSON directly, click **Copy Config File Path** in the **MCP Servers** header to open `~/.gemini/config/mcp_config.json` (see [MCP configuration structure](/docs/mcp#mcp-configuration-structure)). Click **More actions** (**⋮**) next to any server to **Restart**, **Disable**, or **Delete** it. Repository-level `mcp_config.json` files stay blocked in Restricted Mode until you trust the workspace ([Workspace trust](/docs/workspace-trust)).

Note

*   **Knowledge Work layout:** The **Installed** tab shows **Plugins** only and hides **MCP Servers** (configured tools still run in the background). Switch **Settings** > **General** > **Interface Layout** to **Software Engineering** to view, add, or authenticate custom MCP servers, or use `/mcp` in Antigravity CLI.
*   **Marketplace plugins:** Official Marketplace plugins (such as Google Drive or Gmail) manage sign-in under **Plugins** > **Installed**, not under **MCP Servers** or `mcp_config.json`.

### Antigravity CLI

Connect local `stdio` processes or remote Streamable HTTP servers from your terminal with `agy mcp`, manage connections interactively with `/mcp`, or edit `mcp_config.json` directly.

#### Manage MCP servers from the terminal (`agy mcp`)

Register a local `stdio` server or remote Streamable HTTP server in `~/.gemini/config/mcp_config.json`:

```bash
# Add a local stdio server (use -- before server arguments that start with -)
agy mcp add -e GITHUB_PERSONAL_ACCESS_TOKEN=ghp_xxx github -- npx -y @modelcontextprotocol/server-github

# Add a remote Streamable HTTP server with a custom header
agy mcp add --type http -H "Authorization: Bearer YOUR_API_TOKEN" my-remote-server https://api.example.com/mcp/
```

| Subcommand | Description |
| --- | --- |
| **`agy mcp add [flags] <name> <commandOrUrl> [args...]`** | Add or update an MCP server in `~/.gemini/config/mcp_config.json`. |
| **`agy mcp remove <name>`** | Remove a configured MCP server. |
| **`agy mcp list`** | List all configured MCP servers with transport type, status, and command or URL. |
| **`agy mcp enable <name>`** | Enable a disabled MCP server. |
| **`agy mcp disable <name>`** | Disable an MCP server (including plugin-provided servers) without deleting its entry. |

Flags accepted by `agy mcp add` before `<name>`:

| Flag | Description |
| --- | --- |
| **`-t`, `--type <stdio|http>`** | Transport type (`stdio` by default). URLs starting with `http://` or `https://` are detected as `http` automatically. |
| **`-e`, `--env <KEY=value>`** | Set an environment variable for a local `stdio` server (repeatable). |
| **`-H`, `--header <Key: Value>`** | Attach an HTTP request header to a remote `http` server (repeatable; accepts `Key: Value` or `Key=Value`). |
| **`--`** | Stop flag parsing so commands or arguments starting with `-` pass directly to the `stdio` executable. |

#### Interactive MCP manager

Run `/mcp` inside the prompt panel and press Enter to open the **MCP Manager**. It reloads your configuration and groups servers under **Configured** (`~/.gemini/config/mcp_config.json`) and **Plugins** (`~/.gemini/config/plugins`), showing connection status (`✓` connected, `initializing...`, `✗` error, or `-` disabled), authentication badges (`[Authed]` or `[Auth Needed]`), and enabled tools.

| Key | Action |
| --- | --- |
| ↑ / ↓ | Select a configured or plugin MCP server. |
| Enter | Open the inline action menu for the selected server, or confirm the highlighted action. |
| ← / → | Cycle through server actions: **Restart**, **Disable** / **Enable**, **Authenticate** ([OAuth](/docs/mcp#oauth)), or **Sign Out**. |
| Esc | Close the inline action menu or exit the `/mcp` panel. |

Inline server actions inside `/mcp`:

*   **Restart:** Reconnect and reload the server, or enable and start a disabled server.
*   **Disable** / **Enable:** Toggle the server’s `disabled` state in `mcp_config.json` without deleting its entry.
*   **Authenticate:** Start the browser [OAuth](/docs/mcp#oauth) flow (or copy the authorization URL in remote terminals) and paste the authorization code directly in the CLI.
*   **Sign Out:** Clear the stored OAuth token for an authenticated server (confirm with y or cancel with n).

#### Global and workspace server configs

Antigravity CLI loads MCP server definitions from three locations:

*   **Global configuration:** `~/.gemini/config/mcp_config.json` applies to all projects.
*   **Workspace configuration:** `<workspace>/.agents/mcp_config.json` applies only to that workspace.
*   **Plugins:** Enabled [plugins](/docs/plugins) can bundle `<plugin-root>/mcp_config.json` (see [Build plugins](/docs/build-plugins#mcp-servers)).

Edit either config file using the [MCP configuration structure](/docs/mcp#mcp-configuration-structure). The following example connects a remote server and raises its [timeout](/docs/mcp#mcp-server-timeouts) to 600 seconds (10 minutes):

```json
{
  "mcpServers": {
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      },
      "timeoutSeconds": 600
    }
  }
}
```

Remote servers

Remote MCP servers must use the Streamable HTTP transport. Set the endpoint in `serverUrl` (`url` also works). The legacy HTTP+SSE transport and the `httpUrl` and `sseUrl` fields aren’t supported.

### Antigravity IDE

Install supported servers from the built-in MCP Store, or add custom entries in `mcp_config.json`. If you use VS Code, JetBrains IDEs, Visual Studio, Zed, or Xcode instead of standalone Antigravity IDE, see [Antigravity IDE extensions](/docs/ide/extensions).

#### Install from the MCP store

1.  Click **…** at the top of the editor’s agent side panel and select **MCP Servers**.
2.  Hover over a supported server (or open its details) and click **Install**.
3.  Follow any on-screen prompts to finish setup.

Once installed, the server’s tools and resources are available to the editor automatically.

#### Connect a custom server

1.  Click **…** at the top of the editor’s agent side panel and select **MCP Servers**.
2.  Click **Manage MCP Servers**, then click **View raw config**.
3.  Add your server entry following the [MCP configuration structure](/docs/mcp#mcp-configuration-structure) and save.

Antigravity IDE reads global servers from `~/.gemini/config/mcp_config.json` and workspace servers from `.agents/mcp_config.json`.

## Supported MCP servers

Install popular MCP servers across databases, developer tools, CI/CD, design, security, cloud, and productivity services through [Antigravity Marketplace plugins](/docs/marketplace/#browse-marketplace-plugins). Each [plugin](/docs/plugins) bundles a pre-configured MCP server alongside companion skills and setup prompts, and syncs automatically between the Antigravity App and Antigravity CLI:

[Open Marketplace in Antigravity](antigravity://customizations/marketplaces "Open Customizations > Marketplace in the Antigravity App")[Browse all Marketplace plugins](/docs/marketplace/#browse-marketplace-plugins)

### Example: connect Firebase

The official [Firebase](https://firebase.google.com/docs/cli/mcp-server) plugin bundles the Firebase MCP server and companion skills so Antigravity can inspect Firebase projects, Firestore data, security rules, Authentication users, and Crashlytics issues alongside your local code.

Install the **Firebase** plugin from the Marketplace in the Antigravity App or copy its CLI command below:

[Open in Antigravity](antigravity://customizations/marketplaces/antigravity-plugins-official/plugins/firebase "Open Firebase in the Antigravity App")

After connecting, ask the agent to audit live configuration against your repository:

```prompt
Inspect the active Firebase project's Firestore security rules and flag any collection that allows unauthenticated writes.
```

## MCP configuration structure

Across Antigravity App, Antigravity IDE, Antigravity CLI, and [plugins](/docs/plugins) (`<plugin-root>/mcp_config.json`), `mcp_config.json` uses a root `mcpServers` map keyed by unique server identifiers:

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      }
    },
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

### MCP configuration properties

Each entry under `mcpServers` must specify one transport property—`command` for a local `stdio` server or `serverUrl` for a remote Streamable HTTP server—and accepts these optional properties:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| **`command`** | `string` | _Required for `stdio`_ | Executable path or command name that launches a local `stdio` MCP server process. |
| **`serverUrl`** | `string` | _Required for remote_ | Endpoint URL of a remote Streamable HTTP MCP server (`url` also works). |
| **`args`** | `string[]` | `[]` | Command-line arguments passed to `command` (`stdio` transport only). |
| **`env`** | `object` | `{}` | Key-value map of environment variables injected into the local `stdio` server process. |
| **`cwd`** | `string` | — | Working directory for spawning a local `stdio` server process. |
| **`headers`** | `object` | `{}` | Custom HTTP request headers sent with remote `serverUrl` requests (such as `Authorization` or API keys). |
| **`authProviderType`** | `string` | — | Built-in authentication provider. Set to `"google_credentials"` to attach Google Application Default Credentials (ADC). |
| **`oauth`** | `object` | — | Manual OAuth 2.0 client credentials (`clientId` and optional `clientSecret`) for remote servers without Client ID Metadata Documents (CIMD) or Dynamic Client Registration (DCR). |
| **`disabled`** | `boolean` | `false` | When `true`, suspends the server connection without removing its configuration from `mcp_config.json`. |
| **`enabledTools`** | `string[]` | — | Allowlist of tool names exposed from this server. When set, all other tools on the server stay hidden. |
| **`disabledTools`** | `string[]` | `[]` | Denylist of tool names withheld from the agent. |
| **`tools`** | `object` | — | Per-tool settings keyed by tool name (`tools.<toolName>`). `eager` (boolean) registers the tool upfront instead of lazily ([Tool loading](/docs/mcp#tool-loading-lazy-vs-eager)). `background` (`"off"` or `"always"`) runs calls in the foreground (`"off"`) or as background tasks (`"always"`). |
| **`timeoutSeconds`** | `integer` | `180` per tool call, `300` to connect | Timeout, in seconds, for connecting and listing tools, and for each tool call. A negative value such as `-1` turns both off ([MCP server timeouts](/docs/mcp#mcp-server-timeouts)). |

### MCP server timeouts

By default, Antigravity waits up to 5 minutes (`300` seconds) to connect and list tools, and up to 3 minutes (`180` seconds) per tool call. Longer tool calls fail with an error naming the server and limit:

```text
MCP tool call to server "sqlite-explorer" timed out after 3m0s
```

To adjust timeouts for a server, set `timeoutSeconds` in its entry:

*   **Positive integer:** Replaces both the connection and per-tool-call limits (for example, `600` allows up to 10 minutes).
*   **Negative integer (such as `-1`):** Disables both limits.
*   **`0` or unset:** Keeps the defaults.

Because `timeoutSeconds` applies to startup as well as tool calls, avoid setting a value too small for slow-starting servers:

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "timeoutSeconds": 600
    }
  }
}
```

Antigravity SDK

In Python applications built with the [Antigravity SDK](/docs/sdk/overview), pass `mcp_servers=[...]` on `LocalAgentConfig` (or other `AgentConfig` subclasses) using `McpStdioServer` for local `stdio` servers or `McpStreamableHttpServer` for remote Streamable HTTP servers. The SDK runs MCP tools in the same pipeline as built-in tools and Python functions and doesn’t auto-load `~/.gemini/config/mcp_config.json` or `.agents/mcp_config.json`. See the [Antigravity SDK MCP guide](/docs/sdk/mcp) for options, tool filtering, and policy rules.

## MCP authentication

Remote MCP servers authenticate with OAuth 2.0, Google Application Default Credentials, or custom HTTP headers.

### OAuth

Antigravity handles OAuth 2.0 with PKCE automatically for remote servers that support Dynamic Client Registration (DCR) or Client ID Metadata Documents (CIMD)—no extra `oauth` block is required in `mcp_config.json`:

```json
{
  "mcpServers": {
    "oauth-server": {
      "serverUrl": "https://api.example.com/mcp/"
    }
  }
}
```

For server-side redirect URIs, Dynamic Client Registration, and [Client ID Metadata Documents (CIMD)](/docs/build-mcp-servers#client-id-metadata-document-cimd), see the [MCP server authoring guide](/docs/build-mcp-servers#oauth-for-remote-mcp-servers).

#### Authenticate a server

1.  In the Antigravity App, open **Plugins** > **Installed**. (If you use the **Knowledge Work** [interface layout](/docs/settings#interface-layout), switch **Settings** > **General** > **Interface Layout** to **Software Engineering** to show **MCP Servers**.)
    
2.  Under **MCP Servers**, click **Authenticate** next to the server.
    
    ![The MCP Servers section of the Plugins page with the bookmarks-docs server, a red status dot, an Authenticate button, and an Unauthorized error](/assets/image/docs/tools/mcp-oauth-authenticate.png)
    
3.  Complete sign-in in your browser and copy the authorization code.
    
    ![Copy authorization code](/assets/image/docs/tools/mcp-oauth-copy-code.png)
    
4.  Paste the code into **Enter authorization code** and click **Submit**.
    
    ![The bookmarks-docs server in the MCP Servers section with an Enter authorization code field and Submit and Cancel buttons](/assets/image/docs/tools/mcp-oauth-paste-code.png)
    

After authentication succeeds, the server reconnects automatically:

![The bookmarks-docs server in the MCP Servers section with a green status dot, a Sign out button, and 2 tools enabled](/assets/image/docs/tools/mcp-oauth-authenticated.png)

In **Antigravity CLI**, run `/mcp`, select the server marked `[Auth Needed]`, press Enter, and choose **Authenticate** to open the browser flow and paste the authorization code in your terminal.

Access tokens are stored in `~/.gemini/antigravity/mcp_oauth_tokens.json`. Antigravity refreshes expired tokens automatically and removes invalid tokens.

#### Manual client credentials

If a remote server requires your own OAuth client ID (configured in **Add custom MCP server** > **Your own OAuth client** or directly in `mcp_config.json`), add an `oauth` object:

```json
{
  "mcpServers": {
    "oauth-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "oauth": {
        "clientId": "your-client-id",
        "clientSecret": "your-client-secret"
      }
    }
  }
}
```

Register the matching redirect URI on your OAuth client (register both if the server also runs with [Remote Agents](/docs/remote-agents)):

```text
# Antigravity App, Antigravity CLI, and Antigravity IDE
https://antigravity.google/oauth-callback

# Antigravity Remote Agents (antigravity.google.com)
https://antigravity.google.com/oauth/callback
```

### Google credentials

To authenticate against a Google-hosted MCP endpoint with Application Default Credentials (ADC), set `authProviderType` to `"google_credentials"`:

```json
{
  "mcpServers": {
    "my-gcp-service": {
      "serverUrl": "https://example.googleapis.com/mcp/",
      "authProviderType": "google_credentials"
    }
  }
}
```

Configure local ADC and set your quota project before connecting:

```bash
gcloud auth application-default login
gcloud auth application-default set-quota-project {QUOTA_PROJECT}
```

To protect your credentials, Antigravity attaches Google ADC only when `serverUrl` points to a trusted Google domain (such as `*.googleapis.com` or `*.google.com`), `localhost`, or a local `unix://` socket.

### Custom headers

To send static API keys or bearer tokens to a remote server, add them to `headers`:

```json
{
  "mcpServers": {
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

## MCP permissions and access control

Antigravity’s [permissions system](/docs/permissions) controls MCP tool and resource execution. Unconfigured MCP tools run in **Ask** mode and prompt for approval before running. Match tools in your permission rules with these patterns:

| Pattern | Scope |
| --- | --- |
| **`mcp(server/tool)`** | Matches one specific tool on one server. |
| **`mcp(server/*)`** | Matches every tool on the specified server. |
| **`mcp(*)`** | Global wildcard matching any MCP tool across all connected servers. |

## Tool loading: lazy vs. eager

MCP servers can expose dozens of tools with large JSON schemas. Sending every schema on every model turn increases token usage and latency, so Antigravity supports **lazy** (default) and **eager** tool loading.

### Lazy loading (default)

All enabled MCP tools load lazily unless marked eager:

1.  **Schema caching on disk:** When a server connects, Antigravity writes each tool’s schema (`name`, `description`, and `parameters`) to `<app-data-dir>/mcp/<serverName>/<toolName>.json` (`~/.gemini/antigravity/mcp/<serverName>/` in Antigravity App and Antigravity IDE, or `~/.gemini/antigravity-cli/mcp/<serverName>/` in Antigravity CLI), plus an optional `instructions.md` if provided during initialization.
2.  **Compact system prompt:** Antigravity passes `<app-data-dir>/mcp/<serverName>` in the system prompt and lists tool names under `Eager` and `Lazy` instead of full schemas.
3.  **On-demand invocation:** When the agent needs a lazy tool, it reads `<toolName>.json` for parameters and calls the built-in `call_mcp_tool` tool with `ServerName`, `ToolName`, and `Arguments`.

### Eager loading

Setting `"eager": true` on an enabled tool registers its full description and parameter schema upfront as `mcp_<serverName>_<toolName>` (listed under `Eager` in the system prompt):

*   **Direct single-turn call:** The agent invokes `mcp_<serverName>_<toolName>` directly without reading a schema file or calling `call_mcp_tool`.
*   **Higher token cost:** Reserve eager loading for frequently used tools where skipping a schema read outweighs sending the full declaration on every turn.

Note

If Antigravity can’t write a server’s tool schema files to disk during initialization, it falls back to eager loading for all enabled tools on that server.

### Configure eager tools

Add a `tools` map to a server entry in `mcp_config.json` and set `"eager": true` for each tool you want pre-registered:

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      },
      "tools": {
        "read_query": {
          "eager": true
        },
        "list_tables": {
          "eager": true
        }
      }
    }
  }
}
```

Unlisted enabled tools remain lazy-loaded. Eager loading applies after `enabledTools` and `disabledTools` filtering—a tool with `"eager": true` that is in `disabledTools` or absent from a non-empty `enabledTools` list stays hidden.

## Next steps

*   [Build MCP servers](/docs/build-mcp-servers): Build local `stdio` or remote Streamable HTTP MCP servers with OAuth (DCR and CIMD).
*   [MCP Apps](/docs/mcp-apps): Attach interactive HTML views to MCP tools in the Antigravity App.
*   [Build with Google](/docs/build-with-google): Enable curated Google ecosystem bundles that combine skills and MCP servers.
*   [How AI agents work](/docs/learn/how-agents-work): See how MCP tool calls fit into the agent loop alongside built-in tools and swarms.