# Copilot instructions

Project-wide rules for GitHub Copilot in this repository. Prefer the fuller contract in [`AGENTS.md`](../AGENTS.md) when more detail is needed.

## Routing

- Implementation work → **Developer** (`.vscode/agents/developer.agent.md` or `.cursor/agents/developer.md`).
- Review, push, or open/update a GitLab MR → **Reviewer-push** (`.vscode/agents/reviewer-push.agent.md` or `.cursor/agents/reviewer-push.md`) and skills `review-gitlab-mr` / `push-gitlab-mr` under `.vscode/skills` or `.cursor/skills`.
- GitLab is the MR source of truth.

## Must follow

- Respect accepted ADRs under `docs/adr/`.
- Use comment phrasing from `docs/mr-comments.md` for MR descriptions and review comments.
- No secrets in commits; no force-push or merge unless the user explicitly asks.
- Prefer small diffs; ask before commits with unrelated dirty files.

## Do not

- Invent free-form MR comment tone when a template exists in `docs/mr-comments.md`.
- Push or approve MRs while acting as the Developer role.
