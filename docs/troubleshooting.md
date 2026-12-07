# Troubleshooting

This page helps diagnose and fix common documentation and book build problems.

The general diagnostic flow is:

```mermaid
flowchart TD
  symptom[Observe the symptom] --> cause[Identify the verified cause]
  cause --> fix[Apply the fix]
  fix --> rebuild[Rebuild the book]
  rebuild --> verified[Problem verified as fixed]
  rebuild -- still broken: re-diagnose --> cause
```

## Contents

1. [Mermaid preprocessor version notice during the build](#mermaid-preprocessor-version-notice-during-the-build)
2. [Missing chapter in the summary](#missing-chapter-in-the-summary)
3. [Dead relative link or anchor](#dead-relative-link-or-anchor)
4. [Diagram renders on GitHub but not in the book](#diagram-renders-on-github-but-not-in-the-book)

## Mermaid preprocessor version notice during the build

**Cause:** mdbook-mermaid 0.17.1 logs that it was built against mdBook 0.5.0 while running under mdBook 0.5.4. The notice is informational only while the build passes.

**Fix:**

1. Confirm the build still succeeds with the verify command below.
2. Take no further action on the notice itself.
3. Re-verify after any mdBook or preprocessor version change.

**Verify:**

```bash
mdbook build
```

The build completes without errors and writes the HTML output to `book/`.

## Missing chapter in the summary

**Cause:** `SUMMARY.md` lists a chapter whose file does not exist. The book configuration sets `create-missing = false`, so a missing chapter fails loudly instead of becoming an empty placeholder.

**Fix:**

1. Decide whether the chapter should exist.
2. Create the missing file or remove its entry from `SUMMARY.md` in the same change.
3. Update every cross-page link that pointed at the added or removed path.

**Verify:**

```bash
mdbook build
```

The build succeeds with no missing-chapter error.

## Dead relative link or anchor

**Cause:** A link points at a renamed or moved file, or a fragment points at a renamed heading. Changed capitalization also breaks links on case-sensitive systems.

**Fix:**

1. Open the target file and confirm the exact lowercase filename.
2. Open the target heading and derive its anchor (lowercase words joined with hyphens).
3. Update the link to the correct relative path and fragment.
4. Search for other references to the old path and update them in the same change.

**Verify:**

```bash
grep -rn "previous-page-name" docs/
```

The search returns no remaining references to the old path. Then follow the link on the rendered page and confirm it lands on the intended section.

## Diagram renders on GitHub but not in the book

**Cause:** GitHub renders `mermaid` fences natively, but the book renders them only through the `mdbook-mermaid` preprocessor. A missing or unwired preprocessor entry leaves the diagram unrendered in the HTML output.

**Fix:**

1. Confirm `book.toml` wires the preprocessor:

```toml
[preprocessor.mermaid]
command = "mdbook-mermaid"
```

2. Confirm the HTML output uses local Mermaid assets instead of a CDN dependency.
3. Keep one Mermaid source for both renderers and never maintain parallel implementations.
4. Rebuild the book and inspect the diagram in the generated HTML (build detail: [Development](development.md)).

**Verify:**

```bash
mdbook build
```

The build succeeds and the diagram renders in the HTML output under `book/`.
