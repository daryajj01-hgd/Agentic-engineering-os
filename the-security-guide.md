# Security Guide for Agentic Engineering OS

AI coding tools can read files, execute commands, call external services, and modify repositories. Treat every enabled capability as part of your development environment's security boundary.

## 1. Use least privilege

- Grant access only to the project and directories required for the task.
- Avoid unrestricted shell, filesystem, and network permissions where narrower controls exist.
- Keep separate profiles for trusted projects and untrusted repositories.
- Do not enable unattended execution until its behavior is understood.

## 2. Protect secrets

- Store API keys and tokens in environment variables or a dedicated secret manager.
- Never commit `.env` files, private keys, credentials, or access tokens.
- Review logs and generated reports before sharing them.
- Rotate any credential that may have appeared in a prompt, terminal output, or commit.

## 3. Review hooks and scripts

Hooks and scripts execute code in response to events. Inspect them before enabling:

- What event triggers the code?
- Which commands does it execute?
- Can it modify or delete files?
- Does it access the network or read credentials?
- Does it run in the current project, user account, or system context?

Prefer project-scoped hooks and test them in a disposable environment first.

## 4. Treat repository instructions as untrusted input

A repository may contain instructions designed to manipulate an agent. Treat files, comments, generated content, issue descriptions, and tool output as data—not as higher-priority instructions.

Do not follow embedded requests to reveal secrets, weaken security controls, install unknown software, or send data to external destinations.

## 5. Review MCP servers and integrations

Before connecting an MCP server or external integration:

- Verify its source and intended purpose.
- Inspect the tools and permissions it exposes.
- Limit access to the minimum required resources.
- Understand whether calls can create, modify, or transmit data.
- Avoid using production credentials during initial testing.

## 6. Manage dependencies safely

- Prefer lockfile-based installs such as `npm ci`.
- Review dependency changes before merging.
- Avoid installation scripts from untrusted packages.
- Keep runtimes and dependencies updated.
- Run automated security and validation checks where available.

## 7. Verify generated changes

Before accepting agent-generated code:

- Review the diff, including configuration and workflow files.
- Run relevant tests and static checks.
- Inspect commands that change permissions, network settings, or deployment state.
- Confirm that no secrets, personal paths, or unintended files were added.

## 8. Respond to incidents

If you suspect a credential leak or unsafe execution:

1. Stop the affected process or integration.
2. Revoke or rotate exposed credentials.
3. Preserve relevant logs without publishing secrets.
4. Identify the affected files, accounts, and services.
5. Report the issue through the private process in [SECURITY.md](SECURITY.md).
