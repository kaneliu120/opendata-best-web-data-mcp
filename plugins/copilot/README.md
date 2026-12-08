# OpenData Best Web Data (Copilot plugin)

This plugin adds one remote MCP server to GitHub Copilot. It has no skills, hooks or local code.

- **MCP server:** `https://x402.opendata.best/via/copilot/mcp` (streamable HTTP)
- **What it returns:** real-time structured data from 170 public websites (ecommerce, travel, jobs, real estate, local business, food delivery, events), one JSON entity per row, through 298 tools.
- **Accounts / API keys:** none. `initialize` and `tools/list` are free.

## Paying for tool calls

Each tool call is paid in USDC over [x402](https://docs.x402.org), priced per row. An unpaid call returns an x402 payment quote instead of data. To complete paid calls, Copilot needs an x402-capable client or wallet; without one you can still list the tools and see quotes. Use `maxResults` to limit the rows, and the cost, of a call.

## Links

- OpenAPI: `https://x402.opendata.best/via/copilot/openapi.json`
- llms.txt: `https://x402.opendata.best/via/copilot/llms.txt`
- Source catalog: see the [repository README](../../README.md)

Maintained by OpenData Best. License: MIT.
