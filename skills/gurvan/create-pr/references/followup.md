# Follow-up on review feedback and rebasing

Use this reference when an open PR or MR already has review comments to address, needs a rebase onto an updated target branch, or sits in a stack of dependent PRs.

## 1. Triage unresolved threads

1. Fetch the PR metadata and every unresolved discussion thread using the platform command in [gitlab](gitlab.md) or [github](github.md).
2. Group threads by file and decision: clear fixes, items that need clarification, and comments already obsolete on the current head.
3. Ask the user before declining a reviewer's request or expanding scope beyond the PR.

## 2. Apply fixes

1. Commit fixes on top of the reviewed branch as normal commits named after what they fix, keeping reviewed commits intact.
2. Run the project checks covering the touched packages and record the results.
3. Before pushing, run `git fetch origin '<branch>'` and `git merge-base --is-ancestor 'origin/<branch>' HEAD`. If the remote has commits you lack, read them, reconcile the changes, drop duplicate fixes and rerun checks.
4. Push with `git push origin '<branch>'`. If the branch advances, repeat step 3. Use section 3 only for an authorized rebase or restack.

## 3. Rebase and restack

1. Fetch the remote target and branch with `git fetch origin '<target>' '<branch>'`. Reconcile any missing branch commits before rewriting. Record the reviewed remote SHA with `git rev-parse 'origin/<branch>'`.
2. Back up the current head before rebasing: `bk="backup/<slug>-$(date +%Y%m%d%H%M%S)"; git branch "$bk" HEAD`.
3. Rebase onto the updated target: `git rebase 'origin/<target>'`.
4. For a stacked child PR whose base PR was rebased or merged, restack only the child's own commits onto the new base: `git rebase --onto '<new-base>' '<old-base>' '<child-branch>'`.
5. Resolve lockfile or generated-file conflicts by regenerating them with the repository's package manager or build command.
6. Re-run the affected checks after the rebase, then push with `git push '--force-with-lease=refs/heads/<branch>:<reviewed-sha>' origin '<branch>'`.

## 4. Reply, resolve and verify

1. Reply to each addressed thread with the commit SHA and a one-line summary of the change.
2. Resolve threads only when the fix is pushed and verified, or when the user asks. On GitLab, pass the MR number first and the discussion ID second (`glab mr note resolve <iid> <discussion-id>`).
3. Update the PR description when behaviour, evidence or the stacked base changed.
4. Check the latest CI pipeline status on the new head SHA and report the pushed SHA, addressed threads, skipped items and backup branch.
