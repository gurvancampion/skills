---
name: review-pr
description: Use when reviewing an open GitLab MR or GitHub PR (by URL, number, or current branch) with open-code-review (ocr) in delegation mode and optional ponytail-review checks, then drafting and publishing inline comments after approval.
metadata:
  version: "2026.12.19"
---

# Review a PR

Review an open PR or MR with `ocr` (`open-code-review` in delegation mode) as the main review engine, then check connected code for bugs and risk using `ponytail-review` when installed or directly otherwise. Deduplicate findings against existing threads, draft concise inline comments and wait for approval before publishing them as one review. Done when approved comments are published and step 6's report is given, or when the user closes the review without posting. Work files live in `/tmp/review-pr-<id>/`, where `<id>` is the PR or MR number.

> **Prerequisite.** The platform CLI logged in (`glab` or `gh`), and `ocr` (`open-code-review`, install with `npm install -g @alibaba-group/open-code-review`, no OCR LLM key needed in delegation mode). The PR or MR URL, or `git remote get-url origin`, tells the platform. Read [gitlab](references/gitlab.md) or [github](references/github.md) for every platform command below. Record `ocr --version`. When either CLI is missing, unsupported or logged out, tell the user and stop.

> **Override.** An explicit user instruction wins over this skill.

## 1. Load PR context and existing threads

| Need | Source |
|------|--------|
| Target PR or MR | The URL or number the user passed, or the open PR or MR for the current branch |
| Metadata and CI status | Platform command from the reference file, capturing title, description, source and target branches, head SHA and CI status |
| Logged-in user | Platform command, so you can separate your own threads and prior reviews from other reviewers |
| Existing discussions | Platform command listing every thread, author, file path, line, resolution state and outdated state |
| Review language | The PR or MR title, description, commits and existing comments, then `AGENTS.md` or `CONTRIBUTING.md`. Keep this language for drafted comments even when the user prompted in another language |

Done when you have the source and target branches, the head SHA, the CI status, every existing discussion and the review language.

## 2. Check out the head commit and select the range

1. Run `git fetch origin <target> <source>`. When the PR comes from a fork or `<source>` is not on `origin`, fetch the PR ref using the platform command.
2. Confirm whether `HEAD` equals `<head_sha>` (`git rev-parse HEAD`). When it does not, create a detached worktree at `/tmp/review-pr-<id>/head-tree` with `git worktree add --detach /tmp/review-pr-<id>/head-tree <head_sha>` and run every file read, search, git and `ocr` command inside it. Leave the user's checkout untouched.
3. Compute the merge base (`git merge-base origin/<target> <head_sha>`) and select `<range_start>`:
   - On a first review, or after a force-push where your previous reviewed SHA is not an ancestor of `<head_sha>`, set `<range_start>` to `<base>` and review `<base>...<head_sha>`.
   - On a follow-up review where your previous reviewed SHA is an ancestor of `<head_sha>`, set `<range_start>` to `<previous_sha>` and review `<previous_sha>..<head_sha>`, then separately verify every prior finding and thread against `<head_sha>` (including resolved threads, because `isOutdated` is not proof of a fix).
4. Record the commit list (`git --no-pager log <range_start>..<head_sha> --oneline`) and changed files (`git --no-pager diff --stat <range_start>...<head_sha>`).

Done when every file you read comes from `<head_sha>`, `<range_start>` resolves and the diff for the selected range is non-empty.

## 3. Run the review

Use `ocr` in delegation mode as the main review engine, then check connected code and repository conventions. Review only, without editing files or executing PR-controlled scripts.

1. **Run `ocr` in delegation mode.** Run inside the head checkout to triage files and resolve per-file review rules:

   ```bash
   ocr delegate preview --from <range_start> --to <head_sha> --format json
   ocr delegate rule --from <range_start> --to <head_sha> --format json <reviewable_paths...>
   ```

   `ocr delegate preview --format json` returns `.reviewable_files[].path` and `.excluded_files`. `ocr delegate rule --format json` groups results under `.groups[]`, each with `pattern`, `files` and `rule`. Apply every returned per-file rule, skipping checks the repository's linter or typechecker already enforces. Inspect `excluded_files` as well so changed tests, migrations, configs and docs stay in scope for step 3.2 (OCR excludes tests and Markdown by default).
2. **Connected-code quality and conventions.** If `ponytail-review` is installed, invoke it for this pass. Otherwise perform these checks directly. Read the full diff, then trace callers, callees, schemas, migrations, UI components and tests inside the head checkout. Discover the repository's conventions from `AGENTS.md`, `CONTRIBUTING.md`, ADRs and any standards docs they link to, and check them alongside the PR description or linked issue to catch convention breaches and scope drift. State the assumed load from the repository, verify each finding against a concrete input or execution path, and check bugs, risk, scale, missing tests, speed and lean simplifications. For risky boundary changes, state the load-bearing safety fact and whether it is proven or unproven.
3. **Report coverage and findings.** For each finding, cite the observed failure and its source or explain the inference from code. Present the full review report in the conversation, including `ocr --version`, file coverage (every changed path marked reviewed or skipped with a reason), and `Not checked` next to the CI status from step 1.

Done when every changed path is accounted for, every finding is verified against `<head_sha>`, and the review report is shown to the user.

## 4. Draft inline comments and wait for approval

Draft the review comments right after the review report, using the review language from step 1. When the review finds nothing to flag, skip drafting and move to step 6.

1. **Deduplicate against existing threads.** Skip findings another reviewer already covered completely. When your review adds a concrete missing detail or fix to an existing thread, draft a reply to that thread ID instead of opening a duplicate thread. Before raising an issue again, read intervening commits and owner decisions. Respect deliberate changes. If intent is unclear, ask once. Propose reopening only with evidence that the current head still violates the agreed behaviour.
2. **Verify every anchor line.** Inspect `git --no-pager diff --no-ext-diff --no-textconv --no-color -U3 <base>...<head_sha>` and confirm every inline comment targets a line present in the diff (new-side line, removed-side old-line or file-level comment when no hunk line fits).
3. **Stay inline.** Draft only inline diff comments and replies to existing threads. Leave out general top-level summary comments unless the user asks for one or a blocking issue cannot attach to any changed file.
4. **Format concisely.** State the concrete problem and minimal fix for each must-fix and should-fix item without a prefix. Start every nice-to-have or optional comment with `Suggestion :` in French or `Suggestion:` in English. Run the `unslop` skill over every drafted comment when installed, or read its `SKILL.md` when it cannot be invoked. Without `unslop`, keep every comment concise and plain, with no AI filler.
5. **Present for approval.** List every numbered draft with its exact target (`path:line`, removed `path:old-line` or reply thread ID), its kind (fix, suggestion, reply or reopen) and its exact body. Stop and wait for explicit user approval before posting. When the user requests edits, deletions, translation or extra thread replies, update the draft and ask again.

Done when every drafted comment is deduplicated, concise, anchored on a verified diff line or thread ID, and approved by the user.

## 5. Publish the approved review

Publish only the comments the user approved, using the commands in [gitlab](references/gitlab.md) or [github](references/github.md).

1. **Recheck remote head.** Fetch the current remote head SHA right before posting. When it differs from `<head_sha>`, stop without publishing stale comments, report the new head SHA and offer to re-anchor.
2. Write each comment body to its own file under `/tmp/review-pr-<id>/` with a single-quoted heredoc (`<< 'EOF'`), so backticks and `$` pass literally without shell expansion.
3. Publish all inline comments as one batched review so the author receives a single notification. Fall back to individual comments only when the platform or CLI does not support batched drafts, or when the user asks.
4. On GitLab, list your pending drafts first so stale drafts from earlier sessions are not published with this review.
5. Verify the published review after posting (comment count, file paths, lines and non-empty bodies).
6. Remove `/tmp/review-pr-<id>/` and any detached worktree created in step 2 (`git worktree remove --force /tmp/review-pr-<id>/head-tree`).

Done when every approved comment is live and verified on the PR or MR, and temporary files and worktrees are removed.

## 6. Report

Return the PR or MR URL, `ocr --version`, the published comments and thread replies with their `path:line` or link, the choices made without the user (such as skipped duplicates, language choice, incremental range or worktree cleanup), and anything left unverified or waiting for the user (such as formally approving or requesting changes, since this skill does not approve or merge).

## Rules

- Review only. Make no repository edits, commits or pushes, and never execute PR-controlled scripts.
- Wait for explicit user approval before posting, editing, reopening or deleting any PR or MR comment.
- Keep the user's checkout clean and unchanged by reading from a detached worktree whenever `HEAD` differs from `<head_sha>`.
- Cite exact file paths and line numbers from `<head_sha>` for every finding.
- Separate verified findings from unverified checks and CI state.
