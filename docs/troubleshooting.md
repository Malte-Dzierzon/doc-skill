# Troubleshooting

This page helps diagnose and fix common documentation problems.

The general diagnostic flow is:

```mermaid
flowchart TD
  symptom[Observe the symptom] --> cause[Identify the verified cause]
  cause --> fix[Apply the fix]
  fix --> verify[Verify the fix]
  verify --> verified[Problem verified as fixed]
  verify -- still broken: re-diagnose --> cause
```

## Contents

1. [Dead relative link or anchor](#dead-relative-link-or-anchor)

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
