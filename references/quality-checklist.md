# Quality checklist

Copy-paste verification for §11 of `AGENT.md`. Check all applicable items before finishing README, docs, or skill polish work.

## Navigation

- [ ] Root README links to the documentation index.
- [ ] Root README is a concise entry point: no duplicated `docs/` content, one prominent docs link, no invented published URL.
- [ ] README ends with the AI disclaimer followed by the license.
- [ ] `docs/README.md` links to every maintained page, with one-line purpose each.
- [ ] Every listed page exists; no links to missing files or removed headings.
- [ ] Substantial pages have a Contents section; long pages add Quick links.
- [ ] Same-page anchors match GitHub-generated slugs; cross-page links use correct relative paths and valid fragments.
- [ ] Skill changes update `SKILL.md` triggers, the `references/` list, and the docs index in the same change.
- [ ] Self-improvement change, where triggered, proposes one delta, waits for approval, and logs the approved lesson in `self-improvement.md`.
- [ ] No dead image paths.

## Content

- [ ] Each page has one H1, a scope sentence, and exactly one main topic.
- [ ] Each page's first sentence answers its purpose (answer-first).
- [ ] Page matches its declared Diátaxis purpose; no mixed how-to and explanation on one page.
- [ ] How-to pages stay on rails: background concepts get one sentence plus a link to an Explanation or Reference page, not a full digression.
- [ ] Examples and configuration names verified against current source, tests, or manifests.
- [ ] No invented flags, defaults, keys, endpoints, features, or compatibility claims.
- [ ] Unverifiable statements marked as unknown, not stated as fact.
- [ ] Each how-to lists prerequisites, one action per step, and the expected result.
- [ ] Examples show input, command or request, expected output, and result explanation; outputs verified, not invented.
- [ ] Examples cover common failure cases and use synthetic data only.
- [ ] Public APIs follow the reference structure (endpoint, auth, params, responses, errors, version); language examples only for supported SDKs.
- [ ] Documented version or range stated; version-sensitive content matches its release; deprecations and migrations noted.
- [ ] Tutorials reach a working result before introducing theory.
- [ ] Performance statements carry hardware context, workload, and method; estimates labeled as estimates.
- [ ] Terminology consistent across pages; terms explained before use.
- [ ] Sentence case for headings; no skipped heading levels.
- [ ] No duplicated explanations, placeholder pages, or filler sections.

## Diagrams

- [ ] Every documented pipeline or flow has a Mermaid diagram.
- [ ] Diagram matches the verified implementation, including branches and error paths.
- [ ] Correct diagram type chosen (flowchart, sequence, state, ER).
- [ ] Eight nodes or fewer per diagram, or split into sub-processes.
- [ ] Mermaid renders on GitHub (not only in an external editor).
- [ ] Diagram and surrounding text updated together.

## Visual

- [ ] Images exist and are correctly linked with relative paths and alt text.
- [ ] No decorative emojis in headings; alerts used sparingly (max one to two per article).
- [ ] No screenshots with secrets or personal data; screenshots match the current software state.
- [ ] No unnecessary decorative elements, cards, badges, or tables.

## Security and scope

- [ ] No secrets, credentials, or personal data in text, code, or screenshots.
- [ ] No commits, pushes, deployments, or publications made without authorization.
- [ ] App code untouched: no implementation, test, or build-logic changes; builds and checks ran for verification only.
- [ ] No silent skill or prompt rewrites that change runtime behavior without explicit user approval.
- [ ] Diff contains only intentional documentation changes.

## Maintenance and tools

- [ ] Existing accurate content preserved and improved in place.
- [ ] Changed headings, files, commands, or options updated in README, index, Contents, Quick links, and cross-page links.
- [ ] No parallel or contradictory sources for the same fact.
- [ ] Approved skill lessons live only in `self-improvement.md`; no parallel lessons file.
- [ ] Tier matches reality: Tier 1 README self-contained, Tier 2/3 README is a lean entry plus `docs/` or book.
- [ ] `git diff --check` passes.
- [ ] Ran available automated checks and reported actual results: `markdownlint-cli2`, `lychee`, `Vale`, `skills-ref validate` (only what is installed or sensibly integrable; no new dependencies for a check alone).

## mdBook (Tier-3 books only)

Only checked where a Tier-3 book exists; Tier 1 and Tier 2 skip this section.
- [ ] `book.toml` exists, is valid, and points at the canonical source directory; `create-missing = false`.
- [ ] `SUMMARY.md` exists; every chapter points to an existing file; no empty or fictional chapters; order is a logical reading progression.
- [ ] Every meaningful documentation page is either a chapter or has a stated reason for exclusion.
- [ ] `mdbook build` succeeds; search, sidebar, prev/next navigation, and images verified in the HTML output.
- [ ] Mermaid diagrams render in the built book (preprocessor wired when diagrams exist); versions compatible. Distinguish verified rendering (screenshot or inspected DOM output) from mere JS presence.
- [ ] CI workflow, if present, is reported honestly: a written but never executed workflow counts as unverified, not as passing.
- [ ] Generated `book/` output is gitignored; `book.toml`, `SUMMARY.md`, chapters, and theme assets are versioned.
- [ ] README documents the book entry point and local build; no invented published URL; no deployment without authorization.
