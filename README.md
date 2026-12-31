# Vehicle & Equipment Market: Used Cars, Auctions & Equipment Prices

Research used-car, auction and heavy-equipment prices from your AI agent. Ask for a make, model and place and get current listings from the right sites side by side, with price, mileage, year, trim, dealer, location, a link to the listing and the time each price was fetched. Check whether a price is in line with comparable listings (median, middle half and sample size), look up what a model sold for on Cars & Bids, follow live Bring a Trailer auctions and Copart salvage lots, compare EV range and charging, price excavators, loaders and CNC machines from dealers and auctions, find a parts car at a Pick-n-Pull yard, and save a search to see new listings and price changes next time. The plugin covers **car listings** on CARFAX, CarMax and Cars For Sale (US), AutoScout24 (Europe), Trade Me (New Zealand) and YallaMotor (Gulf and Egypt), **auctions** on Cars & Bids, Bring a Trailer and Copart, **EV Database**, **Row52**, and **equipment** on Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet and AuctionTime, with **Caterpillar** specifications.

It works in Claude (chat, Cowork and Claude Code) and installs as a native plugin in OpenAI Codex, Gemini CLI, GitHub Copilot, Grok, Cursor, Hermes Agent and OpenCode, with the skills usable in many more agents (see [Other AI agents](#other-ai-agents-codex-gemini-cli-copilot-and-more)). There are no developer accounts to set up. Searches run as pay-per-result Apify Actors on your own Apify account, and you only pay for results that come back plus a start fee per run.

The Actors are published on Apify Store by the plugin's author (FuelMyAgent; the Store lists the publisher as Muhammad Afzal, user `muhammadafzal`), who is paid when they run. Before the first paid run in a conversation, the agent names the Actor, shows the estimated cost and waits for your yes. You can also search every site by hand on its own pages, without Apify.

## Find and compare only: no bidding or buying

This plugin **finds and compares**. It never bids, buys, makes an offer, reserves a vehicle, puts down a deposit, registers for an auction, requests financing or a trade-in offer, signs in to any site, or contacts a seller, dealer, yard or auction house. It never enters or asks for names, addresses, phone numbers, email addresses, driver's license or ID numbers, or card or bank details. When you want to buy or bid, the agent gives you the listing link and you act on the site yourself.

Every price it shows carries **when it was fetched** and a plain statement that it is a **listing snapshot, not an offer, an appraisal or a valuation**: asking prices, bids and results as the site displayed them at that time. Cars sell and prices change, so confirm with the seller, and have the vehicle or machine inspected and its history and title checked before you buy. Kinds of price are never mixed: dealer asking prices, private asking prices, live bids, finished auction results, site estimates and new-car list prices are labelled and summarized separately.

## What you can ask

- "Used Toyota RAV4 Hybrid near 10001 under 30,000 dollars, 2020 or newer."
- "Find a 2019 Volkswagen Golf under 20,000 euros with less than 80,000 km in Germany."
- "Land Cruiser prices in Dubai." / "Cheapest Corolla on Trade Me in Auckland."
- "Is 24,000 dollars a fair price for a 2019 RAV4 XLE with 45,000 miles?"
- "What do 2020 Golf GTIs list for in Germany?"
- "What have E46 BMW M3s sold for on Cars & Bids?" / "Live Porsche 911 auctions on Bring a Trailer."
- "What did this Bring a Trailer car sell for?" (paste the link)
- "Salvage Camrys on Copart."
- "Compare the Tesla Model 3, Hyundai Ioniq 6 and Volkswagen ID.7: range, charging and UK price."
- "Used mini excavators for sale from US dealers." / "Price of a 2018 Cat 320 with 5,000 hours."
- "Skid steer auctions on IronPlanet." / "Used Haas VF-2 prices." / "Cat D6 specs" (paste the cat.com page).
- "Any 2006 to 2011 Civics at Pick-n-Pull near 95814?"
- "Watch for new RAV4 Hybrid listings under 30k and tell me what changed next week."
- "Build a market report on the Ford Ranger in the US and New Zealand."
- "What would a fair-price check cost?"

The agent picks the sites that cover the place, runs them, waits for the results and shows one comparison, with the Apify cost worked out from the published prices. It says which sites were searched and which places are not covered, so the cheapest car it shows is the cheapest in the rows returned, not a claim about the whole market.

## Sources covered

Every source below is an Apify Actor published by FuelMyAgent under the `muhammadafzal` account. Prices are in [Pricing](#pricing).

**Car listings** (`used-car-search`, `fair-price-check`)

| Place | Site | Actor | What it adds |
|---|---|---|---|
| United States | CARFAX | `carfax-used-cars-scraper` | listings near a ZIP code with VIN, trim, dealer, distance, CARFAX value badge and the history signals shown on the listing |
| United States | CarMax | `carmax-scraper` | CarMax store inventory with VIN, mileage and store |
| United States | Cars For Sale | `cars-for-sale-scraper` | dealer listings from a CarsForSale.com link you paste |
| European AutoScout24 sites (Germany, Austria, Belgium, Spain, France, Italy, Luxembourg, the Netherlands) | AutoScout24 | `autoscout24-scraper` | listings with currency, mileage in km, first registration, power, dealer or private seller |
| New Zealand | Trade Me Motors | `trade-me-motors-scraper` | filters for year, price, odometer, fuel, seller type and listing format; buy-now, start price and bids |
| UAE, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain, Egypt | YallaMotor | `yallamotor-gcc-car-scraper` | used and new cars in local currency, with GCC or imported specs |

**Auctions** (`car-auctions`, `fair-price-check`)

| Need | Site | Actor | What it adds |
|---|---|---|---|
| Finished and live enthusiast-car auctions | Cars & Bids | `cars-and-bids-scraper` | final or current bid, mileage, VIN, reserve, bids and views |
| Live enthusiast-car auctions, and any listing you paste | Bring a Trailer | `bring-a-trailer-auctions-scraper` | current bid, end time, sold or bid-to status for pasted listings |
| Salvage and used lots | Copart | `copart-public-search-scraper` | current bid, Copart's estimated retail value, primary damage, yard, sale date |

**EVs and salvage yards** (`ev-specs`, `salvage-yard-search`)

| Need | Source | Actor |
|---|---|---|
| EV range, efficiency, battery, fast charging, towing, cargo and list prices (Germany, the Netherlands, UK) | EV Database | `ev-database-scraper` |
| Cars at Pick-n-Pull self-service yards (US and Canada), with yard row and date set out | Row52 | `row52-scraper` |

**Heavy equipment and machinery** (`equipment-prices`, `fair-price-check`)

| Need | Site | Actor |
|---|---|---|
| US dealer listings with hours, serial number and price history | Rock & Dirt | `rock-and-dirt-scraper` |
| US dealer listings, second source | Machinery Trader | `machinery-trader-scraper` |
| European listings with price currency, hours and weight | MachineryZone | `machineryzone-scraper` |
| Industrial and workshop machinery, by keyword | Machineseeker | `machineseeker-scraper` |
| Online equipment auctions (US, Canada, UK and Australia sites) | IronPlanet | `iron-planet-scraper` |
| Upcoming farm, construction and truck auctions with current bids | AuctionTime | `auctiontime-scraper` |
| Specifications of current Cat models | Caterpillar | `caterpillar-catalog-scraper` |

Not covered: car listings in the UK, Ireland, Canada, Australia, Japan, India, Latin America, Africa outside Egypt and Asia outside the Gulf, and Switzerland as its own market; private-party US marketplaces; dealer trade-in or instant-offer values; vehicle history reports and title checks; sold prices from Copart, IronPlanet and AuctionTime, and a search of Bring a Trailer's archive; equipment rental rates, specifications of makes other than Cat, and part prices. The agent says so instead of guessing. comparis.ch (Switzerland), LiveAuctioneers, an Australian vehicle data normalizer, the Washington State EV population data and two yacht-listing Actors were reviewed and left out.

## How to set it up

1. Install the plugin. In Claude Code (2.1.292 or newer), one command adds the FuelMyAgent marketplace and installs it:

   ```bash
   claude plugin install vehicle-equipment-market --marketplace FuelMyAgent/fuelmyagent
   ```

   On an older version, run `claude plugin marketplace add FuelMyAgent/fuelmyagent`, then `claude plugin install vehicle-equipment-market@fuelmyagent`. Claude Code downloads plugins with Git, so Git must be installed.

   If you installed the plugin earlier from this repository, remove that copy first so it does not load twice; the [changelog](CHANGELOG.md) has the command.

   In the Claude app (chat and Cowork), [open the plugin in Claude](https://claude.ai/customize/plugins/new?marketplace=FuelMyAgent%2Ffuelmyagent&plugin=vehicle-equipment-market). The **Add marketplace** window comes up with the address filled in: press **Sync**, then **Add** on the plugin. To do it by hand, open **Customize > Plugins**, choose **Add > Add marketplace > Add from a repository** and enter `FuelMyAgent/fuelmyagent`, then choose the plugin and press **Add**.
2. Connect Apify. In Claude Code the plugin brings its own **vehicle-market-data** server; connect it with `/mcp` as described below this list. In the Claude app (chat and Cowork), add the FuelMyAgent connector once: open **Customize > Connectors**, choose **Add custom connector**, name it `FuelMyAgent` and paste `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`. On a Team or Enterprise plan, an owner adds it once for the organization in **Organization settings > Connectors**, and each member then presses **Connect**. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. Both are Apify's official MCP server (`mcp.apify.com`): the plugin's server is limited to its 18 Actors. The FuelMyAgent connector has no such limit: it can start any Actor on Apify, and the plugin's skills tell your AI to use only FuelMyAgent's. A browser window opens for you to sign in or create a free Apify account. Free accounts include monthly usage credit, so you can try it without adding a card. Claude may note that the server is not a separately registered directory connector; that is expected, because it is Apify's hosted server rather than one FuelMyAgent runs. If the plugin's page in Claude shows an Apify connector under **Connectors**, its **Connect** button may lead to Apify's general connector, which cannot start these Actors: add the FuelMyAgent connector as described above.

   In the browser, click your account on the page **Sign in with Apify**, then **Allow access** on the next page. Both pages ask for full access to your Apify account. This access goes to your AI app, not to FuelMyAgent, and you can remove it at any time in Apify, under **Settings > API & Integrations**. With Claude Code, the second page has an orange notice that Apify has not verified the application. It is about Claude Code, not about this plugin.
3. Ask for car listings, a fair-price check, auction results, EV specs, equipment prices, a junkyard search or a market report.

In Claude Code, connect the server with `/mcp`: choose **vehicle-market-data**, then **Authenticate**. Before the sign-in, `/mcp` can show "couldn't load tools" beside it; that is normal. `/vehicle-equipment-market:find-cars Toyota RAV4 near 10001` runs a search directly.

## Other AI agents: Codex, Gemini CLI, Copilot and more

The skills and the **vehicle-market-data** server are the same in every app; only the manifest each app reads differs. Every app signs you in to Apify in the browser, and searches are billed to your own Apify account exactly as in Claude.

| App | Install | What loads |
|---|---|---|
| Claude (chat, Cowork, Claude Code) | [How to set it up](#how-to-set-it-up) | skills, commands, market-report-writer agent, vehicle-market-data server |
| OpenAI Codex (CLI and app) | [OpenAI Codex](#openai-codex) | skills, vehicle-market-data server |
| Gemini CLI (and Qwen Code) | [Gemini CLI](#gemini-cli) | skills, commands, market-report-writer subagent, vehicle-market-data server |
| GitHub Copilot CLI and VS Code | [GitHub Copilot](#github-copilot-cli-and-vs-code) | skills, commands, market-report-writer agent, vehicle-market-data server |
| Grok Build | [Grok Build](#grok-build) | skills, commands, market-report-writer agent, vehicle-market-data server |
| Cursor and Grok Bot | [Grok Bot and Cursor](#grok-bot-and-cursor) | skills, commands, market-report-writer agent, vehicle-market-data server |
| Hermes Agent | [Hermes Agent](#hermes-agent) | skills, vehicle-market-data server |
| OpenCode | [OpenCode](#opencode) | skills, commands, market-report-writer subagent, vehicle-market-data server |
| Antigravity, Kiro, Devin, Factory Droid, Augment, Junie, Mistral Vibe | [More agents](#more-agents) | skills and vehicle-market-data server, plus commands and agent where the app supports them |
| Any other agent with skills support | [More agents](#more-agents) | skills, plus the server URL added by hand |

Version 1.0.3 passes the plugin validators of Claude Code 2.1.357 and Hermes Agent 1.0.3. On 2026-12-23 the install commands for Claude Code, Codex, GitHub Copilot CLI, Grok Build and Qwen Code were run with version 1.0.2, and the plugin installed in each. They have not changed since. The commands for the other apps follow each app's published plugin format and were not run.

### OpenAI Codex

Needs Codex CLI 0.142 or newer (`codex update`). The Codex app uses the same settings, so the plugin appears there too.

```bash
codex plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
codex plugin add vehicle-equipment-market@fuelmyagent
```

```bash
codex mcp login vehicle-market-data
```

The last command opens Apify's sign-in page in your browser. You can also call a skill by name, for example `$used-car-search`. Codex loads the skills and the vehicle-market-data server, but not the commands or the market-report-writer agent, so ask for a market report in plain words there.

### Gemini CLI

```bash
gemini extensions install https://github.com/FuelMyAgent/vehicle-equipment-market
```

When Gemini CLI first connects to the vehicle-market-data server it opens Apify's sign-in page in your browser; if it does not, run `/mcp auth vehicle-market-data` inside Gemini CLI. The extension adds the skills, the `/find-cars`, `/fair-price`, `/auction-results`, `/compare-evs`, `/find-equipment`, `/junkyard`, `/watch-listings` and `/market-report` commands and the market-report-writer subagent. Update it later with `gemini extensions update vehicle-equipment-market`.

Qwen Code installs the same extension: `qwen extensions install FuelMyAgent/vehicle-equipment-market:vehicle-equipment-market`.

### GitHub Copilot CLI and VS Code

```bash
copilot plugin marketplace add FuelMyAgent/fuelmyagent
```

```bash
copilot plugin install vehicle-equipment-market@fuelmyagent
```

In a Copilot CLI session, run `/mcp auth vehicle-market-data` to sign in to Apify. The plugin adds the skills, the eight commands, the market-report-writer agent and the vehicle-market-data server.

In VS Code, turn on the `chat.plugins.enabled` setting, run **Chat: Install Plugin from Source** from the Command Palette and enter `FuelMyAgent/vehicle-equipment-market`.

### Grok Build

```bash
grok plugin install FuelMyAgent/vehicle-equipment-market --trust
```

`--trust` confirms that you trust the plugin; without it, Grok installs nothing. Then open `/mcps`, select **vehicle-market-data** and press `i` to sign in to Apify.

### Grok Bot and Cursor

The plugin is not listed in their marketplaces yet. Once it is, add it from the marketplace and sign in to Apify when the vehicle-market-data server asks.

On grok.com you can use the Actors today without the skills: open Connectors, add a custom connector and paste the server URL below.

### Hermes Agent

Needs Hermes 0.21.6 or newer, which loads Agent Plugins packages (a root `plugin.json`).

```bash
hermes plugins install FuelMyAgent/vehicle-equipment-market --enable
```

The package declares the vehicle-market-data server, but Hermes signs in to a remote server only when your own configuration asks for it. Register the server under the same name with browser sign-in, so Hermes uses your Apify account for it. Run this in a terminal, not from a script, because Hermes starts the sign-in only when it can talk to you:

```bash
hermes mcp add vehicle-market-data --auth oauth --url "https://mcp.apify.com/?tools=muhammadafzal/carfax-used-cars-scraper,muhammadafzal/carmax-scraper,muhammadafzal/cars-for-sale-scraper,muhammadafzal/autoscout24-scraper,muhammadafzal/trade-me-motors-scraper,muhammadafzal/yallamotor-gcc-car-scraper,muhammadafzal/cars-and-bids-scraper,muhammadafzal/bring-a-trailer-auctions-scraper,muhammadafzal/copart-public-search-scraper,muhammadafzal/ev-database-scraper,muhammadafzal/row52-scraper,muhammadafzal/rock-and-dirt-scraper,muhammadafzal/machinery-trader-scraper,muhammadafzal/machineryzone-scraper,muhammadafzal/machineseeker-scraper,muhammadafzal/iron-planet-scraper,muhammadafzal/auctiontime-scraper,muhammadafzal/caterpillar-catalog-scraper"
```

Hermes opens Apify's consent page in your browser. After you allow access it lists the server's tools (the 18 Actors plus the run, dataset and record tools); press Enter to enable them all. `hermes mcp test vehicle-market-data` confirms the connection, and `hermes mcp login vehicle-market-data` signs in again later if the access is ever revoked.

Every search is a paid Actor run on your Apify account, so the package marks the server `untrusted`: Hermes asks before each call and refuses them in unattended runs. Your own server entry replaces the package's entry, including that setting; add `trust: untrusted` under `mcp_servers.vehicle-market-data` in `~/.hermes/config.yaml` to keep the prompts.

To install only one skill instead of the whole package: `hermes skills install FuelMyAgent/vehicle-equipment-market/skills/used-car-search`. The vehicle-market-data server still has to be added as above. The other skills read reference files kept in the `used-car-search` folder (for example `../used-car-search/references/price-table.md`), so install the whole package when you can.

### OpenCode

OpenCode has no plugin bundle, so the skills, the server and the extras are added separately:

```bash
npx skills add FuelMyAgent/vehicle-equipment-market -a opencode -g
```

```bash
opencode mcp add vehicle-market-data --url "https://mcp.apify.com/?tools=muhammadafzal/carfax-used-cars-scraper,muhammadafzal/carmax-scraper,muhammadafzal/cars-for-sale-scraper,muhammadafzal/autoscout24-scraper,muhammadafzal/trade-me-motors-scraper,muhammadafzal/yallamotor-gcc-car-scraper,muhammadafzal/cars-and-bids-scraper,muhammadafzal/bring-a-trailer-auctions-scraper,muhammadafzal/copart-public-search-scraper,muhammadafzal/ev-database-scraper,muhammadafzal/row52-scraper,muhammadafzal/rock-and-dirt-scraper,muhammadafzal/machinery-trader-scraper,muhammadafzal/machineryzone-scraper,muhammadafzal/machineseeker-scraper,muhammadafzal/iron-planet-scraper,muhammadafzal/auctiontime-scraper,muhammadafzal/caterpillar-catalog-scraper"
```

```bash
opencode mcp auth vehicle-market-data
```

For the commands and the market-report-writer subagent, copy the `opencode/commands` and `opencode/agents` folders of this repository into `~/.config/opencode/`.

### More agents

| App | How to install |
|---|---|
| Google Antigravity | `agy plugin install https://github.com/FuelMyAgent/vehicle-equipment-market` |
| Kiro | Powers panel, **Add Custom Power**, **Import power from GitHub**, then `https://github.com/FuelMyAgent/vehicle-equipment-market` |
| Devin (formerly Windsurf) | `devin plugins install FuelMyAgent/vehicle-equipment-market` |
| Factory Droid | `droid plugin marketplace add FuelMyAgent/fuelmyagent`, then `droid plugin install vehicle-equipment-market@fuelmyagent --scope user` |
| Augment (Auggie CLI) | `auggie plugin marketplace add FuelMyAgent/fuelmyagent`, then enable the plugin in `/plugins` |
| JetBrains Junie CLI | `/extensions marketplace add FuelMyAgent/vehicle-equipment-market`, then `/extensions install vehicle-equipment-market` |
| Mistral Vibe | clone this repository into `~/.vibe/plugins/vehicle-equipment-market`, run `/reload-plugins`, then `/mcp login vehicle-market-data` |
| Cline, Kilo Code, Amp, Goose and other agents that read Agent Skills | `npx skills add FuelMyAgent/vehicle-equipment-market` installs the skills; then add the server URL below as a remote MCP server with OAuth in that app |

### Server URL

Any MCP client can use the Actors directly by adding this URL as a remote (streamable HTTP) server with OAuth:

```
https://mcp.apify.com/?tools=muhammadafzal/carfax-used-cars-scraper,muhammadafzal/carmax-scraper,muhammadafzal/cars-for-sale-scraper,muhammadafzal/autoscout24-scraper,muhammadafzal/trade-me-motors-scraper,muhammadafzal/yallamotor-gcc-car-scraper,muhammadafzal/cars-and-bids-scraper,muhammadafzal/bring-a-trailer-auctions-scraper,muhammadafzal/copart-public-search-scraper,muhammadafzal/ev-database-scraper,muhammadafzal/row52-scraper,muhammadafzal/rock-and-dirt-scraper,muhammadafzal/machinery-trader-scraper,muhammadafzal/machineryzone-scraper,muhammadafzal/machineseeker-scraper,muhammadafzal/iron-planet-scraper,muhammadafzal/auctiontime-scraper,muhammadafzal/caterpillar-catalog-scraper
```

## Pricing

The plugin itself is free. Each result is billed by Apify on your account at the Actor's pay-per-event price, plus a start fee per run (none for IronPlanet). Prices below are the Apify Store prices on the FREE tier as of 2026-12-29; paid Apify plans pay the same or less (on the top tiers, about 20 percent less per result for most Actors, about 30 percent less for Bring a Trailer, Rock & Dirt and MachineryZone, and 40 percent less for Machineseeker and IronPlanet). The start fee is the total per run at the Actor's default memory. A search that finds nothing normally charges only the start fee.

| Source | Actor | Per result | Per run start | Example |
|---|---|---|---|---|
| CARFAX | `carfax-used-cars-scraper` | USD 0.010001 | USD 0.007251 | 20 listings: about USD 0.21 |
| CarMax | `carmax-scraper` | USD 0.010001 | USD 0.10 | 20 vehicles: about USD 0.30 |
| Cars For Sale | `cars-for-sale-scraper` | USD 0.025 | USD 0.005 | 10 vehicles: about USD 0.26 |
| AutoScout24 | `autoscout24-scraper` | USD 0.002001 | USD 0.01852 | 20 listings: about USD 0.06 |
| Trade Me Motors | `trade-me-motors-scraper` | USD 0.005001 | USD 0.006251 | 20 vehicles: about USD 0.11 |
| YallaMotor | `yallamotor-gcc-car-scraper` | USD 0.003 | USD 0.005 | 20 listings: about USD 0.07 |
| Cars & Bids | `cars-and-bids-scraper` | USD 0.030001 | USD 0.006251 | 20 auctions: about USD 0.61 |
| Bring a Trailer | `bring-a-trailer-auctions-scraper` | USD 0.014 | USD 0.006251 | 10 auctions: about USD 0.15 |
| Copart | `copart-public-search-scraper` | USD 0.016001 | USD 0.006251 | 20 lots: about USD 0.33 |
| EV Database | `ev-database-scraper` | USD 0.005001 | USD 0.006251 | 10 records: about USD 0.06 |
| Row52 | `row52-scraper` | USD 0.003 | USD 0.006251 | 25 vehicles: about USD 0.08 |
| Rock & Dirt | `rock-and-dirt-scraper` | USD 0.01 | USD 0.005 | 20 listings: about USD 0.21 |
| Machinery Trader | `machinery-trader-scraper` | USD 0.02 | USD 0.005 | 20 listings: about USD 0.41 |
| MachineryZone | `machineryzone-scraper` | USD 0.01 | USD 0.05 | 20 listings: about USD 0.25 |
| Machineseeker | `machineseeker-scraper` | USD 0.005 | USD 0.005 | 20 listings: about USD 0.11 |
| IronPlanet | `iron-planet-scraper` | USD 0.05 | none | 10 listings: about USD 0.50 |
| AuctionTime | `auctiontime-scraper` | USD 0.050001 | USD 0.086929 | 10 listings: about USD 0.59 |
| Caterpillar | `caterpillar-catalog-scraper` | USD 0.05 | USD 0.05 | 1 model: about USD 0.10 |

A US fair-price check (40 CARFAX listings and 20 CarMax) costs about USD 0.71; a European one on AutoScout24 (50 listings) about USD 0.12; adding 20 finished Cars & Bids auctions adds about USD 0.61. Comparing three EV models costs about USD 0.17, a junkyard search about USD 0.08, and a market report for one car about USD 1.31. Before the first paid run in a conversation, and again before anything estimated above USD 0.50, the agent tells you the estimate and waits for your yes. Ask "what will this cost" to get an estimate without running anything.

## Data and privacy

- Your request (a make and model, a ZIP code or place, a price or mileage, a listing link) is sent to Apify's hosted MCP server (`mcp.apify.com`), which runs the Actor on your Apify account. The Actors read public pages of the sites listed in [Sources covered](#sources-covered). No Actor signs in to an account, and the plugin never sends names, contact, ID or payment details anywhere.
- Results are stored in your Apify account's datasets for your plan's retention period, where you can download them as CSV, Excel or JSON. The plugin stores nothing itself and sends nothing to any other service. The `/market-report` command, the `market-report-writer` agent and saved watches write their files only to your working folder.
- **Prices are snapshots.** Every price shows when it was fetched and is a listing snapshot, not an offer, appraisal or valuation. Asking prices, bids, auction results, Copart's estimated retail value, CARFAX value badges and EV Database list prices are labelled and never mixed. A fair-price figure summarizes a capped sample from one or two sites; it is not a valuation.
- **People in the data.** Trade Me returns private sellers' member names and number plates, Cars & Bids returns seller usernames, Machinery Trader and Cars For Sale return dealer phone numbers, AuctionTime returns a seller field, and every site returns seller-written descriptions. The skills never put private sellers' names or usernames, number plates, phone numbers, emails or descriptions into answers, CSV files, watch files or reports; dealers appear by business name only. Rock & Dirt's seller contact option stays off. VINs and serial numbers are shown as listed and never used to look up an owner. The plugin does not look up or track people. Fields an Actor returns still land in the run's dataset in your Apify account.
- **Not advice.** The plugin gives listing evidence, not appraisals, inspections, vehicle history reports, title checks, lending or investment advice. CARFAX history signals are what the listing shows, not a CARFAX report. EV Database range figures are its own estimates; Caterpillar specifications are Cat's published figures for current models.
- Listings, photos, specifications and auction results belong to the sites that publish them: use them for your own research.
- You authorize Apify through OAuth in your app's connector or MCP settings. The plugin itself holds no Apify account details.
- Questions and requests: https://github.com/FuelMyAgent/vehicle-equipment-market/issues

## Frequently asked questions

**Is this an official tool of these sites?** No. The plugin and the Actors are independent and not affiliated with CARFAX, CarMax, CarsForSale.com, AutoScout24, Trade Me, YallaMotor, Cars & Bids, Bring a Trailer, Copart, EV Database, Row52, Pick-n-Pull, Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet, AuctionTime, Caterpillar, or with Apify.

**Can it bid or buy for me?** No. It finds and compares only. It gives you the listing link, and you contact the seller, bid or buy on the site yourself.

**Is the fair price what my car is worth?** No. It is what comparable cars were listed for, or reached at auction, in the sample at the time shown, with the sample size. Asking prices are often above selling prices, and condition, options and history are not fully visible in the rows.

**Why is the price different on the site?** Listings change, cars sell, and auctions move. The agent shows when each price was fetched; the site is always the final word. None of the sources documents whether prices include fees, taxes or a buyer's premium.

**Does it cover the UK, Canada or Australia?** Not for car listings. See [Sources covered](#sources-covered); Row52 covers Pick-n-Pull yards in Canada, and IronPlanet has Canadian, UK and Australian sites for equipment auctions.

**Why no past Bring a Trailer results by model?** The Actor cannot search BaT's archive. Paste listing links and the agent reads them, or open BaT's free model pages yourself. Cars & Bids results can be searched.

**Do I need API keys?** No. Apify signs you in through your browser, and the Actors need no other keys.

## Skills and commands in this plugin

- **used-car-search**: used and new car listings by make, model and place, from the sites that cover it, with price, mileage, dealer and fetched time.
- **fair-price-check**: a car's or machine's price against comparable listings and auction results, with median, middle half, sample size and where your price falls.
- **car-auctions**: Cars & Bids results, live Bring a Trailer auctions and pasted BaT listings, and Copart salvage lots.
- **ev-specs**: EV range, efficiency, battery, fast charging, towing, cargo and list prices from EV Database.
- **equipment-prices**: heavy equipment and machinery from Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet and AuctionTime, and Caterpillar specs.
- **salvage-yard-search**: cars at Pick-n-Pull self-service yards on Row52, for pulling used parts.
- **listing-watch**: a saved search re-run later to show new listings, price changes and auction updates.
- **vehicle-cost-estimate**: the Apify cost of any of the above before running it.
- **/vehicle-equipment-market:find-cars**, **/vehicle-equipment-market:fair-price**, **/vehicle-equipment-market:auction-results**, **/vehicle-equipment-market:compare-evs**, **/vehicle-equipment-market:find-equipment**, **/vehicle-equipment-market:junkyard**, **/vehicle-equipment-market:watch-listings** and **/vehicle-equipment-market:market-report** commands (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode; without the prefix outside Claude).
- **market-report-writer** agent (Claude Code, Cowork, Gemini CLI, Copilot, Grok Build, OpenCode): unattended market reports and watch re-runs within the budget you approve (USD 3 by default, never above USD 10 without an explicit budget), with a Markdown report and a listings CSV on disk.

Codex and Hermes Agent load the skills and the vehicle-market-data server only; there, ask for a market report in plain words. In Codex the skills can also be called by name, for example `$used-car-search`.

## Source and support

Source: https://github.com/FuelMyAgent/vehicle-equipment-market. Changes in each version: [CHANGELOG.md](CHANGELOG.md). Issues and feature requests: https://github.com/FuelMyAgent/vehicle-equipment-market/issues. The Actors are published on Apify Store under the `muhammadafzal` account.

Last verified: 2026-12-29 for prices and 2026-12-17 for everything else. On 2026-12-29 every price was read again from the live Apify listings, and only two start fees had changed: AutoScout24 from about USD 0.074 to USD 0.019 per run, and MachineryZone from USD 0.10 to USD 0.05. On 2026-12-17 every Actor's input schema, output fields and price were read from its live Apify listing (and, where the listing returned only a README summary, from the Actor's full public README and build schema on the Apify API). **Live test (version 1.0.1)**: also on 2026-12-17, each of the 18 Actors was run once with this plugin's documented input, capped at one row. 16 returned a matching row on the first try. Cars & Bids returned one after its search changed to the keyword form `/search?q=`, because the Actor rejected the path `/search/porsche/911`. AutoScout24 returned no listings for a search on autoscout24.de, so the plugin now uses autoscout24.com with a `cy=` country code, the form in the Actor's README, which has not yet been confirmed in a run. The test also showed that Bring a Trailer marks a finished pasted listing `ended` rather than sold or unsold, that Copart's keyword search can return other models, and that Machineseeker and IronPlanet rows can have no price; the skills handle each case. One row per Actor shows that an input works, not that every filter, page or larger cap works. Search URL forms were checked on the sites themselves with read-only requests that day for AutoScout24 (path, country domains and filter parameters; electric is `fuel=E`, not the `fueltype=E` shown in the Actor's README), Bring a Trailer, Machineseeker and IronPlanet; Copart, Rock & Dirt, Machinery Trader, MachineryZone and AuctionTime blocked the check, and Cars & Bids serves only a JavaScript app, so their URL forms come from the Actors' READMEs alone. Known gaps from that reading: CARFAX does not say what happens with neither a ZIP code nor a URL, or what radius it searches; Cars For Sale's search-URL codes are undocumented, so it runs only with a pasted link; Cars & Bids does not document end dates or how auctions that missed their reserve are marked; Copart applies only the keyword of a search URL and returns no sold prices or mileage; Bring a Trailer returns no mileage or VIN fields; Rock & Dirt's mileage unit and AuctionTime's seller and date formats are not documented; IronPlanet and AuctionTime read only the first results page of each URL; Machineseeker has no hours field. The plugin passes the plugin validators of Claude Code 2.1.345 and Hermes Agent 1.0.3.
