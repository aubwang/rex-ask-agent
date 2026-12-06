# Orchestrating agents that make changes

You split the task and keep the planning and decisions. Each worker does one
part and edits files; you check and combine the results.

## May-edit flags

Swap the read-only flag in SKILL.md's table for:

| Agent | May edit |
|---|---|
| Codex | `-s workspace-write` (follow-ups: `-c sandbox_mode=workspace-write`) |
| Claude | `--permission-mode acceptEdits` (instead of `--tools ...`) |
| Antigravity | `--mode accept-edits` (instead of `--settings ...`) |
| OpenCode | `--auto` |

These allow edits, not every command: a worker may be unable to run tests.
Run them yourself.

## Worktrees

One git worktree per worker, so no two edit the same checkout. Workers start
from `HEAD`: commit anything they need first, and leave unrelated local
changes where they are.

```sh
git worktree add -b NAME "$(git rev-parse --show-toplevel)/../NAME-wt" HEAD
```

`rex run -c` that absolute path. A worktree lacks ignored files
(`node_modules`, `.venv`, `.env`): install there, or test after merging.

## The prompt

As in SKILL.md, with paths relative to the worker's worktree (never your
checkout's absolute paths), plus:
- the part it owns: files or modules no other worker touches;
- "Don't commit; I will."
- end the answer with `Status: DONE | DONE_WITH_CONCERNS | NEEDS_CONTEXT |
  BLOCKED`, the files changed, and the checks it actually ran.

On NEEDS_CONTEXT, answer with a follow-up in the same session, with the same
may-edit flag.

## Checking the work

- When a worker exits, read its answer, then its whole diff, new files
  included: `git -C WT add -A && git -C WT diff --cached HEAD`.
- You review every diff yourself and run the tests. You commit and merge,
  and only what you've checked.
- Another agent reviews a worker's diff only if the user asks: then a
  different agent from the one that wrote it, once. Don't loop reviewer and
  fixer.
- Once a worker's work is merged or dropped, close its pane (save a Codex
  worker's session ID first, as in SKILL.md) and remove its worktree:
  `git worktree remove WT` (`--force` for a dropped one, then
  `git branch -D NAME`).
