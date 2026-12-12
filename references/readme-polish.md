# README polish

Rules for §4 of `AGENT.md`: root README as entry point, not a second manual.

## What belongs in the root README

Order from top to bottom:

1. Project name (H1) and one concise verified description.
2. Badges and tags — verified states only (build, version, license), no decorative badges.
3. Banner (optional, at most one image with meaningful alt text).
4. What the project does and its main capabilities — verified behavior only.
5. One prominent docs entry: link to `docs/README.md` (plus Tier-3 book entry where a book exists).
6. One short install / build / use path to a first working result.
7. One short development or contribution entry point, if relevant.
8. AI disclaimer (default, second-to-last) — see below.
9. License and essential metadata, if known (last).
Tier rule: Tier 1 (single package, no `docs/`): README may stay self-contained. Tier 2 (multi-module, no book): shrink README to elevator pitch + quickstart + link hub into `docs/`. Tier 3 (book exists): add the book entry next to the docs entry. Every redundancy between README and deep docs drifts — cut it.

## AI disclaimer

Include this section by default, second-to-last, directly above the license. One short paragraph: what generated the repository, inside which harness — nothing more. Fill `{{harness}}` from verified context only; never invent it, never name a model.

```markdown
## AI disclaimer

This repository was generated with agentic coding assistance inside the {{harness}} harness. Errors may remain — please open an issue if you spot one.
```

Omit it only on explicit project request. Adapt the last sentence to the project's actual feedback channel.

## What does not belong there

- Duplicated `docs/` pages or long guides.
- Invented published book URLs. Without a deployment, point at the raw Markdown index (Tier-3 book: local `mdbook serve`).
- Decorative badges, marketing language (`simply`, `powerful`, `robust`, `seamless`), or filler introductions.
- A missing AI disclaimer without explicit opt-out.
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
