# Routine prompt

A prompt the user pastes into their agent to schedule `improve-skill`. The agent sets it up with its own scheduler, such as a cron job or a routine tool, and the skill itself stays free of scheduling.

Fill in the brackets, then paste:

```text
Set up a recurring job that runs every [Monday at 08:00, <timezone>].
Use the scheduler this environment provides, and show me the schedule before creating it.

Each run:
1. Use the improve-skill skill on past sessions with pull request delivery, without asking questions.
2. Read my sessions from the last [7 days] in [the agent tools to cover, or the bot logs at <path>],
   limited to [the projects or skills to cover, or all projects].
3. Improve the skills those sessions used or should have used, and create a skill
   for any multi-step workflow repeated in two or more sessions.
4. Open a draft PR against [owner/skills-repo] only, with the Accepted / Rejected / Backlog report.
   Skills from any other repo, or synced from upstream, stay as report rows.
   Never merge, never push to the default branch.
5. If no row is accepted, open no PR and send me the report.
```

The job runs on the machine that holds the transcripts, since a cloud routine cannot read local session files. It needs `improve-skill` installed on that machine, and a `gh` login, or the platform's CLI, with push rights on the skills repo.
