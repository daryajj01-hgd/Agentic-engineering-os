# Agentic Engineering OS

**Agentic Engineering OS** is an independent distribution of an agentic software-engineering toolkit. It brings together reusable agents, skills, commands, rules, hooks, workflows, and installer tooling for AI-assisted development across multiple coding environments.

> **Upstream and attribution:** This repository is derived from [Everything Claude Code (ECC)](https://github.com/affaan-m/ECC), originally created and maintained by **Affaan Mustafa** and its contributors. This is an independent snapshot/distribution, not an official ECC release and not affiliated with the upstream maintainers.

The upstream MIT license and copyright notice are preserved in [LICENSE](LICENSE). Please retain those notices when redistributing or modifying upstream-derived material.

## What is included

The imported upstream snapshot contains, among other things:

- Agent definitions, reusable skills, commands, rules, and context resources
- Hooks and workflow automation
- Harness- and editor-specific configuration for supported environments
- Installer, validation, audit, and developer tooling
- JavaScript/Node.js tooling and Python-based utilities

The source tree includes integrations/configuration for environments such as Claude Code, Codex, Cursor, Gemini, OpenCode, Pi, and Zed, as well as additional adapters. Exact capabilities vary by integration; consult the relevant configuration and documentation before enabling a feature.

## Getting started

### Requirements

- Git
- Node.js **18 or newer** and npm for the JavaScript tooling and installer
- Python **3.11 or newer** for Python utilities and Python tests
- A supported coding environment for the integration you intend to install

Some optional integrations may require their own CLI, credentials, or runtime. Those are not installed or configured automatically by this repository.

### Clone the repository

```bash
git clone https://github.com/daryajj01-hgd/Agentic-engineering-os.git
cd Agentic-engineering-os
```

### Inspect the installer before applying changes

The installer supports a dry-run mode. Start by reviewing its options and available profiles:

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
```

Then create and review a dry-run plan for the target and profile you intend to use. For example, after choosing a profile from the list:

```bash
PROFILE_NAME="your-profile"
TARGET="claude"
node scripts/install-plan.js --profile "$PROFILE_NAME" --target "$TARGET"
```

The plan command inspects the proposed installation without modifying the target environment. Review the output and the installer documentation before applying an installation. Do not run an apply command until you understand which files and settings it will change.

The legacy shell entrypoint may install Node dependencies when `node_modules` is absent. It uses `npm install --ignore-scripts --no-audit --no-fund` before invoking the Node installer. You can also install dependencies explicitly with:

```bash
npm install --ignore-scripts --no-audit --no-fund
```

## Development and validation

The repository defines the following project checks:

```bash
npm test
npm run test:python
npm run lint
```

These commands may require development dependencies and Python packages. They have **not** been represented as passing merely because the source snapshot was imported. Run them in your own environment and review any platform-specific prerequisites before relying on the result.

## Upstream synchronization and snapshot model

The `.github/workflows/import-upstream.yml` workflow can be run manually from GitHub Actions to import the latest upstream file snapshot.

- It synchronizes upstream source files into this repository.
- It deliberately preserves this repository's `README.md` and `.github/workflows/` directory.
- Other local changes in paths managed by the import may be overwritten or deleted by a future synchronization.
- The import copies the source tree; it does **not** import the upstream Git commit history.

Keep project-specific documentation and automation in the excluded paths, or update the synchronization workflow before adding local files elsewhere.

## Relationship to the upstream project

- **Upstream:** [affaan-m/ECC](https://github.com/affaan-m/ECC)
- **Original creator/maintainer:** Affaan Mustafa
- **License:** MIT — see [LICENSE](LICENSE)
- **This repository:** [daryajj01-hgd/Agentic-engineering-os](https://github.com/daryajj01-hgd/Agentic-engineering-os)

For upstream release notes, original documentation, contribution policies, and the canonical project status, refer to the upstream repository. Changes made here may diverge from upstream.

## Status

The upstream source snapshot has been imported successfully. That confirms the repository contents were synchronized; it does **not** certify that every integration works on every platform or that a full installation and test matrix has passed. Validate the specific target environment before using it in production.
