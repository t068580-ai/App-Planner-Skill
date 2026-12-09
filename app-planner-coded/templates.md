# Templates

## PLAN.md structure

```markdown
# Build Plan — Version 1

Based on [PRD.md](PRD.md) · <date>

This plan splits version 1 into small milestones. Each milestone ends with:
- **Try it:** something a person can open and use.
- **Commit:** one commit with all the work for that milestone.

Tick the box when the milestone is tried and committed.

## 1. How the pieces fit
| Part | Tool | What it does |
|---|---|---|

### Folder layout (one repo)
<tree>

### Rules for the whole build
- Money ... / Times ... / Languages ... / Security ... / Undecided third parties ... / Undecided numbers ... / Test data ...

## 2. Milestones

### Phase A — Foundations

- [ ] **M1. Project setup**
  - <what gets built>
  - Tables: `...`
  - **Try it:** <what a person does and sees>
  - **Commit:** `<message>`

### Phase B — ...

## 3. Tables
All tables have `id`, `created_at` and `updated_at` unless noted.

### <Group>
| Table | What it stores |
|---|---|

## 4. Decisions needed before certain milestones
| Before | Decision (PRD open question) |
|---|---|
```

A typical phase order for a marketplace: Foundations → Listings → Buying and paying → Talking → When plans change → Fulfilment and after → Admin and launch.

## CLAUDE.md template (keep under 40 lines)

```markdown
# <App name>

<One line: who it's for and what it does.>

## Read first
- [docs/PRD.md](docs/PRD.md): what we are building and why.
- [docs/PLAN.md](docs/PLAN.md): milestones, tables and stack.

## Stack
- `<folder>`: <tool> (<what it is for>)

## How to work
1. **One milestone at a time.** Finish the current milestone in PLAN.md before starting the next.
2. **Plan before you build.** Write a short plan for the milestone and get my OK before writing code.
3. **After each milestone:**
   - Check it works by doing its "Try it" step.
   - Explain the changes in simple words.
   - Commit (using the milestone's commit message) and push.
   - Tick the milestone's box in PLAN.md.
4. **Never change docs/PRD.md without asking me first.**

## Rules from the plan
- <4 to 6 rules every session must follow>
```
