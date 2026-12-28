# Plurnk

> An open-standards, self-hosted agentic operating environment: a model-agnostic virtual machine daemon exposing persistent, non-compacted workspaces to any chat room, browser, terminal, or peer agent over `/acp`, `/mcp`, and `/notifications`.

- **Perpetual Context.** Like a "perpetual stew" for your tokens, Plurnk discards compaction in favor of ongoing, model-owned context curation.
- **Universal Patterns.** Workspace files and streams are indexed automatically, letting the model explore and edit in bulk by regex, XPath, JSONPath, full text, and tree-sitter symbols.
- **Multi-Principal Workspaces.** One durable session graph across interactive terminals, collaborative web and chat rooms, and unattended schedules.

![A live Plurnk workspace shared across the Unix CLI, Plurnk Term, Plurnk Web, and PlurnkBot](https://raw.githubusercontent.com/plurnk/plurnk/main/docs/media/session.webp)

> [!TIP]
> <a href="https://plurnk.github.io/plurnk-book/"><img src="https://plurnk.github.io/plurnk-book/cover/cover-ebook.png" alt="Practicing Plurnk cover" align="right" width="120"></a>
>
> **Read the free book — [Practicing Plurnk: Building Agentic Solutions with Plurnk](https://plurnk.github.io/plurnk-book/)** ([PDF & EPUB](https://github.com/plurnk/plurnk-book/releases/latest)), or mount it directly as an Agent Skill (`skill://plurnk-book/`):
>
> ```sh
> plurnk skills add plurnk-book https://github.com/plurnk/plurnk-book.git --ref skill
> ```
> <br clear="right">

## Quickstart

```sh
npm install -g --ignore-scripts @plurnk/plurnk
plurnk # starts the background daemon on :1066 (CLI, Plurnk Term, and Plurnk Web)
```

Or install via [`install.sh` / Homebrew / Docker / Dev Containers](https://github.com/plurnk/plurnk#get-started), or invite the hosted [`@plurnkbot`](https://plurnk.ai) on Telegram for zero-install collaborative and social plurnking.

## Ecosystem

| Repository | Role |
| --- | --- |
| **[plurnk](https://github.com/plurnk/plurnk)** | Unix CLI, scrollback-native **Plurnk Term** (`pi-tui`), `plurnk acp` `stdio` bridge, and installation recipes. |
| **[plurnk-book](https://github.com/plurnk/plurnk-book)** | **[Practicing Plurnk](https://plurnk.github.io/plurnk-book/)** — free online book teaching agentic solutions with Plurnk. |
| **[plurnk-web](https://github.com/plurnk/plurnk-web)** | Browser and installable PWA workbench (`http://127.0.0.1:1066/`) with live collaborative workspace files. |
| **[plurnkbot](https://github.com/plurnk/plurnkbot)** | Self-hosted Telegram and chat room bridge over ACPv2 (powers hosted [`@plurnkbot`](https://plurnk.ai)). |
| **[plurnk-service](https://github.com/plurnk/plurnk-service)** | Agentic operating environment daemon, virtual machine, `/acp` & `/mcp` endpoints, contracts, and bundled extensions. |
| **[plurnk-bench](https://github.com/plurnk/plurnk-bench)** | Reproducible AppWorld, SWE-bench, SkillsBench, and MCPMark evaluations ([published release bundles](https://github.com/plurnk/plurnk-bench/releases)). |
| **[plurnk-mimetypes-extra](https://github.com/plurnk/plurnk-mimetypes-extra)** | Optional Tree-sitter, ANTLR4, and binary format handlers for `@plurnk/plurnk-mimetypes`. |

MIT licensed. Bring your own model. Report issues in **[plurnk/plurnk](https://github.com/plurnk/plurnk/issues/new/choose)**.
