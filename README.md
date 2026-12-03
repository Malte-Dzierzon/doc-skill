<div align="center">

# doc-skill

**documentation · navigation · maintainability**

![](https://img.shields.io/github/last-commit/Malte-Dzierzon/doc-skill?style=flat-square&color=16242d&labelColor=070e15)
![](https://img.shields.io/badge/skill-agent--ready-0e0e43?style=flat-square&labelColor=070e15)
![](https://img.shields.io/badge/docs-minimalistic-16242d?style=flat-square&labelColor=070e15)

</div>

---

Agent skill that teaches an AI agent to write professional technical documentation: GitHub-native Markdown as the canonical source, mdBook as the searchable manual over the same files.

## doc-skill stack

| Layer | Software |
|---|---|
| Entry point | [`SKILL.md`](SKILL.md) |
| Binding standard | [`AGENT.md`](AGENT.md) |
| Structure decisions | [`references/documentation-structure.md`](references/documentation-structure.md) |
| Anchor mechanics | [`references/markdown-navigation.md`](references/markdown-navigation.md) |
| Diagrams & visuals | [`references/diagrams.md`](references/diagrams.md) |
| Examples, APIs, versions | [`references/api-and-examples.md`](references/api-and-examples.md) |
| Book generation | [`references/mdbook-integration.md`](references/mdbook-integration.md) |
| Verification | [`references/quality-checklist.md`](references/quality-checklist.md) |

---

## Quick start

Install once, then point your agent at `SKILL.md` with a documentation task.

```bash
npx skills add Malte-Dzierzon/doc-skill -g -y
```

Special cases:

- Local checkout with uncommitted changes: `npx skills add <path-to>/doc-skill -g -y`
- Update later: `npx skills update doc-skill -g -y`
- Pin a version by checking out a tag or commit hash before use.

---

## Capabilities

<details>
<summary><b>Write & maintain</b></summary>

- `AGENT.md` — inspect source, write focused pages: answer-first, one Diátaxis purpose per page, verified examples only.

</details>

<details>
<summary><b>Diagram flows</b></summary>

- `references/diagrams.md` — mandatory Mermaid diagrams for pipelines and flows, correct type per situation, diagram and text updated together.

</details>

<details>
<summary><b>Build the book</b></summary>

- `references/mdbook-integration.md` — `book.toml` + `SUMMARY.md` over the same canonical Markdown, Mermaid wired for both renderers, preview via `mdbook serve`, `book/` stays gitignored. Building is not publishing.

</details>

---

## Rules

<details>
<summary><b>Non-negotiables</b></summary>

- One fact in one place; no invented flags, defaults, features, or URLs.
- No decorative visuals in technical pages; no commits, pushes, or deploys without explicit approval.

</details>
