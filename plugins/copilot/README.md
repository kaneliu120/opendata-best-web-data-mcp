# OpenData Shop Web Data (Copilot plugin)

This plugin adds one remote MCP server to GitHub Copilot. It has no skills, hooks or local code.

- **MCP server:** `https://x402.opendata.best/via/copilot/mcp` (streamable HTTP)
- **What it returns:** real-time structured data from 240+ public websites (ecommerce, travel, jobs, real estate, local business, food delivery, events), one JSON entity per row, through 298 tools.
- **Accounts / API keys:** none. `initialize` and `tools/list` are free.

## Paying for tool calls

Each tool call is paid in USDC over [x402](https://docs.x402.org), priced per row. An unpaid call returns an x402 payment quote instead of data. Copilot cannot sign x402 payments itself, so in Copilot you can list the tools and see quotes; to get rows, use a client that holds a wallet (see [How to pay](../../README.md#how-to-pay)). Each tool has a price per row; with the `upto` scheme you pay only for delivered rows. Set `maxResults` to the rows you need: it caps the quote.

## Links

- OpenAPI: `https://x402.opendata.best/via/copilot/openapi.json`
- llms.txt: `https://x402.opendata.best/via/copilot/llms.txt`
- Source catalog: see the [repository README](../../README.md)

Maintained by OpenData Shop. License: MIT.
