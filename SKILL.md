---
name: doc-skill
description: Create, improve, and maintain professional GitHub-native technical documentation for any software project — new docs systems, single pages, navigation and link repair, diagram-backed flow documentation, searchable mdBook manuals, and quality reviews. Use when the user asks for project documentation, docs restructuring, docs validation, or a documentation book.
---

# doc-skill

An agent skill for creating, improving, and maintaining professional technical documentation for any software project.

## When to use this skill

Use this skill when the user asks you to:

- Create documentation for a software project from scratch.
- Improve, restructure, or clean up existing documentation.
- Add a new documentation page to an existing `docs/` system.
- Document a pipeline, workflow, or process flow (with a mandatory Mermaid diagram).
- Fix documentation navigation, links, or outdated content.
- Generate a searchable mdBook manual from existing Markdown documentation.
- Review documentation quality against a defined standard.

Do not activate this skill for writing a project README alone — that is covered by a readme template, not by this skill.

## Binding rules

The binding documentation standard is [`AGENT.md`](AGENT.md). Follow it in full. Nothing in this file or in `references/` overrides it; on conflict, `AGENT.md` wins.

Source hierarchy: explicit project requirements first, then `AGENT.md`, then `references/`, then external standards as supplementary guidance.

## Operating loop

1. **Audit** the target project: source, manifests, tests, examples, existing docs, current links. Trace claims to implementation.
2. **Map** readers and topics; assign each page one Diátaxis purpose; decide the smallest useful set of pages.
3. **Plan** the file tree before writing; skip pages with no real content.
4. **Write** the documentation index (`docs/README.md`) first, then focused pages with Contents and Quick links where appropriate.
5. **Diagram** every documented pipeline or flow with a GitHub-compatible Mermaid diagram; verify it against the implementation.
6. **Book** the result by default: `book.toml` + `SUMMARY.md` over the same files, `mdbook-mermaid` when diagrams exist, `mdbook build`, HTML output verified — or the skip reason stated. Detail: [`references/mdbook-integration.md`](references/mdbook-integration.md).
7. **Connect** pages with relative links and heading anchors; update the root README entry point.
8. **Validate** with the checklist in `AGENT.md` §11 plus [`references/quality-checklist.md`](references/quality-checklist.md).

Stop and report instead of guessing when a required fact cannot be verified. No commits, pushes, deployments, or publications without explicit authorization.

## References

Load only the reference needed for the current task. Each covers one operational detail:

- [`AGENT.md`](AGENT.md) — binding standard; normal documentation work starts here.
- [`references/documentation-structure.md`](references/documentation-structure.md) — which pages to create, merge, or omit (Diátaxis mapping).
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
- Substantive documentation work ships a buildable book; generated HTML is gitignored, never a second source.
- Preserve accurate existing content; improve in place instead of rewriting for style.
