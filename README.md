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
  .mcp.json            the Legevio MCP server
  skills/legevio/      how Legevio works; the base the others build on
  skills/task/         take one task to a hand-in
  skills/plan/         turn a goal into tasks and roles
  skills/catch-up/     what moved, what waits for the person, what is next
```

Guides: [docs.legevio.com](https://docs.legevio.com/start/connect-your-ai/)
