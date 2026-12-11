# README polish

Rules for §4 of `AGENT.md`: root README as entry point, not a second manual.

## What belongs in the root README

1. Project name and one concise verified description.
2. A compact link set: Documentation, Getting started, Usage, Architecture, plus real external resources.
3. What the project does and its main capabilities — verified behavior only.
4. One short install / build / use path to a first working result.
5. One short development or contribution entry point, if relevant.
6. License and essential metadata, if known.
7. One prominent docs entry: link to `docs/README.md`.
Tier rule: Tier 1 (single package, no `docs/`): README may stay self-contained. Tier 2 (multi-module, no book): shrink README to elevator pitch + quickstart + link hub into `docs/`. Tier 3 (book exists): add the book entry next to it. Every redundancy between README and deep docs drifts — cut it.

## What does not belong there

- Duplicated `docs/` pages or long guides.
- Invented published book URLs. Without a deployment, point at the raw Markdown index (Tier-3 book: local `mdbook serve`).
- Decorative badges, marketing language (`simply`, `powerful`, `robust`, `seamless`), or filler introductions.
- Commands, flags, defaults, or options that are not verified in source, manifests, or tests.

## Polish procedure

1. Read the root README and `docs/README.md` together (plus `docs/SUMMARY.md` where a Tier-3 book exists).
2. Cut anything that duplicates a `docs/` page; replace it with one link.
3. Keep exactly one prominent Documentation entry; keep the Tier-3 book entry next to it where a book exists.
4. Verify every link target exists and every command runs.
5. Confirm the README still answers in under a minute: what it is, where the docs start, how to reach first success.

## Guardrails

- App code is out of scope: fix the entry point, never the implementation.
- No commits, pushes, or publishing without explicit authorization.
