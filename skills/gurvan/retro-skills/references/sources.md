# Sources

Where agent tools keep their sessions. Run on the machine or host that holds the transcripts, since a cloud routine cannot read local session files. Check which exist on this machine (`ls`, `command -v`) before asking the user, and ask for any tool, bot or remote host not listed here. Layouts change between versions, so trust what you find over this table.

| Tool | Sessions | List recent |
|---|---|---|
| Claude Code | `~/.claude/projects/<cwd with / and . as ->/<session-id>.jsonl`, subagents in `<session-id>/subagents/`. Claude Code deletes inactive CLI transcripts after about 30 days by default. Check `cleanupPeriodDays` in `~/.claude/settings.json` for an override. | `ls -t ~/.claude/projects/<slug>/*.jsonl \| head` |
| Cursor | `~/.cursor/projects/<workspace-slug>/agent-transcripts/`, as `<id>.jsonl`, `<id>/<id>.jsonl` or `<parent>/subagents/<child>.jsonl` | `ls -t` on those three globs |
| Codex | `~/.codex/sessions/` and `~/.codex/archived_sessions/` | `find ~/.codex/sessions ~/.codex/archived_sessions -name 'rollout-*.jsonl'` where present. Filter by session date |
| OpenCode | Local SQLite database (`~/.local/share/opencode/opencode.db`) or the CLI | `opencode session list` (current project only) and `opencode session export <id>`. For cross-project scans or large sessions where export truncates, inspect the database read-only. Check which tables hold messages in scope (`session` and `message`, `session_v2` and `session_message` with `session_part` for assistant text and tool parts in newer sessions, or both) |
| Paseo | Use `~/.paseo/agents/*/*.json` as an index of provider session IDs and labels when available | `paseo ls --all --json` (`--global` across projects), then read the native provider transcript first. Use `paseo logs <id> --json` (one JSON object with an `items` array) for non-native or plugin providers without a local transcript store |
| A bot or harness (Hermes, Slack, Discord, Telegram, custom) | The session log, database or transcript folder its config names | Check the harness config or session CLI first, and ask the user when neither says |

## Picking sessions

- Deduplicate across stores and launchers by provider and provider session ID. Record the date range actually found and any missing or unreadable transcripts.
- Filter time windows by message timestamps (or `lastUserMessageAt`) rather than file `mtime` or launcher `updatedAt`, since metadata writes and bulk archiving touch older sessions.
- Match a session to a project by its folder slug or the `cwd` field in its first lines.
- Match it to a skill by how it was loaded, never by a grep over the whole file: a skill tool call naming it, a read of `<skill-name>/SKILL.md` in a tool call's arguments, or a slash command in a user message. Some harnesses (Codex among them) list every installed skill's path in the system or developer message, so a whole-file grep matches every session.
- Read the first user message to know what the session was for before reading the rest.
- **Large JSONL files.** Extract the user and assistant text and the tool calls with `jq`, and skip base64 blobs and file dumps.
