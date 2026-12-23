---
name: catch-up
description: Catch the person up on a Legevio project. Covers what moved, what waits for their review or decision, what is blocked, and what comes next. Use when they ask "where are we", "what's new", for a status or daily summary, or what needs them in Legevio.
---

# Catch up on a Legevio project

Read, then report briefly. Change nothing unless the person asks.

## Read

- Use `list_projects` with `compact: true` and `q` if needed. Resolve the project and workspace before reading.
- Read `get_project_state` without filters for working rules once per project each session. Read it again if `stateUpdatedAt` differs from the full page’s `updatedAt`.
- For a task overview, use `get_project_state` with `compact: true`. If you know the previous visit time, add `updatedSince` in ISO 8601 with a time zone. The summary shows one task per active status and up to four recent changes.
- For all next steps, owner questions, risks and working rules without the rest of the page, use `prioritiesOnly: true` instead. If a needed section is missing or renamed, read the full page.
- For more than the sample use `list_tasks` with the relevant statuses:
  - `review`: waiting for the person's decision in **Inbox → Drafts**;
  - `blocked`;
  - `in_progress`.

  Use `fields: ["number", "title", "status", "assigneeType", "updatedAt"]` and a limit.
- Use `list_activity` for review decisions. Its `since` takes an earlier activity cursor. For an individual task use `get_task` with `format: "resume"`, keeping assignment, device delivery, submission and acceptance separate.
- `get_week` when they ask about the plan or the time spent, in the person's time zone if you know it.

## Report

Use five short blocks. Give task numbers, not ids. Leave out any block that has nothing in it:

1. **Waits for you:** results to review and proposals to accept, with numbers.
2. **Blocked:** what is stuck and why.
3. **Moved since last time:** accepted, sent back, newly in progress.
4. **Next:** from the state page.
5. **Risks:** from the state page, only when they are real.

Only accepted results count as done. A result handed in is "waiting for review", whoever made it.

## After

Offer one useful next step, such as taking the next task (the `task` skill). If the state page is out of date against what you read, offer to update it.
