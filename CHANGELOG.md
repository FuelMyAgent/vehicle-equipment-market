# Changelog

## 1.0.4 (2026-12-31)

- Works with one shared Apify connector. In the Claude app (chat and Cowork) you add the FuelMyAgent connector once, `https://mcp.apify.com/?tools=call-actor,fetch-actor-details`, and sign in to Apify; on a Team or Enterprise plan an owner adds it once for the organization and each member presses Connect. That one connector serves every FuelMyAgent plugin, and Apify's own connector can stay on beside it. The README's set-up step says how. In Claude Code and the other apps nothing changes: the plugin brings its Apify server as before.
- Every skill has a new section, "How to start an Actor": it starts each Actor with the Actor's own tool where the plugin's server is connected, and otherwise with `call-actor` on any connected Apify connector. The texts no longer depend on one named server or on the plugin's Connectors tab.
- The skills tell your AI to use only this plugin's Actors: never to search the Apify Store for another Actor and never to run another publisher's Actor, even when a connector's own instructions say to search the Store first. When no connected tool can start an Actor, they give you the FuelMyAgent connector link.
- A run started with `call-actor` gets a spending limit (`maxTotalChargeUsd`): its estimate plus the price of two more results. With an Actor's own tool, the input fields that cap the work are always sent.
- When Apify refuses a spending limit below an Actor's lowest allowed one, the skill starts the run once more at that limit. A run that returned everything asked for is complete, even when it says it stopped at the maximum charge limit. The reason why a run's own usage figures are never quoted as its cost now holds for every account.
- Each run is started once. A skill reads a run that has started with `get-actor-run`, `get-dataset-items` and `get-key-value-store-record`, and never starts the Actor again to read, wait for or check it. Several inputs still mean several runs, and a failed run may be tried once more.
- Skill descriptions also match "use Apify" and "with Apify". 5 descriptions were shortened to make room; their trigger phrases, names and prices are unchanged.

## 1.0.3 (2026-12-29)

- AutoScout24: the start fee fell from about USD 0.074 to USD 0.019 per run. 20 listings now cost about USD 0.06 instead of USD 0.11, and a price check with 50 listings about USD 0.12 instead of USD 0.17.
- MachineryZone: the start fee fell from USD 0.10 to USD 0.05 per run. 20 listings now cost about USD 0.25 instead of USD 0.30.
- Both Actors need less memory since 2026-12-28, and Apify counts the start fee per GB of memory. The price table, the estimates and the cost advice use the new fees.
- Every other price was read again on Apify on 2026-12-29 and has not changed.

## 1.0.2 (2026-12-23)

- Every FuelMyAgent plugin now installs from one marketplace, `FuelMyAgent/fuelmyagent`. In Claude Code it takes one command: `claude plugin install vehicle-equipment-market --marketplace FuelMyAgent/fuelmyagent`. The README has the new steps for the Claude app (a link opens it with the marketplace filled in), Codex, GitHub Copilot CLI, Factory Droid and Augment too. A plugin installed as `vehicle-equipment-market@fuelmyagent-vehicles` keeps working and updating. To switch, first run `claude plugin marketplace remove fuelmyagent-vehicles`, which removes that copy, and then the new command. The server may ask you to sign in to Apify again.
- Corrected install commands in the README: Grok Build needs `--trust` and installs nothing without it, Qwen Code no longer asks you to pick the plugin from a list, and Factory Droid gets the marketplace name it knows. Hermes Agent now installs and enables the plugin with one command.
- The skills, commands and prices are unchanged.

## 1.0.1 (2026-12-17)

- Live test: each of the 18 Actors was run once with this plugin's documented input, capped at one row. The fixes below come from what the runs returned.
- Cars & Bids searches now use the keyword form `https://carsandbids.com/search?q=<make> <model>`. The Actor rejected the make-and-model path `/search/porsche/911` ("model slug does not exist"); the keyword form returned a matching auction.
- AutoScout24 searches now use autoscout24.com with a `cy=` country code, the form in the Actor's README. A search on autoscout24.de returned no listings from the Actor. The .com form is not yet confirmed in a run.
- Bring a Trailer finished listings marked `ended` (neither `sold` nor `unsold`) are labelled "final bid (sale not confirmed)".
- Copart keyword searches can return other models, so rows whose make and model do not match are dropped; a `currentBid` of 0 reads "no bid yet".
- Machineseeker rows without a price and IronPlanet lots before bidding opens ("Coming Soon") read "no price shown". AuctionTime locations show city and state only.

## 1.0.0 (2026-12-17)

- First release under FuelMyAgent, wrapping 18 Apify Actors through Apify's hosted MCP server (`vehicle-market-data`).
- Car listings: CARFAX, CarMax and Cars For Sale (US), AutoScout24 (European domains), Trade Me Motors (New Zealand) and YallaMotor (UAE, Saudi Arabia, Qatar, Kuwait, Oman, Bahrain, Egypt).
- Fair-price checks against comparable listings, with this plugin's own comparable rules, a median from 5 comparables, a middle half from 10, a rough mileage effect from 15, and where the user's price falls.
- Car auctions: Cars & Bids (finished and live), Bring a Trailer (live, and pasted listings) and Copart salvage lots.
- EV specs and list prices from EV Database; used EVs through the car listing sources.
- Heavy equipment and machinery: Rock & Dirt and Machinery Trader (US dealers), MachineryZone (Europe), Machineseeker (industrial machines), IronPlanet and AuctionTime (auctions), and Caterpillar specifications.
- Pick-n-Pull self-service yard inventory from Row52.
- Saved listing watches that report new listings, price changes and auction updates between runs.
- Eight skills (used-car-search, fair-price-check, car-auctions, ev-specs, equipment-prices, salvage-yard-search, listing-watch, vehicle-cost-estimate), eight commands (find-cars, fair-price, auction-results, compare-evs, find-equipment, junkyard, watch-listings, market-report) and the market-report-writer agent.
- Finds and compares only: never bids, buys, reserves, signs in, contacts sellers or enters personal or payment details. Every price shows when it was fetched and that it is a listing snapshot, not an offer or a valuation; kinds of price are never mixed. Private sellers' names, usernames, number plates, phones and seller descriptions are kept out of answers, CSV files and reports.
- Every skill names the Actor as the plugin author's paid Actor, shows the estimate and waits for a yes before the first paid run in a conversation.
- Actor inputs, outputs and prices were read from the live Apify listings on 2026-12-17; no Actor was run through the plugin before release. URL forms for AutoScout24, Bring a Trailer, Machineseeker and IronPlanet were checked on the sites with read-only requests. comparis.ch, LiveAuctioneers, the Australian vehicle data normalizer, the Washington State EV population data, Fraser Yachts and YATCO were reviewed and left out.
