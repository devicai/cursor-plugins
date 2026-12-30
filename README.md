# Devic Platform for Cursor

Connect Cursor to [Devic Platform](https://devic.ai), a platform for building and operating AI agents and assistants. This plugin connects to your existing Devic account over the Model Context Protocol (MCP).

## What you can do

- Inspect and manage Devic projects, agents, and assistants.
- Work with knowledge documents, skills, memory, MCP tool servers, integrations, and triggers.
- Inspect agent execution details and costs when available.

Available operations depend on your Devic account permissions and project configuration. Some tools can modify or delete resources; review their arguments before approving execution.

## Setup

1. Install the plugin from Cursor Marketplace once its listing is available.
2. Connect to Devic and complete OAuth when prompted by Cursor.
3. Use Cursor Agent to interact with your Devic projects.

You can also configure the remote server manually in Cursor's `mcp.json`:

```json
{
  "mcpServers": {
    "devic-platform": {
      "url": "https://devic.mcp.devic.ai/mcp"
    }
  }
}
```

Authentication is handled through OAuth; do not put credentials in the repository.

## Links

- Website: https://devic.ai
- Documentation: https://docs.devic.ai/devic/mcps
- Privacy policy: https://devic.ai/politica-de-privacidad
- Support: info@devic.ai

## License

MIT. The license covers this plugin configuration; the Devic service is governed by its own terms.
