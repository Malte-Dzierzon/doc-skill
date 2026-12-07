# Development

This page shows how to build this manual locally, check changes, and contribute updates.

## Contents

1. [Prerequisites](#prerequisites)
2. [Local workflow](#local-workflow)
3. [Reference](#reference)

## Prerequisites

Install the exact tool versions listed in [Reference](#reference) before building. The manual contains Mermaid diagrams, so the Mermaid preprocessor is required alongside mdBook.

## Local workflow

1. Edit the canonical Markdown under `docs/` and never the generated HTML in `book/`.
2. Build the book with `mdbook build` and confirm it completes without errors.
3. Inspect the generated HTML in `book/` and confirm navigation, search, and diagrams work.
4. Preview longer reading sessions with `mdbook serve` and its live rebuild.
5. Run `git diff --check` and confirm it reports no whitespace problems.
6. Share the diff for review without committing, pushing, or publishing unless explicitly authorized.

```mermaid
flowchart TD
  edit[Edit docs] --> build[Build the book]
  build --> inspect[Inspect the HTML]
  inspect -- looks right --> done[Share the diff]
  inspect -- looks wrong --> fix[Fix the source]
  fix --> edit
```

The `book/` directory holds generated HTML only and stays out of version control as a gitignored build artifact.

## Reference

**Tool versions**

| Tool | Version | Purpose |
|---|---|---|
| mdBook | 0.5.4 | Renders the manual from the canonical Markdown |
| mdbook-mermaid | 0.17.1 | Preprocessor that renders Mermaid diagrams in the book |

**Commands**

```bash
mdbook build
```

Builds the static HTML into `book/`. The build completes without errors and writes the HTML output there.

```bash
mdbook serve
```

Serves a local preview with live rebuild for reading and review.

```bash
git diff --check
```

Reports whitespace problems. Clean output (no output) means the check passes.

```bash
mdbook --version
```

Reports the installed mdBook version. Confirm it matches the version above before reporting a build problem (see [Troubleshooting](troubleshooting.md)).
