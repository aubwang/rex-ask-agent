# rex-ask-agent

An agent skill for asking another coding agent for help from inside the
[Rex](https://www.superlogical.com/rex) terminal multiplexer. Rex runs
terminals in panes and windows that agents can open, read and close from
the command line (`rex run`, `rex capture`, `rex block close`).

Say "ask Gemini what it thinks of this" or "have Codex review this", and
your agent runs that agent's own CLI (`codex exec`, `claude -p`, `agy -p`,
`opencode run`) non-interactively in a new Rex pane. You can watch it work.
Your agent waits for it to exit, reads its answer from a file and checks the
findings against the code before acting on them.

It also covers splitting a change among several agents: one git worktree and
one pane per worker, with your agent reviewing every diff before anything is
merged.

There's no daemon, protocol or sandbox layer: each agent's own headless mode
and its built-in read-only flags do the work, and Rex makes the panes.

## Install

```sh
npx skills add aubwang/rex-ask-agent -g
```

Add `-a claude-code -a codex -a opencode -a antigravity` to choose the agents.
Update with `npx skills update rex-ask-agent`.

## Requirements

- [Rex](https://www.superlogical.com/rex) with a reachable server. Reviews
  can run in a project tab or in a temporary session that the caller cleans up.
- The CLIs of the agents you want to ask, logged in: Codex, Claude Code,
  Antigravity (`agy`) or OpenCode.
- bash (3.2 or newer) and git.

Tested with Rex 1.0.1, Codex CLI 0.174.0, Claude Code 2.1.337,
Antigravity 1.5.25 and OpenCode 2.4.5: all four on macOS; on Linux, Codex
and Claude Code only (Antigravity and OpenCode weren't tested there). These
CLIs' flags change; if one stops working, check its `--help`.

## What's in it

- [`SKILL.md`](SKILL.md): which CLI to run for each agent, read-only flags,
  follow-ups in the same session, how to run it in a pane and check the
  result.
- [`orchestrating.md`](orchestrating.md): read only when other agents make
  changes: may-edit flags, worktrees, and reviewing their diffs.

## License

Apache-2.0
