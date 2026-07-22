# PropellerAds MCP Connector

This repository contains the configuration file for the PropellerAds MCP Connector, which lets you manage your PropellerAds advertising campaigns through a third-party AI assistant application of your choice (e.g. Claude, Cursor).

## What it does

Once connected, your AI assistant can, upon your instructions:

- generate campaign drafts, create and configure campaigns
- set bids and the cost of actions (CPA), define budgets
- duplicate, launch, pause, stop, and archive campaigns
- retrieve reporting and statistics

Actions performed through the Connector take immediate effect on your live account, may spend your real advertising budget, and may be irreversible.

## Requirements

- A PropellerAds account;
- PropellerAds API token;
- An MCP-compatible AI client (e.g. Claude Desktop, Cursor).

## Setup

1. Download the configuration file from this repository and add it to your AI client.
2. Generate a PropellerAds API token from your account settings after confirming your consent to PropellerAds API & MCP Connector Legal Notice and add it to your local configuration. Generating a token requires you to accept the applicable PropellerAds terms.

The configuration file itself does not contain your API token – it is added locally by you. Without a token, the Connector has no access to any account.

## Technical reference

The Connector ships as a `.mcpb` bundle: a thin local stdio MCP server over the public SSP API v5. It runs entirely on your machine; the model itself never sees your API token.

### Available tools

Read-only:

`get_countries`, `get_regions`, `get_cities`, `get_targeting_list`,
`get_targeting_list_types`, `get_campaigns_list`, `get_campaign`,
`get_campaign_rates`, `get_campaign_zone_rates`, `get_campaign_targeting`,
`get_campaign_zone_targeting`, `get_campaign_sub_zone_targeting`,
`get_campaign_sub_zone_other`, `get_best_rates_onclick`, `get_best_rates_push`,
`get_best_rates_interactive_ads`, `get_best_rates_telegram_ads`,
`get_best_rates_fb_traffic`, `get_balance`, `get_statistics`

Modify data / spend budget:

`create_onclick_campaign`, `update_onclick_campaign`, `create_push_campaign`,
`update_push_campaign`, `create_interactive_ads_campaign`,
`update_interactive_ads_campaign`, `create_telegram_ads_campaign`,
`update_telegram_ads_campaign`, `create_fb_traffic_campaign`,
`update_fb_traffic_campaign`, `manage_campaigns_status`, `set_campaign_url`,
`set_campaign_rates`, `manage_campaign_zone_rates`, `set_campaign_targeting`,
`set_campaign_zone_targeting`, `set_campaign_sub_zone_targeting`,
`set_campaign_sub_zone_other`, `add_campaign_creatives`, `update_creative`,
`manage_creatives_status`

Your AI client displays the exact parameter schema for each tool at call time.

### Installing in Claude Desktop

1. Download `propellerads-adv-mcp.mcpb` from the [`mcpb` folder](./mcpb) of this repository.
2. Open **Settings → Extensions** (or **Connectors**).
3. Drag the `.mcpb` file into the window, or click **Install from file** and select it.
4. Fill in the requested configuration (terms acceptance, API token, optional API base URL) and restart/reload the host.

### Configuration variables

| Variable        | Source (user config) | Description |
|-----------------|-----------------------|--------------|
| `SSP_API_TOKEN` | `api_token`           | Bearer token for the SSP API. Required. |
| `SSP_API_BASE`  | `api_base`            | API base URL. Defaults to `https://ssp-api.propellerads.com/v5`. |

## Legal notice

Your AI assistant is a third-party product operated by its own provider and acts as your "Connected AI Agent." PropellerAds does not control your AI assistant and is not responsible for how it interprets your instructions. Account and campaign data retrieved through the Connector will be processed by your AI assistant and its provider under their own terms and privacy policies.

All actions performed through the Connector using your API token – including those taken by your AI assistant – are deemed authorised by you. You bear sole and full responsibility for any and all use of your account performed through the Connector, including any actions taken, instructions given, and their consequences. You are responsible for keeping your PropellerAds API token secure and may revoke it at any time in your account settings.

Use of the Connector and Connected AI Agents is governed by the Advertisers Agreement (including Section 21), the AI Policy, and any applicable Quality Guidelines of PropellerAds. By using this Connector, you confirm that you have reviewed and agree with these terms.
