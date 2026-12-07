# The Short Guide to Agentic Engineering OS

Agentic Engineering OS organizes AI-assisted development into reusable skills, agents, commands, hooks, and environment-specific configuration.

## Skills and commands

Skills package repeatable workflows and supporting knowledge. Commands provide convenient entry points into those workflows.

- **Skills:** reusable task instructions and supporting files
- **Commands:** short invocation surfaces for common tasks
- **Agents:** specialists for bounded responsibilities such as planning, implementation, review, and security
- **Rules:** persistent engineering constraints and project conventions

Prefer a skill when a workflow needs detailed instructions or supporting resources. Prefer a command when a short, repeatable entry point is enough.

## Hooks

Hooks run automatically when a configured event occurs. Common uses include validation before a tool call, formatting after a file change, and reminders at session boundaries.

Before enabling a hook, inspect what it runs, what files it can access, and whether it can modify data or call external services. Start with project-level scope where possible.

## Agents

Agents work best with a clear task boundary and an expected output. For substantial changes, use a workflow such as:

1. Plan the change and identify risks.
2. Implement a small, coherent slice.
3. Run focused tests.
4. Review the diff and address findings.
5. Summarize the result and remaining limitations.

Avoid overlapping parallel tasks that edit the same files.

## MCP servers and integrations

MCP servers can expose tools, files, and authenticated services to an agent. Connect only integrations you need, inspect their available operations, and grant the narrowest permissions possible. Keep credentials outside version control.

## Installation

Inspect available profiles and components before installing:

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
bash install.sh --target claude --profile PROFILE_NAME --dry-run
```

Replace `PROFILE_NAME` with an available profile. Review the plan before applying it.

## Verification

Run the checks relevant to your changes:

```bash
npm test
npm run lint
python3 -m pip install -e ".[dev]"
npm run test:python
```

A passing test suite does not guarantee every optional integration works on every platform. Verify the actual target environment before relying on it.
