# Usage

This guide shows how to solve seven concrete repository-polish tasks with doc-skill. App code stays untouched.

## Contents

1. [Prerequisites](#prerequisites)
2. [Polish the README entry](#polish-the-readme-entry)
3. [Add a new page](#add-a-new-page)
4. [Document a flow with a diagram](#document-a-flow-with-a-diagram)
5. [Repair navigation and links](#repair-navigation-and-links)
6. [Review an agent skill](#review-an-agent-skill)
7. [Improve the skill](#improve-the-skill)
8. [Generate the mdBook](#generate-the-mdbook)
9. [Command and API surface](#command-and-api-surface)
10. [Generic task flow](#generic-task-flow)
11. [See also](#see-also)

## Prerequisites

- doc-skill is installed; see [Getting started](getting-started.md) for the installation steps.
- The agent has read `SKILL.md` and the binding standard `AGENT.md`.
- You work from a local checkout of the target project, so the agent can audit README, docs, and skill surfaces, using sources and manifests as evidence. App code is never modified.

## Polish the README entry

1. Ask the agent to triage the tier and read the root README together with `docs/README.md`.
2. Let the agent cut anything that duplicates a `docs/` page and keep exactly one prominent Documentation link.
3. Let the agent verify every link target and every command.
4. Confirm the page ends with the AI disclaimer followed by the license (detail: [`references/readme-polish.md`](../references/readme-polish.md)).

```text
Read SKILL.md and polish the root README entry point without duplicating docs/.
```

**Expected outcome:** the README answers in under a minute what the project is, where the docs start, and how to reach first success — with no invented URLs.

**If it fails:** the README still duplicates deep docs or links at a missing file; keep the entry and link the detail instead.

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

## Review an agent skill

1. Point the agent at `SKILL.md`, `AGENT.md`, and the affected `references/` file.
2. Let the agent check frontmatter, triggers, binding order, one-fact-one-place, navigation, and guardrails (no app-code changes, no silent behavior-changing rewrites).
3. Let the agent propose at most one concrete delta and wait for approval before touching prompts.

```text
Read SKILL.md and review the agent skill surfaces for clarity and verifiability.
```

**Expected outcome:** explicit triggers, one binding standard, no duplicated rules, and consistent README → `docs/` navigation.

**If it fails:** a rule lives in two places or a trigger is missing; consolidate the fact and link the rest.

## Improve the skill

1. Ask for the self-improvement loop explicitly, or point at the §11 checklist failure the skill caused.
2. Let the agent read [`references/self-improvement.md`](../references/self-improvement.md) and output one `Observation / Expected / Delta` proposal.
3. Approve or reject the single delta; the agent applies it only after approval and logs the lesson in the same file.

**Expected outcome:** one proposed change with file and concrete edit, then — after approval — an applied change plus a dated entry in the lessons log.

**If it fails:** the agent proposes more than one delta or rewrites skill files without approval; reject it and ask for the single-delta format again.

## Generate the mdBook

Tier-3 codebases (or explicit request) only: smaller projects stay book-free.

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

**If it fails:** read the build error, fix the named file, and rebuild; see [Troubleshooting](troubleshooting.md) for common documentation problems.

## Command and API surface

doc-skill exposes no genuine CLI or API surface: there are no commands, flags, or endpoints to reference. The only command you run directly is the skill installation command; book builds belong to Tier-3 target projects (see [Generate the mdBook](#generate-the-mdbook) above).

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

- [Getting started](getting-started.md) — install the skill and reach a first verified polish result.
- [Architecture](architecture.md) — understand the standard, the operating loop, tiers, and references.
- [Troubleshooting](troubleshooting.md) — diagnose common documentation and book build problems.
