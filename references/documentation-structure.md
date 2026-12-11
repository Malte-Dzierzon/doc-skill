# Documentation structure

Decision aid for §3 of `AGENT.md`. It adds no new rules; it helps you choose the smallest useful page set.

## Start from the default tree

```text
docs/
├── README.md              # index, always required
├── SUMMARY.md             # Tier-3 book reading order (Tier 3 only)
├── getting-started.md     # installation + first success
├── usage.md               # common workflows
├── architecture.md        # components, data flow
├── configuration.md       # options and defaults
├── troubleshooting.md     # symptoms → verified fixes
├── development.md         # build, test, contribute
├── performance.md         # only with real measurements
└── reference/             # only if exhaustive detail is warranted
```

## Create, merge, or omit

| Project reality | Decision |
|---|---|
| CLI with flags | Keep `reference/cli.md`; merge small config into `configuration.md`. |
| Library with public API | Keep `reference/api.md`; merge usage examples into `usage.md`. |
| Single config file, few keys | No `reference/` directory; one `configuration.md` is enough. |
| No measurable perf work | Omit `performance.md` entirely, including from the index. |
| Small project (< 3 topics) | Document in root README + one or two `docs/` pages; skip the rest. |
| Large subsystem (auth, plugins) | New focused page (e.g. `authentication.md`), linked from the index. |

## Map each page to one Diátaxis purpose

Assign each planned page exactly one purpose before writing. Splitting by
purpose prevents how-to steps and long explanations from mixing on one page.

| Purpose | Answers | Typical pages |
|---|---|---|
| Tutorial | "Can I get it working?" | `getting-started.md` |
| How-to guide | "How do I do X?" | `usage.md`, `configuration.md` (task parts), `troubleshooting.md` |
| Explanation | "Why and how does it work?" | `architecture.md` |
| Reference | "What exactly exists?" | `reference/cli.md`, `reference/api.md`, exhaustive option lists |

`development.md` usually mixes a how-to (build/test commands) with reference
(tool versions, script inventory) — keep the steps up front and push
exhaustive detail into later sections. `performance.md` mixes explanation
(method) with reference (numbers) — label estimates as estimates.

## Smells

- A page under ~15 lines that will never grow → merge it into its neighbor.
- Two pages answering the same question → keep one, link from the other.
- A `reference/` directory with a single short file → fold it into the parent page.
- Nesting deeper than `docs/reference/*.md` → flatten unless the content genuinely requires it.

## Versions and glossary

- One maintained version → document it plainly, no version-switching machinery. Multiple supported versions → state the version or range each instruction applies to.
- A glossary page only when the project introduces enough specialized terminology to justify one; otherwise explain terms where they first appear.
- With a Tier-3 book, `docs/SUMMARY.md` derives from the kept page set: every maintained page gets a chapter slot in reading order; merged or omitted pages get none. File moves update the summary in the same change.
