# Milkatlas MCP

Find and compare HiPP products with a public, read-only Model Context Protocol server from [Milkatlas](https://milkatlas.com).

The server is designed for assistants helping parents discover product facts, compare packs across markets, find reviewed guidance, and locate current buying information.

## Connect

- **Endpoint:** `https://milkatlas.com/api/mcp`
- **Human documentation:** [milkatlas.com/mcp](https://milkatlas.com/mcp/)
- **Transport:** Streamable HTTP
- **Authentication:** none
- **Access:** public and read-only

The endpoint supports current MCP clients and older clients that still use the 2025 initialize handshake.

## Install as a plugin

This repository is also an Agent Plugins package (`plugin.json`, `mcp.json`, `skills/`) and a Claude Code plugin (`.claude-plugin/`). It holds configuration only: it connects the agent to the hosted server above and adds one skill, `milkatlas-hipp-formula`, on answering HiPP formula questions with it. There is no local code and nothing to configure.

- **Claude Code:** `claude plugin marketplace add milkatlas/milkatlas-mcp`, then `claude plugin install milkatlas@milkatlas`
- **Claude Code, server only:** `claude mcp add --transport http milkatlas https://milkatlas.com/api/mcp`

Every tool call is an HTTPS request to milkatlas.com, which Milkatlas runs. The server counts calls by day, tool and client name; it keeps no address and not what was asked.

## Tools

- `search_products` — find products by name, line, stage, market, form, base, starch, or age
- `resolve_product` — resolve a product name, GTIN, or article code
- `get_product` — read product facts, preparation, nutrition when requested, equivalents, provenance, and sources
- `compare_products` — compare two to four products
- `where_to_buy` — show the primary retailer’s current price and availability information, checkout links, relevant Milkatlas links, and the number of other tracked sellers
- `search_pages` — discover reviewed Milkatlas guides and product pages
- `get_page` — read the answer or full Markdown copy of a public Milkatlas page

## Buying information

Milkatlas is a commercial reference site written by parents. The primary retailer, whose prices the server returns, is the site's partner retailer: it sells and ships the order and pays Milkatlas a share of each sale. Some other sellers pay Milkatlas a referral fee. Nobody pays for a page, a placement or a rating, and a user may buy from any seller.

For the current version of the server, product prices, availability, and direct checkout links are returned only for the primary retailer. Other tracked sellers are represented only by a count. Their names, labels, and direct URLs are not returned by the MCP server.

The site has historically found the primary retailer competitive and may arrange special offers for Milkatlas readers in the future. Prices and availability are snapshots and can change; the relevant Milkatlas product page remains the reference for the wider seller comparison.

## Health and feeding information

The server can answer informational questions using reviewed Milkatlas pages. It is not a substitute for a healthcare professional, and it does not provide individualized medical advice, diagnoses, or a feeding amount calculated for a particular baby.

Product answers include the site’s breastfeeding disclosure. Preparation information keeps the product label’s instructions alongside the relevant public-health guidance.

## Privacy

The service may record coarse, non-content usage counts such as the day, tool, protocol era, and client name so Milkatlas can understand demand and improve discovery. It does not intentionally store user prompts, tool arguments, addresses, or information about a baby. Do not include sensitive or identifying information in a query.

## Source and authority

Answers are generated from public Milkatlas product data and reviewed page copies. Product and guidance answers include links back to the relevant Milkatlas pages and sources. The server is maintained as part of the Milkatlas site and is intended to help assistants send parents to the site’s evidence and context, not replace it.

## Server metadata

The machine-readable listing is available in [`server.json`](./server.json) and uses the official server name `com.milkatlas/formula`.

## Links

- [Milkatlas](https://milkatlas.com)
- [MCP documentation](https://milkatlas.com/mcp/)
- [MCP server endpoint](https://milkatlas.com/api/mcp)
- [MCP server metadata](./server.json)
