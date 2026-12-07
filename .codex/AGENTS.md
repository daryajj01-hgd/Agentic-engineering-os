# Agentic Engineering OS for Codex CLI

Treat the project-local `.codex/config.toml` as the default Codex baseline for this repository. It defines the MCP servers and tool settings included with Agentic Engineering OS. Add heavier or personal extras in `~/.codex/config.toml` only when a task actually needs them.

The canonical Codex section name for Context7 is `[mcp_servers.context7]`. The launcher package remains `@upstash/context7-mcp`; only the TOML section name is normalized for consistency with `codex mcp list` and the reference config.

The sync script (`scripts/sync-ecc-to-codex.sh`) uses a Node-based TOML parser to safely merge the repository's MCP servers into `~/.codex/config.toml`:

- **Add-only by default** — missing servers are appended; existing servers are never modified or removed.
- **Canonical naming** — Context7 is managed as `[mcp_servers.context7]`; legacy `[mcp_servers.context7-mcp]` entries are treated as aliases during updates.
- **Drift warnings** — if an existing server's config differs from the repository recommendation, the script logs a warning.
- **`--update-mcp`** — explicitly replaces managed servers with the latest recommended config.
- **User config is preserved** — custom servers, args, environment variables, and credentials outside managed sections are not touched.

Review `.codex/config.toml` before using it. Never commit personal tokens or credentials.
