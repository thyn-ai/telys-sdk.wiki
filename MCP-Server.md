# MCP Server

`telys mcp` runs Telys as a [Model Context Protocol](https://modelcontextprotocol.io) server over **stdio**, exposing **19 tools** — the full memory surface — to any MCP client. Server source: [`packages/telys-sdk/telys/mcp.py`](https://github.com/thyn-ai/telys-sdk/blob/main/packages/telys-sdk/telys/mcp.py). Registry entry: [`io.github.thyn-ai/telys`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/telys) on the Official MCP Registry.

## Transport & protocol

- Newline-delimited **JSON-RPC 2.0** on stdin/stdout, protocol version **2025-06-18** (the server echoes the client's `protocolVersion` from `initialize`).
- Everything is local: `openWorldHint: false` on every tool — the server makes **no network calls** at query time.
- Introspection (`initialize`, `tools/list`, `ping`) answers from the static tool registry — **no credentials, no runtime**. The signed runtime loads lazily on the first real tool call.

## The 19 tools

### Search & read

| Tool | What it does | Required arguments |
| --- | --- | --- |
| `telys_search` | Semantic + lexical search over a memory collection | `collection`, `query` |
| `telys_search_lexical` | On-device BM25 keyword search | `collection`, `query` |
| `telys_get` | Exact row lookup by id (re-reads repo source slices) | `collection`, `ids` |
| `telys_ids` | List live external ids, optionally `where`-scoped | `collection` |
| `telys_count` | Live row count, optionally `where`-scoped | `collection` |
| `telys_stats` | Row counts and index state for one collection | `collection` |
| `telys_list_collections` | List saved collections in the active store | — |

### Write

| Tool | What it does | Required arguments |
| --- | --- | --- |
| `telys_add` | Add text documents (collection auto-created if absent) | `collection`, `texts` |
| `telys_upsert` | Add-or-replace rows by id (the idempotent write) | `collection`, `texts`, `ids` |
| `telys_update` | Re-embed/replace EXISTING ids (strict: ids required) | `collection`, `texts`, `ids` |
| `telys_delete` | Tombstone rows by id | `collection`, `ids` |
| `telys_create_collection` | Create a collection (fix name + partition key up front) | `name` |

### Index maintenance & tuning

| Tool | What it does | Required arguments |
| --- | --- | --- |
| `telys_compact` | Flush tombstones, merge delta into the base layout | `collection` |
| `telys_build_ivf` | Build per-partition IVF indexes (recall-floor calibrated) | `collection` |
| `telys_build_lexical` | Fit the BM25 lexical index | `collection` |
| `telys_tune` | Produce (and optionally apply) a TuningPlan | `collection` |

### Repo auto-indexer

| Tool | What it does | Required arguments |
| --- | --- | --- |
| `telys_index_repo` | Walk + chunk + ingest a repo, incrementally refreshed | — |
| `telys_repo_search` | Search the auto-indexed repo (re-indexes first, always fresh) | `query` |
| `telys_workspace_info` | Report the configured workspace, repo_id and file count | — |

## Annotations

Every tool ships static MCP annotations. The summary, read straight from the registry:

| Hint | Tools |
| --- | --- |
| `readOnlyHint: true` | `telys_search`, `telys_search_lexical`, `telys_get`, `telys_ids`, `telys_count`, `telys_stats`, `telys_list_collections`, `telys_workspace_info` |
| `destructiveHint: true` | `telys_delete`, `telys_compact` (both idempotent) |
| `idempotentHint: true` | All except `telys_add` and `telys_tune` |
| `openWorldHint: false` | **All 19** — no network, ever |

Two worth a second look: `telys_repo_search` is **not** marked read-only because it re-indexes the repo before searching (a write to the local index); `telys_upsert` — not `telys_add` — is the idempotent write path. `telys_update` is strict by contract: it refuses to insert new ids (use `telys_upsert`).

## Error model

Tool failures surface as MCP tool errors (`isError: true` with a text payload) — the server process **never crashes on input**:

| Situation | What comes back |
| --- | --- |
| Unknown tool name | `isError` + `unknown tool: <name>` |
| Bad arguments / domain failure | `isError` + `<ExceptionType>: <message>` (e.g. `ValueError: collection 'docs' does not exist (create it first)`) |
| Runtime not installed / not logged in | `isError` + `RuntimeNotInstalled: The Telys runtime is not installed. Run \`telys runtime install\` …` — execution is gated on the provisioned runtime, introspection is not |
| Unknown JSON-RPC method | JSON-RPC error `-32601 method not found` |

Each tool's advertised description spells out its parameters, defaults, and failure modes — read them via `tools/list`, no login needed.

## Where next

- Client setup and the login flow: [Getting Started](Getting-Started)
- Why execution needs a login but introspection doesn't: [Architecture](Architecture)
