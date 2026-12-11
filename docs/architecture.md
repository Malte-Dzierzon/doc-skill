# Architecture

This page explains how the doc-skill standard, operating loop, tiers, and references fit together. App code is out of scope.

## Contents

1. [Source hierarchy](#source-hierarchy)
2. [Operating loop](#operating-loop)
3. [Tiers](#tiers)
4. [Single source of truth](#single-source-of-truth)
5. [Self-improvement loop](#self-improvement-loop)
6. [See also](#see-also)

## Source hierarchy

The skill resolves conflicting guidance in a fixed order: explicit project requirements first, then `AGENT.md`, then `references/`, and finally external standards as supplementary guidance.

`SKILL.md` defines when the skill activates and the operating loop it follows. The binding repository-polish standard is `AGENT.md`, and nothing in `SKILL.md` or `references/` overrides it. Each file in `references/` covers one operational detail — README polish, skill review, self-improvement, architecture and ADRs, navigation mechanics, or book generation — and the skill loads only the reference needed for the current task.

## Operating loop

The operating loop moves from evidence to verified output. Audit establishes what the repo surfaces claim by tracing them to source, manifests, tests, and examples — without modifying app code. Map triages the tier and assigns each page one Diátaxis purpose with the smallest useful set of pages. Plan fixes the file tree before any prose exists, with Tier 2/3 outlines approved first. Write produces the documentation index first and then focused pages, including README and skill surfaces. Diagram pairs every documented flow with a matching Mermaid diagram. For Tier 3, a book renders the same files as a searchable manual. Connect links pages with relative paths and heading anchors. Validate checks the result against the checklist in `AGENT.md` before the work counts as done.

```mermaid
flowchart TD
  audit[Audit repo surfaces] --> map[Map readers, tier, topics]
  map --> plan[Plan the file tree]
  plan --> write[Write index then pages]
  write --> diagram[Diagram each flow]
  diagram --> connect[Connect pages with links]
  diagram -. Tier 3 only .-> book[Book the same files]
  book --> connect
  connect --> validate[Validate against the checklist]
  validate -. unverifiable fact: stop and report .-> audit
  validate -. approved skill delta: propose one change, wait for approval .-> audit
```

When a required fact cannot be verified, the loop stops and reports the gap instead of guessing. Commits, pushes, deployments, and publications stay out of scope without explicit authorization. App code is never modified.

## Tiers

Tier 1 keeps a self-contained README. Tier 2 uses a lean README plus `docs/` by Diátaxis. Tier 3 adds a book over the same files with subsystem pages and ADRs. Detail: `AGENT.md` §3.2, [`references/architecture-and-adrs.md`](../references/architecture-and-adrs.md), and [`references/readme-polish.md`](../references/readme-polish.md).

## Single source of truth

Markdown files are the canonical source and render directly on GitHub. When a Tier-3 book exists, `SUMMARY.md` defines the book reading order over the same files, `book.toml` holds the configuration, and the generated HTML stays a gitignored build artifact rather than a second source.

## Self-improvement loop

Skill improvement runs prompt-gated, not as a background engine: a retro happens only on explicit request or when the §11 checklist fails for a skill reason, proposes at most one delta, and applies it only after approval. Approved lessons accumulate in [`references/self-improvement.md`](../references/self-improvement.md). Target-project drift work follows the same file: diff the base commit, patch only pages whose public surface changed, and ignore cosmetic private refactors. Task steps: [Usage](usage.md#improve-the-skill). Contribution path: [Development](development.md#propose-skill-improvements).


## See also

- [Usage](usage.md) — solve README, docs, and skill-review tasks step by step.
- [Development](development.md) — check changes and contribute updates.
