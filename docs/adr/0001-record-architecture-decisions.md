# ADR 0001: Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-07-14
- **Deciders:** Team

## Context

Technical choices were scattered across chats, MRs, and tribal knowledge. New teammates and AI agents lacked a durable record of why the system looks the way it does.

## Decision

We use Architecture Decision Records under `docs/adr/`. Significant, lasting tech decisions are written as ADRs using `template.md`, reviewed, and marked Accepted before they become binding.

## Consequences

- Pros: shared history, clearer MR review, agents can check Accepted ADRs before large changes.
- Cons: small overhead to write and review ADRs; discipline required to keep the index current.

## Alternatives considered

- **Wiki-only docs** — drift-prone and easy to ignore in reviews.
- **No formal decisions** — fastest short-term; costly onboarding and inconsistent agent behavior.
