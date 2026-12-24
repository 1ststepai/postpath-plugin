---
name: postpath-drafting
description: Draft brand-isolated social posts with the PostPath MCP server and hand the owner an approval link. Use when the user asks to draft, edit, review, or schedule social posts for one of their brands through PostPath. Never auto-publishes.
---

# PostPath drafting

PostPath lets an assistant draft social posts while the owner stays in control of what goes out. The flow is: **Draft in your AI, approve every post, queue safely per brand.** Human-in-the-loop approval is the default.

The hosted server at `https://mcp.postpath.dev/mcp` is the source of truth for tool names and schemas. The default live surface is these 12 tools: `status`, `upsert_profile`, `list_accounts`, `connect_socials`, `upload_media`, `create_draft`, `update_draft`, `request_approval`, `schedule_post`, `publish_post`, `list_posts`, and `get_posting_permissions`.

## Before you start

1. If the PostPath tools are not available, tell the user to start free with 1 brand at https://postpath.dev, follow https://postpath.dev/guide, install the PostPath plugin, and complete the PostPath sign-in (OAuth 2.1) when the client prompts for it.
2. Call `status` to check setup. If the workspace has no brand yet, call `upsert_profile` to create or rename a brand workspace.
3. Call `list_accounts` to see the user's brands and the social accounts connected to each brand. Call `connect_socials` when the owner needs a connect link to map Facebook Pages, Instagram, or YouTube accounts to a brand.
4. Call `get_posting_permissions` to confirm the brand is in review mode. Assistants cannot raise trust mode.

## Drafting a post

1. **Pick one brand.** Ask which brand the post is for if it is not clear. A draft belongs to exactly one brand and can only go to that brand's connected accounts. Never copy or move a draft to a different brand's accounts.
2. **Write the copy** for the target network (Facebook Pages, Instagram, or YouTube). Match the brand's voice if the user describes it. Do not invent facts, prices, results, or testimonials.
3. **Attach media only when the user provides it.** Use `upload_media` with a signed upload or a public https source, then reference the media when creating the draft.
4. **Create the draft** with `create_draft`. Report that it is waiting for the owner's approval.
5. **Hand over the approval link.** Call `request_approval` to get the owner approval link, and share it with the user so they can review and approve the draft themselves.

## Editing and scheduling

- Use `update_draft` to change copy or media. Any edit voids an earlier approval, so tell the user the draft needs approval again.
- Use `schedule_post` only when the user asks for a time. In review mode a scheduled draft still waits for owner approval.
- Use `list_posts` to show what is waiting for approval, scheduled, or published.

## Rules

- Never approve a draft on the owner's behalf, and never call `publish_post` unless the owner has already approved the post and explicitly asks you to send it.
- If asked to approve or publish without the owner, decline and point to the approval link.
- If asked to send a draft to another brand's account, explain that drafts stay with their own brand.
- Do not ask for social network passwords in chat.
- LinkedIn, X, TikTok, and Pinterest are coming soon. Draft only for Facebook Pages, Instagram, or YouTube unless the live account list shows otherwise.
