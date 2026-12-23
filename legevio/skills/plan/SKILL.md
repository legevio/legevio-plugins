---
name: plan
description: Turn a goal into Legevio tasks assigned to the project's roles, and propose missing roles. Use when the person asks to plan, break down, add or organise work, fill the board, or staff a Legevio project.
argument-hint: "[the goal to plan]"
---

# Plan work in Legevio

## 1. Read before you plan

- Resolve the project and workspace as in `legevio`. Read `get_project_state` without filters for working rules once per project each session. Read it again if `stateUpdatedAt` differs from the full page’s `updatedAt`.
- `get_project_memory` with `includeContent: false`: the accepted decisions the plan must respect. Read in full only the records you rely on.
- An accepted specification, if the project has one (a record titled "Specification: …" or the same in the project's language, filed under Overview and written with the `spec` skill): read it in full and plan from it. A specification that is handed in and not accepted yet is not a basis: say so, and ask the person to review it first.
- `list_tasks`, filtered by status or with `q`, so you do not duplicate existing tasks.
- `list_team`: the roles that will do the work.

## 2. Shape the tasks

Each task should do one thing a reviewer can check:

- **Title:** a short verb phrase.
- **Brief:** what to do, what done looks like, and what is out of scope. A task planned from the specification names the scenario it serves and carries that scenario's "Done when" as what done looks like. What the specification puts out of scope gets no task.
- **Role:** one of the project's roles from `list_team`. A task for AI names an AI role.
- **Order:**
  - big pieces become a parent with subtasks;
  - blockers name the tasks that must land first;
  - a due date goes on only when the person gave a date.
- **Priority:** high only for what blocks other work.

Keep the plan small: the next few steps, not the whole project.

## 3. Put it on the board

Ask the person once how they want it:

- **Directly:** `create_task` when your connection has `tasks.manage`. Tasks are reversible: create them, then list what you created with their numbers.
- **For approval:** `propose_task` sends each task to **Inbox → Proposals**. Use it when the person asked to see the plan first, or when you cannot create tasks.

Each `create_task` needs its own stable `idempotencyKey`, such as `plan-<topic>-<n>`.

To change existing tasks, use `update_task`, or `propose_task_update` when the person wants to approve. To remove a task, always use `propose_task_delete` with a reason: a person confirms deletions.

## 4. Team gaps

When no role fits the work, propose one with `propose_role`, or a set of seats with `propose_composition`. The person adds the role. You cannot.

## 5. Record the plan

Tell the person what is on the board and what waits for them. If the plan changes **Next** beyond what the board shows, follow the full-page merge in `legevio` step 5.
