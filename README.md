# Awesome Tools MCP Server: Search Curated SaaS & AI Tools and Submit Your Product

Connect Claude Code, Cursor, Claude Desktop, VS Code, Codex, or any MCP client to [Awesome Tools](https://awesome.tools) over Streamable HTTP. Search curated software and AI tools, browse categories and tags, submit your own product for a free dofollow backlink (DR 20+) or a Featured Launch, verify your backlink badge, and send feedback. No API key or sign-in is required.

```bash
claude mcp add --transport http awesome-tools https://awesome.tools/mcp
```

This repository contains the setup manifests and agent skill for the hosted Awesome Tools MCP server at `https://awesome.tools/mcp`.

## Add it

The hosted server uses Streamable HTTP and requires no API key, no account, and no local installation.

### Claude Code

```bash
claude mcp add --transport http awesome-tools https://awesome.tools/mcp
```

Run `/mcp` inside Claude Code to verify the connection and inspect the available tools.

### Cursor

Add this to `~/.cursor/mcp.json` or `.cursor/mcp.json` inside your project:

```json
{
  "mcpServers": {
    "awesome-tools": {
      "url": "https://awesome.tools/mcp"
    }
  }
}
```

### Claude Desktop and claude.ai

Open **Customize** → **Connectors** → **+ Add** → **Add custom connector**:

- **Name:** `Awesome Tools`
- **URL:** `https://awesome.tools/mcp`
- **Authentication:** **No sign in**

### VS Code

Add this to `.vscode/mcp.json` (VS Code uses `servers`, not `mcpServers`):

```json
{
  "servers": {
    "awesome-tools": {
      "type": "http",
      "url": "https://awesome.tools/mcp"
    }
  }
}
```

### Codex

Add this to `~/.codex/config.toml`:

```toml
[mcp_servers.awesome-tools]
url = "https://awesome.tools/mcp"
```

### Claude Code plugin (server + skill together)

This repository is also a Claude Code plugin marketplace:

```bash
claude plugin marketplace add Illyism/awesome-tools-mcp
claude plugin install awesome-tools@awesome-tools-mcp
```

Or install the standalone agent skill in any compatible agent:

```bash
npx skills add Illyism/awesome-tools-mcp
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_tools` | Search published SaaS and AI tools on Awesome Tools by `query`, `category`, `tag`, `isFeatured`, and `limit` (default 20, max 50). |
| `get_tool` | Get a tool by `slug`. Returns full public details for published tools, or submission status, DR eligibility, and next steps for unpublished submissions. |
| `list_categories` | List all directory categories with their `slug` and published tool count. Use these slugs when calling `submit_tool`. |
| `list_tags` | List all directory tags with their `slug` and published tool count. |
| `submit_tool` | Submit your own SaaS or AI tool (`name`, `websiteUrl`, `submitterName`, `submitterEmail`). Saves a draft listing, screens eligibility, and returns `slug`, `token`, and `manageUrl` for free backlink verification (DR 20+) or browser checkout ($149 Featured Launch / $349 In-Depth Review + Blog Feature). |
| `verify_my_backlink` | Check that the Awesome Tools badge or link is live on your site (`slug`, `backlinkUrl`, and `token`) for an unpublished free listing and schedule publication once verified. |
| `submit_feedback` | Send a `bug`, `missing_feature`, `question`, or `other` message to the Awesome Tools team (optionally referencing a tool `slug`). |

## How tool submission works

1. **Submit a draft listing:** Call `submit_tool` with `name`, `websiteUrl`, `submitterName`, and `submitterEmail` to screen the domain and get a `slug`, `token`, and `manageUrl`.
2. **Choose a path:**
   - **Free ($0):** For custom domains meeting the anti-spam quality bar (DR 20+, 30+ referring domains, and 200+ monthly visits or 100+ keywords) that place a visible Awesome Tools badge or link on their homepage (or a page linked from the homepage).
   - **Featured Launch ($149 one-time):** Skips the backlink and domain minimums, goes live within 24 hours after product checks, and includes a permanent listing, featured badge, homepage spotlight, and category placement.
   - **In-Depth Review + Blog Feature ($349 one-time):** Everything in Featured Launch plus a hands-on editorial review and scorecard, 30 days pinned in category top picks (labeled Sponsored), and inclusion in relevant `/blog/*` guides.
3. **Complete in browser or verify badge:** No payment ever happens inside MCP. For free listings, call `verify_my_backlink` with `slug`, `backlinkUrl`, and `token`. For paid tiers, open the returned `manageUrl` to complete Stripe Checkout in your browser.

## Links

- **Website:** [https://awesome.tools](https://awesome.tools)
- **Submit a tool:** [https://awesome.tools/submit](https://awesome.tools/submit)
- **Agent skill (`SKILL.md`):** [https://awesome.tools/SKILL.md](https://awesome.tools/SKILL.md)
- **LLM index (`llms.txt`):** [https://awesome.tools/llms.txt](https://awesome.tools/llms.txt)
- **MCP discovery manifest:** [https://awesome.tools/.well-known/mcp](https://awesome.tools/.well-known/mcp)
- **Support:** [https://awesome.tools/submit](https://awesome.tools/submit) or `sales@awesome.tools`
