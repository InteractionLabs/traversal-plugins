# Traversal for Claude Code

Connects Claude Code to Traversal's remote MCP server so your agent can investigate production incidents, find root causes, and suggest fixes using your observability data. It also adds skills that teach the agent how to run investigations, follow up on findings, and share results.

## Setup

1. Install the plugin:

   ```bash
   claude plugin marketplace add InteractionLabs/traversal-plugins
   claude plugin install traversal@traversal
   ```

2. Start Claude Code, run `/mcp`, select the Traversal server, and sign in with your work email. No API key is needed.

Then ask your agent about a production issue, for example: "Why is checkout-service returning 500s since 14:00?"

## Use an API key instead

You can also connect with a Traversal API key instead of signing in. Add the server directly as described in [Set up with a key](https://docs.traversal.com/using-traversal/mcp#set-up-with-a-key). If you keep this plugin installed for its skills, disable the plugin's Traversal server under `/mcp` so you don't have two.

## Documentation

See [docs.traversal.com](https://docs.traversal.com/using-traversal/mcp).

## License

Apache-2.0
