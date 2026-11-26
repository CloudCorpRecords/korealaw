# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted Koreanics Korean law MCP server. All seven captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `search_law_articles`, `get_law_article`, `get_law_overview`, `list_laws`, `search_bills`, `get_bill`, `latest_briefs` — keyword search and full article text for South Korean Acts and enforcement decrees in English, law structure overviews and the law list, National Assembly bill search and lookup by bill number, and the latest Koreanics briefs.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `korealaw error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `KOREANICS_MCP_URL`. The registry record declares no headers on the remote, so no auth header is ever sent.
