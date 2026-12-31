# Agent rules

This repo runs several Claude Code agents in parallel, each in its own Git worktree.

## Agents on an `agent_N` branch

- Your agent name is your branch name (`git branch --show-current`), e.g. `agent_3`.
- Only create or edit files inside your own `agent_N/` folder.
- Commit only to your own branch. Do not merge, rebase or switch branches.
- Do not touch other agents' worktrees or folders.

## Main session on `main`

- Only the main session merges agent branches.
- Before merging, check each worktree for uncommitted work.
- Merge one branch at a time with `git merge --no-ff agent_N`.
