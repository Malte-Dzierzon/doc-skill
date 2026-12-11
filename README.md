<div align="center">

# doc-skill

**readme · documentation · skills · maintainability**

![](https://img.shields.io/github/last-commit/Malte-Dzierzon/doc-skill?style=flat-square&color=16242d&labelColor=070e15)
![](https://img.shields.io/badge/skill-agent--ready-0e0e43?style=flat-square&labelColor=070e15)
![](https://img.shields.io/badge/docs-minimalistic-16242d?style=flat-square&labelColor=070e15)

</div>

---

Agent skill that teaches an AI agent to polish professional repository surfaces without touching app code: README entry points, GitHub-native Markdown as the canonical source, and agent skill / system-prompt hygiene.

## Documentation

- [Documentation](docs/README.md) — full manual index.
- [Getting started](docs/getting-started.md) — install the skill and reach a first verified polish result.
- [Usage](docs/usage.md) — solve README, docs, and skill-review tasks step by step.
- [Architecture](docs/architecture.md) — how the standard, operating loop, tiers, and references fit together.

## Quick start

Install once, then point your agent at `SKILL.md` with a README, docs, or skill-review task. App code stays untouched.

```bash
npx skills add Malte-Dzierzon/doc-skill -g -y
```

Special cases:

- Local checkout with uncommitted changes: `npx skills add <path-to>/doc-skill -g -y`
- Update later: `npx skills update doc-skill -g -y`

## Development

See [Development](docs/development.md) for the local build and contribution path. Binding polish rules (one fact in one place, no invented flags, defaults, features, or URLs, no app-code changes) live in [AGENT.md](AGENT.md); [Usage](docs/usage.md) and [Architecture](docs/architecture.md) apply them.
