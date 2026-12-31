<p align="center">
  <img src="logo.png" alt="Examplary" width="120">
</p>

# Examplary MCP server

Create tests and review results with your AI agent.

Connect your AI agent to [Examplary](https://examplary.ai) to find, create and update tests, questions, practice spaces and results from the chat, with your own permissions.

This is a hosted, remote MCP server. There is nothing to install or run locally.

| | |
| --- | --- |
| Server URL | `https://mcp.examplary.ai` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 (PKCE, dynamic client registration), or a personal API key |
| Registry name | `ai.examplary/mcp` |

## What you can do

- Create tests and add or edit their questions
- Find and update existing tests and questions
- Set up practice spaces
- Look up and review results

The server exposes the Examplary API as tools, so your agent can do anything your account is allowed to do.

## Setup

Add a remote MCP server in your AI agent with the URL `https://mcp.examplary.ai`. When you first use it, you'll be asked to sign in to Examplary and approve access.

For clients that use a JSON config:

```json
{
  "mcpServers": {
    "examplary": {
      "url": "https://mcp.examplary.ai"
    }
  }
}
```

If your client doesn't support OAuth, create a personal API key in Examplary and send it as a header:

```json
{
  "mcpServers": {
    "examplary": {
      "url": "https://mcp.examplary.ai",
      "headers": {
        "Authorization": "Bearer examp_..."
      }
    }
  }
}
```

Step-by-step guides for popular AI assistants: [examplary.ai/guides/integrations/ai-assistants](https://examplary.ai/guides/integrations/ai-assistants)

## Privacy and security

The agent acts with your own Examplary permissions. Data is stored in the EU. See the [privacy policy](https://examplary.ai/guides/legal/privacy).

## Support

Questions or problems: [hi@examplary.ai](mailto:hi@examplary.ai)

This repository holds the public listing for the Examplary MCP server. The server itself is hosted and maintained by Examplary B.V.
