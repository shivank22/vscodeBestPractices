# Agent instructions

Shared rules for every AI agent working in this repository (Cursor, Copilot, and others).

## Source of truth

- **GitLab** is the source of truth for merge requests (not GitHub PRs).
- Accepted architecture decisions live under [`docs/adr/`](docs/adr/).
- Streamlined MR / review phrasing lives in [`docs/mr-comments.md`](docs/mr-comments.md).

## Which agent to use

| Need | Agent | Cursor | VS Code |
|------|--------|--------|---------|
| Implement features/fixes, write tests, refactor | **Developer** | `/developer` or `.cursor/agents/developer.md` | Chat agent **Developer** (`.vscode/agents/developer.agent.md`) |
| Review a GitLab MR, push branch, open/update MR with standard comments | **Reviewer-push** | `/reviewer-push` or `.cursor/agents/reviewer-push.md` | Chat agent **Reviewer-push** (`.vscode/agents/reviewer-push.agent.md`) |

Do not use Developer to push, create MRs, or post review verdicts on others' work. Hand that off to Reviewer-push.

## Skills

Same workflows exist under both `.cursor/skills/` and `.vscode/skills/` (keep them aligned):

- `review-gitlab-mr` — review a GitLab merge request (checklist + standard comment categories).
- `push-gitlab-mr` — commit (when asked), push, and create/update an MR using templates from `docs/mr-comments.md`.

VS Code discovers `.vscode/agents` and `.vscode/skills` via [`.vscode/settings.json`](.vscode/settings.json).

## Safety

- Never commit secrets (`.env`, credentials, tokens, private keys).
- Never force-push unless the user explicitly asks.
- Never merge an MR unless the user explicitly asks.
- Ask before creating a commit when the working tree has unexpected or unrelated files.
- Prefer small, reviewable diffs.

## Architecture decisions

Before large structural or cross-cutting changes, read accepted ADRs in `docs/adr/`. If the change conflicts with an Accepted ADR, stop and call it out. For new tech decisions that need a lasting record, follow [`docs/adr/README.md`](docs/adr/README.md).

## Coding norms

- Match existing project style and patterns.
- Do not add drive-by refactors unrelated to the task.
- Keep comments only where intent is non-obvious.
- Leave the tree in a state a teammate can review quickly.
