# Versioning & Releases

Current line: **0.1.x** (`telys` 0.1.5 on PyPI; `io.github.thyn-ai/telys` 0.1.5 on the Official MCP Registry). The package follows SemVer: patch for fixes, minor for backward-compatible additions (new tools, new optional parameters), major for breaking changes to the SDK or tool contracts — announced in advance.

## The release train

Releases are cut from the **private source repo** by a zero-touch workflow (`cut-release.yml`): one version bump fans out across every pinned location in a single commit, tests run, and the artifacts publish. Nothing about releasing requires hand-editing version strings.

The multi-file bump list, visible in this mirror:

| File | What it pins |
| --- | --- |
| [`packages/telys-sdk/pyproject.toml`](https://github.com/thyn-ai/telys-sdk/blob/main/packages/telys-sdk/pyproject.toml) | The package version (`0.1.5`) |
| [`server.json`](https://github.com/thyn-ai/telys-sdk/blob/main/server.json) | The MCP Registry version + the `telys` PyPI package pin |
| [`Dockerfile`](https://github.com/thyn-ai/telys-sdk/blob/main/Dockerfile) | The Glama build recipe's `telys==0.1.5` pin |

The sync workflow then republishes the bumped tree to this mirror. The mirror itself carries **no git tags and no GitHub Releases** — the published artifacts are the release.

## The registry / Glama pin-bump rule

Glama's TDQS grades **the pinned version** of the server it builds — so a stale pin means Glama scores (and users install) last release's code. The rule: **the Glama `Dockerfile` pin is bumped in the same release commit as the package version, every release, never by hand between releases.** The `Dockerfile` header in this repo documents exactly that contract; the same discipline applies to `server.json`, which is what the Official MCP Registry serves.

Where things publish:

| Destination | Name | Cadence |
| --- | --- | --- |
| PyPI | [`telys`](https://pypi.org/project/telys) | Every release |
| Official MCP Registry | [`io.github.thyn-ai/telys`](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.thyn-ai/telys) | Every release (from `server.json`) |
| Glama | `io.github.thyn-ai/telys` | Builds from the pinned `Dockerfile` |
| Signed runtime | Fetched by `telys login` / `telys runtime update` | Runtime channel, independent of the SDK train |

The SDK version and the runtime version are deliberately separate trains: `telys version` prints the SDK + format version, and `telys runtime status` reports the installed runtime's own version.

## Verifying what you installed

- **Package:** install from PyPI with hash checking (`pip install telys==0.1.5 --require-hashes` in a locked requirements file) or via `pipx`.
- **Runtime:** verified for you, fail-closed, on install and on every `telys runtime verify` — signature + per-artifact SHA-256 against the embedded release public key. Details: [Security → The signed-runtime trust model](Security#the-signed-runtime-trust-model).

## Related

- [Architecture](Architecture) — the mirror model and the open/closed boundary
- [Security](Security) — credential handling and supply-chain verification
