# VS Code Golden Path (AI + agents + decisions)

Team pack for consistent AI-assisted work in VS Code / Cursor with GitLab merge requests, shared agent roles, and documented tech decisions.

## Quick start

1. Copy this pack into a service repo (or use this repo as the org template).
2. Open the folder in VS Code or Cursor.
3. Start MCP servers from `.vscode/mcp.json` if prompted (no secrets in that file — use env / keychain for tokens).
4. Use agents:
   - **Developer** — implement work (VS Code Chat agents dropdown, or Cursor `/developer`)
   - **Reviewer-push** — MR review and push/open MR (VS Code Chat, or Cursor `/reviewer-push`)

Prerequisites for GitLab flows: [`glab`](https://gitlab.com/gitlab-org/cli) installed and authenticated (`glab auth status`).

## Where things go

| Path | Purpose |
|------|---------|
| [`.vscode/mcp.json`](.vscode/mcp.json) | Shared MCP servers for the IDE |
| [`.vscode/settings.json`](.vscode/settings.json) | Points VS Code at `.vscode/agents` and `.vscode/skills` |
| [`.vscode/agents/`](.vscode/agents/) | VS Code Copilot agents (`*.agent.md`) |
| [`.vscode/skills/`](.vscode/skills/) | VS Code Copilot skills |
| [`.github/copilot-instructions.md`](.github/copilot-instructions.md) | Always-on Copilot project rules |
| [`AGENTS.md`](AGENTS.md) | Portable agent contract (all tools) |
| [`.cursor/agents/`](.cursor/agents/) | Cursor agents (same roles) |
| [`.cursor/skills/`](.cursor/skills/) | Cursor skills (same workflows) |
| [`docs/mr-comments.md`](docs/mr-comments.md) | Streamlined MR / review comment templates |
| [`docs/adr/`](docs/adr/) | Architecture Decision Records |

### Mental model

- **`.vscode`** — MCP plus VS Code–native agents/skills (discovered via workspace settings).
- **`.cursor`** — Cursor-native agents/skills (same Developer / Reviewer-push roles).
- **`.github/copilot-instructions.md`** — how Copilot should behave.
- **`AGENTS.md`** — how any agent should behave.
- **Agents** — *who* does the work (Developer vs Reviewer-push).
- **Skills** — *how* to review or push a GitLab MR.
- **ADRs / mr-comments** — human-editable knobs for decisions and tone.

Keep `.vscode` and `.cursor` agent/skill content in sync when you edit one side.

## Agents

| Agent | VS Code | Cursor | Does | Does not |
|-------|---------|--------|------|----------|
| Developer | [`.vscode/agents/developer.agent.md`](.vscode/agents/developer.agent.md) | [`.cursor/agents/developer.md`](.cursor/agents/developer.md) | Implement features/fixes; respect ADRs | Push, open MRs, post review verdicts |
| Reviewer-push | [`.vscode/agents/reviewer-push.agent.md`](.vscode/agents/reviewer-push.agent.md) | [`.cursor/agents/reviewer-push.md`](.cursor/agents/reviewer-push.md) | Review MRs; push; create/update MRs with standard comments | Force-push or merge unless explicitly asked |

In VS Code, pick the agent from the Chat agents dropdown. In Cursor, use `/developer` or `/reviewer-push`.

## Skills

| Skill | VS Code | Cursor | When |
|-------|---------|--------|------|
| review-gitlab-mr | [`.vscode/skills/…`](.vscode/skills/review-gitlab-mr/SKILL.md) | [`.cursor/skills/…`](.cursor/skills/review-gitlab-mr/SKILL.md) | Review a GitLab MR; leave templated findings |
| push-gitlab-mr | [`.vscode/skills/…`](.vscode/skills/push-gitlab-mr/SKILL.md) | [`.cursor/skills/…`](.cursor/skills/push-gitlab-mr/SKILL.md) | Commit (if asked), push, create/update MR |

Tune comment wording in [`docs/mr-comments.md`](docs/mr-comments.md) — agents must follow that file.

## ADRs

See [`docs/adr/README.md`](docs/adr/README.md). Copy `docs/adr/template.md` to `docs/adr/NNNN-short-title.md` for new decisions.

## Adoption checklist

- [ ] Pack copied into the target repo
- [ ] `glab` authenticated against your GitLab
- [ ] Team agrees on edits to `docs/mr-comments.md`
- [ ] MCP servers started from workspace config (replace/add as needed; never commit secrets)
- [ ] Teammates know **Developer** vs **Reviewer-push** in VS Code Chat and Cursor
