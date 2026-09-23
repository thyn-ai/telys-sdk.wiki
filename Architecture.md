# Architecture

How the public repo relates to the private product, and where the open/closed boundary sits.

## The mirror model

**This repo is a mirror.** The canonical source of Telys lives in a private product repo; `thyn-ai/telys-sdk` is an allowlisted subtree synced out of it. What the allowlist admits:

- `packages/telys-sdk/` — the full open package: SDK facades, embedding/tuning interfaces, the MCP server ([`telys/mcp.py`](https://github.com/thyn-ai/telys-sdk/blob/main/packages/telys-sdk/telys/mcp.py)), the runtime loader, the CLI, embedded **public** verification keys
- Packaging and registry metadata: `pyproject.toml`, `server.json` (Official MCP Registry), `glama.json`, the Glama `Dockerfile`
- `LICENSE` (Apache-2.0) and `NOTICE`

What the allowlist keeps out: the engine source, CI/release workflows, and every private operational file. Edits flow **private → public** via the sync workflow; the mirror is not where development happens (see [Contributing](Contributing)).

## Open server, signed closed runtime

| Open, Apache-2.0 (this repo) | Closed / separately licensed |
| --- | --- |
| The `telys` Python SDK and CLI | The numerical kernel (`libame_kernel`) |
| The full MCP server (19 tools) | The signed on-device runtime the tools drive |
| The runtime *loader* and its verification logic | Runtime binaries themselves (fetched, verified, executed locally) |
| Registry/packaging metadata | License issuance (the platform control plane) |

The SDK never imports engine internals: it talks to a `RuntimeHandle` seam ([`telys/runtime.py`](https://github.com/thyn-ai/telys-sdk/blob/main/packages/telys-sdk/telys/runtime.py)) and loads the runtime through `load_runtime()`. If the runtime is absent, the loader raises `RuntimeNotInstalled` — install it with `telys login` (or, for library development, `pip install "telys[runtime]"`). As the repo's `NOTICE` states: Telys runs on the Algenta engine; the engine and its runtime are separately distributed, **not** Apache-2.0.

The runtime is verified **before first use, fail-closed**: a `manifest.json` of SHA-256 artifact hashes plus a signature, checked against public keys embedded in the package ([`telys/_keys/`](https://github.com/thyn-ai/telys-sdk/tree/main/packages/telys-sdk/telys/_keys)). Two distinct authorities, deliberately: a Telys-owned **release key** signs the runtime manifest, and a **shared platform license key** signs the offline license — one signer authority across products, so no product can mint its own licenses. `telys runtime verify` re-runs the whole check offline, any time.

## Licensing & the login flow

Licensing and billing run on the **shared platform** (accounts portal + control plane), the same substrate the other Algenta-family products use:

1. `telys login` starts an **OAuth 2.0 device authorization (RFC 8628)** against the accounts portal ([accounts.thyn.ai](https://accounts.thyn.ai)).
2. The portal issues a free **Telys Developer API key** (rotatable; control-plane auth for runtime download, renewal, device registration).
3. The CLI generates a device identity — a stable id plus an Ed25519 keypair whose thumbprint binds what comes next to this machine — and registers the device.
4. The control plane mints a **platform-signed RS256 offline license** (product-scoped and device-scoped) and the CLI downloads + verifies the signed runtime.

Two secrets, distinct roles: the API key is the rotatable control-plane credential; the license is what lets the installed runtime run **offline**. After that one login, every memory operation is local — no query-time network, no telemetry, no per-call metering. The free community plan is the default tier (`--plan telys_developer`); `telys serve` (shared, self-hosted memory) is the Team tier.

## The licensing model, in one sentence

Introspection (`initialize`/`tools/list`) needs no credentials; executing tools requires a free community login (`telys login` / device registration) — fully offline thereafter.

## Where next

- [Security](Security) — credential handling and the signed-runtime trust model
- [Versioning & Releases](Versioning-and-Releases) — the release train and the registry pins
