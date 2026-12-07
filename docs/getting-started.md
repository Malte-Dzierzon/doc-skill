# Getting started

This tutorial takes you from installing doc-skill to a first verified documentation result on a real project.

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

After following this tutorial, the skill is installed globally and an agent has produced or improved one documentation page that traces back to verified project behavior.

## Prerequisites

- Node.js with `npx` available on your `PATH`.
- An AI agent that can read local files and run shell commands.
- A local checkout of the target project you want to document.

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

Point the agent at `SKILL.md` and state one concrete documentation task. Keep the first task small, for example a single page:

```text
Read SKILL.md and add a usage page for this project under docs/.
```

The agent then works through the operating loop: it audits the project sources, maps readers and topics, plans the file tree, writes the page, adds a diagram when the page documents a flow, books the result, connects the page with relative links, and validates the change.

## Check the result

Confirm three things before you continue:

1. The new or changed page exists under `docs/` and renders on GitHub.
2. Every statement on the page traces to implementation you can open.
3. The agent reports any fact it could not verify instead of guessing it.

## Understand the core concepts

doc-skill treats GitHub-native Markdown as the canonical source and renders the same files as a searchable mdBook manual. The binding standard is `AGENT.md`: it wins over every other instruction on conflict. Each page serves exactly one Diataxis purpose, and one fact lives in exactly one place while every other page links to it.

## First documentation flow

The diagram below shows the path this tutorial follows, including the stop-and-report branch for unverifiable facts:

```mermaid
flowchart TD
    install[Install the skill] --> point[Point the agent at SKILL.md with a task]
    point --> audit[Audit the target project]
    audit --> write[Write the documentation page]
    write --> build[Build the book]
    build --> verify{Fact verifiable?}
    verify -->|Yes| done[Report the verified result]
    verify -->|No| stop[Stop and report the gap]
```

## Next steps

- [Usage](usage.md) — solve concrete documentation tasks step by step.
- [Architecture](architecture.md) — understand the standard, the operating loop, and the references.
