# GitLab

Commands for a repository whose remote is on GitLab, where a PR is a merge request (MR). Pass `<iid>` as a positional argument (`glab` has no `--mr` flag), and pass `-R <group/project>` when targeting another repository.

| Need | Command |
|------|---------|
| Login | `glab auth status` |
| MR metadata and SHAs | `glab mr view <iid> -F json`, fields `title`, `description`, `source_branch`, `target_branch`, `diff_refs.head_sha`, `diff_refs.base_sha` and `web_url` |
| Open MR for current branch | `glab mr view -F json` |
| Recheck remote head SHA | `glab mr view <iid> -F json \| jq -r '.diff_refs.head_sha'` |
| CI pipeline status | `GLAB_NO_PROMPT=1 glab ci get --merge-request <iid> -F json`, fields `id`, `status` and `web_url`. This exits 0 on failure, so always read `.status` |
| Logged-in user | `glab api user`, field `username` |
| Existing discussions | `glab mr note list <iid> -F json \| jq '. // []'` |
| Fetch MR ref from a fork | `git fetch origin merge-requests/<iid>/head` |

`glab mr note list -F json` returns `null` when there are no discussions, so guard every `jq` pipeline with `. // []`.

## Publish as one batched review

Check for leftover drafts before creating new ones, because `glab mr note draft publish` sends every pending draft you have on that MR:

```bash
glab mr note draft list <iid> -F json | jq '. // []'
```

Write each comment body to a file under `/tmp/review-pr-<iid>/` with a single-quoted `'EOF'` heredoc, then create each pending draft:

```bash
DIR="/tmp/review-pr-<iid>"
mkdir -p "$DIR"

cat > "$DIR/01.md" << 'EOF'
Concrete problem and minimal fix with `inline code` and `$vars`.
EOF

# Diff comment on a new-side line (or range --line 10:15, removed line --old-line 7, or file-level without --line)
glab mr note draft create <iid> --file path/to/file.ts --line 42 -m "$(cat "$DIR/01.md")"

# Reply to an existing discussion thread (8+ char prefix or full ID, mutually exclusive with --file)
glab mr note draft create <iid> --reply abc12345 -m "$(cat "$DIR/02.md")"
```

Inspect pending drafts before publishing, then publish them in one review (`--yes` is required without a TTY):

```bash
glab mr note draft list <iid> -F json | jq '. // [] | .[] | {id, path: .position.new_path, line: .position.new_line, len: (.note | length)}'
glab mr note draft publish <iid> --yes
```

Pass `--reviewer-state requested_changes` or `--reviewer-state reviewed` only when the user explicitly asks to set a review state.

## Individual comment fallback and thread reopening

When `glab mr note draft` is unavailable or the user asks for immediate individual comments, use `glab mr note create` with the same file-backed body pattern:

```bash
glab mr note create <iid> --file path/to/file.ts --line 42 -m "$(cat "$DIR/01.md")"
glab mr note create <iid> --reply abc12345 -m "$(cat "$DIR/02.md")"
```

When the user approves reopening a resolved thread whose bug still applies on `<head_sha>`, pass the MR IID first and the discussion ID second:

```bash
glab mr note reopen <iid> abc12345
```

## Verify after publishing

Confirm every note landed with its expected path, line and non-empty body:

```bash
glab mr note list <iid> -F json | jq --arg user "<username>" \
  '[(. // [])[] | {id: .id[0:8], notes: [.notes[] | select(.author.username == $user) | {id, path: .position.new_path, line: .position.new_line, len: (.body | length)}]} | select(.notes | length > 0)]'
```
