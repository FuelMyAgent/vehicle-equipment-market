# Changelog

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
