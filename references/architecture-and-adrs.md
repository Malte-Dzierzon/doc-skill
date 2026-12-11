# Architecture and ADRs

Rules for architecture explanation and decision records. No app-code changes.

## Explain boundaries, not just files

Describe system boundaries, data flows, trade-offs, and why the system is built this way. Include non-code nodes as first-class citizens: entry points (binaries, CLI commands, API routers), manifests (`Cargo.toml`, `package.json`, `pyproject.toml`), CI workflows, Dockerfiles, schemas, and config files.

Scale the depth:

- Tier 1: one compact module overview, one paragraph plus at most one context diagram.
- Tier 2: C4 context/container view for the core paths plus data flows and ADRs for key decisions.
- Tier 3: full dependency graph bottom-up (leaf dependencies before callers), C4/arc42 views per subsystem, validated Mermaid diagrams.

Analyze bottom-up: leaf modules first from source, then synthesize parent pages from verified module summaries. Delegate oversized subsystems to subagents with a strict schema (purpose, public surface, dependencies, invariants, file references). Keep a module registry in working notes to prevent duplicates.

## ADRs: only what matters, immutable

Location: `docs/adr/` or `docs/decisions/` with sequential numbers like `0017-keep-billing-in-monolith.md`. One ADR per decision, 200-500 words. Format: MADR (context, drivers, considered options including doing nothing, decision, positive and negative consequences).

Skip list — no ADR for:

- cosmetic refactors, local renames, file moves, linter rules;
- easily reversible changes;
- single-module internals whose rationale is obvious from code.

Immutability: never rewrite an accepted ADR. Supersede with a new ADR and mark both directions (`Status: Superseded by ADR-XXXX`).

Label reconstruction honestly: decisions inferred after the fact from code get `Reconstructed from implementation` — code alone cannot prove historic motives.

## Diagrams and verification

Every multi-component flow gets a Mermaid diagram matching the text and the implementation, including branches and error paths. Verify file paths, symbols, CLI flags, and config keys against the repo before writing. How-to pages stay on rails: one sentence plus a link to the Explanation or Reference page for background concepts.
