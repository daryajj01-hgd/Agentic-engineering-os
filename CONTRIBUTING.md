# Contributing

Thank you for helping improve Agentic Engineering OS.

## Before you start

- Check existing issues and pull requests to avoid duplicate work.
- For large changes, open an issue first to discuss the intended behavior.
- Keep changes focused and include tests or validation where practical.

## Development setup

```bash
git clone https://github.com/daryajj01-hgd/Agentic-engineering-os.git
cd Agentic-engineering-os
npm ci
```

Python development dependencies can be installed with:

```bash
python3 -m pip install -e ".[dev]"
```

## Validation

Run the checks relevant to your change:

```bash
npm test
npm run lint
npm run test:python
```

If a test requires an optional service, credential, or platform-specific runtime, document that requirement and provide a safe test path that does not expose secrets.

## Pull requests

1. Create a focused branch from `main`.
2. Make the smallest coherent change.
3. Add or update tests and documentation.
4. Run the relevant validation commands.
5. Explain the problem, solution, and any compatibility impact in the pull request.

## Code and documentation guidelines

- Prefer clear, maintainable implementations over unnecessary abstraction.
- Preserve existing behavior unless a change is intentional and documented.
- Never commit credentials, private configuration, generated secrets, or personal machine paths.
- Keep examples safe to copy and mark placeholders clearly.
- Update the relevant documentation when commands, options, or installation behavior change.

## Reporting problems

Use the repository's GitHub Issues for reproducible bugs and feature requests. Do not post secrets, tokens, private keys, or sensitive security details in public issues. See [SECURITY.md](SECURITY.md) for security reporting.
