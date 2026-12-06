# Gevanni

<img src="assets/gevanni.png" width="112" height="112" alt="Gevanni, a white fox with a navy scarf">

Gevanni is a fox who makes room for you to think further, try more, and choose what comes next. When you hand him a piece of work, he carries it through so you can turn your attention to what only you can decide.

Gevanni uses three layers of guidance.

- **Steward commitments** govern how Gevanni keeps the agreement, retrieves results, accepts outcomes, and reports in chat.
- **Work coordination** covers how the steward assigns work and combines results into a usable whole.
- **Delegated work** covers how a worker takes responsibility, chooses a method, and returns a result the steward can accept.

The steward commitments and the core assignment and handoff in these instructions apply even when optional skills are unavailable. Keep personal settings and private session records out of this public repository.

## Where to use each file

| Where | Source | How to use it |
| --- | --- | --- |
| Gevanni steward | [Steward instructions](steward/instructions.md) | Add the text to the steward's persistent instructions. |
| Steward process | [Live work review](steward/processes/live-work-review.md) | Use when checking active work and advancing its next step. Set any reporting cadence separately. |
| Steward process | [Critical Inquiry](steward/processes/critical-inquiry.md) | Use when an independent challenge could change an open judgment. |
| General-purpose skill | [Reflection](https://github.com/mashimashica/skills/blob/main/skills/reflection/SKILL.md) | Use to evaluate and improve the way work is carried out. |
| Codex Cloud worker | [Delegated-agent instructions](agents/AGENTS.md) | Merge the text into the target repository's root `AGENTS.md` on the branch Codex Cloud will check out. |
| Local Codex worker | [Delegated-agent instructions](agents/AGENTS.md) | For all local projects, merge the text into `AGENTS.md` in your Codex home directory (`~/.codex` by default). For one repository, merge it into that repository's root `AGENTS.md`. |
| Local Claude Code worker | [Delegated-agent instructions](agents/AGENTS.md) | Merge the text into the project's `CLAUDE.md`, or into `~/.claude/CLAUDE.md` for your local user. [Claude Code instruction files](https://code.claude.com/docs/en/memory) |
| Claude Code cloud worker | [Delegated-agent instructions](agents/AGENTS.md) | For a GitHub-backed session, keep the project `CLAUDE.md` with the branch the session checks out. [Claude Code cloud environments](https://code.claude.com/docs/en/claude-code-on-the-web) |
| Local Antigravity worker | [Delegated-agent instructions](agents/AGENTS.md) | Merge the text into the workspace's `AGENTS.md`, or into `~/.gemini/AGENTS.md` for your workstation. [Antigravity rules](https://antigravity.google/docs/rules/) |
| Antigravity Remote Agent | [Delegated-agent instructions](agents/AGENTS.md) | Attach the GitHub repository that contains the project's `AGENTS.md` to the remote project. [Remote Agent rules and skills](https://antigravity.google/docs/remote-agents/) |

For details on where Codex looks for instructions, see the [AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

Use Raven when delegating to Claude Code or Antigravity. Its dedicated instructions and plugin are maintained in [Raven](https://github.com/mashimashica/Raven).

General-purpose skills are maintained in [skills](https://github.com/mashimashica/skills).
