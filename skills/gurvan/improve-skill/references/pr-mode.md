# PR mode

The draft PR is the review gate, so every Accepted row is applied and a human merges or closes it. Done when the draft PR is open, or the run reports why none was needed.

1. **Target repo.** Use the repo the request names. Otherwise use the repo behind the touched skills (`readlink -f`, then `git -C <dir> remote get-url origin`). When skills come from several repos, open one PR per repo. A skill no repo owns, such as a plugin cache copy, is copied into the target repo's skill folder first, following its layout.
2. **Nothing new.** With no Accepted rows, open no PR and return the report. Read the open PRs from earlier runs (`gh pr list --search 'improve-skill in:title'`) and drop each row one of them already carries.
3. **Branch.** Work in a fresh worktree from the up-to-date default branch, on `improve-skill/<YYYY-MM-DD>`. The user's checkout stays as it is.
4. **Edits.** Apply every remaining Accepted row as step 5 of `SKILL.md` describes, then run the checks the repo's `README.md`, `AGENTS.md` or `package.json` names. A failing check is fixed or its row moves to Rejected with the reason.
5. **Privacy.** The repo may be public. Skill text, commits and the PR body carry no secrets, tokens, customer or client names, private URLs or home paths. Evidence is paraphrased.
6. **Publish.** One conventional commit per skill, such as `fix(<skill>): <lesson>` or `feat(<skill>): add <skill>`. Push the branch and open the PR with `gh pr create --draft`, or the platform's equivalent. The body holds the sessions read (tool, project, date range), the full Accepted / Rejected / Backlog report, and the checks run with their results.

The run never merges, never pushes to the default branch and never marks the PR ready for review.
