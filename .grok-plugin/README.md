# Agentic Engineering OS for Grok Build

Use the canonical installer to prepare the Grok target:

```bash
bash install.sh --target grok --profile PROFILE_NAME --dry-run
```

Review the plan, then apply it with the installer. The implementation delegates to `scripts/install-apply.js --target grok`.

For the native Grok plugin flow, add this marketplace and enable the plugin:

```bash
grok plugin marketplace add daryajj01-hgd/Agentic-engineering-os
grok plugin enable agentic-engineering-os
grok plugin validate
```

The `scripts/grok-install.js` entry point handles the operator consent flow. Discovery or trust of a plugin is not the same as consent to every capability. In particular, it does not grant MCP access or enable hooks without the corresponding explicit configuration.

The root `.mcp.json` is a consent-gated MCP source. Review it before enabling connectors such as `chrome-devtools`. A trusted Grok install does not attach chrome-devtools without consent.

The legacy `ECC_HOOK_PROFILE` environment variable remains supported for existing configurations. Use the supported hook profile values documented by the installer.
