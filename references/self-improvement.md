# Self-improvement loop

This page defines the only allowed self-improvement loop for this skill: prompt-gated, one delta per run, no background engine. No app-code changes.

## When to run

Run the retro only in these two cases:

1. The user explicitly asks to improve the skill, a prompt, or the working loop.
2. The validation checklist in `AGENT.md` §11 fails for a skill reason: a trigger is missing, a rule lives in two places, or navigation breaks across `SKILL.md`, `AGENT.md`, and `references/`.

## When not to run

- Do not run a retro on every documentation task.
- Do not persist lessons, rewrite prompts, or touch `SKILL.md` / `AGENT.md` without explicit user approval.
- Do not create a background job, watcher, cron task, or auto-commit loop. There is none.

## Retro procedure

1. **Observe:** name the single failure with file, line or heading, and the observed output.
2. **Expect:** state what the skill should have produced instead, in one sentence.
3. **Propose one delta:** name exactly one file and the concrete change. No second delta, no refactoring.
4. **Stop and wait:** output the proposal in the format below and wait for approval. Apply it only after approval, in the same change that fixes the reported failure.

## Proposal format

```text
Observation: <file, location, what broke>
Expected: <what the skill should have done>
Delta: <one file, concrete change>
Remaining unverified: <what still needs a check>
```

## Drift maintenance for target projects

For documented target projects, work incrementally and only on user request. Ask for the base commit when it is unknown, inspect `git diff <base>..HEAD`, and patch only the pages whose public surface changed. Cosmetic refactors inside private code, local renames, and linter-only changes trigger no rewrite. Public interfaces, CLI flags, configuration schemas, dependencies, build workflows, and system boundaries do trigger a patch or a superseding ADR. This is a prompt instruction, not a script: no state file, no watcher, no auto-update.

## Verification

- The proposal names one file and one change.
- The applied change updates `SKILL.md` triggers, the `references/` list, and the docs index entries in the same change where applicable.
- The applied change passes its checks: `git diff --check` always; `mdbook build` only where a Tier-3 book exists.
- Only checks actually executed are reported as passing.

## Lessons log

Dated, approved lessons live here and nowhere else. One line per lesson; link the change it caused.

- No entries yet.
