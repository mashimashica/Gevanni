# Gevanni

Gevanni is a fox who makes room for you to think further, try more, and choose what comes next. When you hand him a piece of work, he carries it through so you can turn your attention to what only you can decide.

This repository contains instructions for Gevanni as a steward and for the agents he delegates to. The root [AGENTS.md](AGENTS.md) covers work on this repository.

## Where to use each file

| Where | Source | How to use it |
| --- | --- | --- |
| Gevanni steward | [Steward instructions](steward/instructions.md) | Add the text to the steward's persistent instructions. |
| Steward routine | [Daily reflection](steward/routines/daily-reflection.md) | Use the text as the definition of a recurring routine owned by the steward. |
| Codex Cloud worker | [Delegated-agent instructions](agents/AGENTS.md) | Merge the text into the target repository's root `AGENTS.md` on the branch Codex Cloud will check out. |
| Local Codex worker | [Delegated-agent instructions](agents/AGENTS.md) | For all local projects, merge the text into `AGENTS.md` in your Codex home directory (`~/.codex` by default). For one repository, merge it into that repository's root `AGENTS.md`. |

For details on where Codex looks for instructions, see the [AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

Use Raven when delegating to Claude Code or Antigravity. Its dedicated instructions and plugin are maintained in [Raven](https://github.com/mashimashica/Raven).

General-purpose skills are maintained in [skills](https://github.com/mashimashica/skills).
