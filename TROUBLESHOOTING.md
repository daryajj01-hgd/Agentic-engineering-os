# Troubleshooting

This guide covers common setup and installation problems.

## Check the environment

Verify the installed tools:

```bash
git --version
node --version
npm --version
python3 --version
```

Use Node.js 20 or newer. Python 3.11 or newer is required only for Python utilities and tests.

## Dependency installation fails

From the repository root, try:

```bash
npm ci
```

If npm reports a lockfile mismatch, make sure you are on the current `main` branch and have not edited dependency declarations without regenerating the lockfile.

## Inspect the installation before applying it

List the available options:

```bash
bash install.sh --help
node scripts/install-plan.js --list-profiles
node scripts/install-plan.js --list-components
```

Generate a dry-run plan using a profile that exists in the list:

```bash
bash install.sh --target claude --profile PROFILE_NAME --dry-run
```

Replace `PROFILE_NAME` with an available profile. Review the planned file operations before running the same command without `--dry-run`.

## Installation target is not detected

- Confirm the target application is installed.
- Check the target name in `bash install.sh --help`.
- Confirm the current user has permission to write to the target configuration directory.
- Check environment variables that redirect the target application's configuration directory.

## Hooks do not run

- Confirm the target application supports the selected hook type.
- Check the installed hook configuration and the target application's logs.
- Review whether the installation profile included hooks.
- Do not enable hooks globally until you understand what they execute.

## Tests fail

Run the smallest relevant test first, then the full checks:

```bash
npm test
npm run lint
python3 -m pip install -e ".[dev]"
npm run test:python
```

Record the failing command, runtime versions, relevant error output, and operating system when opening an issue. Remove tokens, local paths, and other private data before sharing logs.
