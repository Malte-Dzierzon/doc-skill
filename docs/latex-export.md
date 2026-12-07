# LaTeX export

Markdown stays canonical; LaTeX and PDF are an optional backend only for print-ready output.

## Contents

1. [When to use LaTeX/PDF vs Markdown/mdBook](#when-to-use-latexpdf-vs-markdownmdbook)
2. [Prerequisites](#prerequisites)
3. [Steps](#steps)
4. [Expected output](#expected-output)
5. [Failure cases](#failure-cases)
6. [Upstream skill note](#upstream-skill-note)
7. [See also](#see-also)

## When to use LaTeX/PDF vs Markdown/mdBook

| Use Markdown and mdBook when | Use LaTeX and PDF when |
| --- | --- |
| The manual is read on GitHub or as searchable HTML | A print-ready or paginated PDF is required |
| Navigation, search, and links matter most | Fixed page layout, print styles, or journal formatting matter most |
| You change content frequently | The content is stable and needs a frozen release artifact |

Keep the `.md` files under `docs/` as the source of truth in both cases; the `.tex` and `.pdf` files are generated artifacts, never the canonical copy.

## Prerequisites

- TeX Live installed with `latexmk` available on `PATH`.
- Optional: Pandoc installed for the Markdown-to-LaTeX bridge.

> [!NOTE]
> The Pandoc bridge below is illustrative and was not locally verified in this repo; install Pandoc first if you want to run the conversion step.

## Steps

1. Write or update the canonical Markdown source, for example `guide.md`.
2. Convert the Markdown source to LaTeX with Pandoc.
3. Compile the generated `.tex` file to PDF with `latexmk`.
4. Verify the resulting PDF opens and the canonical HTML output is unchanged.

```bash
pandoc guide.md -o guide.tex && latexmk -pdf guide.tex
```

The export flow with its error branch is:

```mermaid
flowchart TD
    md[Write Markdown] --> tex[Convert to .tex with Pandoc]
    tex --> pdf[Compile PDF with latexmk]
    pdf --> check[Verify PDF]
    check -->|Pass| done[Done]
    check -->|Fail| fix[Read error and fix cause]
    fix --> tex
```

## Expected output

A `guide.pdf` file next to the generated `guide.tex` file. The canonical output is unchanged: the HTML manual under `book/` still builds from the same Markdown sources.

## Failure cases

- Missing TeX Live: the compile step reports that no LaTeX engine is found; install TeX Live and retry.
- Missing latexmk: the compile step reports that the `latexmk` command is not found; install the `latexmk` package and retry.
- Pandoc absent: the conversion step reports that the `pandoc` command is not found; install Pandoc or supply the `.tex` file by another route, then retry the compile step.

## Upstream skill note

The optional upstream skill at <https://github.com/ndpvt-web/latex-document-skill> documents engine auto-detection across pdflatex, xelatex, and lualatex, a latexmk backend, and verbosity control. This repo links to that skill only: no scripts or templates from it are vendored here, and none of its 27 scripts or templates are copied into this manual.

## See also

- [Usage](usage.md) — solve concrete documentation tasks step by step.
- [Development](development.md) — build the manual locally and contribute changes.
- Upstream LaTeX document skill: <https://github.com/ndpvt-web/latex-document-skill> — optional backend for print-ready output.
