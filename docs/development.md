# Development

This page shows how to check documentation changes and contribute updates.

## Contents

1. [Local workflow](#local-workflow)
2. [Propose skill improvements](#propose-skill-improvements)

## Local workflow

1. Edit the Markdown under `docs/`; there is no generated output to touch.
2. Confirm every relative link resolves to an existing file and every fragment matches a heading on its target page.
3. Run `git diff --check` and confirm it reports no whitespace problems.
4. Share the diff for review without committing, pushing, or publishing unless explicitly authorized.

```mermaid
flowchart TD
  edit[Edit docs] --> verify[Verify links and diff]
  verify --> inspect[Read the rendered page]
  inspect -- looks right --> done[Share the diff]
  inspect -- looks wrong --> fix[Fix the source]
  fix --> edit
```

## Propose skill improvements

Skill changes follow [`references/self-improvement.md`](../references/self-improvement.md): one proposed delta per run, applied only after explicit approval, with the approved lesson logged in that same file. Keep the change small — `SKILL.md` triggers, the `references/` list, and the docs index entries in the same change — then verify with `git diff --check`. No background jobs, no auto-commits. Task steps: [Improve the skill](usage.md#improve-the-skill). Loop mechanics: [Architecture](architecture.md#self-improvement-loop).
