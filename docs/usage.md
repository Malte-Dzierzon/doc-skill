# Usage

This guide shows how to solve four concrete documentation tasks with doc-skill.

## Contents

1. [Prerequisites](#prerequisites)
2. [Add a new page](#add-a-new-page)
3. [Document a flow with a diagram](#document-a-flow-with-a-diagram)
4. [Repair navigation and links](#repair-navigation-and-links)
5. [Generate the mdBook](#generate-the-mdbook)
6. [Command and API surface](#command-and-api-surface)
7. [Generic task flow](#generic-task-flow)
8. [See also](#see-also)

## Prerequisites

- doc-skill is installed; see [Getting started](getting-started.md) for the installation steps.
- The agent has read `SKILL.md` and the binding standard `AGENT.md`.
- You work from a local checkout of the target project, so the agent can audit sources, manifests, tests, and existing docs.

## Add a new page

1. Tell the agent which topic the page covers and which Diataxis purpose it serves.
2. Let the agent audit the implementation behind the topic.
3. Let the agent write the page under `docs/` with one H1, a scope sentence, and a Contents list.
4. Let the agent connect the page from the documentation index and related pages with relative links.

```text
Read SKILL.md and add a docs page about <topic> for this project.
```

**Expected outcome:** the page exists under `docs/`, renders on GitHub, and every statement traces to implementation.

**If it fails:** the agent stops and reports the fact it cannot verify; narrow the topic and retry.

## Document a flow with a diagram

1. Name the pipeline or process flow and point the agent at its entry point in the code.
2. Let the agent trace the flow through the implementation.
3. Let the agent describe the flow in text and add a matching GitHub-compatible Mermaid diagram.
4. Let the agent verify the diagram against the implementation and update both together on change.

**Expected outcome:** the page explains the flow in text and ships a diagram that matches the text and the code.

**If it fails:** the diagram and the implementation disagree, so the agent re-traces the code path instead of adjusting the diagram from memory.

## Repair navigation and links

1. Ask the agent to audit internal links and heading anchors across `docs/`.
2. Let the agent fix relative paths and fragments so each one points at an existing file and heading.
3. Let the agent remove links to deleted material instead of leaving dead navigation behind.

**Expected outcome:** every relative path resolves to an existing file and every fragment matches a heading on its target page.

**If it fails:** a renamed page or heading still has inbound links pointing at the old name; search for the old name and update every reference in the same change.

## Generate the mdBook

1. Ask the agent to create or update `book.toml` and `SUMMARY.md` over the same canonical Markdown files.
2. Let the agent run the local build:

```bash
mdbook build
```

3. Let the agent verify navigation, search, and diagrams in the HTML output.
4. Preview the book locally when needed:

```bash
mdbook serve
```

**Expected outcome:** `mdbook build` succeeds and the HTML output shows working navigation, search, and diagrams.

**If it fails:** read the build error, fix the named file, and rebuild; see [Troubleshooting](troubleshooting.md) for common documentation and book build problems.

## Command and API surface

doc-skill exposes no genuine CLI or API surface: there are no commands, flags, or endpoints to reference. The only commands you run directly are the skill installation commands and the local mdBook commands shown above; see [Development](development.md) for the mdBook commands and the contribution workflow.

## Generic task flow

Every task in this guide follows the same shape: meet the prerequisites, act, verify, and finish — with an error branch back to the fix and a stop branch for facts that cannot be verified:

```mermaid
flowchart TD
    prereq[Meet the prerequisites] --> act[Perform the task steps]
    act --> verify[Verify the outcome]
    verify -->|Pass| done[Done]
    verify -->|Fail| fix[Read the error and fix the cause]
    fix --> act
    verify -->|Unverifiable fact| stop[Stop and report]
```

## See also

- [Getting started](getting-started.md) — install the skill and reach a first working documentation result.
- [Architecture](architecture.md) — understand the standard, the operating loop, and the references.
- [Troubleshooting](troubleshooting.md) — diagnose common documentation and book build problems.
