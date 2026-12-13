# GitHub

Commands for a repository whose remote is on GitHub. In `gh api` calls, `{owner}` and `{repo}` resolve from the current git remote or `GH_REPO`. Pass `-R <owner/repo>` to `gh pr` commands when targeting another repository.

| Need | Command |
|------|---------|
| Login | `gh auth status` |
| PR metadata and head SHA | `gh pr view <number> --json number,title,body,baseRefName,headRefName,headRefOid,url,isCrossRepository` |
| Open PR for current branch | `gh pr view --json number,title,body,baseRefName,headRefName,headRefOid,url,isCrossRepository` |
| Recheck remote head SHA | `gh pr view <number> --json headRefOid --jq .headRefOid` |
| CI checks | `gh pr checks <number>` |
| Logged-in user | `gh api user --jq .login` |
| Existing top-level comments | `gh pr view <number> --json comments --jq '.comments[] \| {author: .author.login, body}'` |
| Fetch PR ref from a fork | `git fetch origin pull/<number>/head` |

## Read existing review threads

Use GraphQL instead of `gh pr view --comments` or REST `pulls/<n>/comments`, because only GraphQL exposes `isResolved`, `isOutdated` and thread node IDs:

```bash
OWNER="<owner>"; NAME="<repo>"
gh api graphql --paginate -F number="<number>" -f owner="$OWNER" -f name="$NAME" -f query='
query($owner: String!, $name: String!, $number: Int!, $endCursor: String) {
  repository(owner: $owner, name: $name) {
    pullRequest(number: $number) {
      headRefOid
      reviewThreads(first: 100, after: $endCursor) {
        pageInfo { hasNextPage endCursor }
        nodes {
          id path line isResolved isOutdated viewerCanResolve
          comments(first: 100) {
            pageInfo { hasNextPage endCursor }
            nodes { id databaseId url body author { login } pullRequestReview { databaseId } }
          }
        }
      }
    }
  }
}'
```

When a thread has `comments.pageInfo.hasNextPage` set to `true`, fetch the remaining comments through `node(id: $thread) { ... on PullRequestReviewThread { comments(first: 100, after: $endCursor) { ... } } }` before acting.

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

## Reply to or reopen existing review threads

GitHub's batched review endpoint opens new threads only. Post each approved reply using the thread node ID returned by the GraphQL query above (`THREAD_ID`, not a comment or review ID):

```bash
gh api graphql -f thread="$THREAD_ID" -F "body=@/tmp/review-pr-<number>/reply-01.md" -f query='
mutation($thread: ID!, $body: String!) {
  addPullRequestReviewThreadReply(input: {pullRequestReviewThreadId: $thread, body: $body}) {
    comment { url }
  }
}'
```

Using `-F "body=@<file>"` reads the file directly without shell interpolation. When the user approves reopening a resolved thread whose bug still applies on `<head_sha>`, run:

```bash
gh api graphql -f thread="$THREAD_ID" -f query='
mutation($thread: ID!) {
  unresolveReviewThread(input: {threadId: $thread}) {
    thread { id isResolved }
  }
}'
```

## Verify after publishing

Confirm every comment landed with its expected path, line and non-empty body:

```bash
gh api --paginate "repos/{owner}/{repo}/pulls/<number>/comments" \
  | jq -s --arg user "<login>" '[(add // [])[] | select(.user.login == $user) | {id, path, line, len: (.body | length)}]'
```
