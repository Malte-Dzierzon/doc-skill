# mdBook integration

First-class rules for generating a searchable mdBook HTML manual from the
project's canonical GitHub-native Markdown (§10 of `AGENT.md`). The Markdown
files remain the authoritative source; mdBook only renders them.

## 1. When the book is generated

Automatic default for every substantive documentation task: new docs systems,
restructures, multi-page additions, and flow documentation.

Skip only when the user requests Markdown-only output, the task is an
isolated README edit, the project genuinely has a single standalone page, or
an unresolvable incompatibility forbids mdBook without a second competing
system. State the reason briefly.

## 2. Single source of truth

- Markdown files are authoritative; GitHub shows them directly.
- mdBook reads the same files. Never duplicate chapters into a
  book-specific source directory.
- `SUMMARY.md` defines reading order; `book.toml` defines configuration.
- Generated HTML is a build artifact (`book/`), gitignored by default.
- Reuse an existing docs structure; never replace a working system or
  silently build a competing one. For MDX-based frameworks, assess whether
  underlying Markdown is reusable losslessly first.

## 3. Book architecture

Shape the book for a first-time reader, not as a directory listing:

- **Introduction**: what the project does, main concepts, reader expectations.
- **Getting started**: prerequisites, installation, first success.
- **Tutorials**: complete step-by-step learning, progressive complexity
  (outcome → prerequisites → minimal implementation → behavior check →
  concepts → next links).
- **Guides**: common tasks, workflows, integration, configuration.
- **Architecture/explanations**: components, data flows, decisions.
- **Reference**: API, CLI, options, errors (see `api-and-examples.md`).
- **Operations**: deployment, troubleshooting, performance, security.
- **Appendices last**: glossary, migration notes.

Create only chapters with real content. Beginners must reach first success
before implementation detail.

## 4. book.toml

```toml
[book]
title = "Project Documentation"
description = "Complete documentation for Project"
language = "en"
src = "docs"

[build]
build-dir = "book"
create-missing = false
```

Adapt title, description, authors, and language to verified project facts;
never invent authors or metadata. Rules: `src` points at the canonical docs
dir, `build-dir` never collides with sources, `create-missing = false` so
missing chapters fail loudly instead of becoming empty placeholders. Keep
default preprocessors and native search, sidebar, prev/next navigation,
syntax highlighting, and light/dark themes; add preprocessors only for a
proven need.

## 5. SUMMARY.md

Mandatory. Prefix chapters (unnumbered, root level) before numbered
chapters; `# Part headings` group numbered `- [Title](path/to/file.md)`
entries; suffix chapters stay unnumbered at the end. Every entry points to
an existing file — no draft or fictional chapters. Introduction first,
appendices last, nesting shallow. Each omitted page needs a reason; chapter
moves update every affected link and summary entry in the same change.

## 6. Mermaid in both renderers

GitHub renders `mermaid` fences natively; mdBook needs the
[mdbook-mermaid](https://github.com/badboy/mdbook-mermaid) preprocessor
whenever the book contains diagrams:

```toml
[preprocessor.mermaid]
command = "mdbook-mermaid"

[output.html]
additional-js = ["mermaid.min.js", "mermaid-init.js"]
```

Run `mdbook-mermaid install <book-dir>` so assets stay local — no CDN for
essential rendering. One Mermaid source for both platforms, never parallel
implementations. Validate syntax and inspect real HTML output; never claim
mdBook rendering works because GitHub renders it. Pin preprocessor versions
in reproducible environments. Known observation (mdbook-mermaid 0.17.1
under mdBook 0.5.4): the preprocessor logs that it was built against
mdBook 0.5.0, but the build still succeeds — informational only while the
build passes; re-verify after any mdBook or preprocessor version change.

## 7. GitHub compatibility

Prefer plain headings, relative `.md` links, Mermaid fences, fenced code
with language tags, standard lists/tables/quotes. No MDX, no custom JS
components, no framework syntax, no mdBook-only macros that mislead on
GitHub. Verify relative links and anchors in both environments; use GitHub
alerts only after checking their book presentation.

## 8. Build, test, version

```bash
mdbook serve   # local preview with live rebuild
mdbook build   # static HTML into the configured build dir
mdbook test    # Rust code examples only, not other languages
mdbook clean
```

`book/`, JS assets copied by installers, and editor backups stay out of the
canonical tree: `book.toml`, `SUMMARY.md`, chapters, and hand-written assets
are versioned. Pin exact mdBook/preprocessor versions in CI (from local
`mdbook --version`), document install prerequisites, never depend on
unspecified global tooling. mdBook is not a versioned-docs system: name the
covered version in the text; add multi-version structure only on real need.

## 9. CI without deployment

Validate in existing docs workflows or a small dedicated one: checkout, pin
and install mdBook + preprocessors, `mdbook build`, validate output,
upload HTML as an artifact on docs changes/PRs. Never enable Pages,
push `gh-pages`, change deployment settings, or publish hosting — building
is not publishing; deployment needs separate explicit authorization.

### Deployment (opt-in, explicit authorization only)

Only with separate explicit user authorization for this repo/book: deploy
`book/` to the `gh-pages` branch root via the Pages workflow
(`.github/workflows/docs.yml`). The default stays build-only. Pins:
mdBook 0.5.4, mdbook-mermaid 0.17.1. Validate `book/index.html` exists
before deploying. Trigger paths: `docs/**`, `book.toml`,
`docs/SUMMARY.md`, `.github/workflows/docs.yml`.

## 10. Failure handling

mdBook missing: detect, name the exact prerequisite, finish all source
generation, and report the build unverified. Never install system packages
silently, never claim success without a passing command, never invent a
published book URL — without a deployment, the README points at local
`mdbook serve` plus the raw Markdown.
