# The Longform Guide to Agentic Engineering OS

This guide explains how to work with the toolkit as a coordinated engineering system rather than a collection of isolated prompts.

## 1. Start with the target environment

Identify the coding assistant or editor that will use the configuration. The repository contains environment-specific directories for supported tools. Do not copy every configuration into every environment by default; choose the target you actually use.

Before installation, inspect the available targets and profiles:

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
```

## 2. Choose a focused installation

Profiles provide curated combinations of components. Start with a smaller profile and add capabilities when a project needs them. A smaller installation is easier to understand, audit, and maintain.

Create a plan first:

```bash
node scripts/install-plan.js --profile PROFILE_NAME --target claude
bash install.sh --target claude --profile PROFILE_NAME --dry-run
```

Replace the example profile with one returned by `--list-profiles`. Review the planned paths, then apply only after confirming the changes are appropriate.

## 3. Use agents for bounded responsibilities

Agents are most useful when their role and expected output are clear. A practical workflow for substantial changes is:

1. **Plan:** define the goal, constraints, dependencies, and acceptance criteria.
2. **Implement:** make a focused change with a clear boundary.
3. **Verify:** run the smallest relevant tests, then broader checks.
4. **Review:** inspect correctness, security, maintainability, and compatibility.
5. **Summarize:** record what changed, what passed, and what remains uncertain.

Avoid delegating the same work to multiple agents without a coordination plan. Parallel work is useful when tasks are independent and their file ownership does not overlap.

## 4. Prefer skills for repeatable workflows

Skills package domain knowledge and repeatable procedures. Use them when a task matches their scope, and keep project-specific requirements in the repository rather than relying on assumptions from a generic skill.

When a skill is missing, verify the gap before creating a new one. Keep instructions concise, actionable, and testable.

## 5. Treat hooks and automation as executable code

Hooks can run automatically in response to events. Before enabling them:

- Read the hook implementation and configuration.
- Understand when it runs and what files or processes it can access.
- Check whether it can modify files, access the network, or invoke other tools.
- Prefer the narrowest available scope.
- Test in a disposable project before enabling globally.

## 6. Configure external tools deliberately

MCP servers and other integrations can expose local files, services, or authenticated accounts to an agent. Add only servers that are required, inspect their commands and permissions, and keep credentials in environment variables or a dedicated secret store.

Do not paste tokens into configuration files that may be committed. Avoid broad filesystem access when a narrower directory is sufficient.

## 7. Maintain engineering quality

For JavaScript changes:

```bash
npm test
npm run lint
```

For Python changes:

```bash
python3 -m pip install -e ".[dev]"
npm run test:python
```

Add regression tests for fixed bugs and update documentation when a command, option, or behavior changes.

## 8. Keep the installation reversible

Back up existing configuration before applying changes. Use dry-run output to understand what will be created or replaced. Use the supported uninstall or repair tools only after reviewing the operations they propose.

## 9. Report results honestly

A successful unit test does not prove that every integration works in every editor or operating system. State which commands were run, which environment was tested, and any limitations that remain.
