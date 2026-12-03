# Diagrams and visual system

Mandatory rules for §7–§8 of `AGENT.md`. GitHub-native rendering only: no docs
framework, no external diagram images for processes, no JavaScript.

## 1. Mandatory diagrams for pipelines and flows

Every documented technical pipeline, workflow, or process flow MUST include a
Mermaid diagram. Without it the description is incomplete.

Applies to:

- data processing and data flow
- automation workflows
- agent and tool execution
- API and request lifecycles
- build and deployment pipelines
- authentication processes
- decision logic and branching
- communication between services
- background jobs and async processing
- state transitions and lifecycle processes

```mermaid
flowchart TD
    Start([Trigger]) --> Input[Validate input]
    Input --> Valid{Input valid?}
    Valid -- No --> Error[Return error]
    Valid -- Yes --> Process[Process data]
    Process --> Store[(Store result)]
    Store --> End([Done])
```

Never diagram an unverified process. Never invent architecture:
every node and edge must trace to source code, tests, manifests, or existing
specs. When the process changes, update description and diagram together.

## 2. Choose the right diagram type

| Situation | Type | Example |
|---|---|---|
| Workflows, pipelines, decision processes, component relationships | `flowchart TD` (default) | build pipeline, auth flow |
| Horizontal flow that stays readable | `flowchart LR` | short linear chain, max ~5 boxes |
| Time-ordered communication between parts | `sequenceDiagram` | API request lifecycle |
| States and lifecycle transitions | `stateDiagram-v2` | job states, session lifecycle |
| Data models and relationships | `erDiagram` | schema overview |

Use any other Mermaid type only for a concrete benefit, not for variety.

## 3. Diagram quality rules

1. Show the real flow: all relevant branches, conditions, and transitions.
2. Base every element on verified implementation, not plausible guesses.
3. Cover success and error paths where they exist.
4. Show retries, timeouts, and async handoffs where they exist.
5. Use short, unambiguous labels.
6. Keep the diagram understandable without the surrounding text — but still
   explain components, transitions, and decisions in the text.
7. Prefer ~8 nodes or fewer per diagram. Split large processes into logically
   grouped sub-processes instead of one overloaded chart.

Defaults and prohibitions:

- `flowchart TD` is the default so diagrams stay narrow.
- No unnecessary colors, complex styling, overloaded nodes, or experimental
  Mermaid features.
- Only syntax the GitHub-supported Mermaid version renders. A chart that
  works solely in an external editor does not count as verified.

## 4. Visual hierarchy and alerts

Design for skimming: descriptive headings, short intros, small paragraphs,
code blocks where they help, tables only for real comparisons or structured
reference data. No decorative cards, badges, tables, or callouts.

No arbitrary emojis in headings. No decorative symbols before H1/H2/H3.
Use a consistent heading hierarchy, precise section names, and GitHub alerts
for genuinely important points only — max one to two per article as a guide:

```markdown
> [!NOTE]
> Additional context.

> [!TIP]
> A useful shortcut.

> [!IMPORTANT]
> Information required to reach the goal.

> [!WARNING]
> A relevant warning.

> [!CAUTION]
> Risk such as data loss or security issues.
```

## 5. SVG banners and header graphics

Custom SVG graphics are allowed for README headers, project overview pages,
selected visual explanations, branding, and project identity — only when the
graphic adds real value. No large decorative banners on normal sub-pages.

Rules:

- Store SVG as a standalone asset file.
- Keep vector graphics simple and cleanly structured.
- No embedded scripts or event handlers.
- No unnecessary external resources.
- Provide meaningful alt text; use relative image paths.
- GitHub renders SVG images and the `picture` element. Light/dark variants
  are allowed only when both add genuine visual value.

## 6. Screenshots

Use screenshots only when they show something text or diagrams convey worse.

Rules:

- Store image files in a traceable asset location (e.g. `docs/img/`).
- Write meaningful alt text.
- No personal information, credentials, or real secrets.
- Screenshots must match the current software state; remove or update
  outdated ones.
