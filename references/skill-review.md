# Skill and prompt review

Rules for reviewing an agent skill (`SKILL.md`, `AGENT.md`, `references/`) or an embedded system prompt. No app-code changes.

## Scope

In scope: skill frontmatter, activation triggers, binding order, operating loop, page and reference structure, navigation, examples, guardrails, validation checklist.

Out of scope: implementation, tests, build logic, and any prompt rewrite that changes runtime behavior without explicit user approval. Builds and checks run for verification only.

## Review procedure

1. Read `SKILL.md`, `AGENT.md`, and the loaded `references/` file together. Note the binding order: explicit project requirements first, then `AGENT.md`, then `references/`, then external standards.
2. Check activation: `SKILL.md` frontmatter has `name` and a concrete `description`; `When to use` lists observable triggers (README polish, docs task, skill review); exclusions are explicit.
3. Check for duplication: one fact lives in exactly one place. Skill-level rules stay in `AGENT.md`; operational detail stays in exactly one `references/` file. Cut or link the rest.
4. Check verifiability: no invented flags, defaults, keys, endpoints, or performance claims. Examples trace to source, manifests, or tests.
5. Check navigation: root README → `docs/README.md` → pages stay consistent (plus book order via `SUMMARY.md` where a Tier-3 book exists); relative links only; heading anchors match GitHub slugs.
6. Check guardrails: no commits, pushes, deployments, or publications without explicit authorization; no secrets in text or screenshots; app-code tabu stated.

## Prompt hygiene

- Answer first: each page and each skill trigger opens with what it covers and who it is for.
- One page, one topic; one Diátaxis purpose per page.
- Short sentences, active voice, one name per concept; no marketing filler.
- No decorative emojis in headings; alerts only for genuinely important points.
- Small diffs: improve in place, never rewrite accurate content for style alone.

## Self-improvement boundary

No silent prompt rewrites. Propose at most one concrete delta per run, wait for explicit user approval before touching `SKILL.md`, `AGENT.md`, or persistent prompts, and report what remains unverified. How the loop runs, including the lessons log and drift rules, lives in [`self-improvement.md`](self-improvement.md) and nowhere else.
