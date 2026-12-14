# Twiniti Loop

Twiniti Loop is an open-source, agent-friendly marketing CRM: contacts, segments, campaigns, and email — built so AI agents can operate the CRM through MCP.

Grok Bot plugin for Twiniti Loop — agent CRM over MCP (contacts, segments, campaign drafts).

This plugin wraps the **existing** Twiniti Loop CRM MCP (Streamable HTTP). It connects through the Twiniti MCP gateway (`https://loop-mcp.twiniti.ai/mcp`), which routes to your region automatically from your agent token and namespaces tools as `loop.<tool>`. The package uses the `.cursor-plugin` marketplace bundle format that Grok Bot installs.

- Plugin id: `twiniti-loop`
- Version: `0.3.0`
- License: [MIT](LICENSE-MIT) OR [Apache-2.0](LICENSE-APACHE) (your choice). See [LICENSE](LICENSE).
- Docs / product: [https://loop.eu.twiniti.ai](https://loop.eu.twiniti.ai)
- Connection guide: [Twiniti-crm `docs/AGENT_CONNECTION.md`](https://github.com/Twiniti-Hub/Twiniti-crm/blob/development/docs/AGENT_CONNECTION.md)

## Install

### Grok Bot Marketplace (after publish)

Install **Twiniti Loop** from the Grok Bot marketplace, then open **Plugins** in the sidebar (or **Connect**) and configure the variables below.

### Local

1. Clone or copy this repo to your local Grok Bot plugins path (marketplace bundle root with `.cursor-plugin/`).
2. Reload / reconnect the plugin.
3. Open **Plugins** (sidebar) or **Connect** and set variables.

## Configure

| Variable | Default | Notes |
| --- | --- | --- |
| `LOOP_GATEWAY_TOKEN` | *(secret)* | Twiniti MCP gateway bearer, sent as `Authorization: Bearer …` |
| `LOOP_AGENT_TOKEN` | *(secret)* | Create an agent on the Loop workspace **Agents** page. Token is shown once. Prefix `twiniti_agent_`. Sent as `X-Twiniti-Backend-Loop: Bearer …` |

The gateway routes to your region automatically from your agent token. Do not send a region header.

Upgrading from 0.2.x: delete your old LOOP_REGION value; the gateway now resolves your region from your agent token.

Never commit tokens, Neon URLs, or Hexclave server keys.

## Smoke test

1. Confirm MCP tools load (`tools/list`).
2. Call `loop.list_segments` or `loop.search_contacts` with a short query.

Expected tools include: `loop.search_contacts`, `loop.get_contact`, `loop.create_contact`, `loop.upsert_contact`, `loop.update_contact`, `loop.get_contact_timeline`, `loop.list_segments`, `loop.get_segment`, `loop.estimate_segment_size`, `loop.create_campaign_draft`, `loop.get_campaign_status`.

## Known issue (Cloudflare 1010)

Some non-browser MCP clients receive **Cloudflare error 1010** when calling `loop.*.twiniti.ai`. A browser-like `User-Agent` and/or Cloudflare allowlist for the client may be required. Do not change Cloudflare settings without an explicit Twiniti ops yes.

## Safety

- Prefer Loop MCP tools for contacts, segments, and campaign drafts.
- Never query Neon directly.
- Never paste agent tokens into chat or tickets.
- Campaign **send** is not available via MCP yet.
- Board / kanban is user-only.

## Skills

- `loop-mcp` — general Loop MCP usage
- `loop-contacts` — contact tools
- `loop-campaigns` — segments and campaign drafts

## License

Available under the [MIT License](LICENSE-MIT) or the [Apache License 2.0](LICENSE-APACHE), at your option (same dual-license model as [Twiniti-crm](https://github.com/Twiniti-Hub/Twiniti-crm)).
