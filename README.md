# Awesome Agent Skills

English | [Русский](https://github.com/the3rose/awesome-agent-skills-ru)

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

A curated collection of useful skills, plugins, MCP servers, tools, rules and workflows for AI coding agents.

The catalog lists 290 repositories. Each one was checked against its README and its GitHub metadata on December 26, 2026. [RESEARCH.md](RESEARCH.md) explains how projects were found and why others were left out.

## Table of Contents

- [How to Read an Entry](#how-to-read-an-entry)
- [Supported Agents](#supported-agents)
- [Claude Code](#claude-code)
  - [Skills](#claude-code-skills) · [Plugins](#claude-code-plugins) · [MCP Servers](#claude-code-mcp-servers) · [Hooks](#claude-code-hooks) · [Commands](#claude-code-commands) · [Workflows](#claude-code-workflows) · [Subagents](#claude-code-subagents) · [Tools](#claude-code-tools)
- [OpenAI Codex](#openai-codex)
  - [Skills](#codex-skills) · [Plugins](#codex-plugins) · [MCP Servers](#codex-mcp-servers) · [Agents](#codex-agents) · [Tools](#codex-tools) · [Workflows](#codex-workflows)
- [OpenCode](#opencode)
  - [Plugins](#opencode-plugins) · [Skills](#opencode-skills) · [MCP Servers](#opencode-mcp-servers) · [Agents](#opencode-agents) · [Tools](#opencode-tools)
- [Cursor](#cursor)
  - [Rules](#cursor-rules) · [Extensions](#cursor-extensions) · [MCP Servers](#cursor-mcp-servers) · [Workflows](#cursor-workflows)
- [Windsurf](#windsurf)
  - [Extensions](#windsurf-extensions) · [Rules](#windsurf-rules) · [MCP Servers](#windsurf-mcp-servers) · [Workflows](#windsurf-workflows)
- [Gemini CLI](#gemini-cli)
  - [Extensions](#gemini-cli-extensions) · [Skills](#gemini-cli-skills) · [MCP Servers](#gemini-cli-mcp-servers) · [Tools](#gemini-cli-tools)
- [Cline](#cline)
  - [MCP Servers](#cline-mcp-servers) · [Rules](#cline-rules) · [Extensions](#cline-extensions)
- [Roo Code](#roo-code)
  - [Modes](#roo-code-modes) · [MCP Servers](#roo-code-mcp-servers) · [Extensions](#roo-code-extensions)
- [Aider](#aider)
  - [Architectures](#aider-architectures) · [Conventions](#aider-conventions) · [Integrations](#aider-integrations)
- [Continue](#continue)
  - [Extensions](#continue-extensions) · [Rules](#continue-rules) · [MCP Servers](#continue-mcp-servers)
- [GitHub Copilot](#github-copilot)
  - [Extensions](#github-copilot-extensions) · [Instructions](#github-copilot-instructions) · [Agents](#github-copilot-agents) · [MCP Servers](#github-copilot-mcp-servers)
- [Zed AI](#zed-ai)
  - [Extensions](#zed-extensions) · [Rules](#zed-rules) · [MCP Servers](#zed-mcp-servers)
- [Universal Resources](#universal-resources)
  - [Universal Skills](#universal-skills) · [Universal MCP Servers](#universal-mcp-servers) · [Agent Frameworks](#agent-frameworks) · [AI Development Tools](#ai-development-tools) · [Prompt Collections](#prompt-collections) · [Multi-Agent Workflows](#multi-agent-workflows) · [Standards and Directories](#standards-and-directories)
- [Contributing](#contributing)
- [License](#license)

---

## How to Read an Entry

- `Stars` is a snapshot from December 26, 2026, not a live value.
- `Type` describes how the project is delivered. An MCP server is not labeled as a skill, and a list is labeled `Directory`.
- `Agents` lists agents named in the project's own documentation. The projects were not installed or tested for this catalog.
- `Official` means that the owner of the agent, protocol or integrated service publishes the project. Every entry without this tag is a community project.
- `Archived` means that the repository is read-only on GitHub.
- `Unmaintained` means that the project says it is deprecated or no longer maintained.
- `Inactive` means that the repository had no push in the 12 months before the snapshot.

> [!WARNING]
> Skills, hooks, plugins and MCP servers can run commands and read your files. Review the source and the requested permissions before you install one.

---

## Supported Agents

| Agent | Status in December 2026 | Documentation |
| --- | --- | --- |
| [Claude Code](#claude-code) | Active | [Docs](https://code.claude.com/docs/en/overview) |
| [OpenAI Codex](#openai-codex) | Active | [Docs](https://learn.chatgpt.com/docs) |
| [OpenCode](#opencode) | Active | [Docs](https://opencode.ai/docs/) |
| [Cursor](#cursor) | Renamed Grok Build | [Docs](https://docs.grok.com/build) |
| [Windsurf](#windsurf) | Renamed Devin Desktop | [Docs](https://docs.devin.ai/get-started/devin-intro) |
| [Gemini CLI](#gemini-cli) | Limited to Code Assist Standard and Enterprise | [Docs](https://geminicli.com/docs/) |
| [Cline](#cline) | Joining Replit; hosted accounts end in January 2027 | [Docs](https://docs.cline.bot/cline-overview) |
| [Roo Code](#roo-code) | Shut down | [Announcement](https://roocodeinc.github.io/Roo-Code/) |
| [Aider](#aider) | Little recent development | [Docs](https://aider.chat/docs/) |
| [Continue](#continue) | Read-only, final release published | [Docs](https://docs.continue.dev/) |
| [GitHub Copilot](#github-copilot) | Active | [Docs](https://docs.github.com/en/copilot) |
| [Zed AI](#zed-ai) | Active | [Docs](https://zed.dev/docs/ai/overview) |

---

## Claude Code

### Claude Code Skills

- **[Anthropic Skills](https://github.com/anthropics/skills)** — Anthropic's own skill implementations for Claude, including creative, technical and document skills. `Stars: 212.4k` · `Type: Skill` · `Agents: Claude Code` · `Official`
- **[n8n-skills](https://github.com/czlonkowski/n8n-skills)** — Set of 14 skills for building n8n workflows with the n8n-mcp server. `Stars: 6.9k` · `Type: Skill` · `Agents: Claude Code, Codex`
- **[skill-codex](https://github.com/skills-directory/skill-codex)** — Lets Claude Code call the Codex CLI for analysis, refactoring and edits. `Stars: 1.5k` · `Type: Skill` · `Agents: Claude Code`

### Claude Code Plugins

- **[claude-code-templates](https://github.com/davila7/claude-code-templates)** — Catalog and CLI for installing agents, commands, skills, hooks and settings. `Stars: 35.2k` · `Type: Directory` · `Agents: Claude Code`
- **[claude-hud](https://github.com/jarrodwatts/claude-hud)** — Shows context usage, rate limits, active tools, running agents and to-do progress below the prompt. `Stars: 29.4k` · `Type: Plugin` · `Agents: Claude Code`
- **[claude-plugins-official](https://github.com/anthropics/claude-plugins-official)** — Anthropic's own plugins and the claude-plugins-official marketplace. `Stars: 50.7k` · `Type: Plugin` · `Agents: Claude Code` · `Official`
- **[codex-plugin-cc](https://github.com/openai/codex-plugin-cc)** — Runs Codex code reviews and delegates tasks to Codex from inside Claude Code. `Stars: 36.2k` · `Type: Plugin` · `Agents: Claude Code, Codex` · `Official`
- **[knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins)** — Role-specific plugins built for Claude Cowork and compatible with Claude Code. `Stars: 38.7k` · `Type: Plugin` · `Agents: Claude Code` · `Official`

### Claude Code MCP Servers

- **[claude-code-mcp](https://github.com/steipete/claude-code-mcp)** — Exposes Claude Code as a one-shot MCP tool; it bypasses permissions by default, so review it before use. `Stars: 1.3k` · `Type: MCP Server` · `Agents: Claude Code, Cursor, Windsurf` · `Archived`

### Claude Code Hooks

- **[cchooks](https://github.com/GowayLee/cchooks)** — Python toolkit that handles JSON input and output for custom hooks. `Stars: 131` · `Type: Hook` · `Agents: Claude Code`
- **[claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery)** — Reference project that demonstrates how to control Claude Code with hooks. `Stars: 4k` · `Type: Hook` · `Agents: Claude Code`
- **[claude-code-hooks-multi-agent-observability](https://github.com/disler/claude-code-hooks-multi-agent-observability)** — Captures hook events and displays agent activity on a live dashboard. `Stars: 1.6k` · `Type: Hook` · `Agents: Claude Code`
- **[karanb192/claude-code-hooks](https://github.com/karanb192/claude-code-hooks)** — Marketplace of guardrail hooks that check shell commands and file edits before they run. `Stars: 609` · `Type: Hook` · `Agents: Claude Code, Codex`
- **[tdd-guard](https://github.com/nizos/tdd-guard)** — Enforces test-driven development by validating agent edits; the author recommends its successor, Probity, for new projects. `Stars: 2.4k` · `Type: Hook` · `Agents: Claude Code`

### Claude Code Commands

- **[Claude-Command-Suite](https://github.com/qdhenry/Claude-Command-Suite)** — Slash commands for review, feature creation, security audit and architecture analysis. `Stars: 1.4k` · `Type: Command` · `Agents: Claude Code`
- **[SuperClaude](https://github.com/SuperClaude-Org/SuperClaude_Framework)** — Configuration framework with 30 slash commands that cover the development lifecycle. `Stars: 24k` · `Type: Command` · `Agents: Claude Code`

### Claude Code Workflows

- **[claude-code-action](https://github.com/anthropics/claude-code-action)** — GitHub Action that answers questions and implements changes in pull requests and issues. `Stars: 10.9k` · `Type: Workflow` · `Agents: Claude Code` · `Official`
- **[claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)** — Documented practices and examples for skills, subagents, commands and hooks. `Stars: 76.1k` · `Type: Workflow` · `Agents: Claude Code`
- **[claude-code-security-review](https://github.com/anthropics/claude-code-security-review)** — GitHub Action that reviews code changes for security vulnerabilities. `Stars: 7.5k` · `Type: Workflow` · `Agents: Claude Code` · `Official`
- **[claude-code-workflows](https://github.com/shinpr/claude-code-workflows)** — Development workflows that keep codebase exploration focused on the requested outcome. `Stars: 727` · `Type: Workflow` · `Agents: Claude Code`
- **[ralph](https://github.com/snarktank/ralph)** — Runs Amp or Claude Code in a loop until every PRD item is complete. `Stars: 22.5k` · `Type: Workflow` · `Agents: Claude Code`

### Claude Code Subagents

- **[awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents)** — More than 160 subagent definitions in 10 categories. `Stars: 27.5k` · `Type: Agent` · `Agents: Claude Code`

### Claude Code Tools

- **[ccstatusline](https://github.com/sirmalloc/ccstatusline)** — Configurable status line that shows model, git branch and token usage. `Stars: 13.8k` · `Type: Tool` · `Agents: Claude Code`
- **[claude-agent-sdk-python](https://github.com/anthropics/claude-agent-sdk-python)** — Python SDK for building agents on the Claude Code agent harness. `Stars: 8.9k` · `Type: Framework` · `Agents: Claude Code` · `Official`
- **[claude-code-ide.el](https://github.com/manzaltu/claude-code-ide.el)** — Connects Claude Code to Emacs through MCP. `Stars: 1.7k` · `Type: Integration` · `Agents: Claude Code`
- **[claude-code-system-prompts](https://github.com/Piebald-AI/claude-code-system-prompts)** — Tracks the system prompts found in each Claude Code release. `Stars: 13.4k` · `Type: Prompt` · `Agents: Claude Code`
- **[Claude-Code-Usage-Monitor](https://github.com/Maciek-roboblog/Claude-Code-Usage-Monitor)** — Terminal monitor for Claude Code token usage and rate limits. `Stars: 8.8k` · `Type: Tool` · `Agents: Claude Code`
- **[claudecode.nvim](https://github.com/coder/claudecode.nvim)** — Neovim IDE integration for Claude Code written in Lua. `Stars: 3.2k` · `Type: Integration` · `Agents: Claude Code`
- **[opcode](https://github.com/winfunc/opcode)** — Desktop GUI for managing sessions, custom agents and background agents. `Stars: 22.5k` · `Type: Tool` · `Agents: Claude Code`
- **[tweakcc](https://github.com/Piebald-AI/tweakcc)** — CLI that customizes system prompts, themes, toolsets and UI in Claude Code. `Stars: 2.7k` · `Type: Tool` · `Agents: Claude Code`

---

## OpenAI Codex

### Codex Skills

- **[am-will/codex-skills](https://github.com/am-will/codex-skills)** — Skills for planning, documentation access, frontend work and browser automation. `Stars: 1k` · `Type: Skill` · `Agents: Codex`
- **[awesome-codex-skills](https://github.com/composio-community/awesome-codex-skills)** — Practical skills for automating workflows with the Codex CLI and API. `Stars: 17.7k` · `Type: Skill` · `Agents: Codex`
- **[codex-autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch)** — Iterates autonomously toward a metric that you define for a repository. `Stars: 3.4k` · `Type: Skill` · `Agents: Codex`
- **[OpenAI Skills](https://github.com/openai/skills)** — Former Codex skill catalog, deprecated in favor of openai/plugins. `Stars: 30.8k` · `Type: Skill` · `Agents: Codex` · `Official` · `Unmaintained`

### Codex Plugins

- **[awesome-codex-plugins](https://github.com/hashgraph-online/awesome-codex-plugins)** — Curated list of plugins and skills for Codex and ChatGPT. `Stars: 1.8k` · `Type: Directory` · `Agents: Codex`
- **[OpenAI Plugins](https://github.com/openai/plugins)** — Curated Codex plugin examples from OpenAI, with marketplace manifests. `Stars: 13.2k` · `Type: Plugin` · `Agents: Codex` · `Official`

### Codex MCP Servers

- **[codex-mcp-server](https://github.com/cexll/codex-mcp-server)** — Connects an MCP client such as Claude or Cursor to the Codex CLI. `Stars: 178` · `Type: MCP Server` · `Agents: Claude Code, Codex, Cursor`
- **[CodexMCP](https://github.com/GuDaStudio/codexmcp)** — Lets Claude Code delegate work to Codex with persistent sessions. `Stars: 2k` · `Type: MCP Server` · `Agents: Claude Code, Codex`

### Codex Agents

- **[awesome-codex-subagents](https://github.com/VoltAgent/awesome-codex-subagents)** — More than 170 Codex subagent definitions in 13 categories. `Stars: 6.7k` · `Type: Agent` · `Agents: Codex`

### Codex Tools

- **[awesome-codex-cli](https://github.com/RoggeOhta/awesome-codex-cli)** — Curated list of tools, skills, subagents and plugins for Codex CLI. `Stars: 612` · `Type: Directory` · `Agents: Codex`
- **[codex-acp](https://github.com/agentclientprotocol/codex-acp)** — Adapter that exposes Codex to clients of the Agent Client Protocol. `Stars: 653` · `Type: Integration` · `Agents: Codex, Any ACP client` · `Official`
- **[CodexMonitor](https://github.com/Dimillian/CodexMonitor)** — Desktop app for running several Codex agents across local workspaces. `Stars: 4.4k` · `Type: Tool` · `Agents: Codex`

### Codex Workflows

- **[codex-action](https://github.com/openai/codex-action)** — GitHub Action that runs Codex with controlled privileges. `Stars: 1.4k` · `Type: Workflow` · `Agents: Codex` · `Official`
- **[codex-cli-best-practice](https://github.com/shanraisshan/codex-cli-best-practice)** — Practices and working examples for Codex subagents, skills and MCP. `Stars: 1.1k` · `Type: Workflow` · `Agents: Codex`
- **[oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex)** — Adds prompts, workflows and runtime helpers on top of Codex CLI. `Stars: 34k` · `Type: Workflow` · `Agents: Codex`

---

## OpenCode

OpenCode has separate plugin documentation for V1 and V2. Check which version a plugin supports before installing it.

### OpenCode Plugins

- **[micode](https://github.com/vtemian/micode)** — Brainstorm, plan and implement workflow with session continuity. `Stars: 513` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-dynamic-context-pruning](https://github.com/Tarquinen/opencode-dynamic-context-pruning)** — Reduces token usage by pruning obsolete tool output; development has slowed in favor of its successor, Sleev. `Stars: 4.6k` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-mem](https://github.com/tickernelz/opencode-mem)** — Persistent agent memory stored in a local vector database. `Stars: 2k` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-morph-plugin](https://github.com/morphllm/opencode-morph-plugin)** — Adds Morph fast-apply editing, code search and context compaction. `Stars: 94` · `Type: Plugin` · `Agents: OpenCode` · `Official`
- **[opencode-notifier](https://github.com/mohak34/opencode-notifier)** — Sends sounds and desktop notifications when a session needs attention. `Stars: 874` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-pty](https://github.com/shekohex/opencode-pty)** — Gives the agent interactive pseudo-terminals for long-running processes. `Stars: 617` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-quota](https://github.com/slkiser/opencode-quota)** — Displays rate limits, usage and cost inside OpenCode. `Stars: 1.2k` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-scheduler](https://github.com/different-ai/opencode-scheduler)** — Runs agent tasks on a schedule through launchd or systemd. `Stars: 521` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-supermemory](https://github.com/supermemoryai/opencode-supermemory)** — Persistent memory across sessions through the Supermemory service. `Stars: 1.7k` · `Type: Plugin` · `Agents: OpenCode` · `Official`
- **[opencode-sync](https://github.com/RacFor4k/opencode-sync)** — Syncs global OpenCode V2 config, skills, AGENTS.md and MCP servers across machines through a private GitHub repository, with a PR per device, an encrypted secrets vault and a fail-closed secret scanner. `Stars: 0` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-vibeguard](https://github.com/inkdust2021/opencode-vibeguard)** — Replaces configured secrets with placeholders before requests reach the model provider. `Stars: 217` · `Type: Plugin` · `Agents: OpenCode`
- **[subtask2](https://github.com/spoons-and-mirrors/subtask2)** — Chains prompts, commands and subagents inside OpenCode slash commands. `Stars: 259` · `Type: Plugin` · `Agents: OpenCode`
- **[type-inject](https://github.com/nick-vi/type-inject)** — Injects TypeScript type signatures into file reads and reports type errors on writes. `Stars: 146` · `Type: Plugin` · `Agents: Claude Code, OpenCode`

### OpenCode Skills

- **[opencode-agent-skills](https://github.com/joshuadavidthomas/opencode-agent-skills)** — Tools for loading agent skills dynamically; OpenCode now also has built-in skill support. `Stars: 300` · `Type: Plugin` · `Agents: OpenCode`
- **[opencode-shell-strategy](https://github.com/JRedeker/opencode-shell-strategy)** — Instructions that prevent shell commands from hanging in a non-interactive environment. `Stars: 137` · `Type: Rules` · `Agents: OpenCode`

### OpenCode MCP Servers

- **[opencode-mcp](https://github.com/AlaeddineMessadi/opencode-mcp)** — Delegates coding work from an MCP client to an OpenCode 2.x server. `Stars: 183` · `Type: MCP Server` · `Agents: OpenCode, Any MCP client`

### OpenCode Agents

- **[oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim)** — Multi-agent suite that delegates tasks across mixed models. `Stars: 10.7k` · `Type: Agent` · `Agents: OpenCode`
- **[OpenAgentsControl](https://github.com/darrenhinde/OpenAgentsControl)** — Agents and commands for plan-first development with approval steps. `Stars: 5k` · `Type: Agent` · `Agents: OpenCode`
- **[opencode-swarm](https://github.com/ZaxbyHub/opencode-swarm)** — Architect agent that delegates gated tasks to specialized agents. `Stars: 576` · `Type: Agent` · `Agents: OpenCode`

### OpenCode Tools

- **[awesome-opencode](https://github.com/awesome-opencode/awesome-opencode)** — Community list of plugins, themes, agents and projects. `Stars: 11.4k` · `Type: Directory` · `Agents: OpenCode`
- **[CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad)** — Desktop, web and mobile workspace for OpenCode. `Stars: 2.7k` · `Type: Tool` · `Agents: OpenCode`
- **[nickjvandyke/opencode.nvim](https://github.com/nickjvandyke/opencode.nvim)** — Connects Neovim to a running OpenCode instance with editor context. `Stars: 4k` · `Type: Integration` · `Agents: OpenCode`
- **[ocx](https://github.com/kdcokenny/ocx)** — Manages portable OpenCode profiles and components. `Stars: 982` · `Type: Tool` · `Agents: OpenCode`
- **[OpenChamber](https://github.com/openchamber/openchamber)** — Web, desktop and VS Code interface for OpenCode. `Stars: 14k` · `Type: Tool` · `Agents: OpenCode`
- **[sudo-tee/opencode.nvim](https://github.com/sudo-tee/opencode.nvim)** — Neovim chat frontend for OpenCode with edit review. `Stars: 994` · `Type: Integration` · `Agents: OpenCode`

---

## Cursor

The Cursor desktop app was [renamed Grok Build](https://forum.cursor.com/t/cursor-is-now-grok-build/179623) on November 30, 2026. The [current documentation](https://docs.grok.com/build/agents-window/rules) still places project rules in `.cursor/rules`. This catalog keeps the name Cursor because the projects below use it.

### Cursor Rules

- **[awesome-cursor-rules-mdc](https://github.com/sanjeed5/awesome-cursor-rules-mdc)** — Generated MDC rule files for many libraries, with the generator script. `Stars: 3.6k` · `Type: Rules` · `Agents: Cursor`
- **[awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules)** — Large collection of Cursor project rules by framework and language. `Stars: 41.3k` · `Type: Rules` · `Agents: Cursor`
- **[cursor-security-rules](https://github.com/matank001/cursor-security-rules)** — Security rules that steer Cursor away from exposed secrets and unsafe commands. `Stars: 385` · `Type: Rules` · `Agents: Cursor` · `Inactive`
- **[flyeric0212/cursor-rules](https://github.com/flyeric0212/cursor-rules)** — Rules for several languages and frameworks, documented in Chinese. `Stars: 1.9k` · `Type: Rules` · `Agents: Cursor`
- **[kinopeee/cursorrules](https://github.com/kinopeee/cursorrules)** — Custom instructions and commands tuned for Cursor, in English and Japanese. `Stars: 1.1k` · `Type: Rules` · `Agents: Cursor` · `Inactive`

### Cursor Extensions

- **[community-plugins](https://github.com/cursor/community-plugins)** — Source of the community plugin directory; its README now uses the Grok Build Directory name. `Stars: 4k` · `Type: Directory` · `Agents: Cursor` · `Official`
- **[Cursor Plugins](https://github.com/cursor/plugins)** — Official Cursor plugins for developer tools, frameworks and SaaS products. `Stars: 27.9k` · `Type: Plugin` · `Agents: Cursor` · `Official`

### Cursor MCP Servers

- **[cursor-talk-to-figma-mcp](https://github.com/grab/cursor-talk-to-figma-mcp)** — Lets the agent read and modify Figma designs through a Figma plugin. `Stars: 7.2k` · `Type: MCP Server` · `Agents: Claude Code, Cursor`

### Cursor Workflows

- **[Cursor Cookbook](https://github.com/cursor/cookbook)** — Small examples for Cursor hooks, SDK and cloud agents. `Stars: 4.2k` · `Type: Workflow` · `Agents: Cursor` · `Official`
- **[cursor-memory-bank](https://github.com/vanzan01/cursor-memory-bank)** — Task workflow with persistent project memory, driven by Cursor commands. `Stars: 3.1k` · `Type: Workflow` · `Agents: Cursor`
- **[devin.cursorrules](https://github.com/grapeot/devin.cursorrules)** — Rules and Python tools that add planning, web access and self-correction. `Stars: 5.9k` · `Type: Workflow` · `Agents: Cursor, Windsurf, GitHub Copilot` · `Inactive`
- **[vibe-tools](https://github.com/eastlondoner/vibe-tools)** — CLI that gives agents web research, large-context models and browser automation. `Stars: 4.8k` · `Type: Tool` · `Agents: Claude Code, Codex, Cursor, Windsurf, Cline` · `Inactive`

---

## Windsurf

Windsurf was [renamed Devin Desktop](https://devin.ai/blog/windsurf-is-now-devin-desktop) on June 2, 2026. Its documentation places rules in `.devin/rules` and keeps `.windsurf/rules` as a fallback. Most projects below predate the rename.

### Windsurf Extensions

- **[windsurf.nvim](https://github.com/Exafunction/windsurf.nvim)** — Native Neovim completion source for Windsurf. `Stars: 1.3k` · `Type: Extension` · `Agents: Windsurf` · `Official` · `Archived`
- **[windsurf.vim](https://github.com/Exafunction/windsurf.vim)** — Code completion for Vim and Neovim. `Stars: 5.1k` · `Type: Extension` · `Agents: Windsurf` · `Official` · `Archived`

### Windsurf Rules

- **[awesome-devin](https://github.com/detailobsessed/awesome-devin)** — Community resource list, formerly awesome-windsurf. `Stars: 549` · `Type: Directory` · `Agents: Windsurf`
- **[awesome-windsurfrules](https://github.com/balqaasem/awesome-windsurfrules)** — Fork of awesome-cursorrules restructured for Windsurf global and workspace rules. `Stars: 48` · `Type: Rules` · `Agents: Windsurf` · `Inactive`
- **[rules-gen](https://github.com/blencorp/rules-gen)** — Interactive CLI that generates rule files from the stack that you select. `Stars: 16` · `Type: Tool` · `Agents: Cursor, Windsurf` · `Inactive`
- **[RuleSurf](https://github.com/akapug/RuleSurf)** — Rules framework that keeps project context across Windsurf sessions. `Stars: 19` · `Type: Rules` · `Agents: Windsurf` · `Inactive`
- **[windsurf-antigravity-rules](https://github.com/kinopeee/windsurf-antigravity-rules)** — Custom instructions adapted for Windsurf Cascade and Antigravity. `Stars: 360` · `Type: Rules` · `Agents: Windsurf, Antigravity` · `Inactive`

### Windsurf MCP Servers

No Windsurf-specific MCP server passed verification. Windsurf is an MCP client, so use the servers in [Universal MCP Servers](#universal-mcp-servers).

### Windsurf Workflows

- **[windsurf_best_practice](https://github.com/kamusis/windsurf_best_practice)** — Guidelines, workflows and commit conventions for working in Windsurf. `Stars: 43` · `Type: Workflow` · `Agents: Windsurf`

---

## Gemini CLI

Google moved free, AI Pro and Ultra access to Antigravity CLI on June 18, 2026. Gemini CLI remains available to Code Assist Standard and Enterprise users. See the [Gemini CLI README](https://github.com/google-gemini/gemini-cli#readme) for the current terms.

### Gemini CLI Extensions

- **[awesome-gemini-cli-extensions](https://github.com/Piebald-AI/awesome-gemini-cli-extensions)** — Curated list of Gemini CLI extensions. `Stars: 220` · `Type: Directory` · `Agents: Gemini CLI`
- **[CI/CD](https://github.com/gemini-cli-extensions/cicd)** — Automates deployment and pipelines on Google Cloud. `Stars: 53` · `Type: Extension` · `Agents: Claude Code, Gemini CLI, Antigravity` · `Official`
- **[Code Review](https://github.com/gemini-cli-extensions/code-review)** — Adds a command that reviews code changes. `Stars: 541` · `Type: Extension` · `Agents: Gemini CLI` · `Official`
- **[Conductor](https://github.com/gemini-cli-extensions/conductor)** — Spec-driven development with persistent context, specifications and plans. `Stars: 3.9k` · `Type: Extension` · `Agents: Claude Code, Gemini CLI, Antigravity` · `Official`
- **[Google Workspace](https://github.com/gemini-cli-extensions/workspace)** — Works with Google Docs, Sheets, Slides, Gmail, Chat and Calendar from the terminal. `Stars: 666` · `Type: Extension` · `Agents: Gemini CLI` · `Official`
- **[Jules](https://github.com/gemini-cli-extensions/jules)** — Delegates coding tasks to the asynchronous Jules agent. `Stars: 422` · `Type: Extension` · `Agents: Gemini CLI` · `Official`
- **[Nano Banana](https://github.com/gemini-cli-extensions/nanobanana)** — Generates and edits images with Gemini image models. `Stars: 1.2k` · `Type: Extension` · `Agents: Gemini CLI` · `Official`
- **[Ralph](https://github.com/gemini-cli-extensions/ralph)** — Runs a self-correcting development loop over several turns. `Stars: 339` · `Type: Extension` · `Agents: Gemini CLI` · `Official`
- **[Security](https://github.com/gemini-cli-extensions/security)** — Adds a command that analyzes code changes for security vulnerabilities. `Stars: 805` · `Type: Extension` · `Agents: Gemini CLI` · `Official`
- **[Stitch](https://github.com/gemini-cli-extensions/stitch)** — Connects to the Stitch MCP server to manage UI design projects. `Stars: 496` · `Type: Extension` · `Agents: Gemini CLI` · `Official`

### Gemini CLI Skills

No skill collection made only for Gemini CLI passed verification. Collections that name Gemini CLI as a supported agent are in [Universal Skills](#universal-skills).

### Gemini CLI MCP Servers

- **[gemini-cli-mcp-server](https://github.com/centminmod/gemini-cli-mcp-server)** — Bridges Gemini CLI to Claude Code and other MCP clients. `Stars: 141` · `Type: MCP Server` · `Agents: Claude Code, Gemini CLI` · `Inactive`
- **[gemini-mcp-tool](https://github.com/jamubc/gemini-mcp-tool)** — Lets an MCP client use Gemini CLI or Antigravity CLI for large-context analysis; it now defaults to Antigravity. `Stars: 2.3k` · `Type: MCP Server` · `Agents: Claude Code, Gemini CLI, Antigravity`

### Gemini CLI Tools

- **[awesome-gemini-cli](https://github.com/Piebald-AI/awesome-gemini-cli)** — Curated list of Gemini CLI tools, extensions and guides. `Stars: 837` · `Type: Directory` · `Agents: Gemini CLI`
- **[gemini-cli-desktop](https://github.com/Piebald-AI/gemini-cli-desktop)** — Desktop and web interface for Gemini CLI and Qwen Code. `Stars: 527` · `Type: Tool` · `Agents: Gemini CLI`
- **[run-gemini-cli](https://github.com/google-github-actions/run-gemini-cli)** — GitHub Action that runs Gemini CLI for reviews, triage and on-demand tasks. `Stars: 2.2k` · `Type: Workflow` · `Agents: Gemini CLI` · `Official`

---

## Cline

Cline [is joining Replit](https://docs.cline.bot/joining-replit). Cline accounts, credits and ClinePass end on January 15, 2027. The open source extension, CLI and desktop app keep working with other model providers.

### Cline MCP Servers

- **[mcp-marketplace](https://github.com/cline/mcp-marketplace)** — Submission repository for servers listed in Cline's one-click MCP Marketplace. `Stars: 801` · `Type: Directory` · `Agents: Cline` · `Official` · `Inactive`
- **[memory-bank-mcp](https://github.com/alioshr/memory-bank-mcp)** — Remote memory bank server inspired by Cline Memory Bank. `Stars: 924` · `Type: MCP Server` · `Agents: Claude Code, Cursor, Cline, Roo Code` · `Inactive`

### Cline Rules

- **[blitzingminty/clinerules](https://github.com/blitzingminty/clinerules)** — Standardized rule sets for documentation, Git practice and other development tasks. `Stars: 9` · `Type: Rules` · `Agents: Cline`
- **[Cline Prompts](https://github.com/cline/prompts)** — Community rules and workflows available from the Prompts Library in the extension. `Stars: 1.2k` · `Type: Rules` · `Agents: Cline` · `Official`
- **[clinerules-bank](https://github.com/nurolytix/clinerules-bank)** — Rules for Spark, Trino, Flink, Iceberg, Delta Lake and similar data tools. `Stars: 3` · `Type: Rules` · `Agents: Cline` · `Inactive`
- **[rules_template](https://github.com/Bhartendu-Kumar/rules_template)** — Shared rule and memory template that is linked into each agent's own format. `Stars: 1.1k` · `Type: Rules` · `Agents: Cursor, Windsurf, Cline, Roo Code` · `Inactive`

### Cline Extensions

- **[vscode-clinerules](https://github.com/henryalps/vscode-clinerules)** — VS Code extension for managing project rules in `.clinerules/` or `.roo/`. `Stars: 48` · `Type: Extension` · `Agents: Cline, Roo Code` · `Inactive`

---

## Roo Code

The Roo Code extension [shut down on May 15, 2026](https://roocodeinc.github.io/Roo-Code/) and its repository is archived. The projects below matter mainly to existing installations and to Zoo Code, the community continuation.

### Roo Code Modes

- **[Custom-Modes-Roo-Code](https://github.com/jtgsystems/Custom-Modes-Roo-Code)** — Library of more than 200 custom mode definitions. `Stars: 182` · `Type: Mode` · `Agents: Roo Code`
- **[roo-code-memory-bank](https://github.com/GreatScottyMac/roo-code-memory-bank)** — Mode rules that keep project context in Markdown files between sessions. `Stars: 1.7k` · `Type: Mode` · `Agents: Roo Code` · `Inactive`
- **[RooFlow](https://github.com/GreatScottyMac/RooFlow)** — Experimental modes and YAML system prompts with a built-in memory bank. `Stars: 1.3k` · `Type: Mode` · `Agents: Roo Code` · `Inactive`
- **[rooroo](https://github.com/marv1nnnnn/rooroo)** — Minimal orchestration with a small team of specialized agents. `Stars: 369` · `Type: Mode` · `Agents: Roo Code` · `Inactive`

### Roo Code MCP Servers

- **[modes-mcp-server](https://github.com/ccc0168/modes-mcp-server)** — Creates, reads and updates Roo Code custom modes through MCP. `Stars: 29` · `Type: MCP Server` · `Agents: Roo Code` · `Inactive`
- **[roo-logger](https://github.com/annenpolka/roo-logger)** — Logs commands and code generation performed by the agent. `Stars: 25` · `Type: MCP Server` · `Agents: Claude Code, Cline, Roo Code` · `Inactive`

### Roo Code Extensions

- **[RunVSAgent](https://github.com/wecode-ai/RunVSAgent)** — Runs VS Code coding agents inside JetBrains IDEs. `Stars: 709` · `Type: Extension` · `Agents: Cline, Roo Code`
- **[Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code)** — Community continuation of the Roo Code extension by former contributors. `Stars: 2.2k` · `Type: Extension` · `Agents: Roo Code`

---

## Aider

Aider has seen little recent development. [cecli](https://github.com/cecli-dev/cecli) is an actively developed community fork.

### Aider Architectures

- **[AiderDesk](https://github.com/magiksoft/aider-desk)** — Desktop platform that adds agents, tasks and review around Aider. `Stars: 1.5k` · `Type: Tool` · `Agents: Aider`
- **[cecli](https://github.com/cecli-dev/cecli)** — Community fork of Aider with subagents, hooks and further extensibility. `Stars: 438` · `Type: Tool` · `Agents: Aider`
- **[disler/aider-mcp-server](https://github.com/disler/aider-mcp-server)** — Lets Claude Code plan the work and offload the edits to Aider. `Stars: 311` · `Type: MCP Server` · `Agents: Claude Code, Aider` · `Inactive`

### Aider Conventions

- **[Aider Conventions](https://github.com/Aider-AI/conventions)** — Community-contributed convention files for coding styles and practices. `Stars: 206` · `Type: Rules` · `Agents: Aider` · `Official` · `Inactive`
- **[chr15m/aider-conventions](https://github.com/chr15m/aider-conventions)** — Assembles a CONVENTIONS.md file from Markdown snippets. `Stars: 2` · `Type: Tool` · `Agents: Aider` · `Inactive`

### Aider Integrations

- **[ai-code-interface.el](https://github.com/tninja/ai-code-interface.el)** — One Emacs interface for several coding agents, from the author of aider.el. `Stars: 312` · `Type: Integration` · `Agents: Claude Code, Codex, OpenCode, Aider, GitHub Copilot, Antigravity`
- **[aider-github-action](https://github.com/mirrajabi/aider-github-action)** — GitHub Action that runs Aider and pushes the changes to a branch. `Stars: 59` · `Type: Workflow` · `Agents: Aider`
- **[aider.vim](https://github.com/nekowasabi/aider.vim)** — Sends buffers and selections to Aider from Vim or Neovim. `Stars: 97` · `Type: Integration` · `Agents: Aider` · `Inactive`
- **[aidermacs](https://github.com/MatthewZMD/aidermacs)** — Emacs interface for Aider. `Stars: 937` · `Type: Integration` · `Agents: Aider`
- **[coding-aider](https://github.com/p-wegner/coding-aider)** — JetBrains plugin for Aider. `Stars: 105` · `Type: Integration` · `Agents: Aider`

---

## Continue

The [Continue repository](https://github.com/continuedev/continue#readme) is read-only and no longer actively maintained; 2.0.0 is the final release. Few projects target Continue specifically.

### Continue Extensions

- **[Continue](https://github.com/continuedev/continue)** — Coding agent for VS Code, JetBrains and the terminal; read-only after the final 2.0.0 release. `Stars: 36.7k` · `Type: Extension` · `Agents: Continue` · `Official` · `Unmaintained`

### Continue Rules

- **[czam01/continue-dev](https://github.com/czam01/continue-dev)** — Complete Continue configuration with specialized assistants, documented in Spanish. `Stars: 14` · `Type: Rules` · `Agents: Continue` · `Inactive`

### Continue MCP Servers

- **[context-sync](https://github.com/Intina47/context-sync)** — Local memory for project decisions, constraints and active work. `Stars: 190` · `Type: MCP Server` · `Agents: Claude Code, Codex, Cursor, Windsurf, Continue, GitHub Copilot, Zed`
- **[ux-mcp-server](https://github.com/elsahafy/ux-mcp-server)** — Provides UX, accessibility and usability guidance as MCP resources and tools. `Stars: 41` · `Type: MCP Server` · `Agents: Claude Code, Cursor, Cline, Continue, Zed`

---

## GitHub Copilot

### GitHub Copilot Extensions

- **[copilot.el](https://github.com/copilot-emacs/copilot.el)** — Copilot completions and chat for Emacs. `Stars: 2.3k` · `Type: Extension` · `Agents: GitHub Copilot`
- **[copilot.lua](https://github.com/zbirenbaum/copilot.lua)** — Lua replacement for copilot.vim with an API for other plugins. `Stars: 4.1k` · `Type: Extension` · `Agents: GitHub Copilot`
- **[copilot.vim](https://github.com/github/copilot.vim)** — Copilot suggestions for Vim and Neovim. `Stars: 11.7k` · `Type: Extension` · `Agents: GitHub Copilot` · `Official`
- **[CopilotChat.nvim](https://github.com/CopilotC-Nvim/CopilotChat.nvim)** — Copilot Chat in Neovim. `Stars: 3.6k` · `Type: Extension` · `Agents: GitHub Copilot`
- **[CopilotForXcode](https://github.com/github/CopilotForXcode)** — Copilot completions, chat and code review for Xcode. `Stars: 6.5k` · `Type: Extension` · `Agents: GitHub Copilot` · `Official`
- **[GitHub Copilot for Azure](https://github.com/microsoft/GitHub-Copilot-for-Azure)** — Extensions for developing and deploying Azure applications. `Stars: 282` · `Type: Extension` · `Agents: Claude Code, GitHub Copilot` · `Official`

### GitHub Copilot Instructions

- **[awesome-copilot](https://github.com/github/awesome-copilot)** — Community instructions, agents, skills, hooks, workflows and plugins hosted by GitHub. `Stars: 42.5k` · `Type: Directory` · `Agents: GitHub Copilot` · `Official`
- **[awesome-copilot-agents](https://github.com/Code-and-Sorts/awesome-copilot-agents)** — Curated list of instructions, prompts, skills, MCP servers and agent files. `Stars: 607` · `Type: Directory` · `Agents: GitHub Copilot`
- **[SebastienDegodez/copilot-instructions](https://github.com/SebastienDegodez/copilot-instructions)** — Coding standards and instructions for domain-driven design and testing. `Stars: 198` · `Type: Rules` · `Agents: GitHub Copilot`

### GitHub Copilot Agents

- **[copilot-sdk](https://github.com/microsoft/copilot-sdk)** — SDK for embedding the Copilot agent harness in applications, formerly github/copilot-sdk. `Stars: 10.8k` · `Type: Framework` · `Agents: GitHub Copilot` · `Official`
- **[HVE Core](https://github.com/microsoft/hve-core)** — Agents, prompts, instructions and skills for structured engineering work. `Stars: 1.7k` · `Type: Agent` · `Agents: GitHub Copilot` · `Official`
- **[Squad](https://github.com/github/squad)** — Team of specialist agents that lives in the repository and keeps context. `Stars: 3.5k` · `Type: Agent` · `Agents: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot, Antigravity` · `Official`

### GitHub Copilot MCP Servers

- **[azure-devops-mcp](https://github.com/microsoft/azure-devops-mcp)** — Gives agents access to Azure DevOps; Microsoft recommends its remote server for new setups. `Stars: 2.1k` · `Type: MCP Server` · `Agents: GitHub Copilot, Any MCP client` · `Official`
- **[github-mcp-server](https://github.com/github/github-mcp-server)** — Gives agents access to repositories, issues, pull requests and Actions. `Stars: 35.6k` · `Type: MCP Server` · `Agents: GitHub Copilot, Any MCP client` · `Official`

---

## Zed AI

Zed plans to deprecate MCP server extensions in favor of the [official MCP Registry](https://github.com/modelcontextprotocol/registry). The servers below still install as extensions.

### Zed Extensions

- **[Zed Extensions](https://github.com/zed-industries/extensions)** — Central registry of Zed extensions, including MCP and agent servers. `Stars: 2k` · `Type: Directory` · `Agents: Zed` · `Official`
- **[zed-claude-code-connect](https://github.com/josephsintum/zed-claude-code-connect)** — Tells the Claude Code CLI which file and selection are open in Zed. `Stars: 1` · `Type: Extension` · `Agents: Claude Code, Zed`
- **[zed-stakpak-agent-server](https://github.com/stakpak/zed-stakpak-agent-server)** — Runs the Stakpak DevOps agent in Zed through ACP. `Stars: 25` · `Type: Extension` · `Agents: Zed` · `Official`

### Zed Rules

No maintained rule collection made for Zed passed verification. For shared project instructions, see [AGENTS.md](#standards-and-directories). To generate rule files for several agents, see Ruler and rulesync in [AI Development Tools](#ai-development-tools).

### Zed MCP Servers

- **[mcp-server-brave-search](https://github.com/zed-extensions/mcp-server-brave-search)** — Wraps the official Brave Search MCP server for Zed. `Stars: 30` · `Type: Extension` · `Agents: Zed`
- **[zed-exa-mcp-extension](https://github.com/exa-labs/zed-exa-mcp-extension)** — Connects Zed to Exa's hosted search MCP server. `Stars: 30` · `Type: Extension` · `Agents: Zed` · `Official`
- **[zed-mcp-grafana](https://github.com/sd2k/zed-mcp-grafana)** — Adds the Grafana MCP server to Zed. `Stars: 14` · `Type: Extension` · `Agents: Zed`
- **[zed-mcp-server-context7](https://github.com/akbxr/zed-mcp-server-context7)** — Adds Context7 library documentation to Zed. `Stars: 119` · `Type: Extension` · `Agents: Zed` · `Inactive`
- **[zed-mcp-server-figma](https://github.com/LoamStudios/zed-mcp-server-figma)** — Adds the Framelink Figma MCP server to Zed. `Stars: 43` · `Type: Extension` · `Agents: Zed` · `Inactive`
- **[zed-mcp-server-github](https://github.com/LoamStudios/zed-mcp-server-github)** — Adds the GitHub MCP server to Zed. `Stars: 97` · `Type: Extension` · `Agents: Zed`
- **[zed-svelte-mcp](https://github.com/ghostdevv/zed-svelte-mcp)** — Configures the official Svelte MCP server in Zed. `Stars: 14` · `Type: Extension` · `Agents: Zed`

---

## Universal Resources

These projects support several agents or are independent of any one agent. Each entry lists the agents that its documentation names.

### Universal Skills

- **[.NET Skills](https://github.com/dotnet/skills)** — Skills and custom agents curated by the .NET team. `Stars: 6.6k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor, GitHub Copilot` · `Official`
- **[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)** — Skills that encode engineering workflows, quality gates and practices. `Stars: 126.8k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot, Antigravity`
- **[Agent Skills for Context Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering)** — Skills for agents that build and debug other agents. `Stars: 18.6k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor`
- **[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)** — Behavior guidelines that reduce common coding mistakes made by models. `Stars: 243.3k` · `Type: Skill` · `Agents: Claude Code, Cursor`
- **[antfu/skills](https://github.com/antfu/skills)** — Skills for the Vue, Vite and Nuxt ecosystem based on Anthony Fu's practices. `Stars: 6.2k` · `Type: Skill` · `Agents: Agent-agnostic`
- **[ast-grep Skill](https://github.com/ast-grep/agent-skill)** — Teaches agents to write ast-grep rules for structural code search. `Stars: 921` · `Type: Skill` · `Agents: Claude Code` · `Official`
- **[awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)** — Game development skills for Godot, Unity, Unreal and other engines. `Stars: 18.3k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[Azure Skills](https://github.com/microsoft/azure-skills)** — Skills for choosing, validating and deploying Azure services. `Stars: 1.7k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot` · `Official`
- **[Callstack Agent Skills](https://github.com/callstackincubator/agent-skills)** — React Native skills based on Callstack's production work. `Stars: 1.8k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[caveman](https://github.com/JuliusBrussee/caveman)** — Shortens agent output to reduce token usage. `Stars: 128.8k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI`
- **[cc-skills-golang](https://github.com/samber/cc-skills-golang)** — Skills for idiomatic Go development. `Stars: 4.2k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[Cloudflare Skills](https://github.com/cloudflare/skills)** — Skills for Workers, the Agents SDK and the Cloudflare platform. `Stars: 3.8k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot` · `Official`
- **[Expo Skills](https://github.com/expo/skills)** — Skills for building, deploying, upgrading and debugging Expo apps. `Stars: 4.5k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor` · `Official`
- **[Firebase Agent Skills](https://github.com/firebase/agent-skills)** — Skills for working with Firebase. `Stars: 564` · `Type: Skill` · `Agents: Codex, Cursor, Windsurf, Gemini CLI, GitHub Copilot` · `Official`
- **[Flutter Agent Plugins](https://github.com/flutter/agent-plugins)** — Plugins with skills, MCP configuration and rules for Flutter development. `Stars: 3.3k` · `Type: Plugin` · `Agents: Agent-agnostic` · `Official`
- **[Gemini API Skills](https://github.com/google-gemini/gemini-skills)** — Skills with current guidance for the Gemini API and SDKs. `Stars: 8.3k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor, Antigravity` · `Official`
- **[Google Skills](https://github.com/google/skills)** — Skills for Google products and technologies, including Google Cloud. `Stars: 27.7k` · `Type: Skill` · `Agents: Claude Code, Codex, Antigravity` · `Official`
- **[HashiCorp Agent Skills](https://github.com/hashicorp/agent-skills)** — Skills for Terraform and Packer. `Stars: 962` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot` · `Official`
- **[Hugging Face Skills](https://github.com/huggingface/skills)** — Skills for dataset creation, model training and evaluation. `Stars: 11.6k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor, Gemini CLI` · `Official`
- **[impeccable](https://github.com/pbakaus/impeccable)** — Commands for designing, critiquing and polishing frontends. `Stars: 131.2k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[mattpocock/skills](https://github.com/mattpocock/skills)** — Engineering skills that the author uses in daily work. `Stars: 357.9k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[planning-with-files](https://github.com/OthmanAdi/planning-with-files)** — Keeps plans and progress in Markdown files so that work survives context resets. `Stars: 28.8k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[ponytail](https://github.com/DietrichGebert/ponytail)** — Steers agents toward the smallest complete solution. `Stars: 220k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Cline, GitHub Copilot`
- **[Remotion Skills](https://github.com/remotion-dev/skills)** — Skills for creating videos with Remotion. `Stars: 10.3k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode` · `Official`
- **[scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills)** — Skills for scientific libraries, databases and research tasks. `Stars: 61.8k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor, Gemini CLI`
- **[Stripe AI](https://github.com/stripe/ai)** — Stripe plugins, skills and benchmarks for building on Stripe. `Stars: 2.2k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor` · `Official`
- **[Supabase Agent Skills](https://github.com/supabase/agent-skills)** — Skills for working with Supabase. `Stars: 3.3k` · `Type: Skill` · `Agents: Claude Code, Cursor, Cline, GitHub Copilot` · `Official`
- **[Superpowers](https://github.com/obra/superpowers)** — Development methodology built from composable skills for planning, testing and review. `Stars: 344k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot, Antigravity`
- **[SwiftUI Agent Skill (AvdLee)](https://github.com/AvdLee/SwiftUI-Agent-Skill)** — SwiftUI state management, composition and performance guidance. `Stars: 4k` · `Type: Skill` · `Agents: Claude Code, Codex, Cursor, Gemini CLI`
- **[terraform-skill](https://github.com/antonbabenko/terraform-skill)** — Terraform and OpenTofu guidance on modules, testing and CI. `Stars: 2.5k` · `Type: Skill` · `Agents: Agent-agnostic`
- **[Trail of Bits Skills](https://github.com/trailofbits/skills)** — Skills for security analysis, testing and development. `Stars: 9.2k` · `Type: Skill` · `Agents: Claude Code, Codex`
- **[ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** — Searchable UI styles, palettes and UX guidelines for several frameworks. `Stars: 172.6k` · `Type: Skill` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Roo Code, GitHub Copilot`
- **[Vercel Agent Skills](https://github.com/vercel-labs/agent-skills)** — Skills for React, web design and Vercel optimization. `Stars: 36.4k` · `Type: Skill` · `Agents: Agent-agnostic` · `Official`
- **[VoltAgent skill collection](https://github.com/VoltAgent/claude-code-skills)** — Curated collection of skills from development teams and the community, formerly awesome-agent-skills. `Stars: 38.6k` · `Type: Directory` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[Vue Skills](https://github.com/vuejs-ai/skills)** — Skills for Vue 3 development derived from real-world issues. `Stars: 3.5k` · `Type: Skill` · `Agents: Claude Code`

### Universal MCP Servers

- **[AWS MCP Servers](https://github.com/awslabs/mcp)** — Suite of specialized servers for AWS services and documentation. `Stars: 10.1k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[basic-memory](https://github.com/basicmachines-co/basic-memory)** — Stores persistent knowledge as Markdown files. `Stars: 5.1k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — Controls and inspects a live Chrome browser for debugging and performance work. `Stars: 64.8k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[claude-context](https://github.com/zilliztech/claude-context)** — Semantic code search over an entire codebase using a vector database. `Stars: 12.8k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp)** — Builds a local graph that connects code, documentation and configuration. `Stars: 50.4k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[Context7](https://github.com/upstash/context7)** — Supplies current library documentation to the model. `Stars: 67k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP)** — Terminal control, file search and editing on the local machine. `Stars: 10.7k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)** — Web search and content fetching through Exa. `Stars: 5.4k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)** — Web search, scraping and interaction through Firecrawl. `Stars: 8.1k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[Framelink Figma MCP](https://github.com/GLips/Figma-Context-MCP)** — Provides Figma layout data for implementing designs. `Stars: 16.5k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[GitMCP](https://github.com/idosal/git-mcp)** — Turns any GitHub repository into a remote documentation server. `Stars: 8.6k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[GitNexus](https://github.com/abhigyanpatwari/GitNexus)** — Indexes a codebase into a graph of symbols, calls and execution flows. `Stars: 49.3k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[MCP Reference Servers](https://github.com/modelcontextprotocol/servers)** — Reference servers maintained by the MCP project. `Stars: 93.2k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox)** — Connects agents directly to enterprise databases. `Stars: 17.4k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[mcp-atlassian](https://github.com/sooperset/mcp-atlassian)** — Works with Jira and Confluence, both Cloud and Data Center. `Stars: 6.2k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[mcp-grafana](https://github.com/grafana/mcp-grafana)** — Gives access to a Grafana instance and its data sources. `Stars: 3.8k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[mcp-server-cloudflare](https://github.com/cloudflare/mcp-server-cloudflare)** — Remote servers for managing Cloudflare services. `Stars: 4.6k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[mobile-mcp](https://github.com/mobile-next/mobile-mcp)** — Automates iOS and Android devices, simulators and emulators. `Stars: 11.6k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** — Builds, runs and debugs iOS and macOS projects, formerly XcodeBuildMCP. `Stars: 6.7k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** — Builds, edits and debugs n8n workflows. `Stars: 23.5k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[notion-mcp-server](https://github.com/makenotion/notion-mcp-server)** — Self-hosted Notion server; Notion now supports only its hosted remote server. `Stars: 4.8k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official` · `Unmaintained`
- **[pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server)** — Connects an agent to other models and coding CLIs for second opinions. `Stars: 11.9k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[playwright-mcp](https://github.com/microsoft/playwright-mcp)** — Browser automation through structured accessibility snapshots. `Stars: 41.5k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[Postgres MCP Pro](https://github.com/crystaldba/postgres-mcp)** — Postgres access with index tuning, explain plans and health checks. `Stars: 3.6k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[Sentry Toolkit](https://github.com/getsentry/toolkit)** — Sentry CLI and MCP server for investigating issues, formerly sentry-mcp. `Stars: 1k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[Serena](https://github.com/oraios/serena)** — Semantic code retrieval, editing, refactoring and debugging tools. `Stars: 32.5k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[sonarqube-mcp-server](https://github.com/SonarSource/sonarqube-mcp-server)** — Code quality and security analysis with SonarQube. `Stars: 703` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[spec-workflow-mcp](https://github.com/Pimzino/spec-workflow-mcp)** — Spec-driven development with a dashboard for approvals. `Stars: 4.3k` · `Type: MCP Server` · `Agents: Any MCP client`
- **[Supabase MCP](https://github.com/supabase/mcp)** — Connects Supabase projects to AI assistants. `Stars: 3.1k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[terraform-mcp-server](https://github.com/hashicorp/terraform-mcp-server)** — Works with the Terraform Registry and HCP Terraform APIs. `Stars: 1.6k` · `Type: MCP Server` · `Agents: Any MCP client` · `Official`
- **[Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)** — Connects agents to the Unity editor for scenes, assets and scripts. `Stars: 4.9k` · `Type: MCP Server` · `Agents: Any MCP client`

### Agent Frameworks

- **[Agent Development Kit](https://github.com/google/adk-python)** — Google's code-first Python framework for building and evaluating agents. `Stars: 22.8k` · `Type: Framework` · `Agents: Agent-agnostic`
- **[CrewAI](https://github.com/crewAIInc/crewAI)** — Python framework for multi-agent workflows. `Stars: 62.3k` · `Type: Framework` · `Agents: Agent-agnostic`
- **[FastMCP](https://github.com/PrefectHQ/fastmcp)** — Python framework for MCP servers, clients and interactive apps. `Stars: 29.1k` · `Type: Framework` · `Agents: Any MCP client`
- **[LangGraph](https://github.com/langchain-ai/langgraph)** — Low-level orchestration framework for stateful agents. `Stars: 46.8k` · `Type: Framework` · `Agents: Agent-agnostic`
- **[Mastra](https://github.com/mastra-ai/mastra)** — TypeScript framework for AI applications and agents. `Stars: 30.4k` · `Type: Framework` · `Agents: Agent-agnostic`
- **[Microsoft Agent Framework](https://github.com/microsoft/agent-framework)** — Framework for agents and multi-agent workflows in .NET and Python. `Stars: 510` · `Type: Framework` · `Agents: Agent-agnostic`
- **[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)** — Provider-agnostic Python framework for multi-agent workflows. `Stars: 31.6k` · `Type: Framework` · `Agents: Agent-agnostic`

### AI Development Tools

- **[Agent Package Manager](https://github.com/microsoft/apm)** — Dependency manager with a lockfile for skills, plugins and MCP servers. `Stars: 4.7k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot`
- **[agent-browser](https://github.com/vercel-labs/agent-browser)** — Command-line browser automation for agents. `Stars: 56.9k` · `Type: Tool` · `Agents: Agent-agnostic`
- **[agent-scan](https://github.com/snyk/agent-scan)** — Scans agents, MCP servers and skills for prompt injection and vulnerabilities. `Stars: 3.4k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot`
- **[agent-shell](https://github.com/xenodium/agent-shell)** — Native Emacs shell for ACP agents. `Stars: 2.2k` · `Type: Integration` · `Agents: Any ACP client`
- **[cc-safety-net](https://github.com/kenryu42/cc-safety-net)** — Blocks destructive git and file system commands before they run. `Stars: 2.3k` · `Type: Hook` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[cc-switch](https://github.com/farion1231/cc-switch)** — Desktop app for switching API providers and managing MCP, skills and prompts. `Stars: 164.2k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI`
- **[ccusage](https://github.com/ccusage/ccusage)** — Reports token usage and cost from local agent logs. `Stars: 20.1k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI, Cline, GitHub Copilot, Antigravity`
- **[claude-mem](https://github.com/thedotmack/claude-mem)** — Records session activity and restores relevant context later. `Stars: 124.2k` · `Type: Plugin` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[codecompanion.nvim](https://github.com/olimorris/codecompanion.nvim)** — Neovim assistant with support for models and ACP agents. `Stars: 7k` · `Type: Integration` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI, GitHub Copilot`
- **[context-mode](https://github.com/mksglu/context-mode)** — Keeps large tool output out of the agent's context window. `Stars: 44.6k` · `Type: Plugin` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI, GitHub Copilot`
- **[ctxlint](https://github.com/YawLabs/ctxlint)** — Checks agent context files against the actual codebase. `Stars: 14` · `Type: Tool` · `Agents: Claude Code, Codex, Cursor, GitHub Copilot`
- **[MCP Inspector](https://github.com/modelcontextprotocol/inspector)** — Developer tool for testing MCP servers. `Stars: 11.6k` · `Type: Tool` · `Agents: Any MCP client` · `Official`
- **[mcpm.sh](https://github.com/pathintegral-institute/mcpm.sh)** — Package manager for MCP servers with profiles. `Stars: 1k` · `Type: Tool` · `Agents: Codex, Cursor, Windsurf, Gemini CLI, Cline`
- **[Plannotator](https://github.com/backnotprop/plannotator)** — Visual annotation of plans, specifications and diffs. `Stars: 17.8k` · `Type: Plugin` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI, GitHub Copilot`
- **[playwright-cli](https://github.com/microsoft/playwright-cli)** — Command-line interface to Playwright for coding agents. `Stars: 16.2k` · `Type: Tool` · `Agents: Claude Code, GitHub Copilot` · `Official`
- **[Repomix](https://github.com/yamadashy/repomix)** — Packs a repository into one AI-friendly file. `Stars: 30.1k` · `Type: Tool` · `Agents: Claude Code, Cursor, Cline`
- **[rtk](https://github.com/rtk-ai/rtk)** — Proxy that shortens command output before it reaches the model. `Stars: 91.2k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, GitHub Copilot`
- **[Ruler](https://github.com/intellectronica/ruler)** — Applies one set of rules to many coding agents. `Stars: 3k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, Aider, GitHub Copilot, Zed`
- **[rulesync](https://github.com/dyoshikawa/rulesync)** — Generates agent configuration files from unified rule files. `Stars: 1.8k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, Cline, Roo Code, GitHub Copilot, Zed`
- **[Skill Seekers](https://github.com/yusufkaraaslan/Skill_Seekers)** — Converts documentation, repositories and files into skills. `Stars: 15.6k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor`
- **[skills CLI](https://github.com/vercel-labs/skills)** — CLI for finding and installing agent skills. `Stars: 45.2k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor`
- **[SpecStory](https://github.com/specstoryai/getspecstory)** — Saves AI development conversations as searchable files. `Stars: 1.4k` · `Type: Tool` · `Agents: Claude Code, Codex, Cursor, Gemini CLI, GitHub Copilot`
- **[tokscale](https://github.com/junhoyeo/tokscale)** — Tracks token usage and cost across coding agents. `Stars: 6.1k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, Cline, Roo Code, GitHub Copilot`
- **[worktrunk](https://github.com/max-sixty/worktrunk)** — Git worktree manager for running agents in parallel. `Stars: 13.2k` · `Type: Tool` · `Agents: Claude Code, Codex`

### Prompt Collections

- **[12-factor-agents](https://github.com/humanlayer/12-factor-agents)** — Principles for building reliable LLM applications. `Stars: 27.8k` · `Type: Prompt` · `Agents: Agent-agnostic` · `Inactive`
- **[agent-rules-books](https://github.com/ciembor/agent-rules-books)** — Rules and skills distilled from well-known software engineering books. `Stars: 3.6k` · `Type: Rules` · `Agents: Claude Code, Codex, Cursor`
- **[ai-dev-tasks](https://github.com/snarktank/ai-dev-tasks)** — Markdown prompts that lead from a PRD to a task list and implementation. `Stars: 7.8k` · `Type: Prompt` · `Agents: Claude Code, Windsurf` · `Inactive`
- **[ai-prompts](https://github.com/instructa/ai-prompts)** — Prompts and rules organized by framework and task. `Stars: 1.1k` · `Type: Prompt` · `Agents: Cursor, Windsurf, Cline, GitHub Copilot`
- **[lirantal/agent-rules](https://github.com/lirantal/agent-rules)** — Installable rules on secure coding and testing for several agents. `Stars: 67` · `Type: Rules` · `Agents: Claude Code, Cursor, Gemini CLI, GitHub Copilot`
- **[system-prompts-and-models-of-ai-tools](https://github.com/x1xhlol/system-prompts-and-models-of-ai-tools)** — Archive of system prompts and tool definitions from many AI coding products. `Stars: 145.3k` · `Type: Prompt` · `Agents: Agent-agnostic`

### Multi-Agent Workflows

- **[Agent OS](https://github.com/buildermethods/agent-os)** — Extracts coding standards from a codebase and injects them into specifications. `Stars: 5.7k` · `Type: Workflow` · `Agents: Claude Code, Cursor, Antigravity`
- **[Beads](https://github.com/gastownhall/beads)** — Graph-based issue tracker designed for agents. `Stars: 29.9k` · `Type: Workflow` · `Agents: Claude Code, Codex, Cursor, GitHub Copilot`
- **[BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD)** — Agile method with specialized agents from idea to implementation. `Stars: 57.4k` · `Type: Workflow` · `Agents: Claude Code, Codex, Cursor, GitHub Copilot`
- **[cc-sdd](https://github.com/gotalab/cc-sdd)** — Installs requirements, design, task and implementation workflows as skills. `Stars: 3.8k` · `Type: Workflow` · `Agents: Claude Code, Codex, OpenCode, Cursor, Windsurf, Gemini CLI, GitHub Copilot`
- **[ccmanager](https://github.com/kbwo/ccmanager)** — Manages agent sessions across git worktrees. `Stars: 1.3k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, Cline, GitHub Copilot`
- **[CCPM](https://github.com/automazeio/ccpm)** — Turns PRDs into epics and GitHub issues for parallel agents. `Stars: 8.5k` · `Type: Workflow` · `Agents: Claude Code, Codex, OpenCode, Cursor`
- **[claude-squad](https://github.com/smtg-ai/claude-squad)** — Terminal app that runs several agents in separate workspaces. `Stars: 9k` · `Type: Tool` · `Agents: Claude Code, Codex, Gemini CLI, Aider`
- **[cmux](https://github.com/manaflow-ai/cmux)** — macOS terminal with vertical tabs and agent notifications. `Stars: 29.3k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Gemini CLI`
- **[Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin)** — Skills for planning, reviewing and recording lessons after each change. `Stars: 26.6k` · `Type: Plugin` · `Agents: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot`
- **[GitHub Agentic Workflows](https://github.com/github/gh-aw)** — Runs coding agents in GitHub Actions with safety controls. `Stars: 5.9k` · `Type: Workflow` · `Agents: Claude Code, Codex, GitHub Copilot` · `Official`
- **[GSD Core](https://github.com/open-gsd/gsd-core)** — Spec-driven development and context engineering, the continuation of get-shit-done. `Stars: 12.6k` · `Type: Workflow` · `Agents: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot, Antigravity`
- **[gstack](https://github.com/garrytan/gstack)** — Commands for planning, review, QA and shipping. `Stars: 145.9k` · `Type: Workflow` · `Agents: Claude Code, Codex`
- **[Happy](https://github.com/slopus/happy)** — Mobile and web client for controlling coding agents remotely. `Stars: 25.2k` · `Type: Tool` · `Agents: Claude Code, Codex`
- **[oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)** — Multi-agent orchestration for Claude Code. `Stars: 41.4k` · `Type: Plugin` · `Agents: Claude Code`
- **[oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)** — Agent harness with background agents and multi-model orchestration, formerly oh-my-opencode. `Stars: 71.7k` · `Type: Agent` · `Agents: Codex, OpenCode`
- **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** — Lightweight Markdown specifications agreed before coding starts. `Stars: 77.9k` · `Type: Workflow` · `Agents: Agent-agnostic`
- **[Ruflo](https://github.com/ruvnet/ruflo)** — Agent harness with swarms and memory, formerly claude-flow. `Stars: 85.3k` · `Type: Workflow` · `Agents: Claude Code, Codex`
- **[Spec Kit](https://github.com/github/spec-kit)** — GitHub's toolkit of processes and templates for spec-driven development. `Stars: 157k` · `Type: Workflow` · `Agents: Agent-agnostic`
- **[Taskmaster](https://github.com/eyaltoledano/claude-task-master)** — Task management that turns requirements into ordered agent tasks. `Stars: 28.7k` · `Type: Workflow` · `Agents: Claude Code, Codex, Cursor, Windsurf`
- **[vibe-kanban](https://github.com/BloopAI/vibe-kanban)** — Kanban board for planning, running and reviewing agent work. `Stars: 29.1k` · `Type: Tool` · `Agents: Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot`
- **[wshobson/agents](https://github.com/wshobson/agents)** — Marketplace of plugins, agents, skills and commands. `Stars: 44.1k` · `Type: Plugin` · `Agents: Claude Code, Codex, OpenCode, Cursor, GitHub Copilot`

### Standards and Directories

- **[ACP Registry](https://github.com/agentclientprotocol/registry)** — Registry of agents that implement ACP. `Stars: 510` · `Type: Directory` · `Agents: Any ACP client` · `Official`
- **[Agent Client Protocol](https://github.com/agentclientprotocol/agent-client-protocol)** — Protocol that connects code editors and coding agents. `Stars: 5k` · `Type: Protocol` · `Agents: Any ACP client` · `Official`
- **[Agent Skills](https://github.com/agentskills/agentskills)** — Specification and documentation of the open Agent Skills format. `Stars: 28.4k` · `Type: Protocol` · `Agents: Agent-agnostic` · `Official`
- **[AGENTS.md](https://github.com/agentsmd/agents.md)** — Open format for giving coding agents project instructions. `Stars: 26.2k` · `Type: Protocol` · `Agents: Agent-agnostic` · `Official`
- **[awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code)** — Hand-picked list of Claude Code resources. `Stars: 60.8k` · `Type: Directory` · `Agents: Claude Code`
- **[awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers)** — Large community list of MCP servers. `Stars: 99.6k` · `Type: Directory` · `Agents: Any MCP client`
- **[claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp)** — ACP adapter for the Claude Agent SDK. `Stars: 2.9k` · `Type: Integration` · `Agents: Claude Code, Any ACP client` · `Official`
- **[heilcheng/awesome-agent-skills](https://github.com/heilcheng/awesome-agent-skills)** — Guides, tutorials and directories for agent skills. `Stars: 6.5k` · `Type: Directory` · `Agents: Agent-agnostic`
- **[MCP Registry](https://github.com/modelcontextprotocol/registry)** — Registry service that lists MCP servers for clients. `Stars: 7.6k` · `Type: Directory` · `Agents: Any MCP client` · `Official`

---

## Contributing

Suggestions and corrections are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the criteria and the entry format, or open an issue.

## License

The structure and original text of this catalog are released under the [MIT License](LICENSE). The license does not cover the listed projects. They belong to their authors and keep their own licenses. A listing is not an endorsement by, or an affiliation with, any agent vendor.
