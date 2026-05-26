---
name: project-init
description: "Initialize project context for the current repo. Trigger: /project-init, 'set up this project', 'initialize project context', or when .claude/CLAUDE.md does not exist in the current repo."
---

# project-init — Project Context Setup

## Purpose

Generate `.claude/CLAUDE.md` in the current repo with stack, goals, constraints, and conventions so the agent has full project context without the user repeating it every session.

## When to Run

- User types `/project-init`
- `.claude/CLAUDE.md` does not exist in the current repo
- User says "update project context" or "reinitialize this project"

## Behavior

### Step 1 — Check existing context

If `.claude/CLAUDE.md` exists in the current repo:
- Read it and summarize what it says
- Ask: "Want to update it or keep it as is?"
- If keep → stop
- If update → continue, pre-filling with existing values

### Step 2 — Analyze the repo

Before asking anything, read the repo to infer what you can:

- Detect stack from: `package.json`, `go.mod`, `requirements.txt`, `Cargo.toml`, `pom.xml`, `build.gradle`, `*.csproj`
- Detect framework from dependencies in those files
- Detect package manager from: `pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `bun.lockb`
- Detect test runner from devDependencies or config files (`vitest.config`, `jest.config`, `pytest.ini`, etc.)
- Detect CI from `.github/workflows/`, `.gitlab-ci.yml`, `Jenkinsfile`
- Read `README.md` if it exists for project description and context
- Check for existing `.claude/CLAUDE.md` or `CLAUDE.md` at root

Summarize what you found BEFORE asking questions.

### Step 3 — Ask only what you couldn't infer

Ask these ONE AT A TIME. Skip any that are already clear from the repo analysis.

1. **Goal**: What is this project trying to achieve? Who uses it?
2. **Stack gaps**: Confirm or correct what you found. Anything missing?
3. **Conventions**: Any naming conventions, folder structure rules, or patterns the team follows?
4. **What to avoid**: Frameworks, patterns, or approaches that are off-limits and why?
5. **Key constraints**: Performance requirements, compliance, platform targets, backwards compatibility?
6. **Current phase**: Is this greenfield, active development, maintenance, or pre-release?

### Step 4 — Generate .claude/CLAUDE.md

Create `.claude/CLAUDE.md` in the current working directory with this structure:

```markdown
# Project Context

## What This Is

{project description — one paragraph}

## Stack

- **Language**: {language + version}
- **Framework**: {framework + version}
- **Package manager**: {package manager}
- **Database**: {database + ORM if any}
- **Testing**: {test runner + approach}
- **Styling**: {if frontend}
- **CI**: {CI platform}

## Conventions

{bullet list of team conventions}

## Constraints

{bullet list — what to avoid, compliance, platform targets}

## Current Phase

{greenfield / active development / maintenance / pre-release}

## Goal

{what this project does and who uses it}
```

### Step 5 — Confirm

Tell the user where the file was saved. Remind them this file is local to the repo and can be committed so the whole team benefits from it.
