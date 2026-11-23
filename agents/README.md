# Agents

Custom agents for Flutter development. Each agent lives in its own folder:

```
agents/
  <agent-name>/
    <agent-name>.md     the agent definition
    README.md           what it does, how to install and use it
```

No agents have been published yet.

## Agents vs. skills

- **Skills** live in [`skills/`](../skills) and install with `npx skills add`.
- **Agents** are separate: the `skills` CLI does not install them. Each agent's README explains how to add it to your agent tool, for example by copying the agent file into `.claude/agents/` for Claude Code.

## Adding an agent

1. Create `agents/<agent-name>/` with the agent file and a `README.md`.
2. In the README, cover what the agent does, which tools or agents it supports, how to install it, and an example of using it.
3. Add the agent to the table in the [root README](../README.md).
