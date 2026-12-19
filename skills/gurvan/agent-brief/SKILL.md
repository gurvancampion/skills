---
name: agent-brief
description: Use when writing a task brief for another agent or a scheduled run. Produces a prompt the worker can follow independently.
metadata:
  version: "2026.12.19"
---

# Write an agent brief

Check paths, tools and skills against the worker's workspace and permissions. If you cannot verify access, give the worker a first check and say what to do if it fails.

Fill in the template. Omit unused lines and refer to existing instructions by path.

```text
Goal      <outcome and scope>
Inputs    <working directory, revision, files and instructions>
Access    <allowed tools, writable paths and actions requiring approval>
Skills    <skill names and when to load each>
Output    <deliverable, format and destination>
Verify    <checks and expected results>
Resume    <for long jobs, where and when to save progress and the next step>
Stop      <completion criteria, blockers and what to report for each>
```

Return the filled brief with any assumptions and unresolved inputs. Leave dispatch to the caller.
