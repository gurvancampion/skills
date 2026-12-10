# GitHub

Commands for a repository whose remote is on GitHub. In `gh api` calls, `{owner}` and `{repo}` resolve from the current git remote or `GH_REPO`. Pass `-R <owner/repo>` to `gh pr` commands when targeting another repository.

| Need | Command |
|------|---------|
| Login | `gh auth status` |
| PR metadata and head SHA | `gh pr view <number> --json number,title,body,baseRefName,headRefName,headRefOid,url,isCrossRepository` |
| Open PR for current branch | `gh pr view --json number,title,body,baseRefName,headRefName,headRefOid,url,isCrossRepository` |
| CI checks | `gh pr checks <number>` |
| Logged-in user | `gh api user --jq .login` |
| Existing inline review comments | `gh api --paginate "repos/{owner}/{repo}/pulls/<number>/comments" --jq '.[] \| {id, in_reply_to_id, user: .user.login, path, line, original_line, side, body}'` |
| Existing top-level comments | `gh pr view <number> --json comments --jq '.comments[] \| {author: .author.login, body}'` |
| Fetch PR ref from a fork | `git fetch origin pull/<number>/head` |

## Publish inline comments as one batched review

Write each comment body to a file under `/tmp/review-pr-<number>/` with a single-quoted `'EOF'` heredoc, then assemble `/tmp/review-pr-<number>/review.json` with a script so backticks, quotes and newlines are JSON-encoded cleanly:

```json
{
  "commit_id": "<head_sha>",
  "event": "COMMENT",
  "comments": [
    {
      "path": "path/to/file.ts",
      "line": 42,
      "side": "RIGHT",
      "body": "Concrete problem and minimal fix."
    }
  ]
}
```

- Set `"side": "LEFT"` for a removed line, and add `"start_line"` and `"start_side"` for a multi-line range.
- Keep `"event": "COMMENT"` unless the user explicitly asks for `"REQUEST_CHANGES"`.
- For a file-level comment that cannot anchor on a diff line, post it separately to `repos/{owner}/{repo}/pulls/<number>/comments` with `"subject_type": "file"`, because the batched reviews endpoint expects line anchors.

Submit the batched review:

```bash
gh api --method POST "repos/{owner}/{repo}/pulls/<number>/reviews" \
  --input /tmp/review-pr-<number>/review.json
```

## Reply to existing review threads

GitHub's batched review endpoint opens new threads only. Post each approved reply to another reviewer's thread using the root comment ID (the comment in that thread where `in_reply_to_id` is `null`):

```bash
gh api --method POST "repos/{owner}/{repo}/pulls/<number>/comments/<root-comment-id>/replies" \
  -F "body=@/tmp/review-pr-<number>/reply-01.md"
```

Using `-F "body=@<file>"` reads the file directly without shell interpolation.

## Verify after publishing

Confirm every comment landed with its expected path, line and non-empty body:

```bash
gh api --paginate "repos/{owner}/{repo}/pulls/<number>/comments" \
  | jq -s --arg user "<login>" '[(add // [])[] | select(.user.login == $user) | {id, path, line, len: (.body | length)}]'
```
