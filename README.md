# PropellerAds MCP Connector (Advertiser)

A local [MCP](https://modelcontextprotocol.io) connector for managing PropellerAds
advertising campaigns (onclick, push, interactive ads, Telegram Ads, Paid Social
Traffic) via the public SSP API v5, directly from your AI assistant (Claude Desktop,
etc.).

It ships as a `.mcpb` bundle: a thin stdio server that runs locally on your machine.
Your API token is stored in the host config and is only sent to the SSP API — the
model never sees it and it never leaves your device.

## Requirements

- An MCP-compatible host with `.mcpb` support (e.g. Claude Desktop).
- A PropellerAds SSP advertiser account.
- Accepted API terms and an SSP API token from the **Profile → API** page.

## Installation

1. Download `mcp-ssp-adv.mcpb` — via the **Try MCP Connector** button in the
   assistant chat, on the **Profile → API** page, or from the
   [`mcpb` folder](./mcpb) of this repository.
2. In Claude Desktop: **Settings → Extensions** (or **Connectors**).
3. Drag the `.mcpb` file into the window, or click **Install from file** and select it.
4. During setup, fill in:
   - **I agree to the PropellerAds advertiser terms** — required.
   - **SSP API token** — your token from the Profile → API page.
   - **SSP API base URL** — optional, defaults to
     `https://ssp-api.propellerads.com/v5`, change only if instructed.
5. Restart/reload the host so the connector picks up the config.

No extra setup is required — no Docker, no Node, no build step.

## Important: real budget

Some tools create and modify campaigns and rates (`create_*`, `update_*`, `set_*`,
`manage_*`, `add_*`) — they are marked destructive, and the host will ask for
confirmation before every call. Review campaign parameters before confirming, and
don't approve bulk campaign creation without checking each one.

## Available tools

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

Your MCP host displays the exact parameter schema for each tool at call time.

## Configuration

| Variable         | Source (user config) | Description |
|------------------|-----------------------|--------------|
| `SSP_API_TOKEN`  | `api_token`           | Bearer token for the SSP API. Required. |
| `SSP_API_BASE`   | `api_base`            | API base URL. Defaults to `https://ssp-api.propellerads.com/v5`. |
