# Agentic Engineering OS

**Agentic Engineering OS** is a toolkit for AI-assisted software development. It provides reusable agents, skills, commands, rules, hooks, workflows, and installation tools for multiple coding environments.

## Catalog

Access to 72 agents, 328 skills, and 99 commands is available in this repository.

```text
|-- agents/ # 72 specialized subagents for delegation
|-- commands/ # 99 maintained slash-command shims
|-- skills/ # 328 reusable workflows loaded on demand
```

| Feature | Claude Code | Cursor IDE | Codex CLI | OpenCode |
| --- | --- | --- | --- | --- |
| Agents | PASS: 72 agents | Shared definitions | Shared definitions | 12 native adapters |
| Commands | PASS: 99 commands | Shared definitions | Prompt-based | 31 native commands |
| Skills | PASS: 328 skills | Shared definitions | 10 native skills | 37 native skills |

## What you get

- Reusable agents and task-specific skills
- Commands, rules, and context resources
- Hooks and workflow automation
- Integrations for supported coding assistants and editors
- Installer, validation, audit, and developer tools

The repository includes configuration for environments such as Claude Code, Codex, Cursor, Gemini, OpenCode, Pi, and Zed. Available features differ by environment; check the relevant configuration before enabling them.

## Requirements

- Git
- Node.js 20 or newer (Node.js 22 is recommended)
- npm
- Python 3.11 or newer for Python utilities and Python tests
- The coding environment you want to configure

Some optional integrations require their own CLI, credentials, or runtime.

## Install

Clone the repository:

```bash
git clone https://github.com/daryajj01-hgd/Agentic-engineering-os.git
cd Agentic-engineering-os
```

Install the Node.js dependencies:

```bash
npm ci
```

First inspect the installer options and available profiles:

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
```

Create a dry-run plan before making changes. Replace the example profile with one shown by `--list-profiles`:

```bash
node scripts/install-plan.js --profile PROFILE_NAME --target claude
```

When the plan looks correct, run the installer in dry-run mode for the selected target and profile:

```bash
bash install.sh --target claude --profile PROFILE_NAME --dry-run
```

Review the output before applying changes. To perform the installation, run the same command without `--dry-run`:

```bash
bash install.sh --target claude --profile PROFILE_NAME
```

The example above targets Claude Code. Use `bash install.sh --help` to see the supported targets and options for other environments. Do not apply a profile until you have reviewed the planned file operations.

## Development and tests

Install dependencies with `npm ci`, then run:

```bash
npm test
npm run lint
```

Python checks require the project's development dependencies:

```bash
python3 -m pip install -e ".[dev]"
npm run test:python
```

The automated workflow validates the Node.js toolchain on supported CI versions. A passing CI run does not guarantee every optional integration works on every operating system or editor.

## Project structure

| Directory | Purpose |
| --- | --- |
| `.claude/`, `.codex/`, `.cursor/`, `.gemini/`, `.opencode/`, `.pi/`, `.zed/` | Environment-specific configuration |
| `agents/` | Agent definitions |
| `commands/` | Reusable commands |
| `contexts/` | Context resources |
| `hooks/` | Hook implementations |
| `rules/` | Engineering rules |
| `skills/` | Reusable skills |
| `scripts/` | Installer and developer tooling |
| `tests/` | Automated tests |

## Keeping your installation safe

- Review the dry-run plan before installing.
- Back up existing configuration before applying changes.
- Enable only integrations and hooks you understand and need.
- Keep API keys and other secrets outside version control.
- Re-run validation after changing configuration or updating the repository.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for the license text.
