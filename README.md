# SERPHub MCP Server

[![SERPHub MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/io.serphub/serphub/badges/score.svg)](https://glama.ai/mcp/connectors/io.serphub/serphub)

Connect Claude, ChatGPT, Cursor and other MCP clients to the websites in your **[SERPHub](https://serphub.io)** account: technical SEO audits and issues, search performance across Google, Bing and Yandex, Search Console keywords and pages, content decay, uptime, backlinks, local SEO and AI readiness.

- **MCP endpoint:** `https://serphub.io/mcp` (Streamable HTTP)
- **Sign-in:** OAuth 2.1 with dynamic client registration and PKCE. Claude, Claude Code and ChatGPT are confirmed to open a SERPHub sign-in window the first time, with no key to paste. Cursor and VS Code use a bearer token from **Account → MCP** for now, and any client can.
- **Plans:** every paid SERPHub plan (Starter, Pro, Agency, the free Pro trial, and AppSumo lifetime plans) includes MCP with a monthly allowance of tool calls. The Free plan does not.
- **Docs:** [Connect SERPHub to Claude](https://serphub.io/help/connect-serphub-to-claude) · [Connect SERPHub to ChatGPT](https://serphub.io/help/connect-serphub-to-chatgpt) · [API docs](https://serphub.io/api-docs)

---

## Connect

### Claude (claude.ai, Desktop, mobile)
SERPHub is in Claude's connector directory: open the **[SERPHub listing](https://claude.ai/directory/serphub)**, or in Claude go to **Customize → Connectors** and search for SERPHub, then select **Connect** and sign in.

### Claude Code
```bash
claude mcp add --transport http serphub https://serphub.io/mcp
```
Then run `/mcp` in Claude Code, choose **serphub** and sign in.

Or install the **SERPHub plugin**, which adds the same server plus skills for an SEO health review and a cross-engine search review (see [`plugin/`](./plugin)):
```bash
claude plugin install serphub --marketplace SERPHub/serphub-mcp
```

### ChatGPT
Open the **[SERPHub plugin in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6abcf5986ff8819195314d9ef515e1f7)**, select **Connect** and sign in.

### Cursor
Create a token in SERPHub under **Account → MCP → API Tokens**, then add to `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global):
```json
{
  "mcpServers": {
    "serphub": {
      "url": "https://serphub.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SERPHUB_TOKEN"
      }
    }
  }
}
```
Sign-in with OAuth from Cursor is not supported yet; use a token for now. <!-- Switch this section and examples/cursor-mcp.json back to the URL-only config once SERPHub/SERPHub#267 is live and a real Cursor sign-in works (see the app repo's docs/CLAUDE_CONNECTOR.md). -->

### VS Code
Create a token in SERPHub under **Account → MCP → API Tokens**, then add to `.vscode/mcp.json`:
```json
{
  "servers": {
    "serphub": {
      "type": "http",
      "url": "https://serphub.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_SERPHUB_TOKEN"
      }
    }
  }
}
```

### Any other MCP client
Point it at `https://serphub.io/mcp` over Streamable HTTP. A client that supports MCP OAuth with dynamic client registration and an `https` or loopback (`http://localhost:PORT`) redirect discovers everything from the server's `401` and `/.well-known/oauth-protected-resource/mcp`. If yours doesn't sign in, send `Authorization: Bearer YOUR_SERPHUB_TOKEN` with a token from **Account → MCP**.

---

## Tools

Tools marked ✎ make changes; clients that respect MCP tool annotations ask before running them. SERPHub exposes no tool that deletes a site or a task.

**Sites & monitoring**
- `list_sites`: the websites in your account (call this first to get a `site_id`)
- `get_site`: one site's health score, audit status, uptime and connected integrations
- `create_site` ✎: add a website
- `get_uptime`: uptime status, uptime percentage, response times and the latest checks
- `get_site_history`: weekly snapshots of health score, clicks, impressions, position and issues
- `get_notifications` / `mark_notifications_read` ✎: account alerts

**Technical SEO audits**
- `run_audit` ✎: start a crawl and audit
- `get_audit_progress`: progress of a running audit
- `get_audit`: the latest completed audit's score, issue counts and top issues
- `get_issues`: audit issues, filterable by severity
- `get_pages`: crawled pages with status, titles, word count, Search Console, GA4 and PageSpeed data
- `get_internal_links`: internal link graph and orphan pages
- `get_noindex_candidates`: pages worth noindexing

**Search performance (Google, Bing, Yandex)**
- `get_search_overview`: clicks, impressions, CTR and position with like-for-like period changes, per engine or combined
- `get_keywords`: top Search Console queries and their ranking pages
- `get_visibility`: Search Console visibility: position buckets and top-ranking keywords
- `get_keyword_cannibalization`: keywords where several pages compete
- `get_content_decay`: pages losing (or gaining) clicks over six months
- `get_topic_clusters`: queries grouped into topics
- `get_search_intent`: Search Console queries grouped by search intent

**Backlinks**
- `get_backlinks`: backlink profile and referring domains

**Local SEO**
- `get_business_reviews`: Google Business Profile reviews and ratings
- `get_business_search_terms`: searches that found the Business Profile
- `get_local_rank_grid`: local rank grid scans

**AI readiness**
- `get_ai_readiness`: how ready the site is for AI search and assistants
- `run_ai_readiness_check` ✎: run a new AI readiness check

**Content & workflow**
- `list_content_briefs` / `create_content_brief` ✎: SEO content briefs (uses AI credits)
- `list_tasks` / `create_task` ✎ / `update_task` ✎: SEO tasks
- `list_reports`: saved and scheduled client reports

Some tools appear only when the matching feature is available on your account.

---

## Example prompts

- "Which websites do I have in SERPHub?"
- "What's the SEO health score of example.com and what are its most serious issues?"
- "How has example.com performed over the last 30 days on Google, Bing and Yandex?"
- "Which pages lost the most clicks in the last six months, and which keywords do several pages compete for?"
- "Is example.com up right now, and how fast does it respond?"
- "Create a high-priority task on example.com to fix pages missing a meta description."

---

## Privacy

SERPHub returns only data for websites in your own account or shared with you, under your own sign-in. See the "AI assistants and connected apps" section of the [Privacy Policy](https://serphub.io/privacy). Support: [serphub.io/contact](https://serphub.io/contact) or support@serphub.io.

## License

MIT. See [LICENSE](./LICENSE).
