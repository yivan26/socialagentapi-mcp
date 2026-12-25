# SocialAgentAPI — Remote MCP Server & REST API

Official **Remote MCP Server** and unified **REST API** guide giving AI agents (**Claude Code**, **Claude Desktop**, **Cursor**, **Windsurf**, **Cline**, **Codex**, **Dify**, **n8n**) structured JSON access to **242+ live public data endpoints** across **18 global & Chinese social media platforms** plus **Meta Ad Library** and **Google Ads Transparency**.

- **Website:** https://socialagentapi.com
- **MCP Endpoint (Streamable HTTP + OAuth 2.0):** `https://socialagentapi.com/mcp`
- **REST API Docs:** https://socialagentapi.com/docs
- **Pricing (50 free credits, pay-as-you-go from $5, 0 credits on failed calls):** https://socialagentapi.com/pricing
- **Live Capabilities (free, no key):** https://socialagentapi.com/v1/capabilities

## Supported Platforms (18 + 2 Ad Libraries)

- **Global:** TikTok, Instagram, X (Twitter), Reddit, YouTube, Facebook, LinkedIn, Threads, Telegram, Pinterest
- **China:** Xiaohongshu (RedNote), Douyin, Weibo, Bilibili, Zhihu, Kuaishou, WeChat Articles, WeChat Channels
- **Ad Libraries:** Meta Ad Library, Google Ads Transparency

## Quick Connect (MCP)

### Claude Code
```bash
claude mcp add --transport http socialagentapi https://socialagentapi.com/mcp
```

### Cursor / Claude Desktop / Windsurf (`mcp.json`)
```json
{
  "mcpServers": {
    "socialagentapi": {
      "url": "https://socialagentapi.com/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SOCIALAGENTAPI_KEY"
      }
    }
  }
}
```

## Built-in High-Level Research Tools

| Tool | Purpose |
| --- | --- |
| `brand_buzz` | Cross-platform sentiment, recurring themes, and source posts |
| `comment_insights` | Cluster up to 3,000 comments into topics, buying intent & complaints |
| `account_watch` | Recent post snapshots and breakout comment signals |
| `find_creators` | Discover niche creators with size, engagement & fit scoring |
| `creator_card` | Cross-platform creator lookup from a single profile URL |
| `batch_stats` | Live metrics across up to 2,000 links asynchronously |
| `viral_finder` | Surface breakout posts relative to author baselines |

## License

MIT — Documentation & MCP configuration repository. Live API operated at [socialagentapi.com](https://socialagentapi.com).
