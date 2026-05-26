---
name: uninstall
description: "Uninstall agentica and restore previous state. Trigger: /uninstall, 'desinstalar agentica', 'revertir instalación'."
---

# uninstall — Agentica Uninstaller

## Purpose

Reverse a previous agentica installation by reading the backup manifest and restoring files to their original state.

## Steps

Execute each step in order. Wait for user input before proceeding.

---

### Step 1 — Find backups

Check if `~/.agentica/backup/` exists and list available backups ordered by date (newest first):

```
Backups disponibles:
  1. 2026-05-25T10-30-00  (más reciente)
  2. 2026-05-24T09-15-00
  ...
```

If no backups exist:
> No hay backups de agentica. Nada que revertir.

Stop.

---

### Step 2 — Select backup

If more than one backup exists, ask:
> ¿Qué backup querés restaurar? (default: el más reciente)

If only one exists, use it automatically and inform the user.

Read `manifest.yaml` from the selected backup. Show a summary:

```
Backup del {timestamp}
Agente: {agent}
Addons instalados: {addons}

Archivos a restaurar: N
Archivos nuevos a eliminar: N
```

Ask:
> ¿Confirmás la restauración?

Wait for explicit yes. If no, stop.

---

### Step 3 — Restore files

For each entry in `manifest.yaml`:

**If `backed_up: true`** — the file existed before agentica:
- Copy the backed up file from `~/.agentica/backup/{timestamp}/{relative_path}` back to its `destination`
- This restores what the user had before

**If `backed_up: false`** — the file was new (didn't exist before agentica):
- Delete the file at `destination`
- This leaves no trace of agentica

---

### Step 4 — Done

Report what was restored:

```
✓ Restaurados: N archivos
✓ Eliminados:  N archivos nuevos

Estado anterior restaurado para [AGENT].
Reiniciá tu agente para que tome los cambios.
```

Optionally ask:
> ¿Eliminamos el backup usado? (no afecta otros backups)
