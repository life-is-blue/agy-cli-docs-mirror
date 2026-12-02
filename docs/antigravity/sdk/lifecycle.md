# Lifecycle hooks, triggers, and session persistence

The SDK provides mechanisms for lifecycle hooks, automatic context compaction, background event scheduling, session state persistence, and preview features under the `beta` namespace.

## Lifecycle hooks and cost auditing

You can intercept agent turns, gate or inspect tool calls, handle tool errors, and audit token usage using lifecycle hook decorators from `google.antigravity.hooks`.

Available hook decorators include:

| Decorator | Lifecycle stage | Purpose |
| --- | --- | --- |
| `@hooks.on_session_start` | Session start | Run initialization or logging when a session opens. |
| `@hooks.on_session_end` | Session end | Clean up resources or flush telemetry when a session closes. |
| `@hooks.pre_turn` | Before turn | Inspect or block incoming user prompts (`HookResult`). |
| `@hooks.post_turn` | After turn | Observe completed model response text. |
| `@hooks.pre_tool_call_decide` | Before tool call | Approve, deny, or rewrite arguments (`modified_args`) before execution. |
| `@hooks.post_tool_call` | After tool call | Inspect `ToolResult` payloads after execution completes. |
| `@hooks.on_tool_error` | Tool failure | Log errors or return a custom recovery message string to the model. |
| `@hooks.on_interaction` | User prompt | Handle interactive `ask_question` requests programmatically. |
| `@hooks.on_compaction` | Context compaction | Observe `Step` metadata whenever conversation history is compacted. |
| `@hooks.stop` | Agent idle | Return `StopDecision.CONTINUE` with a `reason` to resume the loop, or `ALLOW_STOP`. |

### Bulk hook registration

Pass a sequence of decorated functions or `Hook` subclass instances to `LocalAgentConfig(hooks=[...])` (or directly to `HookRunner(hooks=[...])`) to register multiple lifecycle hooks at once without constructing per-event hook lists manually. The SDK inspects each hook’s type and routes it to every matching lifecycle pipeline, including classes that inherit from multiple hook interfaces.

For example, you can register turn, tool-decision, post-tool, and error hooks together in a single list:

```python
from google.antigravity import Agent, LocalAgentConfig, hooks, types

@hooks.pre_turn
async def log_turn(prompt: types.Content) -> types.HookResult:
    print(f"User prompt: {prompt}")
    return types.HookResult(allow=True)

@hooks.pre_tool_call_decide
async def audit_tool_call(call: types.ToolCall) -> types.HookResult:
    print(f"Approving tool call: {call.name}")
    return types.HookResult(allow=True)

@hooks.post_tool_call
async def record_tool_result(result: types.ToolResult) -> None:
    print(f"Completed tool call: {result.name}")

@hooks.on_tool_error
async def handle_error(err: Exception) -> str | None:
    print(f"Tool execution failed: {err}")
    return None

hook_suite = [log_turn, audit_tool_call, record_tool_result, handle_error]
config = LocalAgentConfig(hooks=hook_suite)

async with Agent(config) as agent:
    response = await agent.chat("Analyze repository status.")
    print(await response.text())

    # Token usage auditing
    if response.usage_metadata:
        print(f"Turn tokens: {response.usage_metadata.total_token_count}")
```

## Context compaction

As an agent runs multi-turn sessions, its conversation trajectory grows. You can configure automatic sliding-window context compaction on long-running sessions using `CompactionConfig(token_threshold=...)`.

When the active trajectory exceeds `token_threshold`, earlier turns are compacted into a summary while recent turns remain verbatim in context. When `compaction_config` is omitted or `token_threshold` is `None`, the runtime uses its default threshold.

```python
from google.antigravity import (
    Agent,
    CompactionConfig,
    LocalAgentConfig,
    hooks,
    types,
)

@hooks.on_compaction
async def log_compaction(step: types.Step) -> None:
    print(f"Compacted conversation history at step {step.step_index}")

config = LocalAgentConfig(
    compaction_config=CompactionConfig(token_threshold=50_000),
    hooks=[log_compaction],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Perform a multi-step audit across all packages in this repository."
    )
    print(await response.text())
```

## Triggers

Triggers allow you to run tasks automatically based on specific schedules or events.

For example, you can configure a trigger to monitor service status every 60 seconds:

```python
import asyncio
from google.antigravity import Agent, LocalAgentConfig
from google.antigravity.triggers import every

async def check_status(ctx):
    print("Checking background service status...")

config = LocalAgentConfig(triggers=[every(60, check_status)])

async def main():
    async with Agent(config) as agent:
        print("Agent running. Monitoring status every 60 seconds...")
        await asyncio.sleep(120)

if __name__ == "__main__":
    asyncio.run(main())
```

## Session persistence

Session persistence allows you to persist and restore stateful sessions across application restarts. Note that `conversation_id` must be at least 32 characters long and consist only of alphanumeric characters and hyphens (underscores are not allowed).

To configure storage directories and session identifiers for saving or loading a session:

```python
from google.antigravity import LocalAgentConfig

# conversation_id persists or restores an existing session
conversation_id = "session-12345678901234567890123456789012"

config = LocalAgentConfig(
    save_dir="./sessions",
    conversation_id=conversation_id,
    app_data_dir="/path/to/custom/storage",
)
```

## Experimental APIs and beta namespace

Preview and experimental SDK capabilities are isolated under the `google.antigravity.beta` module namespace and `.beta` class or instance accessors (`BetaNamespace`) so they do not clutter the stable API surface. Note that APIs under `beta` may change between minor releases prior to stabilization.

*   **Module-level preview symbols (`google.antigravity.beta`)**: Top-level classes, functions, and submodules decorated with `@beta` are exported under `google.antigravity.beta` (such as `beta.workflows`).
*   **Class and instance `.beta` accessors**: Methods and properties decorated with `@beta` on existing SDK classes (such as `Agent`) are accessed on the `.beta` attribute (for example, `agent.beta.run_workflow(...)`) rather than on the root object.
*   **Marking and inspecting beta symbols**: Use the `@beta` decorator from `google.antigravity.beta` to mark preview symbols or class members, and use `beta.is_beta(obj)` to check at runtime whether a symbol is marked as beta.

```python
from google.antigravity import Agent, LocalAgentConfig, beta
from google.antigravity.hooks import policy

@beta.workflows.define
async def summarize_repo():
    beta.workflows.phase("Inspect")
    summary = await beta.workflows.agent(
        "Summarize the top-level files in this repository.",
        schema={"type": "string"},
        role="Summarizer",
    )
    beta.workflows.log(summary)

config = LocalAgentConfig(policies=[policy.allow_all()])

async with Agent(config) as agent:
    # Call experimental Agent methods through the .beta namespace
    result = await agent.beta.run_workflow(summarize_repo)
    print(result.output)
```

## Sample code

For full working code examples, check out the GitHub repository:

*   [`triggers.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/triggers.py)
*   [`hooks.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/hooks.py)
*   [`compaction.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/compaction.py)
*   [`persistence.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/persistence.py)
*   [`workflows.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/workflows.py)