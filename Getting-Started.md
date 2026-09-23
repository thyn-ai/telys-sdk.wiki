# Getting Started

Install the CLI, log in once, point your AI client at the MCP server. Five minutes.

## Install

**As a CLI** (recommended — isolated environment, on your `PATH`, not pinned to one Python):

```bash
pipx install telys
```

**As a library** (to `import telys` in your own project):

```bash
python -m venv .venv && . .venv/bin/activate
pip install telys
```

Python ≥ 3.10. Runtime platforms: **macOS arm64, Linux x86_64 / arm64**. On Windows, run under **WSL2**.

## Log in (once per machine)

```bash
telys login
```

One command does the whole onboarding: OAuth 2.0 device authorization (RFC 8628) through the accounts portal → a free Telys Developer API key → device registration (an Ed25519 keypair whose thumbprint binds the license to this machine) → a platform-signed **offline license** → download and verification of the signed on-device runtime. After that, Telys runs fully offline — no query-time network, no API key in any client config.

Useful flags: `--no-browser` (print the code instead of opening a browser), `--token` (headless/CI), `--no-install` (provision only, skip the runtime download).

## Run the MCP server

```bash
telys runtime verify   # re-verify the installed runtime's signature + license (offline)
telys mcp              # serve JSON-RPC 2.0 (protocol 2025-06-18) on stdin/stdout
```

You rarely start it by hand. Register it into your clients instead:

```bash
telys mcp install                 # auto-detect installed clients
telys mcp install --client cursor # or: claude, claude-desktop, codex, qwen, all
telys mcp status                  # show where the server is registered
```

…or add this block to a client's MCP config yourself:

```json
{
  "mcpServers": {
    "telys": {
      "command": "telys",
      "args": ["mcp"]
    }
  }
}
```

Claude Desktop, Claude Code, Cursor, Codex, and Qwen Code all speak this stdio shape. No `env` block is needed — there is no API key to pass.

## The licensing model

Introspection (`initialize`/`tools/list`) needs no credentials — the tool list is static and answers from the registry with no runtime loaded. Executing tools requires a free community login (`telys login` / device registration) — fully offline thereafter. The signed runtime loads **lazily, on the first actual tool call**; nothing is fetched, verified, or keyed at server startup.

## As a library

```python
from telys import Telys

db = Telys("./memory")
col = db.create_collection("docs", dim=768, partition_by="tenant_id")  # any dim: 384/768/1024/1536/3072…
col.add(vectors, ids=ids, metadata=metadata)      # bring your own vectors — embedding-agnostic
hits = col.search(qvec, where={"tenant_id": "acme"}, top_k=10, explain=True)
```

The **runtime is required for execution**; the **embedder is optional** — `col.add(vectors, …)` and `col.add_texts(…)` both need the runtime, but only the `*_texts` variants need an embedder (bring your own via `telys.embedding.CallableEmbedder`, or use the on-device bigram embedder). For local development you can install the runtime as a package instead of via the CLI: `pip install "telys[runtime]"`.

## Useful knobs

| Command / variable | Purpose |
| --- | --- |
| `telys mcp --path <dir>` | Memory directory (default `~/.telys/memory` or `$TELYS_MEMORY_PATH`) |
| `telys mcp --workspace <dir>` | Repo root the auto-indexer maps for `telys_repo_search` (default `$TELYS_MCP_WORKSPACE`) |
| `telys mcp --persistent-index` | Persist the repo fingerprint cache so restarts skip re-embedding an unchanged repo |
| `telys mcp --monitor` | Append every JSON-RPC request/response to `mcp-monitor.jsonl` for audit |
| `telys runtime status` / `update` | Inspect / move the installed runtime |
| `telys mem add/search/...` | Use Telys memory straight from the terminal |
| `telys serve` | Self-host a shared memory (Team tier) over a Unix socket or TCP |

## Where next

- The full tool surface: [MCP Server](MCP-Server)
- What `telys login` actually provisions, and why it can run offline: [Architecture](Architecture)
- Full product docs: [docs.telys.ai](https://docs.telys.ai) — [Quickstart](https://docs.telys.ai/quickstart-first-collection) · [CLI reference](https://docs.telys.ai/cli/overview) · [MCP integration](https://docs.telys.ai/mcp/overview)
