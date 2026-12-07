# Agentic Engineering OS

**Agentic Engineering OS** 是一套面向 AI 辅助软件开发的工具集，提供可复用的智能代理、技能、命令、规则、钩子、工作流，以及多种编程环境的安装工具。

你现在可以使用 72 个代理、328 个技能和 99 个命令。

## 功能概览

- 可复用的智能代理与专项技能
- 命令、工程规则和上下文资源
- 钩子与工作流自动化
- 多种 AI 编程助手和编辑器的配置
- 安装、校验、审计和开发工具

仓库包含 Claude Code、Codex、Cursor、Gemini、OpenCode、Pi 和 Zed 等环境的配置。不同环境支持的功能可能不同，启用前请先检查相应配置。

## 环境要求

- Git
- Node.js 20 或更高版本（建议使用 Node.js 22）
- npm
- Python 3.11 或更高版本（仅 Python 工具和测试需要）
- 你希望配置的编程环境

部分可选集成可能需要单独安装 CLI、配置凭据或运行时。

## 安装

克隆仓库：

```bash
git clone https://github.com/daryajj01-hgd/Agentic-engineering-os.git
cd Agentic-engineering-os
```

安装 Node.js 依赖：

```bash
npm ci
```

先查看安装器选项和可用配置：

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
```

选择一个配置方案，先生成安装计划。将示例中的 `PROFILE_NAME` 替换为上一步列出的方案名称：

```bash
node scripts/install-plan.js --profile PROFILE_NAME --target claude
bash install.sh --target claude --profile PROFILE_NAME --dry-run
```

仔细检查计划后，再执行正式安装：

```bash
bash install.sh --target claude --profile PROFILE_NAME
```

以上示例以 Claude Code 为目标。其他环境的目标名称和选项请查看 `bash install.sh --help`。正式安装前请务必检查计划中的文件操作。

## 开发与测试

安装依赖后，可以运行：

```bash
npm test
npm run lint
```

Python 测试需要额外依赖：

```bash
python3 -m pip install -e ".[dev]"
npm run test:python
```

自动化工作流会在 CI 环境中检查 Node.js 和 Python 测试。测试通过并不意味着所有可选集成已在每一种操作系统和编辑器上验证。

## 目录结构

| 目录 | 用途 |
| --- | --- |
| `.claude/`、`.codex/`、`.cursor/`、`.gemini/`、`.opencode/`、`.pi/`、`.zed/` | 不同编程环境的配置 |
| `agents/` | 智能代理定义 |
| `commands/` | 可复用命令 |
| `contexts/` | 上下文资源 |
| `hooks/` | 钩子实现 |
| `rules/` | 工程规则 |
| `skills/` | 可复用技能 |
| `scripts/` | 安装器和开发工具 |
| `tests/` | 自动化测试 |

## 安全建议

- 安装前先检查 dry-run 计划。
- 正式安装前备份已有配置。
- 只启用你了解且确实需要的集成和钩子。
- 不要将 API 密钥或其他机密提交到版本库。
- 修改配置或更新仓库后重新运行验证。

## 许可证

本项目采用 MIT License。详见 [LICENSE](LICENSE)。
