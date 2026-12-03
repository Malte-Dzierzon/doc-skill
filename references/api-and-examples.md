# API and example-driven documentation

Rules for concrete technical content (§7 of `AGENT.md`): examples that teach
through working code, a consistent API reference structure, version-aware
content, and honest interactivity within GitHub-native Markdown limits.

## 1. Example-driven documentation

Prefer a concrete example over an abstract description. When documenting a
feature, command, configuration option, or workflow, include an example that
shows, where relevant:

- Input values.
- The actual command or request.
- Relevant configuration.
- Expected output.
- Explanation of the result.
- Common failure cases.

```bash
$ curl -s http://localhost:8080/health
{"status":"ok","version":"1.4.2"}
```

A bare command without its expected output — or output without the command
that produced it — teaches only half the lesson. Show both, or explain why
one side is omitted.

Rules:

- Every example is checked against the current implementation: real command
  and config names, real parameters, copyable and reproducible.
- Never invent sample output and present it as verified. Unverified output
  is marked as illustrative, not stated as fact.
- Use synthetic data. No credentials, personal information, or real
  production data — in commands, outputs, or screenshots.
- Do not present pseudocode as executable code. Include required imports,
  context, or setup when an example would otherwise mislead.
- Keep each example focused on one point.

## 2. API reference standard

For projects with a meaningful public API, document each endpoint or
operation with the same structure. Omit fields that do not apply; do not pad
thin APIs with empty sections.

- Endpoint and HTTP method (real names from the implementation or the
  official API specification).
- Purpose and behavior.
- Authentication requirements.
- Required and optional parameters.
- Request headers.
- Request body and field descriptions.
- Successful responses.
- Relevant error responses.
- Pagination, where the API paginates.
- Rate limits and retry behavior, where they exist.
- A practical, compact, copyable request example.
- Version and compatibility information.

Provide language-specific examples only for languages or SDKs the project
genuinely supports. Do not generate an elaborate API reference for projects
without a meaningful public API — one `reference/api.md` with the real
surface is enough, and for trivial surfaces a section on an existing page
is better than a new file.

## 3. Version-aware documentation

Documentation must describe the correct version of the target software.
For version-sensitive projects:

- Clearly identify the documented version or supported version range.
- Check feature availability and configuration changes across versions.
- Never document a development branch as if it were a release.
- Prefer version-specific source references where appropriate.
- Identify deprecated features and migration requirements.
- Keep version-specific examples consistent with their corresponding APIs.

When the project maintains multiple supported versions, structure the docs
so readers can tell which instructions apply to their installation. When it
maintains one version, do not build a multi-version system — a single
version note is enough.

## 4. Interactive documentation under GitHub constraints

Interactive examples, embedded consoles, and generated docs sites cannot be
reproduced in plain GitHub Markdown. Instead:

- Prefer runnable, copyable snippets with shown expected outputs.
- Link to verified interactive demonstrations where they exist.
- Link to official API explorers or sandboxes where appropriate.
- Never simulate interactivity through misleading images.
- Never introduce JavaScript or a custom renderer to imitate another docs site.

GitHub-native Markdown stays the default output.

## 5. Documentation generators

Generators (Sphinx, MkDocs, Docusaurus, VitePress, and similar) are optional
solutions for projects that already require a dedicated docs website or
explicitly request one. Never introduce a framework into a repository whose
requirement is GitHub-native Markdown.

Before recommending a generator, evaluate actual project requirements,
maintenance overhead, build complexity, versioning and search requirements,
deployment and hosting, and compatibility with the existing Markdown
content. Prefer the simplest suitable solution. mdBook is exempt from this
evaluation: it renders the same canonical Markdown without a second source
(see `mdbook-integration.md`).
