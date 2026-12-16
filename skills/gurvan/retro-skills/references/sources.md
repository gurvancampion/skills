# Sources

Where agent tools keep their sessions. Run on the machine or host that holds the transcripts, since a cloud routine cannot read local session files. Check which exist on this machine (`ls`, `command -v`) before asking the user, and ask for any tool, bot or remote host not listed here. Layouts change between versions, so trust what you find over this table.

| Tool | Sessions | List recent |
|---|---|---|
| Claude Code | `~/.claude/projects/<cwd with / and . as ->/<session-id>.jsonl`, subagents in `<session-id>/subagents/` | `ls -t ~/.claude/projects/<slug>/*.jsonl \| head` |
| Cursor | `~/.cursor/projects/<workspace-slug>/agent-transcripts/`, as `<id>.jsonl`, `<id>/<id>.jsonl` or `<parent>/subagents/<child>.jsonl` | `ls -t` on those three globs |
| Codex | `~/.codex/sessions/YYYY/MM/DD/rollout-*.jsonl` | `find ~/.codex/sessions -name '*.jsonl' -mtime -7` |
| OpenCode | Local SQLite database (`~/.local/share/opencode/opencode.db`) or the CLI | `opencode session list` (current project only) and `opencode session export <id>`. For cross-project scans or large sessions where export truncates, query `~/.local/share/opencode/opencode.db` read-only |
| Paseo | Agents run by its daemon, each with its provider's own transcript | `paseo ls --all --json` (`--global` across projects), then `paseo logs <id> --json`. Deduplicate Claude Code and OpenCode agents already read from their own stores, keeping `paseo logs` for providers without local transcript files |
| A bot or harness (Hermes, Slack, Discord, Telegram, custom) | The session log, database or transcript folder its config names | Check the harness config or session CLI first, and ask the user when neither says |

## Picking sessions

- Match a session to a project by its folder slug or the `cwd` field in its first lines.
- Match it to a skill with `grep -lE '<skill-name>/SKILL\.md|"skill":"<skill-name>"'` over the candidate files.
- Read the first user message to know what the session was for before reading the rest.
- **Large JSONL files.** Extract the user and assistant text and the tool calls with `jq`, and skip base64 blobs and file dumps.
