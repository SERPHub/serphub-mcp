# SERPHub for Claude

SERPHub is an SEO analytics and website-monitoring platform for site owners, marketers and agencies. This plugin connects Claude to the websites in your own SERPHub account and adds skills that turn the raw data into a short, prioritized answer.

Ask about a site's SEO health score and the issues its latest audit found, its search performance across Google, Bing and Yandex, its top Search Console keywords and pages, pages losing traffic, keywords that several pages compete for, uptime and response times, backlinks, internal links, and Google Business Profile reviews and search terms.

## What you need

- A paid SERPHub plan: Starter, Pro or Agency (the free Pro trial counts), or an AppSumo lifetime plan. The Free plan does not include it.
- At least one website added to SERPHub, with its search engines connected in the SERPHub web app (Google Search Console, and optionally Bing Webmaster Tools and Yandex Webmaster).

The first time Claude uses SERPHub, you sign in to your SERPHub account and approve access. There is no API key to paste.

## Install

In Claude Code:

```
/plugin install serphub --marketplace SERPHub/serphub-mcp
```

or from a terminal, `claude plugin install serphub --marketplace SERPHub/serphub-mcp`. In claude.ai, Claude Desktop and the mobile apps, connect SERPHub from the [Claude directory](https://claude.ai/directory/serphub).

## Skills

- **get-started**: introduces SERPHub, lists your sites and suggests a first question.
- **seo-health-review**: reviews one site's audit, issues, search trend and uptime, and turns them into up to five fixes.
- **search-performance-review**: compares a site's search performance on Google, Bing and Yandex, finds pages losing clicks and pages competing for the same keyword, and suggests actions.

## What it can change

Most tools only read data. A few make changes, and Claude asks before running them unless you choose to always allow them: adding a site, starting an SEO audit or an AI readiness check, creating or updating SEO tasks, creating a content brief (which uses AI credits) and marking notifications as read. SERPHub gives Claude no way to delete a site or a task, and Claude cannot see or change your billing.

## Data and privacy

The plugin itself stores nothing and runs no code. It declares one MCP server, `https://serphub.io/mcp`, which is the same server as the SERPHub connector in the Claude directory. Every request goes to serphub.io under your own sign-in, and SERPHub returns only data for websites in your account or shared with you. Details are in the "AI assistants and connected apps" section of the [SERPHub Privacy Policy](https://serphub.io/privacy).

## Help

- Setup guide: https://serphub.io/help/connect-serphub-to-claude
- Support: https://serphub.io/contact or support@serphub.io

## License

MIT. See [LICENSE](./LICENSE).
