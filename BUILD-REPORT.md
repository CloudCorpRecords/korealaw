# BUILD REPORT — korealaw

Clean-room rebuild of `com.koreanics/korea-law-acts-and-bills` v1.0.0
(remote-only MCP server at `https://koreanics.com/wp-json/koreanics/v1/mcp`),
built 2026-10-28 as a forwarding client. Package: `@reneturcios/korealaw`
0.1.0, registry name `io.github.CloudCorpRecords/korealaw`.

## Surface built

**FULL surface: all 7 captured tools built**, none omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `search_law_articles` | `query` |
| `get_law_article` | `law`, `article` |
| `get_law_overview` | `law` |
| `list_laws` | *(none — no `required` key in the capture, served verbatim)* |
| `search_bills` | `query` |
| `get_bill` | `bill_no` |
| `latest_briefs` | *(none — no `required` key in the capture, served verbatim)* |

Each served tool carries exactly the keys `name`, `title`,
`description`, `inputSchema` — the capture carries a `title`
key per tool, so the fixture carries it and it is served
verbatim (titles include "Search Korean law articles
(English)", "Get a bill", "Latest Koreanics briefs").
Property shapes are served verbatim, including
`search_law_articles`' `limit` (integer 1..20),
`list_laws`' paging (`offset` minimum 0, `limit` 1..200),
`get_bill`'s seven-digit `bill_no`, and `latest_briefs`'
`kind` enum (`bill`, `weekly`). The tool literals were
generated programmatically from
`harness/fixtures/koreanics-tools-original.json` by the
script at `/tmp/laneb9-korealaw-scratch/gen.py`
(parse + re-serialise, spliced into `src/forward.ts`
between the TOOL_DEFS_GENERATED markers) — never
retyped — and the generator's round-trip check confirmed
the generated block parses back deep-equal to the
fixture's 7 tool objects, in order. Tools are registered
via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

The surface is read-only access to a published
legislative dataset: Korean Acts and enforcement decrees,
article by article in English, National Assembly bills
tracked by the upstream service, and the latest briefs.
A public register of primary legal sources; no sends, no
submissions, no screening of any named person or entity.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, titles, descriptions, the `required` arrays
(`query`; `law`+`article`; `law`; none for `list_laws`;
`query`; `bill_no`; none for `latest_briefs`), and the
property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://koreanics.com/wp-json/koreanics/v1/mcp`.
- Env override `KOREANICS_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent, under any environment. Tests assert that no
  `Authorization` header (and no `X-API-Key` header) is sent with an
  empty environment, with a `KOREANICS_API_KEY`-style variable
  present, and with `AUTHORIZATION` / `API_KEY` /
  `KOREANICS_TOKEN` variables present.
- Error rendering `korealaw error:` text for upstream failures
  — labelled reconstruction.
- Upstream results pass through verbatim, including `isError` and
  extra fields. tools/call is forwarded as streamable-HTTP JSON-RPC:
  initialize (protocolVersion `2025-03-26`) →
  notifications/initialized → tools/call, honouring `Mcp-Session-Id`
  when issued; plain-JSON and SSE replies are both parsed. The
  forwarding core takes an injectable fetch; tests stub the
  upstream — no live network calls in tests, and no live call is
  claimed beyond the coordinator's tools/list capture.

## Deviations

**None.** No write-guard workaround was needed in this session:
the lockfile, `npm ci`, `tsc` build and test suite all ran
through the normal routes (direct `node_modules/.bin/tsc` /
`tsx` binaries), and `dist/` is the direct output of
`tsc` on the validated sources.

## Lockfile

Generated clean from birth (Route 3, clean dir, no
`node_modules`, no pre-existing lockfile):
`npm install --package-lock-only --ignore-scripts --offline`
→ success. Parses as JSON; `name` == `@reneturcios/korealaw`;
exactly **128** package entries; sha256
`cb566490f22f3c71411112a565f7c3644c4c82700118b9552d33f4ff4384a080`.
`npm ci --ignore-scripts --offline` then succeeded and the
lockfile sha256 was re-verified **unchanged** afterwards.

## server.json

- Description exactly: "Korean law and Assembly bills in English: search Acts article by article, track bills." — **86 characters** (measured from the file as written).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/korealaw:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio. Dockerfile
  (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/korealaw"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/korealaw`
  and its smoke test asserts the server name `korealaw`.

## Verification (run 2026-10-28, builder session)

1. `npm install --package-lock-only --ignore-scripts --offline`
   → success; lockfile parses, name `@reneturcios/korealaw`,
   128 package entries (see Lockfile).
2. `npm ci --ignore-scripts --offline` → success; lockfile
   sha256 unchanged.
3. `tsc --noEmit` (direct `node_modules/.bin/tsc`) → exit 0.
4. `tsc` build → exit 0; `node dist/cli.js --version` → `0.1.0`.
5. Full suite (`tsx --test test/*.test.ts`, direct
   `node_modules/.bin/tsx`) → **66 tests,
   66 pass, 0 fail** (registration-integrity suite deep-equals
   the served tools/list against the fixture's 7 tools, in
   order, at both the registry level and through an
   in-memory-transport MCP `tools/list`; plus per-tool schema
   detail assertions including the per-tool title checks,
   session handling/reuse, env override, the
   no-Authorization-header assertions under every environment,
   verbatim argument forwarding for all 7 tools and result
   pass-through including upstream isError, SSE parsing, error
   rendering, MCP-layer validation, and CLI behaviour).
6. Parity (harness, tools-file mode):
   `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/koreanics-tools-original.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/korealaw/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/korealaw/parity-out/`
   → **verdict PASS, parity 100.0** (7/7 identical, 0 missing,
   0 extra, no schema diffs). Output in `parity-out/`.
