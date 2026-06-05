# Agent Marketplace - VS Code Copilot Plugins Hub

> This project implements a pattern for distributing reusable [GitHub Copilot Agent Plugins](https://code.visualstudio.com/docs/agent-customization/agent-plugins) - Skills, Agents, MCP Servers, and Hooks - across teams using a single Central Git repository.
>
> **The problem:** teams were copying `SKILL.md` and `.agent.md` files manually, with no shared versioning or discoverability.
>
> **The solution:** one Git repo acts as a **marketplace**. Teams add it to `settings.json` as a `chat.plugins.marketplaces` source - VS Code handles discovery, install, and automatic updates via the Extensions view. No manual file copying ever again.

[![VS Code](https://img.shields.io/badge/VS%20Code-1.123%2B-blue?logo=visual-studio-code)](https://code.visualstudio.com/)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-required-black?logo=github)](https://github.com/features/copilot)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

## Table of Contents

- [What Is an Agent Plugin?](#what-is-an-agent-plugin)
- [Why a Marketplace for Teams?](#why-a-marketplace-for-teams)
- [Prerequisites](#prerequisites)
- [Plugin Structure](#plugin-structure)
- [How It Works  Flow Diagram](#how-it-works--flow-diagram)
- [Sample: Skill  `generate-pytest-template`](#sample-skill--generate-pytest-template)
- [Sample: Agent  `pytest-generator`](#sample-agent--pytest-generator)
- [plugin.json  Plugin Manifest](#pluginjson--plugin-manifest)
- [marketplace.json  Registry](#marketplacejson--registry)
- [settings.json  Consuming the Marketplace](#settingsjson--consuming-the-marketplace)
- [Workspace Plugin Recommendations](#workspace-plugin-recommendations)
- [Suggested Repo Names](#suggested-repo-names)
- [LinkedIn / GitHub Showcase](#linkedin--github-showcase)

---

## What Is an Agent Plugin?

> **Official definition:** Agent plugins are prepackaged bundles of agent customizations that you can discover and install from plugin marketplaces in Visual Studio Code.
>  [VS Code Docs](https://code.visualstudio.com/docs/agent-customization/agent-plugins)

A single plugin can provide **any combination** of:

| Artifact | What it does |
|---|---|
| **Skill** (`SKILL.md`) | On-demand instructions that teach Copilot a repeatable workflow (e.g. scaffold tests, generate SQL) |
| **Agent** (`.agent.md`) | A named Copilot persona with a system prompt, tool restrictions, and skill references |
| **MCP Server** (`.mcp.json`) | External tool integrations surfaced as Copilot tools (databases, APIs, dashboards) |
| **Hook** (`hooks.json`) | Shell commands that fire at agent lifecycle events (e.g. auto-format after every file write) |
| **Slash Command** | `/commands` callable directly in Copilot Chat |

Plugins work **alongside** your locally defined customizations  they don't replace them. Once installed, a plugin's skills appear in *Configure Skills*, its agents appear in the Chat dropdown, and its MCP servers appear in the MCP server list.

**Example:** A `testing-plugin` might bundle:
- a `test-runner` skill with supporting shell scripts
- a `test-reviewer` agent with read-only tool restrictions
- an MCP server connecting to a test reporting dashboard

---

## Why a Marketplace for Teams?

In an organization, teams inevitably build the same Copilot customizations independently  duplicating effort, drifting out of sync, and having no shared upgrade path.

A **Git-hosted marketplace** solves this:

| Problem (without marketplace) | Solution (with marketplace) |
|---|---|
| Every team copies `SKILL.md` files manually | One repo, referenced by all teams via `settings.json` |
| Skills drift out of sync across projects | Single source of truth  `git pull` to update |
| No discoverability  devs don't know what exists | `marketplace.json` registry + Extensions view search (`@agentPlugins`) |
| MCP server configs duplicated in every workspace | Bundled once in the plugin, shared automatically |
| Onboarding requires manual Copilot configuration | New contributors install the plugin in one click |
| No versioning or changelog | Semantic versioning in `plugin.json`; VS Code auto-checks for updates every 24h |

Teams register your marketplace in `settings.json` under `chat.plugins.marketplaces`. VS Code handles discovery, installation, and updates  no manual file management ever again.

---

## Prerequisites

| Requirement | Version / Detail |
|---|---|
| **Visual Studio Code** | `1.123+` |
| **GitHub Copilot** extension | Latest |
| **GitHub Copilot Chat** extension | Latest |
| Agent plugins feature flag | `chat.plugins.enabled: true` (may be org-managed) |
| Git | Any recent version |

> **Note:** Agent plugins are currently in **Preview**. The `chat.plugins.enabled` setting may be managed at the organization level  contact your VS Code admin if you cannot enable it.

---

## Plugin Structure

```
my-plugin/
  plugin.json                    ? Required: plugin manifest and metadata
  skills/
    generate-pytest-template/
      SKILL.md                   ? Skill instructions (loaded on-demand by Copilot)
      run-tests.sh               ? Supporting script referenced by the skill
  agents/
    pytest-generator.agent.md   ? Custom agent persona
  hooks/
    hooks.json                   ? Lifecycle hook configuration
  scripts/
    post-edit-format.sh          ? Script triggered by a hook
  .mcp.json                      ? MCP server definitions
```

> The `plugin.json` manifest tells VS Code where each component lives. All paths are configurable  the structure above is the recommended convention.

---

## How It Works  Flow Diagram

```mermaid
flowchart LR
    A([Author\nPublishes Plugin]) --> B[(GitHub\nMarketplace Repo)]
    B --> C[Team adds repo to\nsettings.json]
    C --> D[VS Code installs plugin\nfrom Extensions view]
    D --> E[Skills / Agents / MCP\navailable in Copilot Chat]
    E --> F([Developer invokes\nskill or agent])
    F --> G([Artifact generated])
```

**Key insight:** Teams only touch `settings.json` once  VS Code handles fetching, caching, and updating the plugin automatically.

---

## Sample: Skill  `generate-pytest-template`

**File:** `skills/generate-pytest-template/SKILL.md`

````markdown
---
name: generate-pytest-template
description: >
  Reads a given Python module, analyzes its public API,
  and generates a production-ready pytest test file with fixtures,
  parametrized cases, and edge-case coverage.
version: 1.0.0
---

# generate-pytest-template

## Purpose
Generate a complete `test_<module>.py` file for a given Python source file
using pytest best practices.

## Steps

1. **Identify the target file**  Ask the user for the Python file path if not provided.
2. **Analyze the module**  Read the file and identify:
   - All public functions and classes
   - Input/return types
   - Raised exceptions
3. **Generate fixtures**  Create `@pytest.fixture` blocks for shared setup.
4. **Generate test cases**  For each function:
   - Happy path with representative inputs
   - Edge cases (empty input, None, boundary values)
   - Exception scenarios using `pytest.raises`
5. **Apply parametrize**  Use `@pytest.mark.parametrize` where multiple input variants exist.
6. **Save the file**  Write to `tests/test_<original_filename>.py` relative to the source file.

## Output Format
```python
import pytest
from <module> import <function>

@pytest.fixture
def sample_data():
    return { ... }

@pytest.mark.parametrize("input,expected", [
    (..., ...),
])
def test_<function>_happy_path(input, expected):
    assert <function>(input) == expected

def test_<function>_raises_on_invalid():
    with pytest.raises(ValueError):
        <function>(None)
```

## Constraints
- Do NOT import test utilities not already in the project.
- Always include a module-level docstring in the generated test file.
- Target `pytest >= 7.0`.
````

> **How it loads:** Copilot reads `SKILL.md` on-demand when the skill is invoked  not on every prompt  keeping context lean and fast.

---

## Sample: Agent  `pytest-generator`

**File:** `agents/pytest-generator.agent.md`

```markdown
---
name: pytest-generator
description: >
  Senior Python test engineer. Generates production-ready pytest suites
  for any Python module  with fixtures, parametrize, and edge cases.
version: 1.0.0
skills:
  - generate-pytest-template
tools:
  - read_file
  - create_file
  - file_search
  - run_in_terminal
---

You are a senior Python test engineer specializing in pytest.

When a user provides a Python file or describes a function:
1. Use the `generate-pytest-template` skill to analyze and scaffold the test file.
2. Run a quick syntax check using the terminal if available.
3. Report a summary: number of test cases, fixtures created, and output file path.

Always prioritize:
- Readable, maintainable test code
- Full coverage of the public API surface
- Parametrized tests over repetitive test functions

Never modify the source file being tested.
```

---

## `plugin.json`  Plugin Manifest

Every plugin requires a `plugin.json` at its root. This is what VS Code reads to discover and load all components.

```json
{
  "name": "agent-marketplace",
  "description": "Reusable Copilot skills, agents, and MCP integrations for Python development teams.",
  "version": "1.0.0",
  "author": {
    "name": "your-github-handle",
    "url": "https://github.com/your-handle"
  },
  "skills": "skills/",
  "agents": "agents/",
  "hooks": "hooks.json",
  "mcpServers": ".mcp.json"
}
```

**Critical rules (from the official docs):**
- `name` must be **kebab-case only**  lowercase letters, numbers, hyphens. No slashes, colons, or namespace prefixes. Invalid names cause the plugin to **silently fail to load**.
- Skill `name` fields in `SKILL.md` frontmatter must also be plain kebab-case  e.g. `test-runner`, NOT `myorg/test-runner`.
- **Bump `version`** in `plugin.json` before pushing updates so VS Code detects the change.

---

## `marketplace.json`  Registry

`marketplace.json` is the machine-readable index of all plugins in this marketplace. VS Code reads this when you search `@agentPlugins` in the Extensions view (`Ctrl+Shift+X`).

```json
{
  "version": "1.0.0",
  "lastUpdated": "2026-06-05",
  "plugins": [
    {
      "name": "generate-pytest-template",
      "version": "1.0.0",
      "description": "Generates a pytest test file for any Python module.",
      "repository": "https://github.com/your-handle/agent-marketplace",
      "path": "plugins/generate-pytest-template",
      "tags": ["python", "testing", "pytest"],
      "minVSCodeVersion": "1.123"
    },
    {
      "name": "snowflake-data-tools",
      "version": "1.2.0",
      "description": "Snowflake TABLE, VIEW, and stored procedure scaffolding.",
      "repository": "https://github.com/your-handle/agent-marketplace",
      "path": "plugins/snowflake-data-tools",
      "tags": ["snowflake", "sql", "data-engineering"],
      "minVSCodeVersion": "1.123"
    }
  ]
}
```

---

## `settings.json`  Consuming the Marketplace

### Option 1  Register as a marketplace (recommended for teams)

Add your GitHub repo as a marketplace source. VS Code fetches `marketplace.json` and shows all plugins in the Extensions view under `@agentPlugins`.

```json
// .vscode/settings.json  or  user settings.json
{
  "chat.plugins.enabled": true,
  "chat.plugins.marketplaces": [
    "your-handle/agent-marketplace"
  ]
}
```

Then browse and install: `Ctrl+Shift+X` ? search `@agentPlugins` ? click **Install**.

### Option 2  Install directly from a Git URL

No marketplace config needed. Run from the Command Palette:

```
Ctrl+Shift+P ? Chat: Install Plugin From Source
? Enter: https://github.com/your-handle/agent-marketplace
```

### Option 3  Use a local clone

```json
// settings.json
{
  "chat.pluginLocations": {
    "C:/path/to/agent-marketplace": true
  }
}
```

---

## Workspace Plugin Recommendations

Projects can **recommend plugins to all contributors** without forcing installation. VS Code notifies new contributors on their first chat message, and they can view recommendations via `@agentPlugins @recommended` in the Extensions view.

**File:** `.github/copilot/settings.json` (committed to the consumer's repo)

```json
{
  "extraKnownMarketplaces": {
    "agent-marketplace": {
      "source": {
        "source": "github",
        "repo": "your-handle/agent-marketplace"
      }
    }
  },
  "enabledPlugins": {
    "generate-pytest-template@agent-marketplace": true
  }
}
```

This is the recommended pattern for team repos  the marketplace is registered at the project level so every new contributor gets the right plugins without manual setup.


## Related Resources

- [Agent plugins in VS Code  Official Docs](https://code.visualstudio.com/docs/agent-customization/agent-plugins)
- [Agent Skills](https://code.visualstudio.com/docs/agent-customization/agent-skills)
- [Custom Agents](https://code.visualstudio.com/docs/agent-customization/custom-agents)
- [MCP Servers](https://code.visualstudio.com/docs/agent-customization/mcp-servers)
- [Hooks for Lifecycle Automation](https://code.visualstudio.com/docs/agent-customization/hooks)
- [GitHub Copilot CLI Plugin Reference](https://docs.github.com/en/copilot/reference/copilot-cli-reference/cli-plugin-reference)

---

## License

MIT  see [LICENSE](LICENSE)




