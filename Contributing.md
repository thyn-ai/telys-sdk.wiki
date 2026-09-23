# Contributing

Contributions are welcome — bug reports first, code by arrangement. The honest model up front: **this repo is a mirror.** The canonical Telys source lives in a private product repo; you change the private source (or get a maintainer to), and the mirror syncs it out. There is no separate public development branch.

## The fastest useful contributions

| You want to… | Do this |
| --- | --- |
| Report a bug | [Open an issue](https://github.com/thyn-ai/telys-sdk/issues) with the `telys version` output, platform (macOS arm64 / Linux x86_64 / arm64 / WSL2), and a minimal repro |
| Report a docs/wikis error | Same tracker — say which page and quote the wrong line |
| Request a capability | Open an issue describing the tool or SDK surface you want; accepted requests are implemented in the private source and flow out with the next mirror sync + release |
| Fix code | Open an issue **first** and say you're working on it — because the source of truth is private, maintainers apply accepted changes there and the sync republishes them here |

## Pull requests

PRs against the mirror are read and reviewed, but they don't merge into a living codebase — they merge into a snapshot. The practical path:

1. Open the issue, agree the change.
2. Title your PR `[telys-sdk] <Title>` (the house convention: `[<package_name>] <Title>`), one concern per PR, [Conventional Commits](https://www.conventionalcommits.org/) for the messages.
3. A maintainer ports the accepted diff to the private source; the next mirror sync brings it back here with you credited in the PR thread.

Please don't hand-edit `server.json` version pins or the Glama `Dockerfile` pin — they're bumped by the release train (see [Versioning & Releases](Versioning-and-Releases)).

## Running the package from source

```bash
git clone https://github.com/thyn-ai/telys-sdk
cd telys-sdk/packages/telys-sdk
pip install -e .
telys --help
```

The SDK, CLI, and MCP introspection all work from a source checkout with no runtime; anything that executes memory operations needs the signed runtime (`telys login`, or `pip install "telys[runtime]"` for library development).

## Ground rules

- Apache-2.0, inbound=outbound per GitHub's Terms of Service §D.6 — no CLA.
- No marketing copy in docs; state what exists, link issues for what doesn't.
- Never commit credentials, license tokens, or runtime binaries.
- Security issues go through the private channels in [Security](Security), never a public PR.

## Wiki etiquette

This wiki is the long-form companion to the README. Keep pages short and task-focused; every command and tool name must match the repo **today** (check against [`packages/telys-sdk`](https://github.com/thyn-ai/telys-sdk/tree/main/packages/telys-sdk) before saving); link absolutely to repo files and relatively between wiki pages; update the [sidebar](_Sidebar) when adding a page.
