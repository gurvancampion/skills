# Body

When the repository has a PR template, keep its headings and fill them, adding a section below only where the template leaves room. Otherwise use the sections below with their headings as written.

**Say each fact once.** If the Summary or a diagram already explains a change, do not repeat it in a table or risk note. Aim for 15 to 30 lines on a small or medium PR, and at most 50 to 70 lines on a large cross-service PR. Let the diff carry helper names, line numbers and minor edits.

## Title

The repository's format from step 1, or Conventional Commits: `type(scope): subject`, imperative, under 70 characters. A squash-merge repository turns the title into the commit message.

## Required sections

```markdown
## Summary

<2 to 3 sentences: problem, what changed and why this approach>
<at most 3 short bullets for the main behaviour shifts, skipping symbol-by-symbol diff recaps>
<one compact visual from diagrams.md>
<what it closes, as a ticket key, a link or the platform's PR reference. When stacked, "Stacked on" and the base PR's reference>

## Evidence

<pairs and key test or command evidence, laid out as in evidence.md>

- Checks: <short pass/fail summary, 1 to 2 lines>
- Not verified: <real gap and reason, omit when everything was verified>

## Merge Danger

**Risk:** <two-way or one-way>, <local | module | service | cross-service | users>
```

**Checks.** When more than 3 commands ran, summarize the passing checks on 1 to 2 lines (`lint, typecheck, unit tests passed`) and place the full list of exact commands inside `<details><summary>Commands</summary>...</details>`. Keep any failing or skipped check visible outside `<details>`.

**Merge Danger.** Keep it to the single `**Risk:**` line for `two-way` changes with `local` or `module` blast radius (adding a short parenthetical only if non-obvious). Expand into separate `**Door:**` and `**Blast Radius:**` paragraphs only when the door is `one-way` or the blast radius is `service`, `cross-service` or `users`:

- **Door.** Two-way when a revert undoes it completely. One-way when it persists something a revert leaves behind: a migration, a changed stored format, sent messages or emails, a public API that consumers adopt, deleted data.
- **Blast radius.** Scan for consumers of a changed API or shared package, persisted data, config and environment variables, deployment order between services, feature flags, layout shift, mobile and narrow widths, performance on large data.

## Optional sections

Omit every optional section by default. Add at most one or two only when they answer a reviewer question that `Summary` does not already cover:

| Section | When | Shape |
|---------|------|-------|
| Change map | Multi-module PR moving responsibility across boundaries, and not already listed in `Summary` | Table: module, before, after, why. Rows are modules, never a raw file list |
| Boundaries and risks | Non-obvious invariants (concurrency, security, migrations, data integrity) | Table: invariant, failure mode, protection, evidence or `Not verified` |
| Deployment | Deploy order between services, migrations, feature flags or manual steps | Numbered steps, marking which gaps block merge |
| Out of scope | Omissions a reviewer would otherwise flag as missing or broken | Short bullets |

## Style

Start each sentence with the fact, without a preamble such as "This PR aims to". Prefer plain sentences over nested parentheticals and code-symbol lists. Use the project's domain words, from `GLOSSARY.md` or `CONTEXT.md` when one exists. Describe only this branch's own commits.
