<div align="center">

# doc-skill

**documentation · navigation · maintainability**

![](https://img.shields.io/github/last-commit/Malte-Dzierzon/doc-skill?style=flat-square&color=16242d&labelColor=070e15)
![](https://img.shields.io/badge/skill-agent--ready-0e0e43?style=flat-square&labelColor=070e15)
![](https://img.shields.io/badge/docs-minimalistic-16242d?style=flat-square&labelColor=070e15)

</div>

---

Agent skill that teaches an AI agent to create, improve, and maintain professional technical documentation for any software project.

GitHub-native Markdown as the canonical source; mdBook renders the same files as a searchable manual.

## Installation

Via the Skills CLI (`npx skills`):

```bash
# From GitHub (includes only pushed state)
npx skills add Malte-Dzierzon/doc-skill -g -y

# From a local checkout (includes uncommitted changes)
npx skills add <path-to>/doc-skill -g -y
```

`-g` installs globally. Agent linking: without `-a` the CLI reuses the last selected or auto-detected agent; pass `-a <agents>` to choose explicitly (see `npx skills add --help`). Update later with `npx skills update doc-skill -g -y`.

## Skill stack

| Layer | Software |
|---|---|
| Entry point | [`SKILL.md`](SKILL.md) |
| Binding standard | [`AGENT.md`](AGENT.md) |
| Navigation mechanics | [`references/markdown-navigation.md`](references/markdown-navigation.md) |
| Structure decisions | [`references/documentation-structure.md`](references/documentation-structure.md) |
| Diagrams and visual system | [`references/diagrams.md`](references/diagrams.md) |
| Examples, APIs, versions | [`references/api-and-examples.md`](references/api-and-examples.md) |
| Book generation (mdBook) | [`references/mdbook-integration.md`](references/mdbook-integration.md) |
| Verification | [`references/quality-checklist.md`](references/quality-checklist.md) |

The agent loads `SKILL.md` and `AGENT.md` for every task and opens
only the reference file the current task needs (Progressive Disclosure).

Source hierarchy on conflict: explicit project instructions override
`AGENT.md`, which overrides the references.

---

## What the skill enforces

- **Verified behavior only.** Claims are traced to source, manifests, tests, or specs. Nothing invented — no flags, defaults, endpoints, features, or performance numbers without evidence.
- **Mandatory diagrams for flows.** Every documented pipeline, workflow, or process gets a GitHub-compatible Mermaid diagram showing the real path including branches and error handling — see [`references/diagrams.md`](references/diagrams.md).
- **Diátaxis page model.** Each page has one purpose: tutorial, how-to guide, explanation, or reference. No mixed how-to and explanation on one page.
- **Answer-first pages.** Every page opens with its purpose: what it covers, what the reader achieves, who it is for.
- **Restrained visuals.** No decorative emojis or badges in technical pages; GitHub alerts only where they earn their place; screenshots only when text or a diagram explains worse.
- **Working navigation.** Relative links, valid heading anchors, maintained Contents and Quick links, one central documentation index — plus a `SUMMARY.md` reading order over the same files.
- **Examples that teach.** Input, command, expected output, and result explanation per example — verified against the implementation, synthetic data only.
- **API references with a fixed shape.** Endpoint, auth, parameters, responses, errors, and version; language examples only for genuinely supported SDKs — see [`references/api-and-examples.md`](references/api-and-examples.md).
- **Version-aware content.** Documented version stated, deprecations and migrations noted, no unreleased branch presented as a release.
- **A book by default.** Substantive work ships a buildable mdBook: `book.toml` plus `SUMMARY.md` over the same canonical Markdown, Mermaid wired for both renderers, generated HTML gitignored — see [`references/mdbook-integration.md`](references/mdbook-integration.md).
- **Benchmarked quality.** Decisions measured against established examples (Redis, Stripe, Django, Rust Book, Go by Example, PostgreSQL, Atlassian Git tutorials, LTTng, DigitalOcean): principles extracted, layouts never copied, no framework introduced for GitHub-native output.
- **Security by default.** No secrets in docs or screenshots; no commits, pushes, or deployments without explicit authorization.

---

## Quick start

Point your agent at `SKILL.md` and give it a documentation task for any project.

```bash
git clone https://github.com/Malte-Dzierzon/doc-skill.git
```

Special cases:

- No install step exists: the skill is markdown only, the agent reads it directly.
- Pin a version by checking out a tag or commit hash before use.

---

## Using the skill

<details>
<summary><b>Create docs</b></summary>

- Agent audits source, manifests, tests, and examples, then writes `docs/README.md` first and focused topic pages after — see [`AGENT.md`](AGENT.md#10-implementation-workflow).

</details>

<details>
<summary><b>Maintain docs</b></summary>

- Agent analyzes existing pages before changing them, updates links in the same change, and never creates parallel sources — see [`AGENT.md`](AGENT.md#9-cross-linking-and-maintenance-rules).

</details>

<details>
<summary><b>Build a book from existing docs</b></summary>

- Agent maps the page set to a reading order, writes `book.toml` and `docs/SUMMARY.md`, wires `mdbook-mermaid` when diagrams exist, and verifies `mdbook build` — see [`references/mdbook-integration.md`](references/mdbook-integration.md).

</details>

<details>
<summary><b>Build and preview the book locally</b></summary>

- Install once: `cargo install mdbook mdbook-mermaid` (pin exact versions in CI via `mdbook --version`), then `mdbook-mermaid install .` in the book root when diagrams exist.
- Preview: `mdbook serve` (live rebuild at `http://localhost:3000`); static output: `mdbook build` into `book/`, which stays gitignored.
- Never publish without a separate explicit request — building is not deploying.

</details>

<details>
<summary><b>Document a pipeline or flow</b></summary>

- Agent verifies the real execution path, draws the correct Mermaid diagram type, and keeps diagram and text in sync — see [`references/diagrams.md`](references/diagrams.md).

</details>

---

## References

<details>
<summary><b>Reference files</b></summary>

- `references/` — one operational detail per file: structure decisions, anchor mechanics, diagrams and visual system, examples/APIs/versions, mdBook generation, verification checklist.

</details>
