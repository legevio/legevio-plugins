---
name: task
description: Take one Legevio task from its brief to a result handed in for review. Use when the person says "do task #12", "take the next Legevio task", "work on this Legevio task" or passes a task number.
argument-hint: "[task number, or empty for the next task]"
---

# Do a Legevio task

Follow the working loop in the `legevio` skill. This skill adds the details for a single task.

## 1. Pick the task

- **A number was given** (`$ARGUMENTS` or the person's words): `get_task` with that number. If there are several projects, add `projectId`.
- **No number:** `list_tasks` with `status: ["ready_for_ai"]`, `fields: ["number", "title", "priority", "assigneeType"]` and a small `limit`. Name the one you will take and why (highest priority, then lowest number), then read it.
- **Not yours to take:** the task is in review, approved or done, or it is assigned to a person. Say so and stop.

## 2. Understand it before you start

- Read the state page with `get_project_state`. Its working rules apply to this task.
- From the brief, write down in two or three lines what "done" means. If the brief leaves something that changes the result open, ask the person one short question. Do not invent requirements.
- When you start, move the task to In progress with `update_task`, so the board and the week show it. Use the `revision` you read.

## 3. Do the work

- Use the context pack first. When the work depends on accepted records listed only in `contextPack.memoryIndex`, fetch them with `get_project_memory` and `ids`.
- Accepted Project Memory wins over drafts and over what you remember. If the brief contradicts accepted Project Memory, say so in the result. Do not silently pick one.
- In code work, keep the evidence as you go: commits, branch, the tests you ran and how they went, the pull request.

## 4. Hand it in

Call `submit_result` once. Include:

- the `taskId`;
- the `revision` and `contextReceiptId` of the `get_task` read you worked from (`null` when it carried `contextReceiptUnavailable` or had no pack);
- a stable `idempotencyKey`, such as `task-<number>-v1`;
- the result: what you did, how you checked it, and what is left open;
- links to the accepted records you built on, as `[Title](record-id)`, and only records you read;
- the evidence you actually produced;
- the project document it belongs in (`overview`, `context`, `decisions`, `notes` or `legal`) and, when one fits, a collection from `list_projects`.

If the response says the task stayed where it was (for example because its revision moved), the draft still landed. Do not hand it in again. Tell the person.

## 5. Close out

- Update the state page with `update_project_state`: where things stand now, what is next, and what waits for the owner. Do not list finished work there.
- Tell the person in two or three lines: what you handed in, that it now waits for their review in **Inbox → Drafts**, and anything open.

## If you cannot finish

Do not hand in a result that only looks finished. Move the task to `blocked` with `update_task`, write the reason on the state page, and tell the person exactly what is missing.
