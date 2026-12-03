# First run

Use the hosted Ryze AI MCP server in Cursor to review analytics and manage posts for a connected social account. Choose a setup option below.

1. **Set up in Ryze AI.** Open [Ryze AI](https://www.get-ryze.ai/) to sign in or create a workspace. Return to the [installation steps](README.md#install) and add the connector to Cursor.
2. **Add the Ryze AI MCP server directly.** Add the entry from [mcp.json](mcp.json) to your project's `.cursor/mcp.json`, with server URL `https://social.get-ryze.ai/mcp`. Keep any existing server entries. Choose the connection prompt in Cursor and complete Ryze sign-in in your browser.
3. **Continue manually.** Open each social platform to review analytics, prepare content or schedule posts in its own tools.

Connect only the social accounts you choose. Ask for review and approval before publishing, scheduling or deleting a post. Account data is available only after sign-in and authorization.

Once the connector is ready, start with a read-only request in Cursor:

> Show the recent analytics for [post URL or ID] on [connected platform]. Read only.
