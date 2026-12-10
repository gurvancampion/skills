---
name: review-pr
description: Review a GitLab MR or GitHub PR with code-review and ponytail-review, then draft and publish inline comments after approval.
disable-model-invocation: true
metadata:
  version: "2026.12.04"
---

# Review a PR

Review an open PR or MR with `code-review` and `ponytail-review`, deduplicate findings against existing threads, draft concise inline comments and wait for approval before publishing them as one review. Done when approved comments are published and step 6's report is given, or when the user closes the review without posting. Work files live in `/tmp/review-pr-<id>/`, where `<id>` is the PR or MR number.

> **Prerequisite.** The platform's CLI, logged in. The PR or MR URL, or `git remote get-url origin`, tells the platform. Read [gitlab](references/gitlab.md) or [github](references/github.md) for every platform command below. When the CLI is missing or logged out, tell the user and stop.

> **Override.** An explicit user instruction wins over this skill.

## 1. Load PR context and existing threads

| Need | Source |
|------|--------|
| Target PR or MR | The URL or number the user passed, or the open PR or MR for the current branch |
| Metadata and CI status | Platform command from the reference file, capturing title, description, source and target branches, head SHA and CI status |
| Logged-in user | Platform command, so you can separate your own threads from other reviewers |
| Existing discussions | Platform command listing every thread, author, file path, line and resolution state |
| Review language | The PR or MR title, description, commits and existing comments, then `AGENTS.md` or `CONTRIBUTING.md`. Keep this language for drafted comments even when the user prompted in another language |

Done when you have the source and target branches, the head SHA, the CI status, every existing discussion and the review language.

## 2. Check out the head commit cleanly

1. Run `git fetch origin <target> <source>`. When the PR comes from a fork or `<source>` is not on `origin`, fetch the PR ref using the platform command.
2. Confirm whether `HEAD` equals `<head_sha>` (`git rev-parse HEAD`). When it does not, create a detached worktree at `/tmp/review-pr-<id>/head-tree` with `git worktree add --detach /tmp/review-pr-<id>/head-tree <head_sha>` and run every file read, search and git command inside it. Leave the user's checkout untouched, and pass the worktree path and exact `<base>...<head_sha>` range to any sub-agent you spawn.
3. Record the merge base (`git merge-base origin/<target> <head_sha>`), the commit list (`git log <base>..<head_sha> --oneline`) and the changed files (`git diff --stat <base>...<head_sha>`).

Done when every file you read comes from `<head_sha>`, `<base>` resolves and `git diff <base>...<head_sha>` is non-empty.

## 3. Run both reviews

Invoke `code-review` and `ponytail-review` when they are installed. When either skill is missing, apply its checks directly from the steps below.

1. **Standards and spec (`code-review`).** Run the Standards and Spec axes in parallel sub-agents with fresh contexts against `<base>...<head_sha>`. Feed the Standards sub-agent the repo's documented standards (`AGENTS.md`, `CONTRIBUTING.md`, `UNIT_TESTS.md`, `AUTHENTICATION.md` and ADRs) plus the Fowler smell baseline. Feed the Spec sub-agent the linked issue or PR description. Skip the Spec sub-agent when no originating spec exists, and note any unrelated commits bundled in the branch. Keep both axes separate in the report.
2. **Connected-code quality (`ponytail-review`).** Read the full diff, then trace callers, callees, schemas, migrations, UI components and tests inside the head checkout. State the assumed load from the repo, verify each finding against a concrete input or execution path, and check bugs, risk, scale, missing tests, speed and lean simplifications.
3. Present both reports in full in the conversation. Record any checks you could not run locally (such as unit tests when `node_modules` is missing) under `Not checked` next to the CI status from step 1.

Done when both reports are verified against `<head_sha>` and shown to the user.

## 4. Draft inline comments and wait for approval

Draft the review comments right after the review reports, using the review language from step 1. When both reviews find nothing to flag, skip drafting and move to step 6.

1. **Deduplicate against existing threads.** Skip findings another reviewer already covered completely. When your review adds a concrete missing detail or fix to another reviewer's thread, draft a reply to that discussion ID instead of opening a duplicate thread.
2. **Verify every anchor line.** Inspect `git diff -U3 <base>...<head_sha>` and confirm every inline comment targets a line present in the diff (new-side line, removed-side old-line or file-level comment when no hunk line fits).
3. **Stay inline.** Draft only inline diff comments and replies to existing threads. Leave out general top-level summary comments unless the user asks for one or a blocking issue cannot attach to any changed file.
4. **Format concisely.** State the concrete problem and minimal fix for each must-fix and should-fix item without a prefix. Start every nice-to-have or optional comment with `Suggestion :` in French or `Suggestion:` in English.
5. **Present for approval.** List every numbered draft with its exact target (`path:line`, removed `path:old-line` or reply thread ID), its kind (fix, suggestion or reply) and its exact body. Stop and wait for explicit user approval before posting. When the user requests edits, deletions, translation or extra thread replies, update the draft and ask again.

Done when every drafted comment is deduplicated, anchored on a verified diff line or thread ID, and approved by the user.

## 5. Publish the approved review

Publish only the comments the user approved, using the commands in [gitlab](references/gitlab.md) or [github](references/github.md).

1. Write each comment body to its own file under `/tmp/review-pr-<id>/` with a single-quoted heredoc (`<< 'EOF'`), so backticks and `$` pass literally without shell expansion.
2. Publish all inline comments as one batched review so the author receives a single notification. Fall back to individual comments only when the platform or CLI does not support batched drafts, or when the user asks.
3. On GitLab, list your pending drafts first so stale drafts from earlier sessions are not published with this review.
4. Verify the published review after posting (comment count, file paths, lines and non-empty bodies).
5. Remove `/tmp/review-pr-<id>/` and any detached worktree created in step 2 (`git worktree remove --force /tmp/review-pr-<id>/head-tree`).

Done when every approved comment is live and verified on the PR or MR, and temporary files and worktrees are removed.

## 6. Report

Return the PR or MR URL, the published comments and thread replies with their `path:line` or link, the choices made without the user (such as skipped duplicates, language choice or worktree cleanup), and anything left unverified or waiting for the user (such as formally approving or requesting changes, since this skill does not approve or merge).

## Rules

- Wait for explicit user approval before posting, editing or deleting any PR or MR comment.
- Keep the user's checkout clean and unchanged by reading from a detached worktree whenever `HEAD` differs from `<head_sha>`.
- Cite exact file paths and line numbers from `<head_sha>` for every finding.
- Separate verified findings from unverified checks and CI state.
