---
name: session-handoff
description: >-
  Use when the user asks to resume, handoff, continue, or check a conversation
  synced from another machine ("接续另一台机器的会话", "继续另一台电脑的工作",
  "看看同步过来的对话", "resume session from other machine"), or asks to push/sync
  the current Antigravity session to Google Drive ("上传当前会话", "同步当前对话").
---

# Cross-Machine Session Handoff (`agy-sync`)

This skill connects Antigravity 2.0 Desktop to your local `agy-sync` cache (`~/.local/share/agy-sync/`) so you can resume work from another Ubuntu machine with minimal token cost.

## Resuming a Synced Session

1. List available remote sessions matching the current workspace first:
   ```bash
   /home/pc/WS/agy-sync/.venv/bin/agy-sync list --remote --workspace "<current_workspace_path>" --limit 5 --json
   ```
   If `remote` is empty for the current workspace, re-run without `--workspace` to show all recent synced sessions.
2. If there is only **one** obvious recent session and the user asked to continue the latest work, read its `handoff_path` directly with `read_file`.
3. If there are **multiple** sessions, present a numbered list showing `[source_machine] title (updated_at, workspace_paths)` and ask the user which number to load.
4. **Token hygiene**: Always load `handoff.md` first. Only read `transcript_path` (`transcript.jsonl`) with `StartLine`/`EndLine` if the user asks for specific details missing from `handoff.md`.
5. Once `handoff.md` is read, briefly summarize where the other machine left off and ask how the user wants to proceed (or continue directly if the next step is obvious).

## Uploading the Current Session

When the user asks to upload or force-sync the current conversation immediately:
```bash
/home/pc/WS/agy-sync/.venv/bin/agy-sync push <conversation_id>
```
If `<conversation_id>` is unknown, run `/home/pc/WS/agy-sync/.venv/bin/agy-sync push` to sync recent changed local conversations.
