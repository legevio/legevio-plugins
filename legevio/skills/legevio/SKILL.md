---
name: legevio
description: How to work in Legevio, the workspace where a team of people and AI roles keeps one project's tasks, review Inbox and accepted Project Memory. Use whenever the Legevio tools (list_projects, get_task, submit_result and the rest) are available, or the person mentions Legevio, a Legevio task number, Project Memory, the Inbox, a role or the project state page.
---

# Legevio

Legevio holds a project for a team of people and AI roles. It has a board of tasks, an Inbox where results wait for review, and Project Memory, which is what the team has accepted as true. You are one of the AIs working in it. You do the work and hand it in. People decide what becomes project truth.

The tools describe their own parameters. This skill covers when to use which, and the rules that hold everywhere.

## The working loop

1. **Start with `get_project_state`.** The state page says where the project stands, what is in progress, what comes next, what waits for the owner, the risks, and **Working rules**. Follow those rules: they are this project's own.
2. **Read the task with `get_task`**, by its number (#12 is `number: 12`). Its brief, its role and its context pack are the current inputs. Prefer them over anything you remember from earlier chats.
   - If the role names a model and effort, run the work on them, or the subagent you hand it to.
   - The pack carries accepted knowledge the task needs. In a large project, the other records are listed in `contextPack.memoryIndex`; fetch the ones you need with `get_project_memory` and `ids`.
3. **Do the work.** Before you start, say what "done" means, based on the brief.
4. **Hand in once with `submit_result`.** Include:
   - the result;
   - the evidence you actually produced: commits, branch, tests run, pull request, links;
   - the `revision` and `contextReceiptId` from the `get_task` read you worked from;
   - the project document it belongs in and, when one fits, a collection from `list_projects`.
   The task moves to Review and the result waits in the Inbox.
5. **Before you stop, update the state page with `update_project_state`**, using the revision you read. Merge your lines into what is there. Never drop other people's lines: the reply lists `droppedLines`, so put back any you did not mean to remove. Keep the page to what is true now. Finished work is not listed there: it is in the tasks and the activity log. `chars` in the read and in the reply says how much room is left.

## What is in Legevio and what you use it for

| In Legevio | What it is | How you use it |
| --- | --- | --- |
| Tasks (board) | Statuses: backlog, ready_for_ai, in_progress, blocked, review, approved, done. Each task names a role. | `list_tasks` with filters, never the whole board. `update_task` for ordinary changes, `create_task` for new ones. |
| Task brief and context | What to do, what done looks like, and the accepted knowledge, files and references attached for the AI. | `get_task`. Files arrive as text; originals are not sent. |
| Project state page | The team's working page. Not Project Memory, and nothing on it needs review. Every version is kept. | Read it first, update it last. |
| Inbox → Drafts | Where hand-ins wait. A person chooses: Add to Project Memory, Accept result, Request revision or Reject. | You cannot decide here. A revision request comes back as a follow-up task. |
| Inbox → Messages | One thread per role or person. | `post_message`. |
| Inbox → Proposals | Proposed tasks, task changes, deletions and roles, which a person accepts or dismisses. | `propose_task`, `propose_task_update`, `propose_task_delete`, `propose_role`, `propose_composition`. |
| Project Memory | Accepted records, the five project documents and the collections. The documents are overview, context, decisions, notes and legal (Asset rights). | `get_project_memory`. It returns only what was accepted. You never write to it directly. |
| Team Room | Roles (AI or human seats) with model, effort, rank and level, and the people in the project. | `list_team`: to assign a task to a role, or to see who holds a seat. |
| Week | Due dates, and how long each task stayed in progress. | `get_week`. To plan a day, give a task a `dueDate` with `update_task`. |
| Activity | The work log, and what people decided about each hand-in. | `list_activity` with `mine: true`: check whether your result was reviewed, accepted or sent back. |
| Wiki and Memory Map | Views over accepted Project Memory, for people. | Link the records you build on as `[Title](record-id)`, and only records you have read. Links between pages come from the text. |

## Rules that hold everywhere

- **A hand-in is a draft until it is accepted.** A person accepts it, or an acceptance rule the project owner turned on. Never say a result is approved, done or in Project Memory until `list_activity` shows it.
- **Only accepted Project Memory is project truth.** Drafts, chats, the state page and your own notes are not.
- **Report only evidence you produced.** Legevio shows it to the reviewer as you reported it, without checking it.
- **Act freely on what can be undone.** Moving and creating tasks, the state page, drafts and messages are all fine when your permissions allow them; say what you did in your reply. Deleting is different: use `propose_task_delete`, and a person confirms it.
- **Retry safely.** Every keyed write takes a stable `idempotencyKey`. Retry a lost response with the same key. If a revision conflicts, read again, merge, and send with a new key.
- **Stay in one project.** When a conversation belongs to one project, work only there. If the person asks about another project, tell them to switch to it in Legevio.

## Two ways you meet Legevio

- **Your AI → Legevio (MCP).** The person connected this app to Legevio. You read the project and hand work in through the tools. What you can do depends on the permissions they granted:
  - `read`
  - `tasks.manage`
  - `drafts.create`
  - `messages.write`
  - `team.manage`

  A tool you cannot see is a permission they did not grant. Name the missing permission. They change it in Legevio under **Settings → MCP access**.
- **Legevio → the person's computer (the bridge).** Legevio starts Claude Code or Codex on their computer to run a role's task, or to answer in an Agent Chat. The task then arrives in your prompt. In a chat, the person picks the mode:
  - **Ask** — ask before every change and command;
  - **Plan only** — read and answer with a plan, change nothing;
  - **Auto** — go ahead in the chat's folders.

## When Legevio is not connected

If the Legevio tools are missing or fail with an authorization error, say so in one line:

- In Claude Code, run `/mcp`, choose **legevio** and sign in.
- In Codex, sign in when it asks for the Legevio connection.

The person finds the connection, its address and its permissions in Legevio under **Settings → MCP access**. Do not guess at project data while you are disconnected.
