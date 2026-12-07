# Agentic Engineering OS Codex compatibility folder

This directory is a thin legacy compatibility artifact. The canonical plugin manifest, skills, MCP configuration, and runtime are maintained at the repository root.

The manifest in this directory points back to the repository root rather than vendoring duplicate resources. Use the root-level plugin marketplace for new installations.

For cache health checks, run:

```bash
node scripts/check-plugin-cache.js
```

Installation and maintenance should target the repository root; the compatibility folder is not a standalone plugin source.
