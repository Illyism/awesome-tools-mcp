---
name: awesome-tools
description: Search curated SaaS and AI tools on Awesome Tools, inspect categories and tags, submit a product for a free DR 20+ backlink listing or a paid Featured Launch, verify backlink badges, and send feedback with the Awesome Tools MCP server.
---

# Use the Awesome Tools MCP Server

Awesome Tools is a curated software and AI tools directory with a remote Streamable HTTP MCP server at `https://awesome.tools/mcp`. No API key or sign-in is required.

## Step 1. Check that the server is connected

Look for these 7 tools (your client may prefix them, for example `mcp__awesome-tools__search_tools`):

- `search_tools`
- `get_tool`
- `list_categories`
- `list_tags`
- `submit_tool`
- `verify_my_backlink`
- `submit_feedback`

If they are not available, tell the user how to add the remote server:

- **Claude Code:** `claude mcp add --transport http awesome-tools https://awesome.tools/mcp`
- **Cursor / Claude Desktop:** Add remote MCP server URL `https://awesome.tools/mcp` (no authentication required).

## Step 2. Discovering and researching tools

1. Call `list_categories` or `list_tags` to see available taxonomy slugs and published tool counts.
2. Call `search_tools` with `query`, `category`, `tag`, `isFeatured`, and `limit` (1–50, default 20) to find published tools.
3. Call `get_tool` with `slug` to read full details for a tool or check the status and eligibility of a pending submission.

## Step 3. Submitting a SaaS or AI tool

Only submit a product when the user has authorized you to submit their website and contact email.

1. Call `list_categories` first if you want to check existing taxonomy slugs.
2. Call `submit_tool` with `name`, `websiteUrl`, `submitterName`, and `submitterEmail` (plus optional `submitterNote`, `botBudget`, `botGoals`, `botListingPlans`, `botInstructions`). This saves a draft submission, screens the domain, and returns `slug`, `token`, `manageUrl`, and eligibility details. No payment ever happens inside MCP.
3. **Choose the listing path with the user:**
   - **Free ($0):** Available for custom domains meeting the anti-spam quality bar (Ahrefs DR 20+, 30+ referring domains, and 200+ monthly visits or 100+ ranking keywords) that place a visible Awesome Tools badge or link on their homepage (or a page linked from the homepage).
   - **Featured Launch ($149 one-time):** Skips the backlink and domain minimums, goes live within 24 hours after product checks, and includes a permanent listing, featured badge, homepage spotlight, and category placement.
   - **In-Depth Review + Blog Feature ($349 one-time):** Everything in Featured Launch plus a hands-on editorial review and scorecard, 30 days pinned in category top picks (labeled Sponsored), and inclusion in relevant `/blog/*` guides.
4. **Completing the listing:**
   - For a **free listing**, place the Awesome Tools badge or link on the product's homepage (or a page linked from the homepage), then call `verify_my_backlink` with `{ "slug": "<tool-slug>", "backlinkUrl": "https://...", "token": "<manage-token>" }`.
   - For a **paid tier ($149 or $349)**, always ask the user for approval first and give them the returned `manageUrl` (or `https://awesome.tools/submit`) so they can review the tier and complete Stripe Checkout in their browser.

## Step 4. Sending feedback

Use `submit_feedback` with `category` (`"bug"`, `"missing_feature"`, `"question"`, or `"other"`), `message`, and optional `slug` to contact the Awesome Tools team (`sales@awesome.tools` / `https://awesome.tools/submit`).
