---
name: whoami
description: "Build the user's personal profile. Trigger: /whoami, 'set up my profile', 'who am I', or when ~/.claude/user-profile.md does not exist."
---

# whoami — Personal Profile Setup

## Purpose

Generate `~/.claude/user-profile.md` with the user's role, background, strengths, and gaps so every session starts with the right depth and tone — no re-explaining needed.

## When to Run

- User types `/whoami`
- `~/.claude/user-profile.md` does not exist
- User says "update my profile" or "my role changed"

## Behavior

### Step 1 — Check existing profile

If `~/.claude/user-profile.md` exists:
- Read it and summarize what it says
- Ask: "Want to update it or keep it as is?"
- If keep → stop
- If update → continue with Step 2, pre-filling answers with existing values

### Step 2 — Run the questionnaire

Ask these questions ONE AT A TIME. Wait for each answer before continuing.

1. **Role**: What's your current role? (e.g. Senior Frontend Engineer, Tech Lead, CTO, indie dev)
2. **Background**: What's your technical background? Which areas do you know deeply?
3. **Current focus**: What are you mainly working on these days? (language, stack, domain)
4. **Strengths**: What do you consider your strongest technical areas?
5. **Gaps**: What are you still learning or where do you prefer more explanation?
6. **Language preference**: Do you prefer responses in English or Spanish? Any other preference?
7. **Communication style**: Do you prefer concise and direct, or more context and explanation?

### Step 3 — Generate the profile

Write `~/.claude/user-profile.md` with this structure:

```markdown
## Who I Am

- **Role**: {role}
- **Background**: {background}
- **Current focus**: {current_focus}

## Strengths

{strengths — bullet list}

## Still Learning

{gaps — bullet list}

## Communication Preferences

- **Language**: {language}
- **Style**: {style}
```

### Step 4 — Confirm

Tell the user where the file was saved and that it will be loaded automatically in every session via the CLAUDE.md global import.
