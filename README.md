# Suwappu Docs

> **Use [suwappu.bot/docs](https://suwappu.bot/docs) for current documentation.** It is built from
> [`gitbook/`](https://github.com/0xSoftBoi/suwappubot/tree/main/gitbook) in the core repository, where CI checks it against the API.
> This repository was last aligned with the product on 2026-08-08 and may lag it.

Builder documentation for Suwappu's hosted MCP server, TypeScript/Python SDKs, Agent REST API, A2A interface, and example projects.

## Principles

- Start builders on read-only discovery, quotes, and simulation.
- Name custody boundaries explicitly: unsigned self-custody preparation is not managed execution.
- Separate repository source versions from packages that are actually published.
- Discover chains, tools, resources, prompts, and Agent Card capabilities at runtime.
- Keep examples copyable without putting secrets in source.

## Local preview

```bash
npm i -g mint
mint dev
```

Validate links with:

```bash
mint broken-links
```

The core implementation lives in [0xSoftBoi/suwappubot](https://github.com/0xSoftBoi/suwappubot).
