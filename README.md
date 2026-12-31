# agent-worktree-fleet
This repository is a small, working example of running several coding agents on one project at the same time. Agents that share a single checkout can overwrite each other's changes. Here, each agent gets its own branch and its own working directory, so its edits stay separate until they are merged.

![Six agent panes next to the main pane in tmux, with the merged branches in GitKraken](docs/01.png)

# Links

[Demo Video](https://www.youtube.com/watch?v=kZ9gtUcS4J0)



# Details

1. Each agent, `agent_1` to `agent_6`, works in its own Git worktree, on a branch of the same name.
2. All the agents run side by side in tmux panes, next to a main Claude Code session.
3. Each agent commits its work to its own branch. In this demo, that is one Markdown file in the agent's folder, such as `agent_1/agent_1.md`.
4. The main session merges the six branches into `main` one by one, each with its own merge commit. Because every agent changed different files, there were no conflicts.
 

 
