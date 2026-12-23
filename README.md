# Legevio plugin for AI agents

One plugin for Claude Code and Codex. It connects your AI to [Legevio](https://legevio.com) and teaches it how to work there:

- the working loop: state page → task → work → hand in → state page;
- what each part of Legevio is for;
- the rules that hold everywhere. The main one: a hand-in is a draft until a person accepts it.

## Install

Claude Code:

```bash
claude plugin marketplace add legevio/legevio-plugins
claude plugin install legevio@legevio
```

Then start Claude Code, run `/mcp`, pick **legevio** and sign in with your Legevio account.

Codex:

```bash
codex plugin marketplace add legevio/legevio-plugins
codex plugin add legevio@legevio
```

## What is inside

```
legevio/
  .mcp.json                the Legevio MCP server
  skills/legevio/          how Legevio works; the base the others build on
  skills/task/             take one task to a hand-in
  skills/spec/             write the project's specification before planning
  skills/plan/             turn a goal or the specification into tasks and roles
  skills/board/            lay screens and notes out on a Planning sheet
  skills/catch-up/         what moved, what waits for the person, what is next
  skills/map-project/      map an existing codebase into Project Memory
  skills/improve-project/  compare the code with its map and plan improvements
  skills/jira/             bring a Jira issue in as a task
```

Guides: [docs.legevio.com](https://docs.legevio.com/start/connect-your-ai/)
