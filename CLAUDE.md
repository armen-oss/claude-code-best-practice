# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a best practices repository for Claude Code configuration, demonstrating patterns for skills, subagents, hooks, commands, and orchestration. It serves as a reference implementation rather than an application codebase. The README CONCEPTS table is the canonical entry point — every concept links to a `best-practice/` doc and an `implementation/` example.

## Repository Layout

| Path | Purpose |
|------|---------|
| `.claude/` | Claude Code config: agents, commands, skills, hooks, rules, settings |
| `.codex/` | Parallel Codex harness config (do not edit during Claude work unless asked) |
| `.mcp.json` | Project-scoped MCP server config (Playwright, Context7, DeepWiki) |
| `agent-teams/` | Self-contained agent-team example with its own `.claude/` and `output/` |
| `best-practice/` | Authoritative reference docs for each Claude Code concept |
| `changelog/` | Drift logs per best-practice doc and per development workflow |
| `development-workflows/` | Cross-model and Raspberry Pi workflow examples |
| `implementation/` | Worked implementation examples paired with each best-practice doc |
| `orchestration-workflow/` | Weather example output + flow diagram |
| `presentation/` | `index.html` presentation (delegated — see `.claude/rules/presentation.md`) |
| `reports/` | Research reports on specific Claude Code topics |
| `tips/` | Curated tip collections (Boris Cherny, Thariq, others) |
| `tutorial/day0/` | First-day setup guides for mac / linux / windows |

## Key Components

### Weather System (Example Workflow)
A demonstration of two distinct skill patterns via the **Command → Agent → Skill** architecture:
- `/weather-orchestrator` command (`.claude/commands/weather-orchestrator.md`): Entry point — asks user for C/F, invokes agent, then invokes SVG skill
- `weather-agent` agent (`.claude/agents/weather-agent.md`): Fetches temperature using its preloaded `weather-fetcher` skill (agent skill pattern)
- `weather-fetcher` skill (`.claude/skills/weather-fetcher/SKILL.md`): Preloaded into agent — instructions for fetching temperature from Open-Meteo
- `weather-svg-creator` skill (`.claude/skills/weather-svg-creator/SKILL.md`): Skill — creates SVG weather card, writes `orchestration-workflow/weather.svg` and `orchestration-workflow/output.md`

Two skill patterns: agent skills (preloaded via `skills:` field) vs skills (invoked via `Skill` tool). See `orchestration-workflow/orchestration-workflow.md` for the complete flow diagram.

### Agent Teams Pattern (`agent-teams/`)
A self-contained example of parallel teammate orchestration. The `agent-teams-prompt.md` defines a shared brief; teammates (Command Architect, Agent Engineer, Skill Designer) coordinate through a shared task list and produce output to `agent-teams/output/`. Crucially, the team has its **own** `.claude/` directory at `agent-teams/.claude/` so it is runnable in isolation via `cd agent-teams && claude`. Do not mix files between the root `.claude/` and `agent-teams/.claude/`.

### Drift-Tracking Workflows
The repo uses a coordinator/researcher pattern to keep best-practice docs in sync with upstream Claude Code changes:
- Coordinator commands live in `.claude/commands/workflows/best-practice/` (e.g. `workflow-claude-skills.md`)
- Research agents live in `.claude/agents/workflows/best-practice/` (e.g. `workflow-claude-skills-agent.md`)
- Drift logs are recorded under `changelog/best-practice/<topic>/`
- The README DEVELOPMENT WORKFLOWS table is refreshed by `/development-workflows` (command at `.claude/commands/workflows/development-workflows.md`, agent at `.claude/agents/workflows/development-workflows-research-agent.md`)

### Skill Definition Structure
Skills in `.claude/skills/<name>/SKILL.md` use YAML frontmatter:
- `name`: Display name and `/slash-command` (defaults to directory name)
- `description`: When to invoke (recommended for auto-discovery)
- `argument-hint`: Autocomplete hint (e.g., `[issue-number]`)
- `disable-model-invocation`: Set `true` to prevent automatic invocation
- `user-invocable`: Set `false` to hide from `/` menu (background knowledge only)
- `allowed-tools`: Tools allowed without permission prompts when skill is active
- `model`: Model to use when skill is active
- `context`: Set to `fork` to run in isolated subagent context
- `agent`: Subagent type for `context: fork` (default: `general-purpose`)
- `hooks`: Lifecycle hooks scoped to this skill

### Presentation System
See `.claude/rules/presentation.md` — all presentation work is delegated to the `presentation-curator` agent.

### Hooks System
Cross-platform sound notification system in `.claude/hooks/`:
- `scripts/hooks.py`: Main handler for Claude Code hook events
- `config/hooks-config.json`: Shared team configuration
- `config/hooks-config.local.json`: Personal overrides (git-ignored)
- `sounds/`: Audio files organized by hook event (generated via ElevenLabs TTS)

Hook events configured in `.claude/settings.json`: PreToolUse, PostToolUse, UserPromptSubmit, Notification, Stop, SubagentStart, SubagentStop, PreCompact, SessionStart, SessionEnd, Setup, PermissionRequest, TeammateIdle, TaskCompleted, ConfigChange.

Special handling: git commits trigger `pretooluse-git-committing` sound.

A parallel Codex setup lives in `.codex/` (config at `.codex/config.toml`, hooks at `.codex/hooks/`). It is NOT used by Claude Code — leave it alone unless explicitly asked to modify it.

### MCP Servers
Project-scoped servers are declared in `.mcp.json` and auto-loaded because `enableAllProjectMcpServers: true` is set in `.claude/settings.json`:
- `playwright` — browser automation (`mcp__playwright__*`)
- `context7` — library docs lookup (`mcp__context7__*`)
- `deepwiki` — repo wiki retrieval (`mcp__deepwiki__*`)

See `best-practice/claude-mcp.md` for guidance on adding servers and scoping permissions.

## Critical Patterns

### Subagent Orchestration
Subagents **cannot** invoke other subagents via bash commands. Use the Agent tool (renamed from Task in v2.1.63; `Task(...)` still works as an alias):
```
Agent(subagent_type="agent-name", description="...", prompt="...", model="haiku")
```

Be explicit about tool usage in subagent definitions. Avoid vague terms like "launch" that could be misinterpreted as bash commands.

### Subagent Definition Structure
Subagents in `.claude/agents/*.md` use YAML frontmatter:
- `name`: Subagent identifier
- `description`: When to invoke (use "PROACTIVELY" for auto-invocation)
- `tools`: Comma-separated allowlist of tools (inherits all if omitted). Supports `Agent(agent_type)` syntax
- `disallowedTools`: Tools to deny, removed from inherited or specified list
- `model`: Model alias: `haiku`, `sonnet`, `opus`, or `inherit` (default: `inherit`)
- `permissionMode`: Permission mode (e.g., `"acceptEdits"`, `"plan"`, `"bypassPermissions"`)
- `maxTurns`: Maximum agentic turns before the subagent stops
- `skills`: List of skill names to preload into agent context
- `mcpServers`: MCP servers for this subagent (server names or inline configs)
- `hooks`: Lifecycle hooks scoped to this subagent (all hook events are supported; `PreToolUse`, `PostToolUse`, and `Stop` are the most common)
- `memory`: Persistent memory scope — `user`, `project`, or `local` (see `reports/claude-agent-memory.md`)
- `background`: Set to `true` to always run as a background task
- `effort`: Effort level override: `low`, `medium`, `high`, `max` (default: inherits from session)
- `isolation`: Set to `"worktree"` to run in a temporary git worktree
- `color`: CLI output color for visual distinction

### Configuration Hierarchy
1. **Managed** (`managed-settings.json` / MDM plist / Registry): Organization-enforced, cannot be overridden
2. Command line arguments: Single-session overrides
3. `.claude/settings.local.json`: Personal project settings (git-ignored)
4. `.claude/settings.json`: Team-shared settings
5. `~/.claude/settings.json`: Global personal defaults
6. `hooks-config.local.json` overrides `hooks-config.json`

### Disable Hooks
Set `"disableAllHooks": true` in `.claude/settings.local.json`, or disable individual hooks in `hooks-config.json`.

### Agent Memory
Subagents with `memory: project` (or `user` / `local`) persist notes across runs in `.claude/agent-memory/<agent-name>/MEMORY.md`. The `weather-agent` has an example at `.claude/agent-memory/weather-agent/MEMORY.md`. See `reports/claude-agent-memory.md` for scope semantics.

## Answering Best Practice Questions

When the user asks a Claude Code best practice question, **always search this repo first** (`best-practice/`, `reports/`, `tips/`, `implementation/`, and `README.md`) before relying on training knowledge or external sources. This repo is the authoritative source — only fall back to external docs or web search if the answer is not found here.

## Workflow Best Practices

From experience with this repository:

- Keep CLAUDE.md under 200 lines per file for reliable adherence
- Use commands for workflows instead of standalone agents
- Create feature-specific subagents with skills (progressive disclosure) rather than general-purpose agents
- Perform manual `/compact` at ~50% context usage
- Start with plan mode for complex tasks
- Use human-gated task list workflow for multi-step tasks
- Break subtasks small enough to complete in under 50% context

### Debugging Tips

- Use `/doctor` for diagnostics
- Run long-running terminal commands as background tasks for better log visibility
- Use browser automation MCPs (Claude in Chrome, Playwright, Chrome DevTools) for Claude to inspect console logs
- Provide screenshots when reporting visual issues

## Git Commit Rules

When committing changes, **create separate commits per file**. Do NOT bundle multiple file changes into a single commit. Each file gets its own commit with a descriptive message specific to that file's changes.

For example, if `README.md`, `best-practice/claude-subagents.md`, and a skill file all changed:
- Commit 1: `git add README.md` → commit with README-specific message
- Commit 2: `git add best-practice/claude-subagents.md` → commit with subagents-doc-specific message
- Commit 3: `git add .claude/skills/weather-fetcher/SKILL.md` → commit with skill-specific message

This makes the git history cleaner and easier to review, revert, or cherry-pick individual changes.

## Documentation

See `.claude/rules/markdown-docs.md` for documentation standards (relative links, back-nav, README table updates). Key docs:
- `best-practice/claude-subagents.md`: Subagent frontmatter, hooks, and repository agents
- `best-practice/claude-commands.md`: Slash command patterns and built-in command reference
- `best-practice/claude-skills.md`: Skill frontmatter and discovery patterns
- `best-practice/claude-settings.md`: `settings.json` keys and precedence
- `best-practice/claude-mcp.md`: MCP server configuration
- `best-practice/claude-memory.md`: Memory file conventions
- `best-practice/claude-power-ups.md`: Productivity recipes
- `best-practice/claude-cli-startup-flags.md`: CLI flag reference
- `orchestration-workflow/orchestration-workflow.md`: Weather system flow diagram
- `reports/`: Deep-dive research (agent memory, advanced tool use, rate limits, etc.)
- `tutorial/day0/`: First-day setup for mac / linux / windows
