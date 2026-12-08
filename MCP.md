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
| `authoring_taxonomy` | `mcp:read` | Return the canonical taxonomy: subjects, themes, topics, difficulties, question types, and vocabulary themes. |
| `questions_search` | `mcp:read` | Search question metadata by subject, theme, topic, difficulty, free text, or caller-owned (`mine`). |
| `questions_get` | `mcp:read` | Fetch one question by ID, including choices, correct index, and explanation. |
| `questions_create` | `mcp:write` | Create a question with choices or an open-response answer. |
| `questions_update` | `mcp:write` | Update only the supplied fields of an existing question. |
| `mocks_list` | `mcp:read` | List every mock exam visible to the caller. There are no filters, including no subject filter. |
| `mocks_get` | `mcp:read` | Fetch one mock exam and its questions, including mock-only questions. |
| `mocks_create` | `mcp:write` | Create a mock exam with inline questions and module slot assignments in one step. |
| `mocks_update` | `mcp:write` | Update a mock's title, slug, description, or module slot ID lists. It does not accept inline questions. |
| `mocks_duplicate` | `mcp:write` | Duplicate an existing mock under a new title and optional slug. |
| `vocabulary_search` | `mcp:read` | Search vocabulary cards by free text or theme. |
| `vocabulary_create` | `mcp:write` | Add a vocabulary flashcard. |
| `vocabulary_update` | `mcp:write` | Update only the supplied fields of an existing flashcard. |

Read-only clients only need `mcp:read`. Authoring workflows that create or
update content need `mcp:write` (which implies read).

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
