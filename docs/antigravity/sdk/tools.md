# Custom tools and agent skills

The SDK lets you extend your agent’s capabilities using [custom Python functions](#custom-python-functions), built-in web tools, built-in system tools, and agent skills.

For Model Context Protocol (MCP) server configuration, check out the [MCP documentation](/docs/sdk/mcp).

## Built-in tools reference

The SDK provides identifiers for built-in system tools through the [`BuiltinTools` enum](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/google/antigravity/types.py) (`google.antigravity.types.BuiltinTools`).

| Identifier | Enum constant | Description |
| --- | --- | --- |
| `list_directory` | `BuiltinTools.LIST_DIR` | List directory contents (legacy; off by default). |
| `search_directory` | `BuiltinTools.SEARCH_DIR` | Search within files (legacy; off by default). |
| `find_file` | `BuiltinTools.FIND_FILE` | Find files by pattern (legacy; off by default). |
| `view_file` | `BuiltinTools.VIEW_FILE` | Read file contents. |
| `create_file` | `BuiltinTools.CREATE_FILE` | Create a new file. |
| `edit_file` | `BuiltinTools.EDIT_FILE` | Edit an existing file. |
| `run_command` | `BuiltinTools.RUN_COMMAND` | Execute a shell command. |
| `ask_question` | `BuiltinTools.ASK_QUESTION` | Prompt user for input (opt-in; excluded from `BuiltinTools.default()`). |
| `invoke_subagent` | `BuiltinTools.INVOKE_SUBAGENT` | Invoke a child subagent (`BuiltinTools.START_SUBAGENT` is retained as a deprecated alias). |
| `run_workflow` | `BuiltinTools.RUN_WORKFLOW` | Execute a multi-agent workflow script. |
| `schedule` | `BuiltinTools.SCHEDULE` | Schedule a timer or recurring cron job. |
| `generate_image` | `BuiltinTools.GENERATE_IMAGE` | Generate or edit images. |
| `search_web` | `BuiltinTools.SEARCH_WEB` | Perform Google Search. |
| `read_url_content` | `BuiltinTools.READ_URL_CONTENT` | Fetch URL content. |
| `finish` | `BuiltinTools.FINISH` | Return final output. |

### Tool group helpers and filtering

In some cases you may want to restrict the tools that your agent can access. You can control the agent’s active tools in `CapabilitiesConfig` with `enabled_tools` or `disabled_tools`, using the built-in tool group helpers:

*   `BuiltinTools.default()`: Default toolset for autonomous agents (excludes `ASK_QUESTION` and legacy directory listing/search tools).
*   `BuiltinTools.read_only()`: Read-only tools that do not modify files or run commands.
*   `BuiltinTools.nondestructive()`: Tools that can read and create or edit files without executing shell commands.
*   `BuiltinTools.minimal()`: Core software engineering tools (`run_command`, `view_file`, `create_file`, and `edit_file`).
*   `BuiltinTools.file_tools()`: File read, create, and edit tools (`view_file`, `create_file`, and `edit_file`).

For example, you can configure your agent to only have access to `read_only` built-in tools:

```python
from google.antigravity import LocalAgentConfig, CapabilitiesConfig
from google.antigravity.types import BuiltinTools

config = LocalAgentConfig(
    capabilities=CapabilitiesConfig(
        enabled_tools=BuiltinTools.read_only()
    )
)
```

### Opting in to interactive user questions (`ASK_QUESTION`)

By default, `BuiltinTools.ASK_QUESTION` is excluded from `BuiltinTools.default()` so that autonomous and headless SDK agents do not unexpectedly block on interactive user prompts.

If you are building an interactive human-in-the-loop agent and want the model to ask clarifying questions, explicitly include `BuiltinTools.ASK_QUESTION` in `enabled_tools`, set `agent_behavior=AgentBehavior.INTERACTIVE`, and attach an interaction handler such as `interactive.AskQuestionHook()` (for terminal prompts) or `@hooks.on_interaction`:

```python
from google.antigravity import (
    AgentBehavior,
    BuiltinTools,
    CapabilitiesConfig,
    LocalAgentConfig,
)
from google.antigravity.utils import interactive

config = LocalAgentConfig(
    hooks=[interactive.AskQuestionHook()],
    capabilities=CapabilitiesConfig(
        agent_behavior=AgentBehavior.INTERACTIVE,
        enabled_tools=BuiltinTools.default() + [BuiltinTools.ASK_QUESTION],
    ),
)
```

## Custom Python functions

In some cases you may want to create custom Python functions that your agent can leverage. You can register custom Python functions in `LocalAgentConfig` as tools for your agent.

For example, you can configure your agent to leverage a custom `get_weather` function:

```python
from google.antigravity import Agent, LocalAgentConfig

def get_weather(city: str) -> str:
    """Returns the current weather for a city."""
    return f"It's sunny in {city}."

config = LocalAgentConfig(tools=[get_weather])

async with Agent(config) as agent:
    response = await agent.chat("What's the weather in Tokyo?")
    print(await response.text())
```

## Built-in web tools

Web search (`SEARCH_WEB`) and URL fetching (`READ_URL_CONTENT`) tools are enabled by default.

For example, you can ask your agent to perform Google searches or read web pages:

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig()

async with Agent(config) as agent:
    response = await agent.chat("Search for latest updates on Gemini.")
    print(await response.text())
```

## Agent skills

In `LocalAgentConfig`, `skills_paths` accepts paths to individual skill directories containing a `SKILL.md` file, as well as parent directories containing multiple skill subdirectories.

For example, you can configure your agent to leverage a custom `code-review` skill:

```python
from google.antigravity import Agent, LocalAgentConfig

config = LocalAgentConfig(
    skills_paths=["/path/to/skills/code-review"],
)

async with Agent(config) as agent:
    response = await agent.chat("Run a code quality audit.")
    print(await response.text())
```

## Sample code

For full working code examples, check out the GitHub repository:

*   [`custom_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/custom_tools.py)
*   [`human_in_the_loop.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/human_in_the_loop.py)
*   [`web_tools.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/web_tools.py)
*   [`agent_skills.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/agent_skills.py)