# HarborRank SEO MCP server

An SEO MCP server for Claude, ChatGPT, Cursor, Codex and Gemini CLI. It gives an AI agent 60 SEO tools over one hosted connection: keyword research, live Google results, rank tracking, Google Maps rank grids, backlinks, site audits, AI visibility, and read-only Google Search Console and Google Analytics.

```txt
https://app.harborrank.com/mcp
```

The server is remote (streamable HTTP) and signs you in with OAuth. There is nothing to install, host or keep running, and no API key to paste. New accounts start with a 7-day free trial: 1,000 credits and one project, with a card at signup.

- Website: [harborrank.com](https://harborrank.com/?utm_source=github&utm_medium=repo&utm_campaign=seo_mcp_server)
- Setup guide and every tool: [harborrank.com/docs/mcp](https://harborrank.com/docs/mcp?utm_source=github&utm_medium=repo&utm_campaign=seo_mcp_server)
- MCP Registry name: `com.harborrank/harborrank`
- Agent skills (18 SEO workflows that use this server): [harborrank/harborrank-skills](https://github.com/harborrank/harborrank-skills)

## Connect

### Claude Code

```bash
claude mcp add --transport http --scope user harborrank https://app.harborrank.com/mcp
```

Run `/mcp`, pick `harborrank`, and sign in.

### Claude Desktop and claude.ai

Settings, then Connectors, then **Add custom connector**. Paste the server URL and approve the sign-in. HarborRank is also listed in Claude's connector directory.

### ChatGPT

Open [HarborRank in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ac8ca2f7924819194a7f81d93adda2f), add it, and approve the sign-in.

### Cursor

Add this to `mcp.json` (Settings, then Tools & Integrations, then **New MCP Server**). The same file is in [`configs/mcp.json`](configs/mcp.json).

```json
{
  "mcpServers": {
    "harborrank": {
      "url": "https://app.harborrank.com/mcp"
    }
  }
}
```

### Codex

```bash
codex mcp add harborrank --url https://app.harborrank.com/mcp
```

### Check that it works

Ask your agent: "Which HarborRank projects can you see?" It calls `whoami` and `list_projects`. Neither uses credits.

## What the tools do

| Job | Tools | Credits |
| --- | --- | --- |
| Projects and account | `whoami`, `list_projects`, `create_project`, `delete_project`, `get_upgrade_link` | none |
| Google Search Console | `get_search_console_performance`, `inspect_urls`, `get_search_console_sitemaps` | none |
| Google Analytics 4 | `get_landing_page_performance`, `get_ai_referral_traffic`, `get_analytics_report` | 10 a report; 25 for landing pages joined with Search Console |
| Site audit | `run_site_audit`, `get_audit_status`, `get_audit_issues`, `get_audit_pages`, `compare_site_audits`, `get_core_web_vitals` | the crawl, the comparison and Core Web Vitals use none; Lighthouse about 4 a page |
| Keyword research | `research_keywords`, `get_keyword_metrics`, `get_domain_keyword_suggestions` | about 50 for a search that returns 150 to 300 keywords |
| Google results | `get_serp_results`, `find_serp_competitors` | varies with the number of keywords |
| Domains | `get_domain_overview`, `get_ranked_keywords`, `get_domain_ranks` | about 80 for an overview |
| Backlinks | `get_backlinks_overview`, `get_backlinks_profile` | about 80 |
| Local and Google Maps | `search_local_businesses`, `get_local_serp_results`, `get_google_business_questions`, `list_business_categories`, `run_local_grid`, `get_local_grid` | 3 for a 20-result Maps check; a grid scan is 3 a point (75 for a 5x5 grid) |
| Rank tracking | `get_rank_tracker`, `get_rank_history`, `check_rankings`, `add_rank_tracker_competitors`, `list_saved_keywords`, `save_keywords`, `set_cluster_target_page` | reading uses none; `check_rankings` about 26 for 10 keywords checked to the top 10 on desktop |
| AI visibility | `get_ai_brand_visibility`, `ask_ai_models`, `get_ai_brand_tracking` | among the larger calls; reading tracking uses none |
| Reports | `get_report`, `create_share_report`, `list_share_reports`, `delete_share_report` | reading and sharing use none |
| Branded client reports | `set_report_branding`, `set_client_report_goals`, `get_client_report_data`, `publish_client_report`, `get_client_report_link` | 100 for each report published |
| Local market research | `save_local_businesses`, `list_saved_businesses`, `update_saved_business`, `research_local_business`, `get_business_teardown` | research about 200 a business |

Reading your own Search Console data and crawling your own site use no credits. Third-party search data does. The server's own tool list is the source of truth; ask your agent to list the tools after you connect.

## What a research session costs

We measured one. These four calls were the keyword research for our own "SEO MCP server" page, with the credit balance read before and after each call:

| Call | What it asked for | Credits |
| --- | --- | --- |
| `get_search_console_performance` | Which queries bring the page impressions | 0 |
| `research_keywords` | Ideas around "seo mcp" (32 keywords returned) | 21 |
| `get_serp_results` | Live top 20 for 3 keywords | 18 |
| `get_keyword_metrics` | Volume, difficulty and intent for 10 keywords | 17 |
| **Total** | | **56** |

On the Basic plan ($29 a month, 15,000 credits) that session costs about 11 cents, and the plan covers about 270 of them a month.

## Plans

| Plan | Price a month | Credits a month | Projects |
| --- | --- | --- | --- |
| Basic | $29 | 15,000 | 1 |
| Pro | $79 | 45,000 | 15 |
| Agency | $199 | 120,000 | 50 |

Scheduled rank checks, full backlinks, Lighthouse, local grid scans, local business research and the AI visibility checks need a paid plan. Pro and Agency add branded client reports, 7x7 grids and up to 10 tracked competitors per rank tracker. Current prices are on the [pricing page](https://harborrank.com/pricing?utm_source=github&utm_medium=repo&utm_campaign=seo_mcp_server).

## Prompts to try

- "Pull my Search Console queries for the last 90 days where my average position is between 5 and 20, then get keyword difficulty for them."
- "Inspect these five URLs and tell me which ones Google has not indexed and why."
- "Crawl my site, 200 pages, and list the issues that affect the most pages first."
- "Which of my tracked keywords moved this week, and who moved above me?"
- "Check the Google Maps results for 'electrician' from downtown Springfield, MA, and from three miles south."
- "Ask ChatGPT, Claude, Gemini and Perplexity what the best tool in my category is, and tell me which pages they cite."

Agents make a lot of calls. Tell yours to start from Search Console, which uses no credits and is your real data, and to ask before a batch that would spend more than a few hundred credits.

## How it compares

[SEO MCP servers compared](https://harborrank.com/features/mcp?utm_source=github&utm_medium=repo&utm_campaign=seo_mcp_server) puts this server next to the Ahrefs, Semrush, SE Ranking, Serpstat and open-source Search Console servers, with each vendor's plan price and what its MCP access needs. In short: if you already pay for one of those suites, use its server, and your agent quotes the database your reports come from. If you want keyword, SERP, rank, Maps and Search Console data in one hosted server from $29 a month, that is what this one is for.

## What is in this repository

The server runs at `https://app.harborrank.com/mcp`. This repository holds what a client or a directory needs to connect to it:

- [`server.json`](server.json): the MCP Registry manifest.
- [`configs/mcp.json`](configs/mcp.json): the client config for Cursor and other clients that read `mcpServers`.

Issues are open for connection problems and tool requests. For account questions, write to support@harborrank.com.

## Troubleshooting

- **The client cannot connect.** Check the URL is exactly `https://app.harborrank.com/mcp`, with no trailing path.
- **Sign-in loops or fails.** Remove the server from your client, add it again, and sign in from the new prompt.
- **"Project not found".** Ask the agent to call `list_projects` and use the ID it returns.
- **Search Console or Google Analytics says "not connected".** Connect it on the project's Integrations page in the app. One Google sign-in covers both.
- **A tool says you are out of credits.** Check the balance on the billing page. Search Console reads still work at zero.

## License

The files in this repository are MIT licensed. HarborRank is operated by Soltra LLC.
