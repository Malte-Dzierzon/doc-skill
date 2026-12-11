# Getting started

This tutorial takes you from installing doc-skill to a first verified README, docs, or skill polish result on a real project. App code stays untouched.

## Contents

1. [Outcome](#outcome)
2. [Prerequisites](#prerequisites)
3. [Install the skill](#install-the-skill)
4. [Run your first documentation task](#run-your-first-documentation-task)
5. [Check the result](#check-the-result)
6. [Understand the core concepts](#understand-the-core-concepts)
7. [First documentation flow](#first-documentation-flow)
8. [Next steps](#next-steps)

## Outcome

After following this tutorial, the skill is installed globally and an agent has polished one README entry, one documentation page, or one skill surface so that every statement traces back to verified project behavior.

## Prerequisites

- Node.js with `npx` available on your `PATH`.
- An AI agent that can read local files and run shell commands.
- A local checkout of the target project you want to polish (README, docs, or skill surfaces).

## Install the skill

Run one command:

```bash
npx skills add Malte-Dzierzon/doc-skill -g -y
```

The command registers doc-skill globally, so any agent session can load it. Two variants cover the special cases from the quick-start section:

```bash
npx skills add <path-to>/doc-skill -g -y
```

Use the local variant when you work from a checkout with uncommitted changes. Later, refresh the installation with:

```bash
npx skills update doc-skill -g -y
```

## Run your first documentation task

Point the agent at `SKILL.md` and state one concrete polish task. Keep the first task small, for example a single entry or page:

```text
Read SKILL.md and polish the root README entry point for this project without duplicating docs/.
```

The agent then works through the operating loop: it audits the repo surfaces (README, docs, skills, plus source as evidence), triages the tier, maps readers and topics, plans the file tree, writes the index and the page, adds a diagram when the page documents a flow, connects the page with relative links, and validates the change. Only large Tier-3 codebases add a book step. App code is never modified.

## Check the result

Confirm three things before you continue:

1. The new or changed page exists under `docs/` and renders on GitHub.
2. Every statement on the page traces to implementation you can open.
3. The agent reports any fact it could not verify instead of guessing it.

## Understand the core concepts

doc-skill treats GitHub-native Markdown as the canonical source. For large Tier-3 codebases the same files can additionally render as a searchable mdBook manual. The binding standard is `AGENT.md`: it wins over every other instruction on conflict. Each page serves exactly one Diataxis purpose, one fact lives in exactly one place, and the tier decides the depth: Tier 1 stays lean, Tier 2 gets a lean README plus `docs/`, Tier 3 adds a book. App code is out of scope.

## First documentation flow

The diagram below shows the path this tutorial follows, including the stop-and-report branch for unverifiable facts:

```mermaid
flowchart TD
    install[Install the skill] --> point[Point the agent at SKILL.md with a task]
    point --> audit[Audit the target project]
    audit --> write[Write the documentation page]
    write --> link[Connect pages with links]
    link --> verify{Fact verifiable?}
    verify -->|Yes| done[Report the verified result]
    verify -->|No| stop[Stop and report the gap]
```

## Next steps

- [Usage](usage.md) — solve README, docs, and skill-review tasks step by step.
- [Architecture](architecture.md) — understand the standard, the operating loop, tiers, and references.
