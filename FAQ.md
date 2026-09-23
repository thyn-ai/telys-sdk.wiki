# FAQ

## Is Telys free?

The SDK and MCP server are Apache-2.0 open source. Running them requires the free community plan: one `telys login` per machine (device registration, no payment). Paid tiers add things like `telys serve` (shared, self-hosted memory — Team tier). Pricing: [telys.ai/pricing](https://telys.ai/pricing).

## What needs a login, and what doesn't?

- **No login:** `initialize`, `tools/list`, `ping` — the full tool list, descriptions, and annotations answer from the static registry with no credentials and no runtime.
- **Login required:** every actual tool call — the memory operations the signed runtime executes. `telys login` once per machine; fully offline thereafter.

## Does introspection phone home?

No. `tools/list` is served from the static in-process registry; the server makes no network calls at all (`openWorldHint: false` on all 19 tools). The only network steps in the product's life are the one-time login/device-registration and optional runtime updates.

## Where does the runtime come from? Is it open source?

The numerical kernel (`libame_kernel`) is closed and ships as a signed on-device runtime: `telys login` downloads it from the release host and verifies the signature + artifact hashes locally **before first use — fail-closed**. The runtime source is not public and is licensed separately from this repo (see the repo `NOTICE`). What's open is everything around it: the SDK, the MCP server, the loader, and the verification logic. Details: [Architecture](Architecture).

## I'm logged in — does anything still leave my machine?

No. The offline license is verified locally against an embedded public key; search, add, compaction, tuning, and the repo indexer all run in-process on your machine. There is no hosted inference and no telemetry in the execution path.

## Is Windows supported?

The runtime ships for **macOS arm64** and **Linux x86_64 / arm64**. On Windows, run Telys under **WSL2** — the CLI and MCP server work there unchanged.

## Do I need an embedding API key?

No. Telys is embedding-agnostic: add your own vectors (`col.add(vectors, …)`), bring your own embedder (`telys.embedding.CallableEmbedder`), or use the built-in on-device bigram embedder. No external embedding service is required.

## How do I report a bug?

- Ordinary bug → [GitHub Issues](https://github.com/thyn-ai/telys-sdk/issues), or the shared front door [thyn-ai/feedback](https://github.com/thyn-ai/feedback).
- Security issue → **never** a public issue; see [Security](Security).

## My question isn't here

- Product docs: [docs.telys.ai](https://docs.telys.ai)
- [GitHub Issues](https://github.com/thyn-ai/telys-sdk/issues) for bugs and capability requests
