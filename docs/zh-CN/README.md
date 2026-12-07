# Agentic Engineering OS

Agentic Engineering OS 为 AI 辅助软件开发提供可复用的代理、技能、命令、规则、钩子和工作流。

你现在可以使用 72 个智能体、328 项技能和 99 个命令了。

| 功能特性 | Claude Code | OpenCode | 状态 |
| --- | --- | --- | --- |
| 智能体 | PASS: 72 个 | 共享定义 | 原生适配 |
| 命令 | PASS: 99 个 | 共享定义 | 指令驱动 |
| 技能 | PASS: 328 项 | 共享定义 | 原生技能 |

## 跨工具功能对等

| 功能特性 | Claude Code | Cursor IDE | Codex CLI | OpenCode |
| --- | --- | --- | --- | --- |
| **智能体** | 72 | 共享 (AGENTS.md) | 共享 (AGENTS.md) | 12 |
| **命令** | 99 | 共享 | 基于指令 | 31 |
| **技能** | 328 | 共享 | 10 (原生格式) | 37 |

## 安装

```bash
git clone https://github.com/daryajj01-hgd/Agentic-engineering-os.git
cd Agentic-engineering-os
npm ci
bash install.sh --help
```

正式安装前，请先查看可用配置并运行 dry-run，确认文件变更计划。
