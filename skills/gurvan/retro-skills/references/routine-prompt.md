# Routine prompt

A prompt the user pastes into any agent harness (Claude Code, OpenCode, Paseo, Hermes, or a chat bot) to schedule `retro-skills`. The harness sets it up with its own scheduler, such as a cron job or routine tool, and the skill itself stays free of scheduling.

Fill in the brackets, then paste:

```text
Set up a recurring job that runs every [Friday at 12:00, <timezone>].
Use the scheduler this environment provides, and show me the schedule before creating it.

Each run:
1. Use the retro-skills skill on past sessions with [report-only | pull request] delivery, without asking questions.
2. Read my sessions from the last [7 days] in [the agent tools to cover, or the bot logs at <path>],
   limited to [the projects or skills to cover, or all projects].
3. Suggest edits for skills those sessions used or missed, and propose a new skill
   for any multi-step workflow repeated in two or more sessions.
4. For pull request delivery, open a draft PR against [owner/skills-repo] only.
   Skills from any other repo, or synced from upstream, stay as report rows.
   Never merge, never push to the default branch.
5. For report-only delivery (or when no row is accepted), edit no files, open no PR and send me the concise report.
```

The job runs on the machine or host that holds the transcripts, since a cloud routine cannot read local session files. It needs `retro-skills` installed there, and a `gh` or `glab` login with push rights only when using pull request delivery.
