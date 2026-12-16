# Traversal plugins

Plugins that connect coding agents to [Traversal](https://traversal.com), so your agent can investigate production incidents and find root causes using your observability data.

Each plugin bundles:

- The Traversal remote MCP server (`https://api.traversal.com/mcp`)
- Skills that teach the agent how to investigate, follow up, and share results

| Agent | Plugin | Authentication |
|---|---|---|
| Claude Code | [`plugins/claude`](plugins/claude) | Sign in to Traversal, or a Traversal API key (see [`plugins/claude`](plugins/claude)) |
| Cursor | [`plugins/cursor`](plugins/cursor) | Sign in to Traversal, or a Traversal API key (see [`plugins/cursor`](plugins/cursor)) |
| Codex | [`plugins/codex`](plugins/codex) | Sign in to Traversal |
| OpenCode | [`plugins/opencode`](plugins/opencode) | Sign in to Traversal, or a Traversal API key in `TRAVERSAL_API_KEY` |

You need a Traversal account. Each plugin signs in with your Traversal account by default; if you need an API key instead, create one at [app.traversal.com](https://app.traversal.com/settings/api-keys) under **Settings > API keys**.

## Install

### Claude Code

```bash
claude plugin marketplace add InteractionLabs/traversal-plugins
claude plugin install traversal@traversal
```

Then start Claude Code, run `/mcp`, select the Traversal server, and sign in with your work email.

### Cursor

Install **Traversal** from the Cursor Marketplace, then click **Connect** next to Traversal in **Cursor Settings → Tools & MCP** and sign in.

### Codex

```bash
codex plugin marketplace add InteractionLabs/traversal-plugins
```

Then install **Traversal** from the plugin list.

### OpenCode

Requires OpenCode 2.

```bash
opencode plugin add @traversal/opencode
opencode mcp auth traversal
```

To use an API key instead, set `TRAVERSAL_API_KEY`. See [`plugins/opencode`](plugins/opencode).

### Other MCP clients

Any client that supports streamable HTTP can connect directly. See [docs.traversal.com](https://docs.traversal.com/using-traversal/mcp).

## Repository layout

```
plugins/
├── claude/   Claude Code plugin (.claude-plugin/plugin.json, .mcp.json)
├── cursor/   Cursor plugin (.cursor-plugin/plugin.json, mcp.json)
├── codex/    Codex plugin (plugin.json, mcp.json)
└── opencode/ OpenCode plugin (npm package: package.json, src/index.ts)
.claude-plugin/marketplace.json   Claude Code marketplace
.cursor-plugin/marketplace.json   Cursor marketplace
.agents/plugins/marketplace.json  Codex marketplace
```

## Support

Open an issue in this repository, or contact support@traversal.com.

## Security

To report a security issue, see [SECURITY.md](SECURITY.md). Please don't open a public issue.

## License

[Apache-2.0](LICENSE)
