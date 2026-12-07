# Agentic Engineering OS for Gemini CLI

This file provides Gemini CLI with project-wide engineering practices, review standards, and security checks.

## Overview

Agentic Engineering OS provides reusable engineering workflows across supported coding environments, with 72 specialized agents, 328 skills, and 99 commands. Gemini CLI support is focused on project-local instructions in `.gemini/GEMINI.md`, together with the shared tools and configuration assets installed for the Gemini target.

## Core workflow

1. Plan before editing large features.
2. Prefer test-first changes for bug fixes and new functionality.
3. Review for security before shipping.
4. Keep changes self-contained, readable, and easy to revert.

## Coding standards

- Prefer immutable updates over in-place mutation.
- Keep functions small and files focused.
- Validate user input at boundaries.
- Never hardcode secrets.
- Fail loudly with clear error messages instead of silently swallowing problems.

## Security checklist

Before any commit:

- No hardcoded API keys, passwords, or tokens
- All external input validated
- Parameterized queries for database writes
- Sanitized HTML output where applicable
- Authorization and authentication checked for sensitive paths
- Error messages scrubbed of sensitive internals

## Delivery standards

- Use conventional commits: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`
- Run targeted verification for touched areas before shipping
- Prefer contained local implementations over adding new third-party runtime dependencies

## Useful project resources

- `AGENTS.md` for repository-wide operating rules
- `skills/` for deep workflow guidance
- `commands/` for reusable command patterns
- `mcp-configs/` for shared connector baselines
