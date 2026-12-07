# Agentic Engineering OS for Codex

Install the native Codex plugin from this repository's marketplace:

```bash
codex plugin marketplace add daryajj01-hgd/Agentic-engineering-os
codex plugin add agentic-engineering-os@agentic-engineering-os
codex plugin list --json
```

The marketplace and plugin registration are safe to run again. Repeating the commands updates the registration without creating duplicate entries.

Codex plugin installation is separate from Claude Code and does not use Claude's `user`, `project`, or `local` install scopes.

Review and trust the plugin before enabling its hooks or tools. The plugin provides configuration and entry points; it does not automatically grant access to external accounts or secrets.

The legacy managed sync path remains available for users who need file-based configuration. Native Codex plugin installation and legacy managed sync are separate installation modes.
