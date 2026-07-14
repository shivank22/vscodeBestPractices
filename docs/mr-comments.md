# Standard MR and review comments

Single source of truth for streamlined GitLab merge request wording. Agents (especially **Reviewer-push**) must use these templates. Fill placeholders in `{{braces}}`; keep the section headers and tone.

Edit this file to tune corp wording; do not invent parallel styles in skills or agents.

---

## 1. MR description

Use when creating or updating an MR (`glab mr create` / `glab mr update`).

```markdown
## Summary
{{1–3 bullets describing what changed and why}}

## Test plan
- [ ] {{manual or automated check}}
- [ ] {{manual or automated check}}

## Risks
{{none / short risk note}}

## ADRs
{{none / links to docs/adr/NNNN-*.md}}
```

---

## 2. Approve

```markdown
**Approve** — Looks good. {{optional one-line note}}
```

---

## 3. Request changes (blocking)

```markdown
**Request changes** — Blocking: {{what must be fixed before merge}}.
Expected: {{concrete expected outcome}}.
```

---

## 4. Nit (non-blocking)

```markdown
**Nit** — {{small polish suggestion}}. Non-blocking.
```

---

## 5. Question

```markdown
**Question** — {{clarifying question}}. Happy to approve once answered.
```

---

## 6. Security / ADR flag

```markdown
**Security / ADR** — {{risk or decision conflict}}. Please confirm against {{docs/adr/… or security expectation}} before merge.
```

---

## 7. Push / ready note

Use on the MR discussion (or in the description footer) after push / when opening an MR.

```markdown
**Ready for review** — Branch pushed. Summary: {{one sentence}}. Please review against the test plan in the description.
```
