# Security

If you remember one line: **never report security problems in public issues, PRs, or discussions.**

## Reporting a vulnerability

Report privately through either channel:

1. **GitHub Security Advisories** (preferred) — this repo's **Security → Report a vulnerability** tab.
2. **Email** — `security@algenta.ai` (the shared security contact for all Algenta-family products).

Include where possible: impact description, the affected component (SDK, CLI, MCP server, runtime loader), reproduction steps or PoC, and the package version tested (`telys --version`). What to expect: acknowledgement within 3 business days, initial assessment and severity triage within 7, regular updates, coordinated disclosure with a published advisory once a fix is available, and credit (unless you prefer anonymity).

## Scope

**In scope** — this repository's own code:

- The MCP server (`telys/mcp.py`) — request handling, tool dispatch, error paths
- The login/onboarding client — device-code flow, token and key storage, transport security
- The runtime loader and the signature/hash verification logic
- Insecure defaults in the package

**Out of scope for this repository** (redirect privately to `security@algenta.ai`):

- The closed runtime kernel (`libame_kernel`) itself
- The accounts portal, license issuance, and control-plane infrastructure

## Credential handling

- **Keys are lazy, per call — never at startup.** `telys mcp` starts with no credentials loaded; introspection needs none. The signed runtime and its license are located and verified on the first actual tool call, not when the server boots.
- **Two secrets, distinct roles:** a rotatable API key (control-plane auth for downloads/renewals) and a device-bound RS256 offline license (what lets the runtime run offline). Neither is ever printed to logs; the device private key is written `0600` under the Telys home directory.
- **No API key in client configs.** The MCP client config is just `command: telys, args: [mcp]` — there is no secret to leak from `mcpServers` JSON.
- Secrets on disk live under the Telys home (`~/.telys`), readable only by the owning user; overrides via `TELYS_*` env vars are honored for rotation and air-gapped deployments.

## The signed-runtime trust model

The runtime you execute is closed and arrives signed. Before first use — **fail-closed** — the loader verifies:

1. the runtime manifest's **signature** against the embedded Telys release public key ([`telys/_keys/telys_release_pub.pem`](https://github.com/thyn-ai/telys-sdk/tree/main/packages/telys-sdk/telys/_keys));
2. every artifact's **SHA-256** against that manifest;
3. the **RS256 offline license** against the embedded shared-platform license public key (issuer and audience pinned; one signer authority across products — no product-local license keys).

Only public keys ship in this repo. Rotation and self-hosted overrides: `TELYS_RELEASE_PUBKEY[_FILE]`, `TELYS_LICENSE_PUBKEY[_FILE]`, `TELYS_LICENSE_ISSUER`, `TELYS_LICENSE_AUDIENCE`. Re-check the installed runtime any time, offline: `telys runtime verify`.

## Reporting cheatsheet

- Security vulnerability → private advisory or `security@algenta.ai` (**never** a public issue)
- Ordinary bug → [GitHub Issues](https://github.com/thyn-ai/telys-sdk/issues)
- Everything else → [docs.telys.ai](https://docs.telys.ai)
