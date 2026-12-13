<p align="center">
  <a href="https://www.useago.com/mcp/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-mark-white.svg">
      <img src="assets/logo-mark.svg" alt="AGO" width="72">
    </picture>
  </a>
</p>

<h1 align="center">AGO MCP server</h1>

<p align="center">
  Work on your AGO customer support agents from Claude, ChatGPT and Codex.<br>
  <a href="https://www.useago.com/mcp/">Website</a> /
  <a href="https://ago.mintlify.app/guides/mcp-integration-howto">Setup guide</a> /
  <a href="https://ago.mintlify.app/api/mcp-tool-api">Tool reference</a>
</p>

```
https://mcp.useago.com/mcp
```

[AGO](https://www.useago.com/) runs AI agents that answer your customers, inside your product and in your support channels. The AGO MCP server lets your AI assistant work in your AGO workspace: read conversations and tickets, keep the knowledge base current and improve your agents, within the permissions an admin grants.

This is a hosted server. Add the address above to your assistant and sign in with your AGO account: there is nothing to install or run, and its source code is not in this repository. This repository holds its documentation and its [MCP Registry](https://registry.modelcontextprotocol.io/) entry, [`server.json`](server.json).

## Connect your assistant

Claude, Claude Code, ChatGPT and Codex register with AGO on their own, so there is no API key and no client ID to enter. An admin of your AGO workspace signs in, chooses the workspace and the permissions.

**Claude.** In Settings, Connectors, add a custom connector with the address above. Leave the client ID empty.

**Claude Code.**

```bash
claude mcp add --transport http ago https://mcp.useago.com/mcp
```

Then run `/mcp` in a new session and choose Authenticate.

**Codex.**

```bash
codex mcp add ago --url https://mcp.useago.com/mcp
codex mcp login ago
```

**ChatGPT.** In developer mode, create a connector with the address and sign in with OAuth.

## What your assistant can do

Each tool needs a permission granted at sign in, so the list your assistant sees depends on the connection. A few of them:

| Task | Tool |
|---|---|
| Edit an agent's instructions in its draft, preview the answers, then publish | `update_agent_draft`, `preview_agent_draft`, `publish_agent_draft` |
| Search the knowledge base, correct a document or add one | `search_documents`, `update_document`, `create_document` |
| Read conversations with the sources each answer cited and the feedback customers left | `list_conversations`, `list_conversation_messages`, `list_feedback` |
| Run test questions against an agent before release | `run_simulation_quick_test`, `start_simulation_run` |
| Review the knowledge gaps AGO detected and the changes it recommends | `list_knowledge_update_requests` |
| Follow escalated tickets, evaluations and conversation volumes | `list_tickets`, `get_dashboard_analytics` |

The [tool reference](https://ago.mintlify.app/api/mcp-tool-api) lists them all with their permissions.

### What the tools can change

Beyond reading, and only with the permissions granted at sign in, the tools can:

- **Delete** documents, knowledge sources, agents, tools, prompt templates, workflows, apps, simulation data, tasks and CRM records
- **Publish** an agent's draft or settings, which changes the answers end users get right away; workflows; and apps or static sites, which go live on the public web
- **Send and run**: run workflows and agent tests, whose steps can call the systems connected to your workspace and send messages; comment on tasks and notify team members
- **Change access**: create users in the workspace, and grant or revoke their permissions

The server cannot make payments. Tools that change or delete data are flagged as destructive, so clients such as Claude ask for your approval before running them.

## Security

- Only an admin of the workspace can approve a connection, and they choose its permissions
- Every connection is listed in AGO under Studio, Monitoring, OAuth connections, where an admin can revoke it
- `mcp.useago.com` accepts only the access tokens AGO issues at sign in. API keys and browser sessions are refused there
- An agent's changes can be prepared in its draft and tested before they are published, but tools with write permission on agents can also change the live agent directly
- Document and prompt edits are versioned and can be restored in AGO

Sign in follows the MCP authorization specification: OAuth 2.1 with PKCE, client ID metadata documents and protected resource metadata. Details in [OAuth sign in](https://ago.mintlify.app/api/mcp-oauth).

## Several workspaces or an API key

The shared address connects one workspace per connection. To keep several workspaces side by side, or to connect another MCP client with an API key, use the address of each workspace: `https://<your-workspace>.api.useago.com/api/v1/mcp`. See the [setup guide](https://ago.mintlify.app/guides/mcp-integration-howto).

## Support

Questions or problems: [support@useago.com](mailto:support@useago.com). To see AGO on your own support, [talk to the team](https://www.useago.com/contact/).

## License

The documentation and configuration in this repository are under the [MIT license](LICENSE). The AGO service is covered by the [AGO terms](https://www.useago.com/terms/).
