# PropellerAds MCP Connector

The PropellerAds MCP Connector lets you manage your PropellerAds advertising campaigns through a third-party AI assistant application of your choice (e.g. Claude, Cursor).

The Connector is a hosted (remote) MCP server:

```
https://mcp.propellerads.com/
```

There is nothing to download or install: add this URL to your AI client and sign in with your PropellerAds account.

> The downloadable `.mcpb` bundle previously distributed from this repository is discontinued. If you installed it, remove it from your AI client and connect to the URL above instead.

## What it does

Once connected, your AI assistant can, upon your instructions:

- generate campaign drafts, create and configure campaigns
- set bids and the cost of actions (CPA), define budgets
- duplicate, launch, pause, stop, and archive campaigns
- manage zones, zone groups, creatives, and campaign folders
- retrieve reporting and statistics

Actions performed through the Connector take immediate effect on your live account, may spend your real advertising budget, and may be irreversible.

## Requirements

- A PropellerAds advertiser account;
- An MCP-compatible AI client that supports remote MCP servers with OAuth (e.g. Claude, Claude Code, Cursor).

## Setup

1. Add `https://mcp.propellerads.com/` to your AI client as a remote MCP server (see the examples below).
2. When the client opens the PropellerAds sign-in page, log in to your PropellerAds account and approve the access request. Granting access requires you to accept the applicable PropellerAds terms.

No API token has to be created or stored in a configuration file: the client obtains access through OAuth after you sign in. Without your approval, the Connector has no access to any account.

### Claude (claude.ai and Claude Desktop)

1. Open **Settings → Connectors**.
2. Click **Add custom connector**.
3. Enter the name `PropellerAds` and the URL `https://mcp.propellerads.com/`.
4. Click **Connect** and sign in to your PropellerAds account.

### Claude Code

```sh
claude mcp add --transport http propellerads https://mcp.propellerads.com/
```

Then run `/mcp` inside Claude Code and authenticate the `propellerads` server.

### Cursor

Add the server to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "propellerads": {
      "url": "https://mcp.propellerads.com/"
    }
  }
}
```

Then open **Settings → MCP** and log in to the `propellerads` server.

### Other clients

Any client that supports the Streamable HTTP transport with OAuth 2.0 authorization works the same way: point it at `https://mcp.propellerads.com/` and complete the sign-in when prompted.
