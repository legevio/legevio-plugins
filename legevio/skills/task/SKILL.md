---
name: task
description: Take one Legevio task from its brief to a result handed in for review. Use when the person says "do task #12", "take the next Legevio task", "work on this Legevio task" or passes a task number.
argument-hint: "[task number, or empty for the next task]"
---

# Do a Legevio task

Follow the working loop in the `legevio` skill. This skill adds the details for a single task.

## 1. Pick the task

- Read `get_project_state` without filters for working rules once per project each session. Read it again if `stateUpdatedAt` differs from the full page’s `updatedAt`. In a work read, check `continuation.stateUpdatedAt`. Treat `workingNotes` as a preview.
- With no number, filter `list_tasks` by your confirmed `assigneeId`, `status: "ready_for_ai"` and a small `limit`. Prefer higher priority, then lower number.
- If the work the person asks for has no task, search first (`list_tasks` with `q`). If there is none and your connection has `tasks.manage`, create it with `create_task` before you read or change the project's files or run its commands: `status: "in_progress"`, `assigneeType: "ai"` and the AI role you work as from `list_team` as `assigneeId`. With no AI role in the project, leave it unassigned in the Backlog. Never create the task at hand-in.
- For an assigned task, call `get_task` with `format: "work"`, the number, `projectId` and `workspaceId`. Read the `continuation` section. Use `format: "resume"` only when deciding between tasks. Follow the latest `followUp` if present, then check its own assignment and current work read. Never start another copy of work under review, completed or held by someone else.
- Honor `nextAction`. If `incompleteHistory` lists `submissions`, verify the latest result and correction in the task before starting. Resolve `check_files` or `check_assignment` before starting. For `wait_for_computer` or `check_delivery`, leave the task to its existing pickup. If you are answering that original automatic message, verify the exact project, task, role and Ready for AI status in the full read before proceeding. A device reply alone never proves work began.

## 2. Understand it before you start

- Keep the selected task's full work read. Only a preview or a different task needs a fresh work read. Check current instructions, reviewer feedback and permitted source files. Verify local originals by file id and hash. If inputs changed, reconcile them before proceeding.
- From the brief, write down in two or three lines what "done" means. If the brief leaves something that changes the result open, ask the person one short question. Do not invent requirements.
- If starting, move the task to In progress with `update_task`, passing the `revision` you read as `expectedRevision`. Save the new `revision` returned by `update_task`. Skip this move when resuming your own work already in progress. On conflict, reread and check assignment, status and inputs before continuing.

## 3. Do the work

- Use the context pack first. Look up `acceptedResult.memoryItemId` and relevant `acceptedMemoryIds` there. For records listed only in `contextPack.memoryIndex`, use `get_project_memory` with `ids` and the same project and workspace. Current accepted text may differ from the hand-in. Never guess a missing link by title.
- Accepted Project Memory wins over drafts and over what you remember. If the brief contradicts accepted Project Memory, say so in the result. Do not silently pick one.
- In code work, keep the evidence as you go: commits, branch, the tests you ran and how they went, the pull request.

## 4. Hand it in

Call `submit_result` once. Include:

- the `taskId`;
- `expectedRevision` from your successful move to In progress (use the `get_task` revision if you made no change). Keep the `contextReceiptId` of the original `get_task` read you worked from (`null` when it carried `contextReceiptUnavailable` or had no pack);
- a stable `idempotencyKey`, such as `task-<number>-v1`;
- the result: what you did, how you checked it, and what is left open;
- links to the accepted records you built on, as `[Title](record-id)`, and only records you read;
- the evidence you actually produced;
- the project document it belongs in (`overview`, `context`, `decisions`, `notes` or `legal`) and, when one fits, a collection from `list_projects`.

If the response says the task stayed where it was, the draft still landed. Report its actual status. Do not hand it in again or force the task to Review over someone else's changes.

## 5. Close out

- Follow the `legevio` working notes rule only for a new decision, blocker or next step that the board does not already show.
- Tell the person what you handed in, its actual review status and anything open.

## If you cannot finish

Do not hand in an incomplete result as finished. Move your task to `blocked` with `update_task` and tell the person exactly what is missing. Add a working note only if the reason is missing elsewhere.
