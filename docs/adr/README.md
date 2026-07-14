# Architecture Decision Records (ADRs)

We record lasting technical decisions as ADRs so humans and agents share the same context.

## When an ADR is required

Write an ADR when the change:

- Introduces or replaces a significant library, service, or pattern
- Changes API contracts, data models, or auth boundaries
- Sets a convention the team must follow going forward
- Resolves a meaningful trade-off with lasting consequences

Skip ADRs for routine bugfixes, docs-only edits, and local refactors that do not set policy.

## Lifecycle

| Status | Meaning |
|--------|---------|
| **Proposed** | Under discussion; not yet binding |
| **Accepted** | Binding for the project |
| **Deprecated** | Still true historically; avoid for new work |
| **Superseded** | Replaced by another ADR (link it) |

## Naming

Files live in this folder as:

```text
NNNN-short-kebab-title.md
```

- `NNNN` is a zero-padded sequence (`0001`, `0002`, …)
- Copy [`template.md`](template.md) for new ADRs
- Link Accepted ADRs from MR descriptions when relevant ([`docs/mr-comments.md`](../mr-comments.md))

## Who reviews

Tech leads (or the owning squad) review Proposed ADRs. Mark **Accepted** only after review agreement. Agents must treat **Accepted** ADRs as binding and call out conflicts.

## Index

| ADR | Title | Status |
|-----|-------|--------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
