# OpenData Best — Web Data MCP (x402)

Live public web data as structured rows for AI agents, over a remote MCP server.
Each call is paid in USDC via x402, priced per row; empty results and errors are not charged.

- **MCP server URL:** `https://x402.opendata.best/via/mcpso/mcp`
- **Transport:** Streamable HTTP, stateless (MCP `2025-06-18` and `2026-07-28`)
- **Accounts / API keys:** none. Discovery (`initialize`, `tools/list`) is free; paid tools return an x402 `402` quote that your agent's wallet signs.
- **OpenAPI:** `https://x402.opendata.best/via/mcpso/openapi.json`
- **llms.txt:** `https://x402.opendata.best/via/mcpso/llms.txt`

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

Paid calls need an x402-capable client or wallet (USDC on Base, Polygon, Arbitrum, Monad, World Chain or Solana).

## Pricing

Each call is paid in USDC via x402, priced per row; empty results and errors are not charged. Every `402` quote shows the price. Set `maxResults` to cap the rows (and the cost) of a call.
Empty results (`404 no_results`), invalid input (`422`), upstream errors and timeouts (`503`, see `error.code`) are not charged.

## Catalog

170 sources and 298 paid endpoints (generated from `https://x402.opendata.best/via/mcpso/openapi.json`; the live tool list is authoritative).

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
