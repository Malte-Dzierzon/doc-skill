<div align="center">

# doc-skill

**documentation · navigation · maintainability**

![](https://img.shields.io/github/last-commit/Malte-Dzierzon/doc-skill?style=flat-square&color=16242d&labelColor=070e15)
![](https://img.shields.io/badge/skill-agent--ready-0e0e43?style=flat-square&labelColor=070e15)
![](https://img.shields.io/badge/docs-minimalistic-16242d?style=flat-square&labelColor=070e15)
![](https://img.shields.io/badge/book-live-16242d?style=flat-square&labelColor=070e15)

</div>

---

Agent skill that teaches an AI agent to write professional technical documentation: GitHub-native Markdown as the canonical source, mdBook as the searchable manual over the same files.

## Documentation

- [Documentation](docs/README.md) — full manual index.
- [Getting started](docs/getting-started.md) — install the skill and reach a first working result.
- [Usage](docs/usage.md) — solve concrete documentation tasks step by step.
- [Architecture](docs/architecture.md) — how the skill standard, operating loop, and references fit together.

## Quick start

Install once, then point your agent at `SKILL.md` with a documentation task.

```bash
npx skills add Malte-Dzierzon/doc-skill -g -y
```

Special cases:

- Local checkout with uncommitted changes: `npx skills add <path-to>/doc-skill -g -y`
- Update later: `npx skills update doc-skill -g -y`

## Book

Searchable manual built with mdBook over the same Markdown sources:

```bash
cargo install mdbook --version 0.5.4
cargo install mdbook-mermaid --version 0.17.1
mdbook build
mdbook serve
```

Live book: <https://Malte-Dzierzon.github.io/doc-skill/> — deployed via the opt-in GitHub Pages workflow; unverified live until pushed.

## Development

See [Development](docs/development.md) for the local build and contribution path. Binding writing rules (one fact in one place, no invented flags, defaults, features, or URLs) live in [AGENT.md](AGENT.md); [Usage](docs/usage.md) and [Architecture](docs/architecture.md) apply them.
