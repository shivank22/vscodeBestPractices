---
name: review-gitlab-mr
description: >-
  Reviews GitLab merge requests with a standard checklist and comment categories.
  Use when the user asks to review an MR, leave review comments, check a GitLab
  diff, or when acting as Reviewer-push against someone else's changes.
---

# Review GitLab Merge Request

## Prerequisites

1. Confirm `glab` is installed and authenticated: `glab auth status`.
2. Confirm `origin` points at GitLab.
3. Identify the MR (number, URL, or current branch).

## Load context

```bash
glab mr view <id-or-branch>
glab mr diff <id-or-branch>
```

If no id is given, use the MR for the current branch: `glab mr view`.

Also skim accepted ADRs under `docs/adr/` when the MR touches architecture, APIs, data, or cross-cutting infra.

## Checklist

Review for:

1. **Correctness** — logic matches the stated intent; edge cases covered.
2. **Tests** — adequate coverage for the change; test plan is realistic.
3. **Security** — no secrets, unsafe input handling, or auth gaps introduced.
4. **ADR compliance** — aligns with Accepted ADRs; flag conflicts.
5. **Breaking changes** — callers, APIs, migrations, config called out.

## Output format

Structure findings with categories from [`docs/mr-comments.md`](../../../docs/mr-comments.md) only:

- **Request changes (blocking)**
- **Nit**
- **Question**
- **Security / ADR flag**
- **Approve** (only when nothing blocking remains)

Include file paths and a clear expected fix for each blocking item.

## Publishing comments

- Default: present the review in chat; do **not** post to GitLab until the user asks.
- When asked to publish, use `glab` (e.g. `glab mr note` / discussion commands available in your `glab` version) and paste only templated wording from `docs/mr-comments.md`.
- Never approve or merge unless the user explicitly asks. Humans own final approve/merge.

## Safety

- Never force-push.
- Never invent free-form review tone when a template exists.
