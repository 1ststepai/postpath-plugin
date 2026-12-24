# PostPath

Cursor, Grok Bot, and Gemini CLI plugin that connects agents to [PostPath](https://postpath.dev) through PostPath's hosted remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

PostPath helps founders, operators, and small teams that manage one or more brands draft social posts with AI while keeping review in their own hands. Human-in-the-loop approval is the default.

Start free with 1 brand at [https://postpath.dev](https://postpath.dev). Setup walkthrough: [https://postpath.dev/guide](https://postpath.dev/guide).

## How PostPath works

1. **Draft in your AI.** Ask Cursor, Grok Bot, or Gemini to draft a post for one of your brands. PostPath saves it as a draft in your approval queue.
2. **Approve every post.** You review each draft on the PostPath desk or through the owner approval link. Assistants cannot approve their own drafts, and editing a draft after approval clears the earlier approval.
3. **Queue safely per brand.** Each draft belongs to one brand and can only go to that brand's connected accounts, so posts from different brands stay separate.

## Platforms

| Platform | Status |
| --- | --- |
| Facebook Pages | Available (official API) |
| Instagram | Available (official API) |
| YouTube | Available (official API) |
| LinkedIn | Coming soon |
| X | Coming soon |
| TikTok | Coming soon |
| Pinterest | Coming soon |

## Install

### Cursor

1. Open **Cursor Settings > Plugins**.
2. Search for **PostPath**.
3. Click **Install**, then complete the PostPath sign-in prompt.

Until the plugin is listed in the marketplace, you can add the MCP server directly in Cursor's MCP settings:

```json
{
  "mcpServers": {
    "postpath": {
      "type": "http",
      "url": "https://mcp.postpath.dev/mcp"
    }
  }
}
```

### Grok Bot

Add the hosted MCP URL `https://mcp.postpath.dev/mcp` in Grok Bot connectors, or install this plugin, then complete the PostPath sign-in prompt.

### Gemini CLI

Install the extension from this repository:

```bash
gemini extensions install https://github.com/1ststepai/postpath-plugin
```

Gemini CLI reads `gemini-extension.json` and connects to `https://mcp.postpath.dev/mcp`. Complete the PostPath sign-in prompt on first use.

## Connection (OAuth 2.1)

PostPath uses a remote Streamable HTTP MCP server at `https://mcp.postpath.dev/mcp`. Connecting requires signing in with your PostPath account through OAuth 2.1 (with PKCE and dynamic client registration). The client prompts for sign-in when the plugin first connects. Tool calls run as the PostPath user who authorized the connection. No API keys or passwords are stored in this repository.

## Components

| Component | Path | What it does |
| --- | --- | --- |
| MCP server | `mcp.json` | Connects Cursor and Grok Bot to the hosted PostPath MCP server over OAuth 2.1. |
| Gemini extension | `gemini-extension.json` | Connects Gemini CLI to the same hosted PostPath MCP server. |
| Skill | `skills/postpath-drafting/SKILL.md` | Guides the agent to draft posts for one brand at a time, place them in the approval queue, and hand the owner the approval link without auto-publishing. |
| Logo | `assets/logo.png` | PostPath logo (512x512). |

## What agents can do

The default live MCP surface is 12 tools:

| Tool | Purpose |
| --- | --- |
| `status` | Read connector status |
| `upsert_profile` | Create or rename a brand workspace |
| `list_accounts` | List brands and connected social accounts |
| `connect_socials` | Return a connect link so the owner can map accounts to brands |
| `upload_media` | Upload one media file from a signed upload or a public https source |
| `create_draft` | Save a draft post into the approval inbox |
| `update_draft` | Edit a draft and void prior approval |
| `request_approval` | Create a 1-click owner approval link |
| `schedule_post` | Schedule a post; review mode still requires owner approval |
| `publish_post` | Publish through official APIs after owner approval |
| `list_posts` | List drafts and posts |
| `get_posting_permissions` | See review, hold, or auto-post for a brand |

The hosted server is the source of truth for tool names and schemas.

## Try it

- "List my PostPath brands and the social accounts connected to each."
- "Draft an Instagram post for my brand about this week's launch and put it in my PostPath approval queue."
- "Which PostPath drafts are waiting for my approval? Give me the approval link for the latest one."

## Links

- Website: https://postpath.dev
- Guide: https://postpath.dev/guide
- Developers: https://postpath.dev/developers
- Privacy policy: https://postpath.dev/privacy
- Terms of service: https://postpath.dev/terms
- Support: evan@1ststep.ai

## License

MIT. Copyright 2026 Pancis Financial Consulting LLC / PostPath. See [LICENSE](LICENSE).
