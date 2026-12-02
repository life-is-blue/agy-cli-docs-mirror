# Multi-agent subagent delegation

Orchestrate complex tasks across specialized subagents with isolated toolsets and execution contexts.

Subagents can help your main agent work on complex tasks. The main agent can decompose a task and delegate subtasks to subagents where each subagent has its own independent context window.

Depending on your use case, you can leverage [dynamic self-cloning subagents](#dynamic-self-cloning-subagents) or [static custom subagents](#static-custom-subagents).

## Dynamic self-cloning subagents

Your main agent can create subagents that inherit its permissions and toolsets.

For example, you can enable dynamic subagent creation during execution so that your main agent can spawn subagents on demand:

```python
from google.antigravity import Agent, LocalAgentConfig, types

config = LocalAgentConfig(
    capabilities=types.CapabilitiesConfig(enable_subagents=True)
)

async with Agent(config) as agent:
    response = await agent.chat("Decompose and audit this codebase.")
    print(await response.text())
```

## Static custom subagents

You can use the SDK to define subagents with dedicated tools, model overrides, skill configurations, or specific system instructions that differ from the main agent. Custom tools passed to a subagent’s `tools` list are automatically registered with the runtime and scoped to that subagent’s context unless also included in the parent agent’s `tools` list.

For example, you can configure a subagent that specializes in code reviews:

```python
from google.antigravity import Agent, LocalAgentConfig, types

def my_custom_reviewer_tool(file_path: str) -> str:
    """Audits docstrings in a python file."""
    # Add your custom tool logic here
    return f"Verified {file_path}"

reviewer = types.SubagentConfig(
    name="code_reviewer",
    description="Audits source code for style compliance.",
    system_instructions="Check function docstrings in Python files.",
    tools=[my_custom_reviewer_tool],
)

config = LocalAgentConfig(
    subagents=[reviewer],
)

async with Agent(config) as agent:
    response = await agent.chat(
        "Check function docstrings in Python files under src/."
    )
    print(await response.text())
```

### Configuring subagent skills (`skills_config`)

By default, subagents inherit all skills configured on the parent agent. You can control how each subagent discovers and accesses skills by setting `skills_config` on `SubagentConfig` to one of three modes (or wrapping one in `types.SubagentSkillsConfig`):

*   **`types.SubagentInheritSkillsConfig`**: Inherits parent skills, optionally filtered to an allowlist of `skill_names` and augmented with additional filesystem directories in `extra_skills_paths`.
*   **`types.SubagentOverrideSkillsConfig`**: Replaces parent skills entirely with subagent-specific `skills_paths` or in-memory `inline_skills` (`types.InlineSkill`). At least one of `skills_paths` or `inline_skills` must be non-empty.
*   **`types.SubagentNoneSkillsConfig`**: Disables all skills for the subagent, isolating its context from parent skills.

```python
from google.antigravity import Agent, InlineSkill, LocalAgentConfig, types

# 1. Filter inherited parent skills by name and add an extra directory
security_auditor = types.SubagentConfig(
    name="security_auditor",
    description="Audits code using security skills.",
    skills_config=types.SubagentInheritSkillsConfig(
        skill_names=["owasp-check"],
        extra_skills_paths=["/path/to/security-skills"],
    ),
)

# 2. Override parent skills with subagent-only paths or inline skills
style_reviewer = types.SubagentConfig(
    name="style_reviewer",
    description="Checks formatting rules with dedicated skills.",
    skills_config=types.SubagentOverrideSkillsConfig(
        skills_paths=["/path/to/style-skills"],
        inline_skills=[
            InlineSkill(
                name="docstring-style",
                description="Google Python docstring conventions.",
                content="# Docstrings\nRequire Args and Returns sections.",
            )
        ],
    ),
)

# 3. Disable all skills for a lightweight helper subagent
summarizer = types.SubagentConfig(
    name="summarizer",
    description="Summarizes findings without loading any skills.",
    skills_config=types.SubagentNoneSkillsConfig(),
)

config = LocalAgentConfig(
    skills_paths=["/path/to/parent-skills"],
    subagents=[security_auditor, style_reviewer, summarizer],
)
```

## Sample code

For full working code examples, check out the GitHub repository:

*   [`subagents.py`](https://github.com/google-antigravity/antigravity-sdk-python/blob/main/examples/getting_started/subagents.py)