# n2n-memory

让 AI 编程助手记住每个项目的技术决策。n2n-memory 是一个本地 MCP 服务，助手可以在新会话中查询同一仓库的知识图谱。

[![npm](https://img.shields.io/npm/v/n2n-memory?style=flat&label=npm&color=007ec6)](https://www.npmjs.com/package/n2n-memory)
[![Monthly downloads](https://img.shields.io/npm/dm/n2n-memory?style=flat&label=Monthly%20downloads&color=2ea44f)](https://www.npmjs.com/package/n2n-memory)
[![CI](https://img.shields.io/github/actions/workflow/status/n2ns/n2n-memory/ci.yml?branch=main&style=flat&label=CI)](https://github.com/n2ns/n2n-memory/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/n2ns/n2n-memory?style=flat&label=License&color=64748b)](https://github.com/n2ns/n2n-memory/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/n2ns/n2n-memory?style=flat&label=Stars&color=e3b341&logo=github)](#-star-增长记录)

[English](../README.md) · [快速配置](#-快速配置) · [工具参考](./API_REFERENCE_zh.md)

例如，在一个仓库里记录“报表按 UTC 划分日期”，下次修改报表时，让助手先查这项约定。项目记忆保存在 `.mcp/memory.json`，当前任务状态保存在 `.mcp/context.json`。助手需要主动调用工具来读写这些文件。

![在同一项目的两个会话中写入、读回 ReportDay 决策。另一个项目使用独立的记忆文件。](images/project-memory-zh.svg)

## 🚀 快速配置

需要 Node.js 20 或更高版本、npm 10 或更高版本，以及支持本地 stdio MCP 服务的客户端。

### 1. 配置 MCP 客户端

#### Claude Desktop（Windows）
配置文件路径: `%APPDATA%\Claude\claude_desktop_config.json`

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

添加名为 `n2n-memory` 的本地 stdio 服务。命令填写 `npx`，参数填写 `["-y", "n2n-memory"]`。在 VS Code 中将 `type` 设为 `stdio`。

#### 其他 MCP 客户端
- 本服务使用 stdio MCP 协议，可接入任何支持本地命令启动 MCP 的客户端。
- 排查路径问题时，可在客户端环境中设置 `N2N_LOG_LEVEL=debug`。

### 2. 写入并读回一条决策

在有 Git 仓库的测试项目里向助手提出以下请求。

> 用 `n2n_add_entities` 创建名为 `ReportDay` 的决策实体，记录“报表按 UTC 划分日期”。首次使用时先让我确认项目根目录。

然后在同一项目中开一个新会话，请助手用 `n2n_open_nodes` 读取 `ReportDay`。返回的记录应包含刚才的 UTC 约定。

⭐ 如果你用 n2n-memory 在新会话里找回了项目决策，欢迎在 [GitHub 上给 n2n-memory 点个 Star](https://github.com/n2ns/n2n-memory)。

### 项目路径与团队共享

本服务完全由路径驱动，AI 助手在调用工具时需要关注以下几点：

1. **项目根目录绝对路径**: 调用任何 `n2n_*` 工具时，必须传入当前项目根目录或工作区顶级目录的**绝对路径**（`projectPath`）。
2. **初始化握手**: 如果 `.mcp` 尚不存在，需要按服务返回的 `detectedRoot` 再次调用工具，并传入 `confirmNewProjectRoot`。
3. **自动存储**: 长效记忆保存在 `[项目路径]/.mcp/memory.json`，活跃任务上下文保存在 `[项目路径]/.mcp/context.json`。
4. **协作共享**: 建议在需要共享知识图谱时提交 `.mcp/memory.json`。是否提交 `context.json` 取决于团队是否希望共享当前任务状态。

如果团队希望共享长效记忆，推荐使用以下 `.gitignore` 策略：

```gitignore
.mcp/context.json
!.mcp/
!.mcp/memory.json
```

如果项目记忆可能包含私有实现细节，请继续忽略整个 `.mcp/` 目录。

### 常用工具
- `n2n_add_entities`: 创建新实体。
- `n2n_add_observations`: 追加观测事实。
- `n2n_create_relations`: 在已存在实体之间建立联系。
- `n2n_read_graph`: 读取项目图谱及活跃上下文（支持 `summaryMode` 及分页）。
- `n2n_get_graph_summary`: 快速获取实体索引摘要（支持分页）。
- `n2n_update_context`: 更新当前任务状态及后续计划。
- `n2n_search`: 关键词或模糊搜索图谱（支持分页）。
- `n2n_delete_entities`: 删除实体及其关联关系。
- `n2n_delete_observations`: 删除实体中的指定观测事实。
- `n2n_delete_relations`: 删除指定关系。
- `n2n_open_nodes`: 按名称精确检索特定节点。
- `n2n_export_markdown`: 将图谱导出为项目根目录内的 Markdown 文件。

## 安全与治理说明

- 已存在但无法读取的 JSON 文件会被视为数据完整性错误，而不是空记忆。
- 导出路径必须是相对路径，并且必须保留在项目根目录内部。
- 指向不存在实体的关系会被拒绝。
- 只有 README 的普通目录不会被识别为项目根目录；请使用 `.git`、`package.json` 或语言构建文件等真实项目标记。
- 服务日志默认隐藏完整本地路径。排查路径问题时可设置 `N2N_LOG_LEVEL=debug`。
- `n2n_delete_entities`、`n2n_delete_observations`、`n2n_delete_relations` 会修改或清理持久化记忆，请结合 CI 或人工流程进行保护。
- 默认建议将 `context.json` 保持未提交；只有在需要共享活跃任务状态时再提交。
- 遵循 [SECURITY.md](../SECURITY.md) 的安全问题提交流程。

## FAQ

### n2n-memory 是向量数据库吗？

不是。n2n-memory 存储的是确定性的 JSON 知识图谱。可以用 Git 查看知识图谱的变更。

### 应该提交 `.mcp/memory.json` 吗？

当知识图谱对团队有价值时，可以提交 `.mcp/memory.json`。如果其中可能包含私有实现细节，则应继续忽略。`context.json` 是活跃任务状态，通常更适合保持未提交。

### n2n-memory 会把数据发送到云端吗？

不会。n2n-memory 是本地 MCP server，只读写项目目录下的文件。

### 它和全局 memory 有什么不同？

全局 memory 跟随助手或用户账号，容易跨项目混用。n2n-memory 跟随代码仓库，让不同项目的记忆保持隔离。

### 它能和 Claude Desktop、Cursor、VS Code 一起用吗？

可以，只要客户端支持 stdio MCP server。本 README 提供了 Claude Desktop 和 Cursor / VS Code MCP 配置示例。

## 📖 相关文档

- **[设计方案](./DESIGN_zh.md)**: 为什么需要项目级隔离？
- **[API 参考手册](./API_REFERENCE_zh.md)**: 工具描述和 Schema。
- **[开发指南](./DEVELOPMENT_zh.md)**: 如何构建、测试和扩展。
- **[npm Trusted Publishing 配置指南](./NPM_TRUSTED_PUBLISHING_zh.md)**: 如何用 GitHub Actions 和 OIDC 安全发布 npm 包。
- **[变更日志](./CHANGELOG_zh.md)**: 版本演进与故障记录。
- **[llms.txt](../llms.txt)**: 面向 AI 编程代理和回答引擎的简短项目摘要。

## N2NS Lab 的其他项目

- [N2N Nexus](https://github.com/n2ns/n2n-nexus) — 让 AI 编程会话跨设备沟通、分派任务。

## ⭐ Star 增长记录

<a href="https://www.star-history.com/#n2ns/n2n-memory&amp;Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=n2ns/n2n-memory&amp;type=Date&amp;theme=dark">
    <img src="https://api.star-history.com/svg?repos=n2ns/n2n-memory&amp;type=Date" alt="n2n-memory Star 增长记录" width="100%">
  </picture>
</a>

## 📄 许可证
本项目采用 [Apache-2.0 许可证](../LICENSE)。

---

由 [N2NS Lab](https://n2ns.com) 出品。
