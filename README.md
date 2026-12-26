<p align="center">
  <img src="./assets/n2n-memory-logo.png" width="92" alt="n2n-memory logo">
</p>

# n2n-memory

Give your coding assistant a record of decisions it can look up in a new session. n2n-memory is a local MCP server that keeps a separate knowledge graph in each project.

[![npm](https://img.shields.io/npm/v/n2n-memory?style=flat&label=npm&color=007ec6)](https://www.npmjs.com/package/n2n-memory)
[![Monthly downloads](https://img.shields.io/npm/dm/n2n-memory?style=flat&label=Monthly%20downloads&color=2ea44f)](https://www.npmjs.com/package/n2n-memory)
[![CI](https://img.shields.io/github/actions/workflow/status/n2ns/n2n-memory/ci.yml?branch=main&style=flat&label=CI)](https://github.com/n2ns/n2n-memory/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/n2ns/n2n-memory?style=flat&label=License&color=64748b)](https://github.com/n2ns/n2n-memory/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/n2ns/n2n-memory?style=flat&label=Stars&color=e3b341&logo=github)](#-star-history)

[Quick start](#-quick-start) · [Tools reference](./docs/TOOLS_REFERENCE.md) · [简体中文](./docs/README_zh.md)

For example, record how a report defines a day. The next time you change the report, ask your assistant to look up that decision. The assistant reads and writes project knowledge in `.mcp/memory.json` and active task context in `.mcp/context.json` through MCP tools.

![One session saves the ReportDay decision and a second session retrieves it. Another project has a separate memory file.](docs/images/project-memory.svg)

## 🚀 Quick start

Requires Node.js 20 or later, npm 10 or later, and an MCP client that can start a local stdio server.

### 1. Configure your MCP client

#### Claude Desktop (Windows)

Configuration file: `%APPDATA%\Claude\claude_desktop_config.json`

```json
{
  "mcpServers": {
    "n2n-memory": {
      "command": "npx",
      "args": ["-y", "n2n-memory"]
    }
  }
}
```

#### Cursor / VS Code

Add a local stdio server named `n2n-memory`. Set the command to `npx` and the arguments to `["-y", "n2n-memory"]`. In VS Code, set `type` to `stdio`.

#### Other MCP clients
- The server uses stdio MCP and can be wired to any MCP client that supports local command execution.
- If your client supports it, set `N2N_LOG_LEVEL=debug` only when troubleshooting local path resolution.

### 2. Usage guide

#### Save and retrieve a decision

Open a test Git repository and ask your assistant:

> Use `n2n_add_entities` to create a decision named `ReportDay` with the observation “Reports use UTC day boundaries.” Ask me to confirm the project root before initializing memory.

Start a new session in the same project. Ask the assistant to read `ReportDay` with `n2n_open_nodes`. The result should include the UTC rule you saved.

⭐ If your next session picks up a decision you saved here, [star n2n-memory on GitHub](https://github.com/n2ns/n2n-memory).

#### Project paths and team sharing

This service is path-driven. AI assistants should pay attention to:

1. **Absolute Project Root**: When calling any `n2n_*` tool, provide the absolute path of the current project root or workspace top-level directory (`projectPath`).
2. **Initialization Handshake**: The first call in a project that has no `.mcp/` yet does **not** create anything. The server detects the project root and replies with `status: "AWAITING_CONFIRMATION"` and a `detectedRoot`. Call the same tool again with `confirmNewProjectRoot` set to that exact `detectedRoot` to initialize memory. Folders without a real project marker (`.git`, `package.json`, language build files, …) are rejected outright, so memory is never created in an arbitrary directory.
3. **Auto Storage**: Durable memory is saved to `[ProjectPath]/.mcp/memory.json`; active task context is saved to `[ProjectPath]/.mcp/context.json`.
4. **Collaboration**: Commit `.mcp/memory.json` when the knowledge graph should be shared with the team. Commit `context.json` only if your workflow wants active task state shared.

Storage layout inside each project:

```text
<project-root>/
└── .mcp/
    ├── memory.json    # durable knowledge graph — commit to share with the team
    └── context.json   # active task context — usually kept local
```

Recommended `.gitignore` policy for teams that want to share durable memory:

```gitignore
.mcp/context.json
!.mcp/
!.mcp/memory.json
```

If your project memory may contain private implementation details, keep the whole `.mcp/` directory ignored.

#### Available tools

- **Graph writes** (`n2n_add_entities`, `n2n_add_observations`, `n2n_create_relations`): add entities, observations, and relations to build the knowledge graph.
- **Graph reads** (`n2n_read_graph`, `n2n_get_graph_summary`, `n2n_search`, `n2n_open_nodes`): read the full graph, get a lightweight summary, search, or open specific entities.
- **Context** (`n2n_update_context`): update active task state before commits and handoffs.
- **Maintenance** (`n2n_delete_entities`, `n2n_delete_observations`, `n2n_delete_relations`, `n2n_export_markdown`): delete entities, observations, or relations; export the graph to Markdown.

See [Tools reference](./docs/TOOLS_REFERENCE.md) for parameter schemas and usage notes.

## ⚙️ Configuration

n2n-memory runs as a stdio MCP server with no CLI subcommands — start it with `npx -y n2n-memory` (or `n2n-memory` once installed). Storage location is derived from the `projectPath` you pass to each tool, not from configuration.

| Variable | Description | Default |
| --- | --- | --- |
| `N2N_LOG_LEVEL` | Set to `debug` (case-insensitive) for full project paths. By default, the logger shows only the project directory name. | unset |

## 🔐 Security and governance notes

- `n2n_delete_entities`, `n2n_delete_observations`, and `n2n_delete_relations` are destructive and should be governed by review workflows.
- Keep `context.json` uncommitted by default, and commit `.mcp/memory.json` only when team sharing is intentional.
- Existing but unreadable JSON files are treated as data integrity errors, not as empty memory.
- Export paths must be relative and must stay inside the project root.
- Relations that point to missing entities are rejected.
- Generic README-only folders are not treated as project roots; use a real project marker such as `.git`, `package.json`, or language-specific build files.
- Full local paths are hidden from server logs by default. Set `N2N_LOG_LEVEL=debug` when diagnosing path issues.
- See [SECURITY.md](./SECURITY.md) for vulnerability reporting.

## 📖 Related docs

- **[Design](./docs/DESIGN.md)**: Why project-level isolation?
- **[Tools reference](./docs/TOOLS_REFERENCE.md)**: MCP tool parameter schemas and usage notes.
- **[Development](./docs/DEVELOPMENT.md)**: How to build, test and extend.
- **[Roadmap](./ROADMAP.md)**: Planned features and what's coming next.
- **[Changelog](./CHANGELOG.md)**: Version history and incident recovery.
- **[Contributing](./CONTRIBUTING.md)**: How to report issues and contribute.
- **[Security](./SECURITY.md)**: How to report vulnerabilities.

## More from N2NS Lab

- [N2N Nexus](https://github.com/n2ns/n2n-nexus) — Connect AI coding sessions so they can exchange messages and delegate work across machines.

## ⭐ Star History

<a href="https://www.star-history.com/#n2ns/n2n-memory&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=n2ns/n2n-memory&amp;type=Date&amp;theme=dark">
    <img src="https://api.star-history.com/svg?repos=n2ns/n2n-memory&amp;type=Date" alt="n2n-memory Star History" width="100%">
  </picture>
</a>

## 📄 License

This project is licensed under the [Apache-2.0 License](./LICENSE).

---

Built by [N2NS Lab](https://n2ns.com).
