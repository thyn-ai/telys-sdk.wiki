# Telys Wiki

**Telys** — embedded, on-device memory & retrieval for AI applications. In-process, **zero cloud roundtrips** at query time. Source: [thyn-ai/telys-sdk](https://github.com/thyn-ai/telys-sdk) (Apache-2.0). Hosted product docs: [docs.telys.ai](https://docs.telys.ai).

The public package carries the complete developer-facing surface: the `Telys`/`Collection` facades, query/filter types, the `EmbeddingProvider` and `Tuner`/`TuningPlan` interfaces, the full MCP server (19 tools, protocol 2025-06-18, stdio), a runtime loader, and the `telys` CLI. The numerical kernel the tools drive is a separately distributed, **signed on-device runtime** fetched by `telys login` (free community license) — the engine stays closed, the client plane is open.

## Pick your path

| I want to… | Start here |
| --- | --- |
| **Use Telys from an AI client** (Claude, Cursor, Codex, Qwen) | [Getting Started](Getting-Started) → [MCP Server](MCP-Server) |
| **Use Telys as a Python library** (`import telys`) | [Getting Started](Getting-Started#as-a-library) → [SDK README](https://github.com/thyn-ai/telys-sdk/blob/main/packages/telys-sdk/README.md) |
| **Understand the trust boundary** (mirror, signed runtime, licensing) | [Architecture](Architecture) → [Security](Security) |
| **Report a bug or contribute** | [Contributing](Contributing) → [Security](Security) |
| **Releases & registries** (release train, Glama pin, MCP Registry) | [Versioning & Releases](Versioning-and-Releases) |

Stuck? Check the [FAQ](FAQ), then [GitHub Issues](https://github.com/thyn-ai/telys-sdk/issues).

## 60-second quickstart

```bash
pipx install telys        # CLI in an isolated env — the recommended install
telys login               # free device license + signed on-device runtime — fully offline thereafter
telys runtime verify      # confirm the runtime the tools drive is present and authentic
telys mcp                 # serve JSON-RPC 2.0 (protocol 2025-06-18) on stdin/stdout
```

You rarely start the server by hand — `telys mcp install` writes the server entry into your AI client's config (Claude, Cursor, Codex, Qwen). Details: [Getting Started](Getting-Started).

## The MCP server at a glance

**19 tools** covering the full memory surface: semantic + lexical search, CRUD (`add` / `upsert` / `update` / `delete` / `get`), collection admin (`create` / `list` / `stats` / `ids` / `count`), index maintenance (`compact` / `build_ivf` / `build_lexical` / `tune`), and a repo auto-indexer (`index_repo` / `repo_search` / `workspace_info`). Every tool ships static MCP annotations; `openWorldHint: false` throughout — the server makes no network calls. Full table: [MCP Server](MCP-Server).

Introspection (`initialize`/`tools/list`) needs no credentials and no runtime. Executing memory tools requires the one-time free `telys login` (device authorization, free community plan) — fully offline thereafter, no API key in the client config.

## Architecture in one paragraph

This repo is a **mirror** of the Telys package inside the private product repo — an allowlisted subtree (SDK, MCP server, CLI, packaging metadata) synced out on every change. What you can read is the open client plane; what you execute is the signed, closed runtime (`libame_kernel`) that `telys login` downloads and verifies locally — signature and artifact hashes are checked **before first use, fail-closed**. Licensing runs on the shared platform: OAuth 2.0 device authorization (RFC 8628) through the accounts portal issues a free, device-bound RS256 offline license; after that one login, every query is local. Full picture: [Architecture](Architecture).

## Links

- Repo: [thyn-ai/telys-sdk](https://github.com/thyn-ai/telys-sdk) · PyPI: [`telys`](https://pypi.org/project/telys) (0.1.5)
- MCP Registry: [`io.github.thyn-ai/telys`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/telys)
- Website: [telys.ai](https://telys.ai) · Docs: [docs.telys.ai](https://docs.telys.ai) · Account & billing: [accounts.thyn.ai](https://accounts.thyn.ai)
