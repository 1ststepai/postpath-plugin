# PostPath

Cursor plugin that connects agents to [PostPath](https://postpath.dev) through PostPath's hosted remote [Model Context Protocol](https://modelcontextprotocol.io/) server.

PostPath helps founders, operators, and small teams that manage one or more brands draft social posts with AI while keeping review in their own hands.

## How PostPath works

1. **Draft in your AI.** Ask Cursor to draft a post for one of your brands. PostPath saves it as a draft in your approval queue.
2. **Approve every post.** You review each draft on the PostPath desk or through the owner approval link. Assistants cannot approve their own drafts, and editing a draft after approval clears the earlier approval.
3. **Queue safely per brand.** Each draft belongs to one brand and can only go to that brand's connected accounts, so posts from different brands stay separate.

## Early Access platforms

| Platform | Status |
| --- | --- |
| Facebook Pages | Available in Early Access (official API) |
| Instagram | Available in Early Access (official API) |
| YouTube | Available in Early Access (official API) |
| LinkedIn | Coming soon |
| TikTok | Coming soon |

## Install

1. Open **Cursor Settings > Plugins**.
2. Search for **PostPath**.
3. Click **Install**, then complete the PostPath sign-in prompt.

Until the plugin is listed in the marketplace, you can add the MCP server directly in Cursor's MCP settings:

```json
{
  "mcpServers": {
    "postpath": {
      "type": "http",
      "url": "https://postpath-mcp.1ststep.ai/mcp"
    }
  }
}
```

## Connection (OAuth 2.1)

PostPath uses a remote Streamable HTTP MCP server at `https://postpath-mcp.1ststep.ai/mcp`. Connecting requires signing in with your PostPath account through OAuth 2.1 (with PKCE and dynamic client registration). Cursor prompts for sign-in when the plugin first connects. Tool calls run as the PostPath user who authorized the connection. No API keys or passwords are stored in this repository.

## Components

| Component | Path | What it does |
| --- | --- | --- |
| MCP server | `mcp.json` | Connects Cursor to the hosted PostPath MCP server over OAuth 2.1. |
| Skill | `skills/postpath-drafting/SKILL.md` | Guides the agent to draft posts for one brand at a time, place them in the approval queue, and hand the owner the approval link without auto-publishing. |
| Logo | `assets/logo.png` | PostPath logo (512x512). |

## What agents can do

| Area | Capabilities |
| --- | --- |
| Setup | Check connection and setup status, list brands and connected social accounts, and start connecting social accounts. |
| Drafts | Create and edit post drafts, and attach media by upload or from a public https URL. |
| Review | Show drafts, scheduled posts, and their status, and return an owner approval link for a draft. |
| Scheduling | Schedule a draft for a time, or cancel a scheduled post back to a draft. Review mode still requires owner approval. |

The hosted server is the source of truth for tool names and schemas.

## Try it

- "List my PostPath brands and the social accounts connected to each."
- "Draft an Instagram post for my brand about this week's launch and put it in my PostPath approval queue."
- "Which PostPath drafts are waiting for my approval? Give me the approval link for the latest one."

## Links

- Website: https://postpath.dev
- Developers: https://postpath.dev/developers
- Privacy policy: https://postpath.dev/privacy
- Terms of service: https://postpath.dev/terms
- Support: evan@1ststep.ai

## License

MIT. Copyright 2026 Pancis Financial Consulting LLC / PostPath. See [LICENSE](LICENSE).
