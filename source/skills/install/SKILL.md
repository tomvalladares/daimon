---
name: install
description: "Install agentica to your AI agent. Trigger: /install, 'install agentica', 'set up agentica'."
---

# install — Agentica Installer

## Purpose

Copy agentica source files to the correct paths for the selected AI agent, with optional addons and user profile injection.

Run this skill from the root of the agentica repo.

## Steps

Execute each step in order. Wait for user input before proceeding to the next step.

---

### Step 1 — Detect agent

Ask:
> ¿Para qué agente querés instalar agentica?
> 1. Claude Code (~/.claude/)
> 2. Cursor (~/.cursor/)
> 3. Kiro (~/.kiro/)
> 4. Codex (~/.codex/)

Wait for selection. Store as `$AGENT`.

---

### Step 2 — Select addons

Ask:
> ¿Qué addons querés incluir? (podés elegir varios)
> 1. engram — memoria persistente entre sesiones (requiere binario + MCP)
> 2. sdd — flujo Spec-Driven Development (agents + commands)
> 3. skills — skills de trabajo (chained-pr, cognitive-doc, work-unit-commits)
> 4. output-styles — estilos de respuesta (solo Claude Code)
> 5. Ninguno — solo el system prompt base

Wait for selection. Store as `$ADDONS[]`.

If Cursor was selected and output-styles is in `$ADDONS`, warn and remove it:
> Cursor no soporta output-styles, se omitirá ese addon.

If Kiro was selected:
- If output-styles is in `$ADDONS`, warn and remove it:
  > Kiro no soporta output-styles, se omitirá ese addon.
- If sdd is in `$ADDONS`, inform the user:
  > Los commands SDD se instalarán como steering files con `inclusion: manual` en Kiro.
  > Los agents SDD se instalarán como agentes con JSON wrapper en `~/.kiro/agents/`.
- If skills is in `$ADDONS`, inform the user:
  > Las skills se instalarán como agentes con JSON wrapper en `~/.kiro/agents/`.

If Codex was selected:
- If output-styles is in `$ADDONS`, warn and remove it:
  > Codex no soporta output-styles, se omitirá ese addon.
- If sdd is in `$ADDONS`, inform the user:
  > Los commands SDD no tienen equivalente en Codex y se omitirán — el sdd-orchestrator en AGENTS.md cubre esa funcionalidad.
  > Los agents SDD se instalarán como archivos `.toml` en `~/.codex/agents/`.
- If skills is in `$ADDONS`, inform the user:
  > Las skills se copian directamente a `~/.agents/skills/` — mismo formato que daimon, sin transformación.

---

### Step 2b — Engram preflight (only if engram selected)

Engram requires a binary installed separately. Check if it's already available:

```bash
which engram
```

**If found**: inform the user and continue.
> engram ya está instalado. Continuamos.

**If NOT found**: detect the OS and show the install command:

- macOS (brew available):
  ```
  Para instalar engram:
  brew tap Gentleman-Programming/homebrew-tap
  brew install engram
  ```

- Linux / Windows:
  ```
  Descargá el binario desde:
  https://github.com/Gentleman-Programming/engram/releases
  
  Descomprimí y mové el binario a un directorio en tu PATH (ej: /usr/local/bin/).
  ```

Ask:
> ¿Ya instalaste engram o querés hacerlo antes de continuar?
> 1. Sí, ya está instalado (o lo voy a instalar ahora)
> 2. Omitir engram por ahora

If omit: remove engram from `$ADDONS[]` and continue.
If yes: after the user confirms, run `engram setup {agent-slug}` to wire the MCP:

| Agent | Slug |
|-------|------|
| Claude Code | `claude-code` |
| Cursor | *(MCP config injected directamente — no requiere `engram setup`)* |
| Kiro | *(manual via UI — no requiere `engram setup`)* |
| Codex | *(via `~/.codex/config.toml` o `codex mcp` CLI — no requiere `engram setup`)* |

For Claude Code: `engram setup claude-code`
For Cursor: skip `engram setup`, the MCP config is written directly to `~/.cursor/mcp.json`.
For Kiro: skip `engram setup`. Inform the user that the MCP config must be added manually:
> engram no tiene setup automático para Kiro todavía. Para activar la memoria:
> Abrí Kiro → Settings → MCP Servers y agregá el servidor engram manualmente.
> Consultá la documentación: https://kiro.dev/docs/mcp/
For Codex: skip `engram setup`. Inform the user:
> Para activar engram en Codex, agregá el servidor MCP en `~/.codex/config.toml` o ejecutá:
> `codex mcp add engram`
> Consultá la documentación: https://developers.openai.com/codex/cli

If `engram setup` fails, warn the user but do not abort — the protocol instructions will still be injected into the system prompt.

---

### Step 3 — User profile

Check if `~/.claude/user-profile.md` exists.

If it exists:
> Encontré tu perfil de usuario en ~/.claude/user-profile.md. ¿Lo incluimos en el system prompt?
> 1. Sí
> 2. No

If it does NOT exist:
> No tenés perfil de usuario todavía. Podemos crearlo ahora para personalizar el system prompt.
> 1. Crear perfil ahora (corre /whoami)
> 2. Omitir por ahora

If user chooses to create: run the `whoami` skill inline before continuing.

Store decision as `$INCLUDE_PROFILE`.

---

### Step 4 — Confirm plan

Show a summary before touching any file:

```
Instalación para: [AGENT]

System prompt base:  source/system-prompt.md
Addons:
  [✓/–] engram       → source/engram-protocol.md
  [✓/–] sdd          → source/sdd-orchestrator.md
  [✓/–] skills       → source/skills/ (chained-pr, cognitive-doc, work-unit-commits)
  [✓/–] output-styles → source/output-styles/
Perfil de usuario:  [incluido / omitido]

Destinos:
  system prompt  → [path según agente]
  skills         → [path según agente]
  agents (sdd)   → [path según agente]
  commands (sdd) → [path según agente]
  output-styles  → [path según agente]

¿Confirmás la instalación?
```

**If Kiro**, show adapted summary instead:

```
Instalación para: Kiro

Steering files (inclusive: always):
  ~/.kiro/steering/daimon.md          ← source/system-prompt.md
  [✓/–] ~/.kiro/steering/engram.md    ← source/engram-protocol.md
  [✓/–] ~/.kiro/steering/sdd-orchestrator.md ← source/sdd-orchestrator.md

Agentes (~/.kiro/agents/):
  [✓/–] Core: project-init, whoami
  [✓/–] Skills: chained-pr, cognitive-doc-design, work-unit-commits
  [✓/–] SDD agents: sdd-apply, sdd-archive, sdd-design, sdd-explore,
                    sdd-propose, sdd-spec, sdd-tasks, sdd-verify

Commands SDD como steering manual (~/.kiro/steering/commands/):
  [✓/–] sdd-apply, sdd-archive, sdd-continue, sdd-explore,
        sdd-ff, sdd-init, sdd-new, sdd-onboard, sdd-verify

Perfil de usuario: [incluido en daimon.md / omitido]

¿Confirmás la instalación?
```

**If Codex**, show adapted summary instead:

```
Instalación para: Codex

~/.codex/AGENTS.md:
  source/system-prompt.md
  [✓/–] + source/engram-protocol.md
  [✓/–] + source/sdd-orchestrator.md
  [✓/–] + perfil de usuario

Skills (~/.agents/skills/):
  [✓/–] Core: project-init, whoami
  [✓/–] Skills: chained-pr, cognitive-doc-design, work-unit-commits

Agents SDD (~/.codex/agents/*.toml):
  [✓/–] sdd-apply, sdd-archive, sdd-design, sdd-explore,
        sdd-propose, sdd-spec, sdd-tasks, sdd-verify

Nota: los commands SDD se omiten (cubiertos por sdd-orchestrator en AGENTS.md).

¿Confirmás la instalación?
```

Wait for explicit yes before proceeding. If no, stop.

---

### Step 5 — Backup existing files

Before touching anything, check which destination files already exist and back them up.

Backup directory: `~/.agentica/backup/{timestamp}/` where `{timestamp}` is the current datetime in format `YYYY-MM-DDTHH-MM-SS`.

For each file that will be written or overwritten:
- If it exists at the destination: copy it to the backup directory preserving the relative path structure
- If it does not exist: note it as "new" in the manifest (nothing to back up)

If output-styles is in `$ADDONS` and `$AGENT` is Claude Code: also include `~/.claude/settings.json` in the backup (it will be modified to set `outputStyle`).

After backing up, write a manifest at `~/.agentica/backup/{timestamp}/manifest.yaml`:

```yaml
timestamp: {timestamp}
agent: {AGENT}
addons: {ADDONS[]}
include_profile: {INCLUDE_PROFILE}
files:
  - destination: ~/.claude/CLAUDE.md
    backed_up: true        # existed before, backed up
  - destination: ~/.claude/skills/whoami/SKILL.md
    backed_up: false       # did not exist, new file
  # ... one entry per file installed
```

This manifest is what `/uninstall` uses to reverse the installation.

---

### Step 6 — Build system prompt

**For Claude Code, Cursor, and Codex:**

Construct the final system prompt in memory by concatenating in order:

1. Content of `source/system-prompt.md`
2. If engram in `$ADDONS`: append content of `source/engram-protocol.md`
3. If sdd in `$ADDONS`: append content of `source/sdd-orchestrator.md`
4. If `$INCLUDE_PROFILE` is yes: append content of `~/.claude/user-profile.md`

Write the result to the destination system prompt path from `agents.yaml`.

---

**For Kiro:**

Write individual steering files instead of a single composed prompt. Each file needs YAML frontmatter at the very top (no blank lines before it).

**`~/.kiro/steering/daimon.md`** — always included:
```
---
inclusion: always
---
[content of source/system-prompt.md]
[if $INCLUDE_PROFILE: append content of ~/.claude/user-profile.md]
```

**`~/.kiro/steering/engram.md`** — only if engram in `$ADDONS`, always included:
```
---
inclusion: always
---
[content of source/engram-protocol.md]
```

**`~/.kiro/steering/sdd-orchestrator.md`** — only if sdd in `$ADDONS`, auto-included:
```
---
inclusion: auto
name: sdd-orchestrator
description: SDD workflow orchestrator. Include when the user invokes SDD commands or asks about spec-driven development.
---
[content of source/sdd-orchestrator.md]
```

Create `~/.kiro/steering/` if it doesn't exist.

---

### Step 6 — Copy files

**For Claude Code, Cursor, and Codex (skills only):**

For each selected addon, copy the corresponding source files to the destination paths from `agents.yaml`:

**skills** (always copy core skills: project-init, whoami):
- `source/skills/project-init/` → `[skills_dir]/project-init/`
- `source/skills/whoami/` → `[skills_dir]/whoami/`

**skills addon** (if selected):
- `source/skills/chained-pr/` → `[skills_dir]/chained-pr/`
- `source/skills/cognitive-doc-design/` → `[skills_dir]/cognitive-doc-design/`
- `source/skills/work-unit-commits/` → `[skills_dir]/work-unit-commits/`

**sdd addon** (if selected, Claude Code and Cursor only):
- `source/agents/` → `[agents_dir]/`
- `source/commands/` → `[commands_dir]/`

**output-styles addon** (if selected, Claude Code only):
- `source/output-styles/` → `[output_styles_dir]/`
- After copying, read the `name` field from the frontmatter of each installed output style file.
  - If there is only one output style: automatically set it in `~/.claude/settings.json` as `"outputStyle": "{name}"`.
  - If there are multiple: ask the user which one to activate, then set it.
  - Update `settings.json` by merging — preserve all other keys. Use `jq` if available, otherwise read-modify-write as JSON.
  - If `settings.json` does not exist yet, create it with `{ "outputStyle": "{name}" }`.

Create destination directories if they don't exist.

---

**For Codex — SDD agents:**

Codex sub-agents are TOML files. Each `source/agents/*.md` must be converted:

For each file in `source/agents/*.md` (only if sdd in `$ADDONS`):
1. Parse the YAML frontmatter to extract `name` and `description`
2. Read the body content (everything after the closing `---` of the frontmatter)
3. Write `~/.codex/agents/{name}.toml`:
```toml
name = "{name from frontmatter}"
description = "{description from frontmatter}"
developer_instructions = """
{body content of the markdown file}
"""
```

Create `~/.codex/agents/` if it doesn't exist.

Note: commands are not installed for Codex — the sdd-orchestrator in AGENTS.md already covers those meta-commands.

---

**For Kiro:**

Kiro agents are JSON files with a `prompt` field pointing to a markdown file via `file://` URI.
Skill and agent markdown files are copied to `~/.kiro/agents/prompts/`, then a JSON wrapper is created at `~/.kiro/agents/`.

**Core skills** (always install: project-init, whoami):

For each skill in `[project-init, whoami]`:
1. Copy `source/skills/{skill}/SKILL.md` → `~/.kiro/agents/prompts/{skill}.md`
2. Read the `name` and `description` fields from the frontmatter of `SKILL.md`
3. Write `~/.kiro/agents/{skill}.json`:
```json
{
  "name": "{name from frontmatter}",
  "description": "{description from frontmatter}"
  "prompt": "file://{absolute path to ~/.kiro/agents/prompts/{skill}.md}"
}
```

**skills addon** (if selected): apply the same process for `chained-pr`, `cognitive-doc-design`, `work-unit-commits`.

**sdd addon** (if selected):

*Agents* — for each file in `source/agents/*.md`:
1. Copy to `~/.kiro/agents/prompts/{agent}.md`
2. Read `name` and `description` from frontmatter
3. Write `~/.kiro/agents/{agent}.json` with the same JSON structure above

*Commands* — install as steering files with `inclusion: manual`:
For each file in `source/commands/*.md`:
1. Read its content
2. Write to `~/.kiro/steering/commands/{command}.md` with prepended frontmatter:
```
---
inclusion: manual
---
[original content]
```

Create `~/.kiro/agents/`, `~/.kiro/agents/prompts/`, and `~/.kiro/steering/commands/` if they don't exist.

---

### Step 8 — Done

Report what was installed:

```
✓ Backup         → ~/.agentica/backup/{timestamp}/
✓ System prompt  → [destination path]
✓ Skills         → [destination path] (N skills)
✓ Agents (sdd)   → [destination path] (N agents)    ← if sdd
✓ Commands (sdd) → [destination path] (N commands)  ← if sdd
✓ Output styles  → [destination path]               ← if output-styles
✓ outputStyle    → ~/.claude/settings.json          ← if output-styles + Claude Code

Agentica instalado para [AGENT].
Reiniciá tu agente para que tome los cambios.
Para revertir: /uninstall
```

## Agent path reference

Read `agents.yaml` at the repo root to resolve all destination paths. Do not hardcode paths.

### Claude Code / Cursor

| Key in agents.yaml | Description |
|--------------------|-------------|
| `system_prompt`    | Destination for the final composed system prompt |
| `skills`           | Destination for skill directories |
| `agents`           | Destination for sub-agent files (sdd) |
| `commands`         | Destination for slash command files (sdd) |
| `output_styles`    | Destination for output style files |

### Kiro

| Key in agents.yaml  | Description |
|---------------------|-------------|
| `steering`          | Destination for steering `.md` files (system prompt, engram, sdd-orchestrator, commands) |
| `agents`            | Destination for agent JSON wrapper files |
| `agent_prompts`     | Destination for agent markdown content files (referenced via `file://` from JSON wrappers) |

### Codex

| Key in agents.yaml | Description |
|--------------------|-------------|
| `system_prompt`    | Destination for the final composed `AGENTS.md` |
| `skills`           | Destination for skill directories (direct copy, same format) |
| `agents`           | Destination for SDD sub-agent `.toml` files |
