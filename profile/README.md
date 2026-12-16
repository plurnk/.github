# Plurnk

> An open-source agentic operating environment for persistent workspaces and workflows.

Plurnk replaces hidden context compaction with model-owned context curation, projects MCP servers lazily so agents stay fast across hundreds of live tools without pre-filtering, indexes workspaces across regex, XPath, JSONPath, full text, and tree-sitter/ANTLR4 symbols, and exposes one durable SQLite runtime over **ACPv2**, **MCP (`2026-07-28`)**, **Agent Skills**, **OAuth 2.1 / WAG**, and **OpenTelemetry**.

## Quickstart

```sh
npm install -g @plurnk/plurnk
# or: brew install plurnk/tap/plurnk
plurnk
```

## Repositories

- **[plurnk](https://github.com/plurnk/plurnk)** — one-shot CLI, scrollback-native interactive terminal, and `plurnk acp` stdio bridge.
- **[plurnk-service](https://github.com/plurnk/plurnk-service)** — daemon, virtual machine, `/acp` & `/mcp` HTTP servers, contracts, and extensions.
- **[plurnk-web](https://github.com/plurnk/plurnk-web)** — browser and installable PWA workbench with live collaborative workspace files.
- **[plurnkbot](https://github.com/plurnk/plurnkbot)** — self-hosted Telegram bot and embeddable chat bridge over ACPv2.
- **[plurnk-bench](https://github.com/plurnk/plurnk-bench)** — reproducible AppWorld, SWE-bench, and native-harness evaluations with raw ledgers.
- **[plurnk-mimetypes-extra](https://github.com/plurnk/plurnk-mimetypes-extra)** — optional tree-sitter, ANTLR4, and format handlers.

## Published Evaluation Evidence (`v13.0.0`)

- **AppWorld (`deepseek/deepseek-flash`, 10 live MCP servers / 469 unfiltered tools, zero few-shots):** `90.5%` TGC / `83.9%` SGC (`test_normal`), `85.1%` TGC / `71.9%` SGC (`test_challenge`), `$0.015/pass` — [release bundle](https://github.com/plurnk/plurnk-bench/releases/tag/evidence-2026-12-14-appworld-v13-deepseek-flash).
- **AppWorld (`Qwen4-35B-A3B-IQ4_XS` on local RTX 5070 Ti 16GB, 469 live MCP tools, `$0` API):** `89.5%` TGC (`dev`), `82.7%` TGC (`test_normal`), `2.0%` MCP error rate, `86.6%` cache hit — [release bundle](https://github.com/plurnk/plurnk-bench/releases/tag/evidence-2026-12-14-appworld-v13-rtx5070).

MIT licensed. Bring your own model.
