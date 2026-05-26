# daimon — portable AI agent configuration

Daimon is a curated set of prompts, skills, and agents you install once into your AI tool of choice. It gives any supported agent a consistent identity, persistent memory, and a structured workflow for spec-driven development — without locking you into any specific IDE or CLI.

Supports **Claude Code**, **Cursor**, **Kiro**, and **Codex**.

---

## Quick start

```bash
# 1. Clone the repo
git clone https://github.com/your-org/daimon ~/.daimon
cd ~/.daimon

# 2. Open the repo in your agent and run the installer
/install
```

The installer walks you through target selection, addon choices, and writes all files to the correct paths. No manual copying needed.

---

## What gets installed

| Component | Description |
|-----------|-------------|
| **System prompt** | Daimon's identity and behavioral rules — the Socratic advisor persona |
| **Skills** | Reusable task packages: `chained-pr`, `cognitive-doc-design`, `work-unit-commits`, `whoami`, `project-init` |
| **engram addon** | Persistent memory protocol that survives sessions and context compactions |
| **sdd addon** | Spec-Driven Development workflow — 8 sub-agents and 9 commands for structured feature work |
| **output-styles** | Response style personas (Claude Code only) |

---

## Supported targets

| Target | System prompt | Skills | Agents | Commands |
|--------|--------------|--------|--------|----------|
| Claude Code | `~/.claude/CLAUDE.md` | `~/.claude/skills/` | `~/.claude/agents/` | `~/.claude/commands/` |
| Cursor | `~/.cursor/rules/agentica.mdc` | `~/.cursor/skills/` | `~/.cursor/agents/` | — |
| Kiro | `~/.kiro/steering/daimon.md` | `~/.kiro/agents/` (JSON) | `~/.kiro/agents/` (JSON) | `~/.kiro/steering/commands/` (manual) |
| Codex | `~/.codex/AGENTS.md` | `~/.agents/skills/` | `~/.codex/agents/` (TOML) | — |

---

## Addons

### engram — persistent memory

Requires the `engram` binary installed separately:

```bash
# macOS
brew tap Gentleman-Programming/homebrew-tap
brew install engram

# Linux / Windows
# Download from https://github.com/Gentleman-Programming/engram/releases
```

After installing, the installer wires the MCP automatically for Claude Code. Cursor, Kiro, and Codex require manual MCP configuration.

### sdd — Spec-Driven Development

Installs 8 sub-agents (`sdd-apply`, `sdd-archive`, `sdd-design`, `sdd-explore`, `sdd-propose`, `sdd-spec`, `sdd-tasks`, `sdd-verify`) and the orchestrator that ties them together.

Invoke with `/sdd-new <feature>` to start a structured feature cycle from exploration to archive.

---

## Source layout

```
agents.yaml          ← target and addon definitions (paths, formats, options)
source/
  system-prompt.md   ← Daimon identity and rules
  engram-protocol.md ← persistent memory protocol
  sdd-orchestrator.md← SDD workflow orchestrator
  agents/            ← 8 SDD sub-agent definitions
  commands/          ← 9 SDD slash commands
  skills/            ← installable skill packages
  output-styles/     ← response style personas
```

`agents.yaml` is the single source of truth for destination paths. The installer reads it at runtime — nothing is hardcoded.

---

## Uninstall

```
/uninstall
```

Reads the backup manifest created during installation and restores all files to their previous state.

---

## Based on

Built on top of [gentle-ai](https://github.com/Gentleman-Programming/gentle-ai) — daimon is the portable core without the CLI installer.
