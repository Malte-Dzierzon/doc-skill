# AGENT.md — Documentation and Repository Polish Standard

## Purpose

Create and maintain clean, navigable repository surfaces for **any software project** (the target project): root README entry point, multi-file Markdown documentation, and — where present — agent skills (`SKILL.md`, `AGENT.md`, `references/`) and system prompts. App code is out of scope.

Use the documentation style of [Weft](https://github.com/Weft-Rust/Weft/tree/master/docs) as the primary reference. Reproduce its information architecture and navigation principles, not its content or project-specific details.

The result must feel like a carefully maintained technical manual: compact entry points, focused topic pages, obvious navigation, reliable links, examples that match the actual code, and — where a skill exists — clear activation triggers with no duplicated rules.

## Source hierarchy

On conflict, this order wins:

1. Explicit project requirements.
2. This file (`AGENT.md`).
3. The accompanying `references/` files.
4. External documentation standards (Google developer style, Microsoft style, Diátaxis) as supplementary guidance.

## 1. First inspect the project

Before writing documentation, inspect the repository and establish what the target project actually does.

1. Read the existing `README.md`, manifests (`Cargo.toml`, `package.json`, `pyproject.toml`, `go.mod`, etc.), workspace files, configuration files, examples, tests, and relevant source modules. Where the repo contains an agent skill or system prompt, also read `SKILL.md`, `AGENT.md`, `references/`, and the prompt text.
2. Identify the actual user-facing features, commands, configuration options, public APIs, execution pipeline, architecture, and supported platforms.
3. Trace important claims to their implementation. Follow relevant functions and call paths; do not infer behavior from names alone.
4. Identify existing documentation, README entry points, skill surfaces, and links. Preserve accurate material and improve it instead of replacing it indiscriminately.
5. Build a short internal map of topics and decide which deserve their own page.
6. Record actual defaults, prerequisites, and limits from code and config — never assume them.

Do not invent features, flags, defaults, configuration keys, API endpoints, performance claims, compatibility guarantees, or architecture components. Mark anything not verified in the repository as unknown instead of presenting it as fact.

## 2. Design principles

Follow these principles throughout the documentation:

- **GitHub-native Markdown first.** The documentation must render and navigate correctly on GitHub without a custom documentation website, JavaScript, or a build step. A Tier-3 book may render these same files; it never replaces them as the source.
- **A book only for Tier 3.** Large Tier-3 codebases may ship a buildable mdBook (`book.toml` + `SUMMARY.md` + `mdbook build`) alongside the Markdown; Tier 1 and Tier 2 stay book-free. Full criteria in [`references/mdbook-integration.md`](references/mdbook-integration.md) §1.
- **Polish surfaces, not code.** README, `docs/`, skills, and prompts are in scope; implementation, tests, and build logic are never modified to match docs. Builds and checks run for verification only.
- **One page, one main topic.** Split by meaningful subject, not by arbitrary word count. Separate the four Diátaxis purposes (see §3); do not mix tutorial, how-to, explanation, and reference on one page.
- **Answer first.** Every page opens with a precise statement of purpose: what it is about, what the reader can do or learn, who it is for. No long general introductions.
- **Small entry points, detailed reference pages.** Keep the root README concise and move in-depth explanations into `docs/`. Full entry-point rules: [`references/readme-polish.md`](references/readme-polish.md).
- **Navigation is part of the content.** Readers must be able to find a section, jump to it, and follow related links without searching manually.
- **Diagrams for flows.** Every documented pipeline, workflow, or process flow includes a GitHub-compatible Mermaid diagram (see [`references/diagrams.md`](references/diagrams.md)). A flow description without a diagram is incomplete.
- **Progressive detail.** Start with the purpose and the practical answer; put edge cases, internals, and exhaustive options in later sections or dedicated reference pages.
- **No documentation theatre.** Avoid empty pages, repeated explanations, filler introductions, decorative badges, and unnecessary diagrams.
- **Examples must be real.** Prefer examples copied from or checked against the current codebase. Keep them minimal and runnable where possible.
- **Skills stay tidy.** Where a skill exists, keep one binding standard, one fact in one place, and explicit activation triggers. Full rules: [`references/skill-review.md`](references/skill-review.md).
- **Learn from the best, adapt to the constraints.** Benchmark documentation decisions against established examples (Redis commands for testable references, Stripe for API structure, the Django and PostgreSQL docs for navigable depth, the Rust Book and Go by Example for progressive learning through working code, Atlassian Git tutorials and LTTng for visual explanation and version awareness, DigitalOcean for practical guides). Extract the underlying principle and adapt it to the target project's requirements and GitHub-native Markdown limits. Never copy their layouts or introduce their frameworks.
- **Do not copy Weft's content.** The target project's terminology, commands, architecture, and file layout must come from the target project itself.

## 3. Recommended documentation layout

Use this as the starting point. Adapt it to the real feature set and omit pages that would contain no useful information.

```text
README.md
AGENT.md
book.toml                  # Tier-3 book configuration (Tier 3 only)

docs/
├── README.md                 # Documentation landing page / index
├── SUMMARY.md                # Tier-3 book reading order over the same files
├── getting-started.md        # Installation and first successful use
├── usage.md                  # Common workflows and practical examples
├── architecture.md           # Components, data flow, and design
├── configuration.md          # Configuration sources, options, and defaults
├── performance.md            # Benchmarks, profiling, and optimization notes
├── troubleshooting.md        # Symptoms, causes, and verified solutions
├── development.md            # Building, testing, contributing, local workflow
└── reference/
    ├── README.md             # Reference index
    ├── cli.md                # Commands and flags, if a CLI exists
    ├── configuration.md      # Exhaustive option reference, if warranted
    └── api.md                # Public API reference, if one exists
```

Rules for applying this layout:

- `docs/README.md` is the GitHub entry point and central index; with a Tier-3 book, `docs/SUMMARY.md` is the book's reading order over the same files. Keep both current where both exist; the index serves browsing, the summary serves sequential reading.
- Keep only pages supported by real project topics. Do not create placeholder files just to match the tree.
- If a topic is small, keep it in a relevant existing page instead of creating a separate file.
- If a reference page becomes large, split it by subsystem and add an index in that directory.
- Do not create nested directories more than two levels deep unless the content genuinely requires it.
- Keep filenames lowercase and use hyphens only when needed, e.g. `getting-started.md`.
- `reference/api.md` follows the API standard in [`references/api-and-examples.md`](references/api-and-examples.md) — but only for projects with a meaningful public API. No elaborate reference for thin surfaces.
- No documentation generator (Sphinx, MkDocs, Docusaurus, VitePress, or similar) unless the project already uses one or explicitly requests a docs website. mdBook is exempt from this rule: it renders the same canonical Markdown without a second source. Full criteria in [`references/mdbook-integration.md`](references/mdbook-integration.md) §2.

### 3.1 Documentation types (Diátaxis)

Assign each page exactly one of these purposes. See [`references/documentation-structure.md`](references/documentation-structure.md) for the decision aid.

| Type | Answers | Example page |
|---|---|---|
| Tutorial | "How do I reach a first working result?" | `getting-started.md` — guided steps to first success |
| How-to guide | "How do I solve this concrete problem?" | `usage.md`, `troubleshooting.md` — steps in order, prerequisites first |
| Explanation | "Why is it built this way?" | `architecture.md` — components, connections, design decisions |
| Reference | "What exactly does X accept or return?" | `reference/cli.md`, `reference/api.md` — complete, precise technical facts |

Do not mix purposes on one page. A how-to names prerequisites, gives steps in order (one action per step), states the expected outcome, and documents relevant errors and limits. An explanation describes architecture and trade-offs without turning into a procedure. A reference is exhaustive and precise, not a walkthrough.

Tutorials lead the reader to a working result through progressive complexity: state the desired outcome, establish prerequisites, guide through the minimum successful implementation, show the resulting behavior, explain the important underlying concepts, then link to advanced guides and reference material. Teach through small working examples; hold theory back until the reader has something practical to attach it to.

### 3.2 Project tiers (scale)

Triage the tier before planning pages. Full architecture depth: [`references/architecture-and-adrs.md`](references/architecture-and-adrs.md); entry-point rule: [`references/readme-polish.md`](references/readme-polish.md).

| Tier | Signals | README | Docs |
|---|---|---|---|
| Tier 1 — Compact | Single package, few files, low coupling | Self-contained: why, install, example, license | README plus optional `ARCHITECTURE.md` / `CONTRIBUTING.md`; no forced `docs/` |
| Tier 2 — Structured | Multi-module app/library/CLI, config or API surface, tests and CI | Lean pitch + quickstart + link hub into `docs/` | `docs/` by Diátaxis (guides, reference, decisions) |
| Tier 3 — Deep | Multi-crate/service or monorepo, deep dependencies | Lean front door + install overview + link matrix | Book over the same files (`SUMMARY.md` maintained), subsystem pages, ADRs |

For Tier 2 and Tier 3 initial builds, present the detected tier and the proposed outline (page tree, plus `SUMMARY.md` for a Tier-3 book) for approval before generating all pages, unless autonomous execution was requested. Tier 1 and small fixes proceed directly.

## 4. Root README structure

The root `README.md` is the project landing page, not the full manual.

It should normally follow this order from top to bottom:

1. Project name (H1) and a concise description.
2. Badges and tags (build, version, license) — verified states only, no decoration.
3. Banner image (optional, at most one, with meaningful alt text).
4. What the project does and its main capabilities, based only on verified behavior.
5. Documentation entry: links to Documentation, Getting started, Usage, Architecture, and relevant external resources.
6. A short installation/build/use path that gets a new user to a working result.
7. A short development or contribution entry point, if relevant.
8. AI disclaimer (default, second-to-last).
9. License and other essential project metadata, if known (last).

Add one prominent link to [`docs/`](docs/README.md) or directly to [`Documentation`](docs/README.md). Do not duplicate entire documentation pages in the root README. When the project has a Tier-3 book, also add a book entry: how to build locally (`mdbook serve` after installing mdBook and any wired preprocessor) plus a link to the raw Markdown index. Never invent a published book URL. Full entry-point rules: [`references/readme-polish.md`](references/readme-polish.md).

## 5. Documentation index (`docs/README.md`)

The documentation index must be easy to scan. Group links by reader intent or topic, with one short explanation per link.

Example structure — replace the entries with the target project's actual pages:

```markdown
# Documentation

A short sentence describing the scope of this documentation.

## Start here
- [Getting started](getting-started.md) — install the project and run it for the first time.
- [Usage](usage.md) — common workflows and practical examples.

## Internals
- [Architecture](architecture.md) — how the main components fit together.
- [Performance](performance.md) — measurement and optimization.

## Reference
- [Configuration](configuration.md) — supported settings and their behavior.
- [CLI reference](reference/cli.md) — commands and flags.

## Development
- [Development](development.md) — build, test, and contribution workflow.
- [Troubleshooting](troubleshooting.md) — diagnose common problems.
```

Do not list missing files. Every link must point to a real, maintained page.

## 6. Page structure and navigation

### 6.1 Page header

Every page starts with exactly one H1, followed by a brief answer-first explanation of what the page covers and who it is for.

For substantial pages, add a manually maintained `Contents` section near the top. Use numbered links for main sections and nested bullets for important subsections. Keep it useful; do not list every tiny heading. GitHub already provides an automatic outline from headings — add a manual Contents list only where it genuinely helps navigation.

```markdown
# Configuration

This page explains how the project loads and applies its configuration.

## Contents
1. [Configuration sources](#configuration-sources)
2. [Loading order](#loading-order)
3. [Available options](#available-options)
   - [Output settings](#output-settings)
   - [Performance settings](#performance-settings)
4. [Examples](#examples)
```

### 6.2 Quick links

Use a compact `Quick links` line when a page is long or contains several closely related sections. Place it after the short introduction or after a short note, as appropriate.

```markdown
## Quick links
[Configuration sources](#configuration-sources) | [Loading order](#loading-order) | [Options](#available-options) | [Examples](#examples)
```

Use quick links to expose the most frequently visited sections. They complement the full Contents list; they do not replace it on a large page.

### 6.3 Heading and anchor rules

Use ordinary Markdown headings. GitHub automatically creates anchor IDs from headings.

- Use descriptive, stable headings in sentence case: `## Configuration sources`, not `## Configuration Sources`.
- Prefer simple headings such as `## Configuration sources` and `### Environment variables`.
- Exactly one H1 per page. Never skip heading levels.
- Avoid duplicate headings on the same page because their generated anchors become harder to predict.
- Do not add custom HTML anchors unless GitHub's generated anchor cannot represent a real requirement.
- When changing a heading, update every Contents, Quick links, and cross-page link that points to it.

### 6.4 Navigation must work in three directions

**Within the same page:**

```markdown
[Loading order](#loading-order)
```

**To another page:**

```markdown
[Architecture](architecture.md)
```

**To a heading on another page:**

```markdown
[Configuration loading order](configuration.md#loading-order)
```

For links to another directory, use the correct relative path:

```markdown
[CLI reference](reference/cli.md)
```

Use relative paths for links inside this repository. Do not hard-code the repository's GitHub URL for internal pages; relative links continue to work on branches, forks, and local clones.

Use meaningful link labels. Avoid vague labels such as `here`, `this`, or `click here`.

### 6.5 Related links

Where useful, finish a page with a small `See also` section linking to closely related material. Child pages normally end with links to the parent section and relevant siblings. Do not add it mechanically when the page has no meaningful related destination.

## 7. Writing and technical content

- Write in clear, direct technical English unless the existing project documentation consistently uses another language.
- Prefer active voice: "The server checks the action", not "The action is checked".
- Write short, unambiguous sentences — one idea each. Cut filler words and marketing language ("simply", "powerful", "robust", "seamless"). Say what happens.
- Use one name for each concept throughout the docs. Explain a term before relying on it. Use concrete names instead of abstractions.
- Prefer short paragraphs, descriptive headings, and focused lists.
- Use tables only when they make comparisons or option references easier to scan.
- Put commands and source examples in fenced code blocks with the correct language identifier (`bash`, `toml`, `rust`, `json`, etc.).
- Explain non-obvious arguments, side effects, defaults, and failure modes.
- Distinguish clearly between required, optional, and conditional behavior. Mark optional steps explicitly.
- State prerequisites and supported platforms only when verified. Document limits and failure states honestly.
- Keep implementation details out of introductory pages unless users need them to complete a task.
- Link to source files or tests when that helps a maintainer verify a technical detail. Prefer a relative source link where GitHub can resolve it.

### Technical procedures

For concrete instructions:

1. Name prerequisites first.
2. State the goal and the expected outcome.
3. Give steps in the correct order, one concrete action per step, starting each step with a verb.
4. Provide necessary commands with correct language tags.
5. Describe the successful end state so the reader can verify it.
6. Document relevant error cases, limits, and failure states.

### Examples and code snippets

Every example must be checked against the current implementation. Full rules
for example-driven content, API references, version awareness, and
GitHub-native interactivity: [`references/api-and-examples.md`](references/api-and-examples.md).

- Do not invent commands or configuration names.
- Do not present pseudocode as executable code.
- Include required imports, context, or setup when an example would otherwise be misleading.
- Every example is syntactically correct, matches the documented version, uses real parameter and config names, and is copyable and reproducible.
- Show the command and its expected output together, explain the result, and cover common failure cases.
- No real credentials, private information, or secrets in examples. Use synthetic data.
- Keep examples focused on one point.
- Update examples when APIs, names, defaults, or behavior change.

### Performance documentation

Performance claims require evidence. Include the hardware/software context, command or workload, relevant configuration, and measurement method when available. Separate measured results from estimates and design expectations. Never describe a change as faster without a reproducible comparison or a clearly stated reason.

### Diagrams in technical pages

Every documented pipeline, workflow, or process flow includes a Mermaid diagram beside the textual explanation. The diagram never replaces the explanation: describe the key components, transitions, and decisions in the text. Full diagram rules live in [`references/diagrams.md`](references/diagrams.md).

## 8. Visual style

Aim for the clean GitHub Markdown appearance used by Weft:

- Clear H1/H2/H3 hierarchy.
- Short introductory text before detailed sections.
- A compact Contents list on substantial pages.
- A Quick links row for long pages.
- Consistent code fences and terminology.
- Diagrams for flows; screenshots only when they show something text or diagrams convey worse.
- Images stored in a predictable location such as `docs/img/`, with relative links and meaningful alt text.

Full visual rules (alerts, SVG assets, screenshots, skimmable hierarchy) live in [`references/diagrams.md`](references/diagrams.md). The short version:

- No emojis or decorative symbols in headings.
- GitHub alerts only for genuinely important points, max one to two per article.
- SVG graphics as standalone asset files, no scripts or external resources.
- Tables and callouts only where they add real value.

Avoid:

- Emoji and decorative symbols in technical documentation.
- Excessive badges, callout blocks, or nested blockquotes.
- Huge walls of prose without headings.
- Overly fragmented pages containing only a few lines.
- Repeated copies of the same explanation across several files.
- A custom docs framework, frontend app, or theme that replaces Markdown as the source — unless the project already uses one or there is a concrete requirement for it. mdBook rendering the same Markdown files is not a replacement; only introduce custom mdBook themes for a concrete visual identity or usability need.

## 9. Cross-linking and maintenance rules

Treat internal links as part of the documentation API.

Whenever a page, file, heading, command, option, or example changes:

1. Search for references to the old name or path.
2. Update the root README, documentation index, Contents lists, Quick links, and cross-page links.
3. Check that every relative path resolves to an existing file.
4. Check that every fragment points to an existing heading on the target page.
5. Remove links to deleted or obsolete material; do not leave dead navigation behind.
6. Check capitalization and spelling of filenames, because links can behave differently across operating systems.

- Do not silently break inbound links. When renaming a page or a widely referenced heading, update all known references in the same change.
- Chapter moves or renames also update `SUMMARY.md`; `book.toml` path changes stay consistent with the real directory layout.
- Skill changes update `SKILL.md` triggers, the `references/` list, and the docs index in the same change. Full rules: [`references/skill-review.md`](references/skill-review.md); self-improvement loop: [`references/self-improvement.md`](references/self-improvement.md).
- Pin mdBook and preprocessor versions wherever the book builds automatically; keep custom theme assets under version control; never depend on unspecified global tooling.
### Maintaining existing documentation

- Analyze existing documentation before changing it: read the page, its inbound links, and the code it describes.
- Analyze existing skills before changing them: read `SKILL.md`, `AGENT.md`, the affected `references/` file, and the inbound docs links.
- Preserve accurate content and improve it in place instead of rewriting it for style alone.
- When a feature or architecture changes, update the affected page at the responsible spot; do not create a second page describing the same topic.
- Remove or correct outdated information in the same change that makes it outdated.
- Never create parallel or contradictory sources for the same information. One fact lives in exactly one place; everything else links to it.

### Safety and scope guardrails

- No commits, pushes, deployments, or publications without explicit authorization. Building the book never implies publishing it: no GitHub Pages, no `gh-pages` pushes, no external hosting without a separate explicit request. Exception: a GitHub Pages / `gh-pages` deploy for this book is allowed only with separate explicit user authorization for this repo/book; the default remains build-only and building never implies publishing.
- App code is out of scope: never modify implementation, tests, or build logic to match docs. Fix the docs or report the gap; builds and checks run for verification only.
- No silent skill or prompt rewrites that change runtime behavior without explicit user approval. Propose at most one concrete delta per run. Full loop rules: [`references/self-improvement.md`](references/self-improvement.md).
- No secrets, credentials, or real private data in documentation or screenshots.
- No unnecessary changes to unaffected files.
- No large rewrites for style alone.
- Treat documentation changes like normal technical changes: traceable, verifiable, maintainable.

## 10. Implementation workflow

When asked to create or improve a project's documentation, follow this order. Each step is self-contained and verifiable before moving on; stop and report instead of guessing when a required fact cannot be verified.

1. **Audit:** inspect source, manifests, tests, and examples as evidence, plus existing README, `docs/`, skill surfaces (`SKILL.md`, `AGENT.md`, `references/`), prompts, and current links. Never modify app code. For Tier 2/3, map entry points and cross-module dependencies bottom-up (leaves before callers); include manifests, CI, Dockerfiles, and schemas as system nodes.
2. **Map:** identify the intended readers (including skill consumers), triage the tier per §3.2, and fix the smallest useful set of documentation topics.
3. **Plan:** propose or internally establish the file tree before writing. Avoid creating files without a clear purpose. For Tier 2/3 initial builds, present tier plus outline for approval unless autonomous execution was requested.
4. **Write the index first:** establish the intended navigation and page responsibilities in `docs/README.md` (plus the `SUMMARY.md` reading order for a Tier-3 book).
5. **Write focused pages:** document verified behavior and add Contents / Quick links where appropriate. Review skill surfaces per [`references/skill-review.md`](references/skill-review.md) when in scope; explain boundaries and record ADRs per [`references/architecture-and-adrs.md`](references/architecture-and-adrs.md) when architecture is in scope.
6. **Add diagrams:** draw or update the Mermaid diagram for every documented flow; verify it against the implementation.
7. **Build the book (Tier 3 only):** create or update `book.toml`, finalize `SUMMARY.md`, wire `mdbook-mermaid` when diagrams exist, and run `mdbook build`. Tier 1 and Tier 2 skip this step with a stated reason. Full rules: [`references/mdbook-integration.md`](references/mdbook-integration.md).
8. **Connect the pages:** add relative file links and direct heading links at the point where readers need them.
9. **Update the root README:** add a clear documentation entry point (Markdown index, plus local book entry only where a Tier-3 book exists) and remove duplicated detail where appropriate. Full rules: [`references/readme-polish.md`](references/readme-polish.md).
10. **Validate:** run the checks below — including the mdBook section where a book exists — and inspect the final diff.
11. **Propose skill delta (only when triggered):** follow [`references/self-improvement.md`](references/self-improvement.md); output one proposal and wait for approval before touching skill files.

Do not rewrite accurate documentation merely to make it look different. Prefer small, justified changes that improve accuracy, discoverability, or maintainability.

## 11. Validation checklist

Before finishing, verify all applicable items. Full copy-paste list: [`references/quality-checklist.md`](references/quality-checklist.md).

- [ ] Statements verified against implementation; no invented features or defaults.
- [ ] Examples show input, command, expected output, and result explanation; outputs verified, failure cases covered, synthetic data only.
- [ ] Public APIs follow the reference structure (endpoint, auth, params, responses, errors, version); examples use supported languages only.
- [ ] Documented version or range is stated; deprecations and migrations noted; examples match their version.
- [ ] One clear main purpose per page; tutorials reach a working result before introducing theory; no mixed Diátaxis types.
- [ ] Every documented flow has a GitHub-compatible Mermaid diagram matching the text.
- [ ] Root README is a concise entry point: no duplicated `docs/` content, one prominent docs link, book entry only where a Tier-3 book exists, no invented published URL.
- [ ] Skill surfaces reviewed where present: valid frontmatter, explicit triggers, one binding standard, no duplicated rules, app-code tabu stated.
- [ ] Self-improvement loop respected where triggered: one proposed delta, approval before skill edits, lesson logged in `references/self-improvement.md`.
- [ ] Images exist, are correctly linked, and carry meaningful alt text; no decoration-only assets.
- [ ] Internal links and heading fragments resolve; index lists every maintained page.
- [ ] Where a Tier-3 book exists: `book.toml` is valid and points at the canonical source dir; `SUMMARY.md` lists only existing chapters in a logical order.
- [ ] Where a Tier-3 book exists: `mdbook build` succeeds and search, navigation, diagrams, and images in the HTML output verified — or the missing prerequisite reported honestly with the build unverified.
- [ ] `git diff --check` passes; diff contains only intentional changes and no app-code modifications.
- [ ] Documentation-site builds or checks run where the target project has them. Report only checks actually executed.

If a link cannot be verified automatically, inspect its target manually. Do not claim that links or examples were validated unless they were actually checked.

## 12. Expected result

The target project should have a documentation experience with the same core qualities as Weft:

- A short project README with a clear Documentation entry point.
- A browsable `docs/` directory containing focused topic pages.
- A central documentation index.
- Clickable Contents and Quick links inside longer pages.
- Direct links to headings in other pages.
- Consistent structure and terminology.
- Accurate, maintainable technical content.
- Tidy skill surfaces where present: explicit triggers, one binding standard, no duplicated rules.
- Diagrams that make every documented flow immediately graspable.
- A buildable mdBook for Tier-3 codebases (`book.toml` + `SUMMARY.md`) rendering the same Markdown as a searchable manual with working navigation.

The objective is not to maximize the number of Markdown files. The objective is to make the right information immediately reachable, while keeping the documentation lightweight and native to GitHub.

The final measure is reader effectiveness, not presentation: can readers find what they need, understand the concept, complete the task, verify the result, grasp limits and failure cases, and keep learning without friction. Prioritize correctness, clarity, discoverability, practical usefulness, and maintainability over decoration.
