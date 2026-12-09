# MCP endpoint

The platform exposes a Model Context Protocol (MCP) endpoint for AI-assisted
authoring. Its tools let an MCP client search and edit the question bank, build
mock exams, and inspect vocabulary without using the web UI.

## Endpoint

```
https://<your-origin>/mcp
```

Transport: Streamable HTTP (`POST /mcp` with a JSON-RPC 2.0 envelope).

## Authentication

Both personal access tokens (PATs) and OAuth access tokens are accepted as bearer
credentials:

```
Authorization: Bearer extra_pat_…
```

Create a PAT under **Settings → API tokens** in the workspace dashboard. OAuth
connector clients can instead complete the authorization-code flow under
`/oauth/*` and present the resulting access token the same way.

## Available tools and required scopes

| Tool | Scope | Purpose |
|------|-------|---------|
| `authoring_taxonomy` | `mcp:read` | Return the canonical taxonomy plus common source aliases (`WIC`, `ALG`, `CS`, …). |
| `taxonomy_resolve` | `mcp:read` | Resolve a source code or human label (e.g. `WIC`, `ALG`, `Words in Context`) to canonical keys. |
| `questions_search` | `mcp:read` | Search question metadata by subject, theme, topic, difficulty, free text, or caller-owned (`mine`). Returns `has_more` and `next_offset`. |
| `questions_get` | `mcp:read` | Fetch one question by ID, including choices, correct index, and explanation. |
| `questions_create` | `mcp:write` | Create a question with choices or an open-response answer. |
| `questions_create_many` | `mcp:write` | Create several bank questions atomically through the kit validator. |
| `questions_update` | `mcp:write` | Update only the supplied fields of an existing question. |
| `mocks_list` | `mcp:read` | List every mock exam visible to the caller. Pass `include_ids: false` for a compact list. |
| `mocks_get` | `mcp:read` | Fetch one mock exam and its questions, including mock-only questions. |
| `mocks_validate` | `mcp:read` | Dry-run a mock payload; returns every validation error and a preview without writing. |
| `mocks_create` | `mcp:write` | Create a mock exam with inline questions and module slot assignments in one step; returns the mock, question IDs, and slot counts. |
| `mocks_update` | `mcp:write` | Update a mock's title, slug, description, or module slot ID lists. It does not accept inline questions. |
| `mocks_duplicate` | `mcp:write` | Duplicate an existing mock under a new title and optional slug. |
| `import_validate` | `mcp:read` | Validate any question/mock/vocabulary kit and return every error plus a preview. |
| `import_commit` | `mcp:write` | Validate and commit a kit atomically; returns the created IDs. |
| `vocabulary_search` | `mcp:read` | Search vocabulary cards by free text or theme. |
| `vocabulary_create` | `mcp:write` | Add a vocabulary flashcard. |
| `vocabulary_update` | `mcp:write` | Update only the supplied fields of an existing flashcard. |

Read-only clients only need `mcp:read`. Authoring workflows that create or
update content need `mcp:write` (which implies read).

## Math content rule

Every math expression in a math question must be KaTeX-delimited: `$...$` for
inline math, `$$...$$` for display math. Delimit the whole expression, not just
the exponent: `$f(x)=x^2+3x-4$`, not `f(x) = x^2 + 3x - 4`.

A standalone equation goes in its own `$$...$$` block with a blank line before
and after, and the prose follows on a new line. Never glue prose to the closing
delimiter (`$$f(x)=90+80x$$For…`) and never put a display equation inside a
sentence. Short variable references stay inline: `$f$`, `$x$`.

Never send Unicode superscripts (`x²`), bare `^`, `√`, `π`, `θ`, `°`, `≤`,
`≥`, `≠`, `±`, `×`, `÷`, or `≈` outside the delimiters. The import/commit
validator rejects them with an `invalid input` error, and `questions_create`,
`questions_update`, `mocks_create`, and the import tools all run through it.

One expression is one math segment. Do not tear a single expression into
several `$...$` pieces, and never leave a call, an operator, or an exponent in
plain text:

| Rejected | Write instead |
| --- | --- |
| `The function $f$($x$) is defined…` | `The function $f(x)$ is defined…` |
| `The equation $t$ = 12$s$ + 13` | `The equation $t=12s+13$` |
| `The graphs of $y$ = $3x$ + 5` | `The graphs of $y=3x+5$` |
| ``$L$(4) = 19 and $L$(−2) = −5`` | ``$L(4)=19$ and $L(-2)=-5$`` |
| `$190x^{undefined}$` | `$190x^{2}$` |
| `$E(x)=3\cdot2^{@@M6@@}$` | `$E(x)=3\cdot2^{cx}$` |

Everything inside `$...$` is LaTeX, ASCII only: `-` not `−`, `\pi` not `π`,
`\theta` not `θ`, `\sqrt{a}` not `√a`, `\le` / `\ge` / `\ne` not `≤` / `≥` / `≠`,
`\cdot` not `·`, and `$20^\circ\text{C}$` not `20°C`. A literal dollar sign in a
price is `\$`: `from \$40 to \$45`, never `$40 ... $45`.

The validator also rejects converter leftovers: an unresolved image token
(`@@M6@@`) and the literal word `undefined` inside math both fail with
`invalid input`.

Prefer `mocks_validate` before `mocks_create` on a large PDF/HTML import: it
returns the full error list, so one pass fixes every problem.

Mocks are validated and published by `mocks_create` in a single step: there is
no draft state to edit afterwards.

## No-delete rule

The MCP endpoint intentionally does **not** expose destructive operations. A
PAT-backed or OAuth-backed client cannot delete questions, mocks, vocabulary, or
tokens. Deletion is reserved for the web UI so there is always a human in the
loop. Revoke a token from the Settings page instead.

## OAuth discovery

The endpoint publishes RFC 9728 / RFC 8414 metadata:

- `GET /.well-known/oauth-protected-resource`
- `GET /.well-known/oauth-authorization-server`

Authorization code flow is served under `/oauth/*`. For CI and scripting, a PAT
bypasses the OAuth dance entirely.
