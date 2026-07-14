---
name: push-gitlab-mr
description: >-
  Commits when asked, pushes the branch, and creates or updates a GitLab merge
  request using standard description and ready-for-review templates. Use when
  the user asks to push, open an MR, update an MR, or ship a branch via GitLab.
---

# Push and open/update GitLab MR

## Prerequisites

1. `glab auth status` must succeed.
2. `origin` must be GitLab.
3. Read [`docs/mr-comments.md`](../../../docs/mr-comments.md) for MR description and **Ready for review** wording.

## Branch naming

Prefer: `mr/<slug>-YYYYMMDD` or the team's existing convention if already on a named feature branch. Do not rename a branch with an open MR unless asked.

## Workflow

1. **Status** — `git status`, `git diff`, and `git log` as needed. Refuse to commit files that look like secrets (`.env`, credentials, keys).
2. **Commit** — Only when the user asked to commit, or explicitly asked to push and there are uncommitted changes they want included. Ask for a commit message if none was given. Never use `--no-verify` or amend pushed commits unless explicitly requested and safe.
3. **Push** — `git push -u origin HEAD` (no force-push unless the user explicitly requests it).
4. **MR create or update**
   - Create: `glab mr create` with title + description filled from the **MR description** template in `docs/mr-comments.md`.
   - Update existing: `glab mr update` (and optional `glab mr note` with the **Ready for review** snippet).
   - Support draft / labels / reviewers only when the user specifies them.
5. **Return** the MR URL (`glab mr view --web` or JSON `web_url`).

### Example create

```bash
glab mr create \
  --title "<title>" \
  --description "$(cat <<'EOF'
## Summary
- ...

## Test plan
- [ ] ...

## Risks
none

## ADRs
none
EOF
)" \
  --target-branch main
```

Adjust `--target-branch` to the repo default when not `main`.

## Safety

- No force-push; no merge unless the user explicitly asks.
- Confirm before committing if the dirty tree contains unrelated files.
- Descriptions and notes must follow `docs/mr-comments.md` sections.
