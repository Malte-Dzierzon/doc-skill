---
name: doc-skill
description: Create, improve, and maintain professional GitHub-native repository surfaces for any software project — README entry points, docs systems, single pages, navigation and link repair, diagram-backed flow documentation, searchable mdBook manuals, quality reviews, and agent skill / system-prompt hygiene. App code is out of scope. Use when the user asks for project documentation, README polish, docs restructuring, docs validation, a documentation book, or a skill/prompt review.
---

# doc-skill

An agent skill for creating, improving, and maintaining professional repository surfaces — README, docs, and agent skills / system prompts — for any software project. App code is out of scope.

## When to use this skill

Use this skill when the user asks you to:

- Create documentation for a software project from scratch.
- Improve, restructure, or clean up existing documentation.
- Polish or repair a root README entry point without duplicating docs/ content.
- Add a new documentation page to an existing `docs/` system.
- Document a pipeline, workflow, or process flow (with a mandatory Mermaid diagram).
- Fix documentation navigation, links, or outdated content.
- Generate a searchable mdBook manual from existing Markdown documentation (Tier-3 codebases or explicit request).
- Review documentation quality against a defined standard.
- Review or tidy an agent skill (`SKILL.md`, `AGENT.md`, `references/`) or system prompt for clarity, navigation, and verifiability.
- Improve the skill itself via the prompt-gated loop in [`references/self-improvement.md`](references/self-improvement.md): one proposed delta per run, applied only after explicit approval.

Do not write a project README from scratch alone — that is covered by a readme template, not by this skill. Polishing an existing README entry point and wiring it to `docs/` is in scope.

## Binding rules

The binding documentation standard is [`AGENT.md`](AGENT.md). Follow it in full. Nothing in this file or in `references/` overrides it; on conflict, `AGENT.md` wins.

Source hierarchy: explicit project requirements first, then `AGENT.md`, then `references/`, then external standards as supplementary guidance.

## Operating loop

1. **Audit** the target repo surfaces: root README, `docs/`, `SKILL.md` / `AGENT.md` / `references/` and prompts where present, plus source, manifests, tests, and examples as evidence. Trace claims to implementation. Never modify app code.
2. **Map** readers and topics (including skill consumers); assign each page one Diátaxis purpose; decide the smallest useful set of pages.
3. **Plan** the file tree before writing; skip pages with no real content.
4. **Write** the documentation index (`docs/README.md`) first, then focused pages with Contents and Quick links where appropriate; polish the root README entry point in the same change.
5. **Diagram** every documented pipeline or flow with a GitHub-compatible Mermaid diagram; verify it against the implementation.
6. **Book** only for Tier 3 or on explicit request: `book.toml` + `SUMMARY.md` over the same files, `mdbook-mermaid` when diagrams exist, `mdbook build`, HTML output verified. Tier 1 and Tier 2 stay book-free — state the skip reason. Detail: [`references/mdbook-integration.md`](references/mdbook-integration.md).
7. **Connect** pages with relative links and heading anchors; keep README → `docs/` navigation consistent (plus book order where a Tier-3 book exists).
8. **Validate** with the checklist in `AGENT.md` §11 plus [`references/quality-checklist.md`](references/quality-checklist.md).

Stop and report instead of guessing when a required fact cannot be verified. No commits, pushes, deployments, or publications without explicit authorization.

## References

Load only the reference needed for the current task. Each covers one operational detail:

- [`AGENT.md`](AGENT.md) — binding standard; normal polish work starts here.
- [`references/documentation-structure.md`](references/documentation-structure.md) — which pages to create, merge, or omit (Diátaxis mapping).
- [`references/readme-polish.md`](references/readme-polish.md) — root README entry-point polish without content duplication.
- [`references/skill-review.md`](references/skill-review.md) — agent skill and system-prompt review: frontmatter, binding order, scope guardrails.
- [`references/self-improvement.md`](references/self-improvement.md) — prompt-gated self-improvement: when to run a retro, one-delta proposals, incremental drift rules.
- [`references/architecture-and-adrs.md`](references/architecture-and-adrs.md) — boundaries, C4/arc42 depth per tier, MADR records with skip-list and immutability.
- [`references/markdown-navigation.md`](references/markdown-navigation.md) — Contents, Quick links, and anchor mechanics.
- [`references/diagrams.md`](references/diagrams.md) — mandatory flow diagrams, diagram-type selection, and visual rules.
- [`references/api-and-examples.md`](references/api-and-examples.md) — example-driven content, API reference standard, version awareness, GitHub-native interactivity.
- [`references/mdbook-integration.md`](references/mdbook-integration.md) — book generation, `book.toml`/`SUMMARY.md`, Mermaid wiring, compatibility, build/CI, deploy limits.
- [`references/quality-checklist.md`](references/quality-checklist.md) — copy-paste verification checklist.

## Rules

- GitHub-native Markdown only: no docs framework or custom site. The single permitted build step is mdBook rendering the same canonical Markdown; nothing else compiles the docs.
- Document verified behavior only. Never invent flags, defaults, keys, or performance claims.
- One fact lives in exactly one place; everything else links to it.
- Every documented flow ships with a matching Mermaid diagram; update both together.
- Tier-3 documentation work ships a buildable book; Tier 1 and Tier 2 stay book-free. Generated HTML is gitignored, never a second source.
- Preserve accurate existing content; improve in place instead of rewriting for style.
- App code is out of scope: never modify implementation, tests, or build logic to match docs — fix the docs or report the gap. Builds and checks run for verification only.
- Self-improvement is prompt-gated: no background engine, no silent rewrites, no persistence without approval. Detail: [`references/self-improvement.md`](references/self-improvement.md).
