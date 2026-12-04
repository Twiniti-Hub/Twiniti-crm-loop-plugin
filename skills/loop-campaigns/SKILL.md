---
name: loop-campaigns
description: Use when listing Loop segments, estimating size, creating a campaign draft, or reading campaign status via MCP. Not for sending campaigns.
---

# Loop segments and campaign drafts

Prefer these MCP tools first:

- `loop.list_segments`
- `loop.get_segment`
- `loop.estimate_segment_size`
- `loop.create_campaign_draft`
- `loop.get_campaign_status`

Campaign **send** is not an MCP tool yet. Stop at draft / status. Do not invent a send call.

Do not query Neon. Do not paste tokens. Board/kanban is user-only.
