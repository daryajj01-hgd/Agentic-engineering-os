# Agentic Engineering OS

**Agentic Engineering OS** is a toolkit for AI-assisted software engineering. It provides reusable agents, skills, commands, rules, hooks, workflows, and installation tools across supported coding environments.

<p align="center">
  <strong>Language:</strong>
  <a href="README.md">English</a> |
  <a href="README.zh-CN.md">简体中文</a>
</p>

## Catalog

| Resource | Included |
| --- | ---: |
| Specialized agents | 72 |
| Reusable skills | 328 |
| Commands | 99 |

The repository includes configuration and adapters for Claude Code, Codex CLI, Cursor, Gemini CLI, OpenCode, Pi, Zed, Antigravity, Qoder, Grok Build, and additional environments. Native feature coverage varies by harness; consult each environment's guide before enabling integrations.

## Quick start

Requirements: Git, Node.js 20 or newer, and npm. Python 3.11 or newer is required only for Python utilities and tests.

Clone the repository and install dependencies:

```bash
git clone https://github.com/daryajj01-hgd/Agentic-engineering-os.git
cd Agentic-engineering-os
npm ci
```

For Claude Code's native plugin flow:

```bash
claude plugin marketplace add daryajj01-hgd/Agentic-engineering-os
claude plugin install agentic-engineering-os@agentic-engineering-os --scope user
claude plugin list
```

The plugin exposes namespaced commands such as `/agentic-engineering-os:plan`. Plugin installation and the full file-based installer are separate modes. **After installing the plugin, do not run the full installer with `--profile full` on top of it.** Choose one installation mode for a given scope.

For the guided file-based installer, first inspect the available targets and profiles:

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
```

Generate and review a dry-run plan before applying it:

```bash
bash install.sh --target claude --profile PROFILE_NAME --dry-run
```

Replace `PROFILE_NAME` with a profile listed by the installer. Remove `--dry-run` only after reviewing the planned file operations. Other supported targets are listed by `bash install.sh --help`.

## CLI runtime

Some optional workflows, including unified memory, require the project CLI runtime on your `PATH`. From the cloned repository, install the local command links with:

```bash
npm link
agentic-engineering-os --help
command -v agentic-engineering-os-memory-mcp
```

The memory MCP binary is optional and is only needed when configuring the corresponding MCP server. A plugin-only install does not automatically install the standalone CLI runtime.

## Integrations and guides

- [Codex navigation guide](docs/CODEX-NAVIGATION-GUIDE.md)
- [Hermes setup](docs/HERMES-SETUP.md)
- [Mistral Vibe guide](docs/MISTRAL-VIBE-GUIDE.md) — includes the focused command `install.sh --target mistral-vibe --skills tdd-workflow`
- [Selective installation and profiles](docs/SELECTIVE-INSTALL-ARCHITECTURE.md)
- [Command and agent map](docs/COMMAND-AGENT-MAP.md)
- [Migration guide](docs/MIGRATION-1X-TO-2.0.md)
- [Token optimization](docs/token-optimization.md)
- [Release notes](docs/releases/2.2.0/release-notes.md)
- [OpenCode setup](.opencode/README.md)
- [Codex plugin setup](.codex-plugin/README.md)
- [Pi setup](.pi/README.md)
- [Kimi setup](.kimi/README.md)
- [Kiro setup](.kiro/README.md)

## GitHub Copilot

The repository includes prompt files under `.github/prompts/`. Enable prompt-file discovery in `.vscode/settings.json` with:

```json
{
  "chat.promptFiles": true
}
```

Available prompt workflows include `/plan`, `/tdd`, and `/security-review`. See `.github/copilot-instructions.md` for the shared safety baseline.

## MCP configuration

Use `/mcp` for Claude Code runtime disables; Claude Code persists those choices in `~/.claude.json`.

`AGENTIC_ENGINEERING_OS_DISABLED_MCPS` is an install/sync filter for generated MCP configuration, not a live Claude Code toggle. Do not use project `settings.json` to disable already-loaded runtime MCP servers.

## Keeping installations safe

- Review every dry-run plan before applying changes.
- Back up existing configuration before installation.
- Enable only integrations and hooks you understand and need.
- Keep API keys, tokens, and other secrets outside version control.
- Require explicit approval before external actions such as publishing, posting, or modifying third-party resources.
- Re-run validation after changing configuration or updating the repository.

## Development and tests

Install dependencies with `npm ci`, then run:

```bash
npm test
npm run lint
```

Python checks require the development dependencies:

```bash
python3 -m pip install -e ".[dev]"
npm run test:python
```

The automated workflow validates the Node.js toolchain on Node.js 20 and 22 and runs the Python checks. Passing CI does not certify every optional integration on every operating system or editor.

## Project structure

| Directory | Purpose |
| --- | --- |
| `.claude/`, `.codex/`, `.cursor/`, `.gemini/`, `.opencode/`, `.pi/`, `.zed/` | Environment-specific configuration |
| `agents/` | Agent definitions |
| `commands/` | Reusable commands |
| `contexts/` | Context resources |
| `hooks/` | Hook implementations |
| `rules/` | Engineering rules |
| `skills/` | Reusable workflows |
| `scripts/` | Installer and developer tooling |
| `manifests/` | Selective-install catalogs and schemas |
| `tests/` | Automated tests |

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE).
