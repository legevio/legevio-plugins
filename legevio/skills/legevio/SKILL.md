---
name: legevio
description: How to work in Legevio, the workspace where a team of people and AI roles keeps one project's tasks, review Inbox and accepted Project Memory. Use whenever the Legevio tools (list_projects, get_task, submit_result and the rest) are available, or the person mentions Legevio, a Legevio task number, Project Memory, the Inbox, a role or the project state page.
---

# Legevio

Legevio holds a project for a team of people and AI roles. It has a board of tasks, an Inbox where results wait for review, and Project Memory, which is what the team has accepted as true. You are one of the AIs working in it. You do the work and hand it in. People decide what becomes project truth.

The tools describe their own parameters. This skill covers when to use which, and the rules that hold everywhere.

## The working loop

**Task first.** When your connection has `tasks.manage`, put the task In progress before you read or change the project's files or run its commands for a piece of work. Find it (`list_tasks`, then `get_task` with `format: "work"`) and move it with `update_task`, or create it yourself with `create_task` already In progress, naming the AI role you work as from `list_team`. With no AI role in the project, create it unassigned in the Backlog. Nobody has to approve this, and hand-in is too late to create it. A status question or a discussion needs no task and changes nothing.

1. **Resolve the project once.** If needed, use `list_projects` with `compact: true` and a title fragment in `q`. Carry both `projectId` and `workspaceId` (`null` for private) through the session. Ask if namesakes remain ambiguous. Omit `compact` for goals or collections.
2. **Read the working rules.** Read `get_project_state` without filters for working rules once per project each session. Read it again if `stateUpdatedAt` differs from the full page’s `updatedAt`. Use `compact: true` and optionally `updatedSince` for task overviews only. For a known task call `get_task` once with `format: "work"`, the exact address and its number or id. For triage only, use `format: "resume"` without a receipt. On older servers use the advertised formats only.
3. **Read the decision before acting.** In a work read, check `stateUpdatedAt` and decisions under `continuation`. In a preview they are at the top level. Check `nextAction`, feedback and pickup. A `followUp` points to the latest reachable correction. Use its own work read for assignment, inputs, revision and receipt. An earlier approval can coexist with a pending `followUpResult`. Treat `workingNotes` as a preview. Missing evidence is unknown.
   - `incompleteHistory` lists lookups that reached their limit. If it includes `submissions`, verify the latest result and correction in the task before starting. Missing links or notices in a partial history are inconclusive.
   - If the role names a model and effort, run the work on them, or the subagent you hand it to.
   - Use `acceptedResult.memoryItemId` to locate the accepted record. Other accepted task records may appear in `acceptedMemoryIds`. Read the current text in the pack or fetch missing records from `contextPack.memoryIndex` with `get_project_memory` and `ids` at the same project address. An approved result may have no Memory record.
   - Use `sources` to locate inputs. If the summary omits material, check the full pack and its exclusions. Follow audience restrictions. Say what is missing if an essential file is unavailable.
4. **Hand in once with `submit_result`.** Include the result, evidence, document and optional collection. Pass the task's `revision` as `expectedRevision`. After moving to In progress, use the new `revision` returned by `update_task`. Keep the original full read's `contextReceiptId` (or `null` if none). If the draft landed without moving the task, report it. Never resubmit or overwrite another person's change to force the move.
5. **Edit working notes only when something changed.** Skip information already on the board or in activity. Read `get_project_state` without filters first. If `canEdit`, change only the relevant lines and send the entire merged `content` to `update_project_state` with that full read's `revision` as `expectedRevision`. Never save a summary. Preserve other notes, reread and merge on conflict, and check `droppedLines` for unintended removals.

## What is in Legevio and what you use it for

| In Legevio | What it is | How you use it |
| --- | --- | --- |
| Tasks (board) | Statuses: backlog, ready_for_ai, in_progress, blocked, review, approved, done. Each task names a role. | `list_tasks` with filters, never the whole board. `update_task` for ordinary changes, `create_task` for new ones. |
| Task brief and context | What to do, what done looks like, and the accepted knowledge, files and references attached for the AI. | `get_task`. Files arrive as text; originals are not sent. |
| Project state page | Current working notes and open decisions. | Read in full once per project each session, on changes and before editing. |
| Inbox → Drafts | Where hand-ins wait. A person chooses: Add to Project Memory, Accept result, Request revision or Reject. | You cannot decide here. A revision request comes back as a follow-up task. |
| Inbox → Messages | One thread per role or person. | `post_message`. |
| Inbox → Proposals | Proposed tasks, task changes, deletions and roles, which a person accepts or dismisses. | `propose_task`, `propose_task_update`, `propose_task_delete`, `propose_role`, `propose_composition`. |
| Project Memory | Accepted records, the five project documents and the collections. The documents are overview, context, decisions, notes and legal (Asset rights). | `get_project_memory`. It returns only what was accepted. You never write to it directly. |
| Planning | Sheets of cards and arrows: screens, mockups, notes. A working surface, not Project Memory. | `get_board` to read, `list_files` for the pictures, `update_board` to add or move cards; `add_local_file` (solo project) or `start_file_upload` and `add_file` (team project) to add a picture that is not in the project yet. The `board` skill has the rules. |
| Team Room | Roles (AI or human seats) with model, effort, rank and level, and the people in the project. | `list_team`: to assign a task to a role, or to see who holds a seat. |
| Week | Due dates, and how long each task stayed in progress. | `get_week`. To plan a day, give a task a `dueDate` with `update_task`. |
| Activity | The work log and decisions on hand-ins. | For a handoff use `list_activity` with `taskId` and omit `mine`. Use `mine: true` only for this token's hand-ins. |
| Wiki and Memory Map | Views over accepted Project Memory, for people. | Link the records you build on as `[Title](record-id)`, and only records you have read. Links between pages come from the text. |

## Hand work to another AI, pick up your own

Two AI apps on one computer (for example Codex and Claude Code) can share a project: each works as a role of its Team Room.

- **Hand off.** Put the pictures in first (the `board` skill, step 2) and lay them out on a sheet. Find the receiving role with `list_team`. Then `create_task` (or `update_task`) with `assigneeType: "ai"`, `assigneeId` that role, `status: "ready_for_ai"` and a brief that says what to build and what done looks like.
- **Attach the selected cards and pictures.** Use the card ids from `update_board` or `get_board`. For each intended card add a `contextRefs` entry with `kind: "board"`, the card id as `refId`, and the sheet id in `note` (for example `Planning sheet: sheet-123`). For each picture also add `kind: "file"` with its `fileId` as `refId`. Give each new entry its own `id`, `audience: ["ai"]` and `createdAt`. Keep existing references and audience restrictions when updating. The receiver can use the sheet id with `get_board` to inspect the layout.
- **Check delivery.** A private role's `list_team` entry may show `pickup.availability` and `provider`. Only `online` indicates a ready computer. A missing field means unknown. In `get_task` with `format: "resume"`, `pickup.delivery` concerns the task's one conversation, possibly before reassignment. A device reply alone proves neither execution nor completion. Never restart work because a computer went offline.
- **Pick up your own.** Use your confirmed role id from `list_team` as `assigneeId` in a small `list_tasks` query with `status: "ready_for_ai"`. Check the chosen task before taking it.
- **Verify originals.** Use only permitted `contextPack.files`. Match their ids to `continuation.originals` for SHA-256. If needed, use `list_files` in the same project to resolve a computer file by id. Only open a path inside `~/Legevio/` (Windows: `$HOME\Legevio\`) and check its SHA-256. If a required original is missing or differs, stop and identify the file. A preview or another computer's path cannot replace it.

## Rules that hold everywhere

- **A hand-in is a draft until it is accepted.** A person or an enabled project rule accepts it. Check `get_task` or `list_activity` for the decision, the task status for completion and `get_project_memory` for current accepted text.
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
  - `files.add`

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
