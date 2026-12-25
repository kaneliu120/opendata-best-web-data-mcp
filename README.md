# OpenData Shop — Web Data MCP (x402)

Live public web data as structured rows for AI agents, over a remote MCP server.
Every source is priced per row in USDC and paid with x402. Empty results and errors are not charged.

- **MCP server URL (all sources):** `https://x402.opendata.best/via/mcpso/mcp`
- **One source per server:** `https://x402.opendata.best/s/<slug>/mcp` (for example `https://x402.opendata.best/s/github-com/mcp`). Use this when your client struggles with a long tool list.
- **Transport:** Streamable HTTP, stateless (MCP `2025-06-18` and `2026-07-28`)
- **Accounts / API keys:** none. Discovery (`initialize`, `tools/list`) is free; a paid tool call first returns an x402 quote that your wallet signs (see [How to pay](#how-to-pay)).
- **OpenAPI:** `https://x402.opendata.best/via/mcpso/openapi.json`
- **llms.txt:** `https://x402.opendata.best/via/mcpso/llms.txt`
- **Prefer an account instead of a wallet?** Use the OpenData Shop AI gateway at `https://ai.opendata.best/mcp`.
- **AI gateway, same x402 payment:** `https://ai.opendata.best/x402/mcp` takes x402 at the same per-row prices and adds nine sources this server does not carry (Allegro, Eventim, IndiaMART, Kompass, PedidosYa, Rappi, Realtor.ca, Target, Temu). It lists five entry tools (`list_categories`, `search_sources`, `describe_source`, `get_price_quote`, `run_extraction`); every endpoint as its own tool is at `https://ai.opendata.best/x402/mcp/full`.

## Connect

Claude Code:

```bash
claude mcp add --transport http opendata-web-data https://x402.opendata.best/via/mcpso/mcp
```

Any MCP client (`mcp.json`):

```json
{
  "mcpServers": {
    "opendata-web-data": {
      "type": "http",
      "url": "https://x402.opendata.best/via/mcpso/mcp"
    }
  }
}
```

Claude Code, Cursor and most chat apps can list the tools and read the price quote, but they cannot sign an x402 payment, so a paid call stops at the quote. To get rows you need a client that holds a wallet, such as the scripts in [How to pay](#how-to-pay), or an x402-capable agent wallet. Payments are in USDC on Base, Polygon, Arbitrum, Monad, World Chain, Solana or Incentiv; the HTTP API also accepts MPP.

## How to pay

A paid tool call works like this:

1. Call the tool without payment. The server answers with an error result whose content is the x402 quote (`x402Version`, `resource`, `accepts[]`). Each entry in `accepts` is one way to pay: `scheme` (`upto` or `exact`), `network`, `asset` (USDC) and `amount` in USDC base units (6 decimals, so `2000` = $0.002).
2. Sign one of the `accepts` entries with your wallet and call the same tool again with the same arguments, putting the signed payment in the request's `_meta["x402/payment"]`.
3. The result carries the rows and the settlement receipt in `_meta["x402/payment-response"]`.

Use the `upto` scheme when you can. With `upto` you sign the quoted maximum and are charged only for the rows actually delivered. With `exact` you pay the full quote, also when the source simply has fewer rows than you asked for. An `exact` run that stops early (time limit or failure) with fewer rows than quoted costs nothing, and you keep its rows. `upto` uses Permit2, so the paying wallet needs a one-time USDC approval for the Permit2 contract; if it has none, pay with `exact`.

Set `maxResults` to the number of rows you actually want: it sets both the quote and the most you can be charged.

The two scripts below do the whole flow with the official x402 SDKs. They read the private key from the `EVM_PRIVATE_KEY` environment variable; never put a key in code or in an MCP client config. Run them with `QUOTE_ONLY=1` first to see the quote without signing anything.

### Python

```bash
pip install "x402[mcp,evm]" eth-account
QUOTE_ONLY=1 python pay_mcp.py
EVM_PRIVATE_KEY=0x... python pay_mcp.py
```

```python"""Pay for one OpenData Shop MCP tool call with x402 (Python).

pip install "x402[mcp,evm]" eth-account
EVM_PRIVATE_KEY=0x... python pay_mcp.py
Set QUOTE_ONLY=1 to print the 402 quote without signing anything.
"""
import asyncio
import os

from eth_account import Account
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client
from x402 import x402Client
from x402.mcp import x402MCPSession
from x402.mechanisms.evm import EthAccountSigner
from x402.mechanisms.evm.exact import ExactEvmClientScheme
from x402.mechanisms.evm.upto import UptoEvmClientScheme

# One source per server keeps the tool list short: /s/<slug>/mcp
URL = "https://x402.opendata.best/s/github-com/mcp"
TOOL = "github_com__search"
ARGS = {"query": "x402 mcp", "searchType": "repositories", "maxResults": 1}


async def main() -> None:
    quote_only = os.environ.get("QUOTE_ONLY") == "1"
    key = os.environ.get("EVM_PRIVATE_KEY") or Account.create().key.hex()
    signer = EthAccountSigner(Account.from_key(key))

    payments = x402Client().set_spend_controls({"max_amount_per_payment": "$0.05"})
    # upto first: you sign the quoted maximum, then pay only for delivered rows.
    payments.register("eip155:*", UptoEvmClientScheme(signer))
    payments.register("eip155:*", ExactEvmClientScheme(signer))

    async with streamablehttp_client(URL) as (read, write, _):
        async with ClientSession(read, write) as session:
            mcp = x402MCPSession(session, payments, auto_payment=not quote_only)
            await mcp.initialize()
            result = await mcp.call_tool(TOOL, ARGS)
            # Quote only: the error text is the 402 quote (accepts[] with scheme, network, amount).
            for item in result.content:
                print(getattr(item, "text", item)[:3000])
            if result.payment_response:
                print("receipt:", result.payment_response.model_dump(by_alias=True, exclude_none=True))


asyncio.run(main())
```

### TypeScript

```bash
npm install @x402/mcp @x402/evm @modelcontextprotocol/sdk viem tsx
QUOTE_ONLY=1 npx tsx pay-mcp.ts
EVM_PRIVATE_KEY=0x... npx tsx pay-mcp.ts
```

```typescript// Pay for one OpenData Shop MCP tool call with x402 (TypeScript).
// npm install @x402/mcp @x402/evm @modelcontextprotocol/sdk viem
// EVM_PRIVATE_KEY=0x... npx tsx pay-mcp.ts      (QUOTE_ONLY=1 prints the quote without paying)
import { StreamableHTTPClientTransport } from "@modelcontextprotocol/sdk/client/streamableHttp.js";
import { createx402MCPClient } from "@x402/mcp";
import { ExactEvmScheme } from "@x402/evm/exact/client";
import { UptoEvmScheme } from "@x402/evm/upto/client";
import { generatePrivateKey, privateKeyToAccount } from "viem/accounts";

// One source per server keeps the tool list short: /s/<slug>/mcp
const url = new URL("https://x402.opendata.best/s/github-com/mcp");
const quoteOnly = process.env.QUOTE_ONLY === "1";
const account = privateKeyToAccount(
  (process.env.EVM_PRIVATE_KEY as `0x${string}` | undefined) ?? generatePrivateKey(),
);

const client = createx402MCPClient({
  name: "opendata-example",
  version: "1.0.0",
  // upto first: you sign the quoted maximum, then pay only for delivered rows.
  schemes: [
    { network: "eip155:*", client: new UptoEvmScheme(account) },
    { network: "eip155:*", client: new ExactEvmScheme(account) },
  ],
  autoPayment: true,
  onPaymentRequested: async ({ paymentRequired }) => {
    for (const a of paymentRequired.accepts) console.log(a.scheme, a.network, a.amount, "(USDC base units)");
    return !quoteOnly; // false = do not sign
  },
});

await client.connect(new StreamableHTTPClientTransport(url));
try {
  const result = await client.callTool("github_com__search", {
    query: "x402 mcp",
    searchType: "repositories",
    maxResults: 1,
  });
  console.log(JSON.stringify(result.content).slice(0, 2000));
  if (result.paymentResponse) console.log("receipt:", result.paymentResponse);
} catch (err) {
  if (!quoteOnly) throw err; // quote only: the denied payment ends the call here
} finally {
  await client.close();
}
```

To call another source, change the URL to `https://x402.opendata.best/s/<slug>/mcp` and pick a tool name from `tools/list`. Tool names are `<slug with _ for ->__<endpoint>`, for example `github_com__search`.

## Pricing

Each tool has a price per row in USDC, shown in its description and in every quote. A quote covers inputs × `maxResults` rows (lookup tools that take IDs or URLs count one row per input), up to the tool's per-call cap, so the quote is that row count × the row price. With `upto` you pay only for delivered rows; with `exact` you pay the whole quote, or nothing if the run stops early with fewer rows than quoted.
Empty results (`404 no_results`), invalid input (`422`), upstream errors and timeouts (`503`, see `error.code`) are not charged. If a paid reply never arrives, repeat the same call with the same payment within 1 hour; a result already paid for comes back without a second charge.

## Directory listings

The same server is listed in several MCP directories. Each listing has its own URL so we can see which directory a user came from; all of them serve the same tools and prices.

| Directory | MCP server URL |
|---|---|
| mcp.so | `https://x402.opendata.best/via/mcpso/mcp` |
| Official MCP Registry (also used for Glama) | `https://x402.opendata.best/via/registry/mcp` |
| GitHub Copilot / VS Code plugin | `https://x402.opendata.best/via/copilot/mcp` |
| TensorBlock awesome-mcp-servers | `https://x402.opendata.best/via/tensorblock/mcp` |
| MCP HQ | `https://x402.opendata.best/via/mcphq/mcp` |
| Kiro | `https://x402.opendata.best/via/kiro/mcp` |
| mcpservers.org | `https://x402.opendata.best/via/mcpservers/mcp` |

MPP directories list the HTTP API instead of MCP: `https://x402.opendata.best/via/mpp-402index/openapi.json` (402index) and `https://x402.opendata.best/via/mpp-dev/openapi.json` (mpp.dev). The MPP view charges the full quote once the run is complete with at least one row, also when the source has fewer rows, so set `maxResults` to the rows you need. A run that stops early (time limit or failure) with fewer rows than quoted costs nothing, and you keep its rows.
## Catalog

Generated from `https://x402.opendata.best/via/mcpso/openapi.json`. Sources are added over time, so the live tool list and that OpenAPI file are authoritative for current counts.

### Advertising

| Source | Slug | Endpoints |
|---|---|---:|
| Google Ads Transparency Creatives (237 Regions) | `google-ads-transparency-vn` | 1 |

### Artificial Intelligence/Machine Learning

| Source | Slug | Endpoints |
|---|---|---:|
| Hugging Face Models Datasets and Spaces Data | `huggingface-co` | 1 |

### Business

| Source | Slug | Endpoints |
|---|---|---:|
| AlloVoisins France Local Services Data | `allovoisins-com` | 1 |
| Angi US Contractors and Cost Guides | `angi-com` | 1 |
| Care.com Caregivers Day Care and Jobs | `care-com` | 1 |
| Clutch B2B Agencies and Reviews | `clutch-co` | 3 |
| Company Registry Search and Lookup | `company-registry` | 2 |
| Crunchbase Company and Funding Data | `crunchbase-com` | 3 |
| Europages B2B Companies and Products | `europages-com` | 3 |
| Fiverr Gigs Reviews and Sellers | `fiverr-com` | 2 |
| HomeStars Canada Contractors Directory | `homestars-com` | 1 |
| iPROS Japan Industrial Manufacturers and Products | `ipros-com` | 2 |
| Jiffy On Demand Home Services Data | `jiffyondemand-com` | 1 |
| Realtor.com Real Estate Agents Directory | `realtor-com-agents` | 1 |
| Sanctions Screening - OFAC, EU and Canada | `sanctions-screening` | 2 |
| TaskRabbit Taskers and Services Data | `taskrabbit-com` | 1 |
| EU Public Tenders Search (TED) | `ted-tenders` | 1 |
| Thomasnet US Industrial Suppliers | `thomasnet-com` | 2 |
| Trustpilot Reviews and Company Profiles | `trustpilot-com` | 3 |
| Xometry Manufacturing Capabilities and Materials | `xometry-com` | 3 |
| Yelp Local Businesses and Reviews Data | `yelp-com` | 1 |

### Communication

| Source | Slug | Endpoints |
|---|---|---:|
| Phone Number Intelligence | `phone-number-intelligence` | 1 |

### Data

| Source | Slug | Endpoints |
|---|---|---:|
| Apartments.com US Rentals Units and Fees | `apartments-com` | 1 |
| Apple App Store Apps and Reviews | `apps-apple-com` | 3 |
| Bayut MENA Property Sale and Rent | `bayut-com` | 1 |
| Booli Sweden Listings Sold Prices and Agents | `booli-se` | 1 |
| Crexi Commercial Real Estate Listings | `crexi-com` | 3 |
| Daft.ie Ireland Property Sale and Rent | `daft-ie` | 1 |
| Dot Property Southeast Asia Real Estate | `dotproperty-com` | 1 |
| Realestate.com.au Australia Property Data | `ealestate-com-au` | 1 |
| FINN.no Norway Real Estate Listings | `finn-no` | 1 |
| Funda Netherlands Property Listings | `funda-nl` | 1 |
| Hepsiemlak Turkey Properties and Projects | `hepsiemlak-com` | 1 |
| Idealista Spain Italy and Portugal Homes | `idealista-com` | 1 |
| Immobiliare.it Italy Property Listings | `immobiliare-it` | 1 |
| ImmoScout24 Germany Austria and Spain | `immobilienscout24-com` | 1 |
| Lottery Results API | `lottery-results` | 1 |
| LOTTO.de Results API | `lotto-de-com` | 1 |
| Mega Millions Results API | `megamillions-com` | 1 |
| Metrocuadrado Colombia Real Estate Data | `metrocuadrado-com` | 1 |
| UK National Lottery Results API | `national-lottery-co-uk` | 1 |
| Naver Land Korea Property Listings | `naver-com` | 1 |
| 99.co Singapore and Indonesia Property | `ninetynine-co-sg` | 1 |
| OpenSooq MENA Real Estate Listings | `opensooq-com` | 1 |
| Otodom Poland Property Listings Data | `otodom-pl` | 1 |
| Google Play Apps and Reviews | `play-google-com` | 3 |
| Powerball Results API | `powerball-com` | 1 |
| Properati Colombia Property Listings Data | `properati-com-co` | 1 |
| Property Finder MENA Listings and Insights | `propertyfinder-ae` | 1 |
| PropertyGuru Singapore and Malaysia Homes | `propertyguru-com` | 1 |
| Realtor.com US Homes Sale and Rent | `realtor-com` | 1 |
| Rightmove UK Property Sale and Rent | `rightmove-com` | 1 |
| SeLoger France Property Listings Data | `seloger-com` | 1 |
| Website Traffic, Rankings and App Charts | `similarweb-com` | 3 |
| SUUMO Japan Property Listings Data | `suumo-com` | 1 |
| The Lott Australia Results API | `the-lott-com` | 1 |
| US Building Permits and Licenses Data | `us-permits-licenses` | 1 |
| Zillow Trulia and HotPads Real Estate | `zillow-com` | 1 |
| Zoopla UK Listings Sold Prices and Agents | `zoopla-co-uk` | 1 |
| Zumper US Rentals and Property Listings | `zumper-com` | 1 |

### Email

| Source | Slug | Endpoints |
|---|---|---:|
| Email Risk Validator | `email-risk-validator` | 1 |

### Entertainment

| Source | Slug | Endpoints |
|---|---|---:|
| Douban Movies Books and Community Data | `douban-com` | 1 |

### Events

| Source | Slug | Endpoints |
|---|---|---:|
| AXS Live Events Venues and Tickets Data | `axs-com` | 1 |
| Eventbrite Events Organizers and Tickets Data | `eventbrite-com` | 1 |
| Gametime Events and Ticket Listings | `gametime-co` | 3 |
| SeatGeek Events and Tickets | `seatgeek-com` | 3 |
| StubHub Events Performers and Tickets Data | `stubhub-com` | 1 |
| Ticketmaster Events Venues and Pricing Data | `ticketmaster-com` | 1 |
| TicketNetwork Events and Ticket Listings | `ticketnetwork-com` | 3 |
| TickPick Events and Prices | `tickpick-com` | 3 |
| Vivid Seats Events and Ticket Listings | `vividseats-com` | 3 |

### Finance

| Source | Slug | Endpoints |
|---|---|---:|
| Bloomberg News and Market Data | `bloomberg-com` | 3 |
| Yahoo Finance Quotes and Market Data | `finance-yahoo-com` | 3 |
| Polymarket Odds, Events and Markets | `polymarket-com` | 3 |
| SEC EDGAR Filings and Financials Data | `sec-edgar` | 3 |

### Food

| Source | Slug | Endpoints |
|---|---|---:|
| Deliveroo Restaurants and Menu Prices | `deliveroo-com` | 2 |
| DoorDash Restaurants Menus and Stores | `doordash-com` | 3 |
| Foodora Restaurants Menus and Offers | `foodora-com` | 2 |
| Foodpanda Asia Restaurants and Menus | `foodpanda-com` | 3 |
| GrabFood Menus and GrabMart Catalog | `grab-com` | 3 |
| iFood Brazil Restaurants and Menus | `ifood-com-br` | 3 |
| Instacart Grocery Products and Retailers | `instacart-com` | 2 |
| Talabat Middle East Restaurants and Menus | `talabat-com` | 2 |
| Uber Eats Restaurants Menus and Search | `ubereats-com` | 2 |
| Wolt Restaurants Stores and Menus | `wolt-com` | 2 |

### Jobs

| Source | Slug | Endpoints |
|---|---|---:|
| Bayt Middle East Jobs and Companies | `bayt-com` | 3 |
| Freelancer Jobs Profiles and Contests | `freelancer-com` | 3 |
| Glassdoor Jobs Reviews and Salaries | `glassdoor-com` | 2 |
| Indeed Global Job Search | `indeed-com` | 2 |
| SEEK Jobs Reviews and Salaries | `seek-com` | 2 |
| Upwork Jobs Freelancers and Services | `upwork-com` | 3 |

### Mapping

| Source | Slug | Endpoints |
|---|---|---:|
| Google Maps Places and Reviews Data | `google-maps-scraper` | 3 |

### Movies

| Source | Slug | Endpoints |
|---|---|---:|
| IMDb Movies Series and People Data | `imdb-com` | 1 |

### Music

| Source | Slug | Endpoints |
|---|---|---:|
| Spotify Tracks, Artists and Podcasts | `spotify-com` | 2 |

### News, Media

| Source | Slug | Endpoints |
|---|---|---:|
| Hacker News Stories Jobs and Comments | `hackernews-com` | 3 |
| New York Times Articles | `nytimes-com` | 3 |
| Substack Posts and Newsletters | `substack-com` | 3 |

### Social

| Source | Slug | Endpoints |
|---|---|---:|
| Nextdoor Neighborhoods and Businesses Data | `nextdoor-com` | 1 |
| RedNote (Xiaohongshu) Notes and Creators | `rednote-com` | 3 |
| Telegram Public Channels and Posts Data | `telegram-com` | 1 |
| Public Chat Groups and Channels Data | `whatsapp-com` | 3 |

### Sports

| Source | Slug | Endpoints |
|---|---|---:|
| 4Racing South Africa Horse Racing Data API | `4racing-com` | 1 |
| BC.Game Odds and Player Props Data API | `bc-game-com` | 2 |
| bet365 Player Props and Horse Racing Data API | `bet365-com` | 2 |
| Betano Germany Sports Odds Data API | `betano-de` | 2 |
| Betfred Horse Racing and Lottery Data API | `betfred-com` | 2 |
| BetMGM Odds Data API | `betmgm-com` | 1 |
| BetOnline Odds Data API | `betonline-ag` | 1 |
| Bovada Odds Data API | `bovada-lv` | 1 |
| bwin Odds and Horse Racing Data API | `bwin-com` | 2 |
| Caesars Sportsbook Odds Data API | `caesars-com` | 2 |
| DraftKings Odds and Player Props Data API | `draftkings-com` | 2 |
| Emirates Racing Authority Horse Racing Data API | `emirates-racing-com` | 1 |
| Equibase Horse Racing Data API | `equibase-com` | 1 |
| FanDuel Odds and Player Props Data API | `fanduel-com` | 2 |
| France Galop Horse Racing Data API | `france-galop-com` | 1 |
| Global Horse Racing Data API | `horse-racing` | 1 |
| Japan Racing Association Horse Racing Data API | `jra-com` | 1 |
| Ladbrokes Odds Data API | `ladbrokes-com` | 1 |
| LeTrot Horse Racing Data API | `letrot-com` | 1 |
| LoveRacing NZ Horse Racing Data API | `loveracing-nz-com` | 1 |
| Japan NAR Horse Racing Data API | `nar-com` | 1 |
| NHRA South Africa Horse Racing Data API | `nhra-co-za` | 1 |
| Orbit Exchange Betting Exchange Prices API | `orbitxch-com` | 2 |
| Paddy Power Odds and Horse Racing Data API | `paddypower-com` | 2 |
| Pinnacle Odds Data API | `pinnacle-com` | 1 |
| Player Props and DFS Projections API | `player-props` | 1 |
| PrizePicks Player Props Data API | `prizepicks-com` | 1 |
| PS3838 Odds Data API | `ps3838-com` | 1 |
| Sports Odds Data API | `sports-odds` | 1 |
| Sportsbet Odds and Horse Racing Data API | `sportsbet-com-au` | 2 |
| Stake Odds Data API | `stake-com` | 1 |
| Underdog Fantasy Player Props Data API | `underdogfantasy-com` | 1 |
| Unibet Australia Odds and Horse Racing Data API | `unibet-com-au` | 2 |
| William Hill Odds and Horse Racing Data API | `williamhill-com` | 2 |

### Tools

| Source | Slug | Endpoints |
|---|---|---:|
| GitHub Repositories Issues and Profiles Data | `github-com` | 1 |
| Web Page to Markdown API | `stealth-web` | 2 |

### Travel

| Source | Slug | Endpoints |
|---|---|---:|
| Agoda Hotels Prices Rooms and Reviews Data | `agoda-com` | 1 |
| Airbnb Stays Listings Prices and Reviews Data | `airbnb-com` | 1 |
| Booking.com Hotels Prices and Availability Data | `booking-com` | 1 |
| Despegar Latin America Hotels and Flights Data | `despegar-com` | 1 |
| Expedia Hotels Flights Cars and Activities Data | `expedia-com` | 1 |
| Skyscanner Flights Hotels and Travel Deals Data | `skyscanner-net` | 1 |
| Traveloka Hotels Flights and Reviews Data | `traveloka-com` | 1 |
| Travelstart Flights Hotels and Buses Data | `travelstart-com` | 1 |
| Trip.com Hotels Trains and Attractions Data | `trip-com` | 1 |
| Tripadvisor Hotels Restaurants and Attractions Data | `tripadvisor-com` | 1 |

### Video, Images

| Source | Slug | Endpoints |
|---|---|---:|
| YouTube Videos, Channels, Comments and Transcripts | `youtube-research-scraper` | 3 |
| YouTube Shorts Search and Views | `youtube-shorts-scraper` | 1 |

### eCommerce

| Source | Slug | Endpoints |
|---|---|---:|
| 1688 Global Wholesale and Suppliers | `alibaba-1688-com` | 3 |
| Amazon Products Search and Best Sellers | `amazon-com` | 2 |
| ASOS Fashion Products Prices and Stock | `asos-com` | 2 |
| Cdiscount France Products and Offers | `cdiscount-com` | 3 |
| Costco Products Prices and Warehouses | `costco-com` | 3 |
| Coupang Korea Products and Sellers | `coupang-com` | 3 |
| DHgate Wholesale Products and Sellers | `dhgate-com` | 3 |
| eBay Global Listings Prices and Sellers | `ebay-com` | 2 |
| Etsy Listings Shops and Reviews | `etsy-com` | 3 |
| Faire Wholesale Brands and Products | `faire-com` | 3 |
| Global Sources B2B Products and Suppliers | `globalsources-com` | 3 |
| Lazada Southeast Asia Products and Shops | `lazada-com` | 2 |
| Mercado Libre Latin America Stores and Catalog | `mercadolibre-com` | 2 |
| Mercari Japan Listings and Sellers | `mercari-com` | 3 |
| MonotaRO Japan Industrial MRO Catalog | `monotaro-com` | 3 |
| OLX Brazil Classifieds Vehicles and Real Estate | `olx-com-br` | 3 |
| Rakuten Japan Products Shops and Rankings | `rakuten-com` | 3 |
| SHEIN Fashion Products Prices and Categories | `shein-com` | 2 |
| Shopee Regional Products Suggestions and Shops | `shopee-com` | 2 |
| Walmart Products and Reviews | `walmart-com` | 3 |
| Watsons Asia Pacific Products and Reviews | `watsons-com` | 3 |

## License

MIT

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=opendata-best-web-data&config=%7B%22url%22%3A%22https%3A%2F%2Fx402.opendata.best%2Fvia%2Fkiro%2Fmcp%22%2C%22disabled%22%3Afalse%2C%22autoApprove%22%3A%5B%5D%7D)

## Privacy and support

- Privacy policy: https://opendata.best/privacy
- Support: kane@opendata.best
