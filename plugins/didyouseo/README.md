# DidYouSEO plugin for Claude

This plugin adds DidYouSEO's SEO tools and 14 SEO skills to Claude.

## What the plugin contains

- **One MCP server**, declared in [`.mcp.json`](.mcp.json): DidYouSEO's remote
  server at `https://didyouseo.com/mcp` (HTTP). The plugin uses no other server.
  Nothing is installed or run on your computer.
- **14 skills** in [`skills/`](skills). They use only the tools of the server above.

## Sign in

On first use, Claude asks you to sign in to DidYouSEO (OAuth). New accounts get
a 7-day free trial.

Google Search Console and Google Analytics 4 are not separate MCP servers. You
connect them one time in your DidYouSEO account (Settings). The DidYouSEO
server then reads their data for the sites in your account. When a skill says
"Search Console connected", it means this connection in DidYouSEO.

## Tools

The server has 31 tools:

- **Audits and sites:** `run_seo_audit`, `get_audit_result`, `list_sites`,
  `register_site`, `get_site_score`, `get_page_score`
- **Google Search Console:** `get_search_console_keywords`,
  `get_search_console_changes`, `get_search_console_cannibalization`,
  `get_search_console_pages`, `get_search_console_page_queries`
- **Google Analytics 4:** `get_ga4_organic_traffic`
- **ChatGPT Ads (read-only):** `list_chatgpt_ad_accounts`,
  `get_chatgpt_ads_performance`, `query_chatgpt_ads`
- **Keywords and backlinks:** `get_keyword_data`, `get_keyword_ideas`,
  `get_backlink_summary`
- **Saved reports and IndexNow:** `save_report`, `list_reports`, `get_report`,
  `set_report_sharing`, `submit_to_indexnow`
- **Checks for any URL:** `run_pagespeed_insights`, `analyze_meta_tags`,
  `check_robots_txt`, `validate_schema`, `serp_preview`, `check_core_web_vitals`,
  `check_open_graph`, `check_hreflang`

## Skills

`seo-audit-fix-plan`, `weekly-seo-report`, `client-seo-report`,
`traffic-drop-diagnosis`, `striking-distance-keywords`, `low-ctr-title-fix`,
`keyword-research-brief`, `keyword-cannibalization-fix`, `long-question-answers`,
`on-page-seo-rewrite`, `competitor-seo-comparison`, `ai-search-readiness`,
`ai-assistant-traffic`, `pre-launch-seo-check`

## Links

- Documentation: https://didyouseo.com/mcp-server/claude-code
- Support: https://didyouseo.com/contact
- Privacy policy: https://didyouseo.com/privacy
- Terms: https://didyouseo.com/terms
