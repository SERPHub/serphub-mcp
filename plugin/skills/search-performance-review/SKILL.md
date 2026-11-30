---
name: search-performance-review
description: Compare one SERPHub site's search performance across Google, Bing and Yandex and find the pages and keywords that need attention. Use when the user asks how a site is doing in search, why traffic dropped, how Bing or Yandex compare with Google, which pages are losing clicks, or which pages compete for the same keyword.
---

Use this skill when the user wants to understand a site's search traffic across engines, rather than its technical audit.

## Inputs
- The site. If the user did not name it, or named one that `list_sites` does not return, call `list_sites` and ask which site. Never guess a `site_id`.
- The period. Default to the last 30 days; accept up to 180.

## Steps
1. Call `get_search_overview` once per engine: `source` set to `google`, then `bing`, then `yandex`, with the same `days`.
   - An engine that answers that it is not connected is not connected: say so once and skip it. Do not treat it as zero traffic.
   - If Google answers that access was lost, tell the user to reconnect Google in the SERPHub web app.
2. For each connected engine, report clicks, impressions, CTR and average position from `kpi.current`, and the change from `kpi.changes`.
   - Use `kpi.changes` as given. Do not work out your own percentages from `current` and `previous`: when `compared_days` is present, Google had not reported the whole period yet, and the change covers only the first `compared_days` days of each period.
   - A change of `null` means there is nothing to compare against (the earlier period had no clicks, for example). Say "new" or "no earlier data", never 0% or infinite growth.
   - If `kpi.current.no_data` is true, the engine reported nothing for the period. Say so rather than reporting zeros.
   - A lower average position is better. Google data runs about two to three days behind; the most recent days can be missing.
3. Call `get_content_decay` with `view` set to `trend` to find pages losing clicks over the last six months.
   - A page flagged `insufficient_data` has too little traffic to judge. Leave it out rather than calling it stable or declining.
   - If the answer says an engine needs reconnecting, pass that on.
   - Yandex has no per-page data, so losing pages come from Google, or Bing with `engine` set to `bing`.
   - An empty list with `status` ready means no page is losing clicks. Say that.
4. Call `get_keyword_cannibalization` to find keywords where several pages compete.
   - The brand name ranking on many pages, or pages that are language versions of each other, is expected. Do not recommend merging them; focus on non-brand keywords where two pages in the same language compete.
5. If Search Console is connected, call `get_keywords` for the top queries behind the numbers.

## Output
- One line per connected engine: clicks and the change, impressions, average position. Then one line on which engines are not connected.
- Up to five losing pages, the biggest absolute loss first, with the clicks lost.
- Up to three keywords where pages compete, with the competing URLs.
- Three to five concrete actions, most important first, such as refreshing a losing page or merging competing pages.

Then offer to create SEO tasks for the actions with `create_task`. Only create tasks the user agrees to, one call per task, with the priority they choose.

## Do not
- Do not invent clicks, positions, changes or pages. Report only what the tools returned, and say plainly when a tool returned nothing.
- Do not add the engines' numbers together or compare one engine's position with another's as if they were the same scale.
- Do not create a task without the user's confirmation.

If the user's own instructions conflict with this skill, follow the user.
