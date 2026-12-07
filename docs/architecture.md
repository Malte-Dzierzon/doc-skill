# Architecture

This page explains how the doc-skill standard, operating loop, and book rendering fit together.

## Contents

1. [Source hierarchy](#source-hierarchy)
2. [Operating loop](#operating-loop)
3. [Single source of truth](#single-source-of-truth)
4. [See also](#see-also)

## Source hierarchy

The skill resolves conflicting guidance in a fixed order: explicit project requirements first, then `AGENT.md`, then `references/`, and finally external standards as supplementary guidance.

`SKILL.md` defines when the skill activates and the operating loop it follows. The binding documentation standard is `AGENT.md`, and nothing in `SKILL.md` or `references/` overrides it. Each file in `references/` covers one operational detail, such as navigation mechanics or book generation, and the skill loads only the reference needed for the current task.

## Operating loop

The operating loop moves from evidence to verified output. Audit establishes what the project does by tracing claims to the implementation. Map assigns each page one Diátaxis purpose and keeps the smallest useful set of pages. Plan fixes the file tree before any prose exists. Write produces the documentation index first and then focused pages. Diagram pairs every documented flow with a matching Mermaid diagram. Book renders the same files as a searchable manual. Connect links pages with relative paths and heading anchors. Validate checks the result against the checklist in `AGENT.md` before the work counts as done.

```mermaid
flowchart TD
  audit[Audit the project] --> map[Map readers and topics]
  map --> plan[Plan the file tree]
  plan --> write[Write index then pages]
  write --> diagram[Diagram each flow]
  diagram --> book[Book the same files]
  book --> connect[Connect pages with links]
  connect --> validate[Validate against the checklist]
  validate -. unverifiable fact: stop and report .-> audit
```

When a required fact cannot be verified, the loop stops and reports the gap instead of guessing. Commits, pushes, deployments, and publications stay out of scope without explicit authorization.

## Single source of truth

Markdown files are the canonical source and render directly on GitHub. mdBook reads those same files; it never replaces them. `SUMMARY.md` defines the book reading order, `book.toml` holds the configuration, and the generated HTML in `book/` stays a gitignored build artifact rather than a second source.

## See also

- [Usage](usage.md) — solve concrete documentation tasks step by step.
- [Development](development.md) — build the manual locally and contribute changes.
