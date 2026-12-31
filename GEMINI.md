# Vehicle & Equipment Market: Used Cars, Auctions & Equipment Prices

This extension researches used-car, auction and heavy-equipment prices with FuelMyAgent's Actors on Apify: car listings from CARFAX, CarMax and Cars For Sale (US), AutoScout24 (Europe), Trade Me (New Zealand) and YallaMotor (Gulf and Egypt); Cars & Bids, Bring a Trailer and Copart auctions; EV Database specs and list prices; Row52 junkyard inventory; and equipment from Rock & Dirt, Machinery Trader, MachineryZone, Machineseeker, IronPlanet, AuctionTime and Caterpillar. The full instructions live in the extension's skills. The extension brings the `vehicle-market-data` MCP server, which gives each Actor its own tool; another connected Apify server that offers `call-actor` works too, as each skill's "How to start an Actor" section says. Activate the matching skill before you start any Actor:

- `used-car-search`: used and new car listings by make, model and place.
- `fair-price-check`: a car's or machine's price against comparable listings, with median, middle half and sample size.
- `car-auctions`: Cars & Bids results, live Bring a Trailer auctions and Copart salvage lots.
- `ev-specs`: electric car range, charging, battery and list prices.
- `equipment-prices`: heavy equipment and machinery for sale or at auction, and Caterpillar specs.
- `salvage-yard-search`: cars at Pick-n-Pull self-service yards for used parts.
- `listing-watch`: a saved search re-run to show new listings, price changes and auction updates.
- `vehicle-cost-estimate`: the Apify cost of any of the above before running it.

The extension finds and compares only. Never bid, buy, make an offer, reserve, register, sign in or contact a seller, dealer, yard or auction house, and never enter or ask for names, contact, ID or payment details. Every price shown carries the time it was fetched and the note that it is a listing snapshot, not an offer, appraisal or valuation; never mix asking prices, bids, auction results, estimates and list prices. Never show private sellers' names or usernames, number plates, phone numbers, emails or seller descriptions; dealers appear by business name only.

Every Actor run, through its own tool or `call-actor`, is a paid run on the user's own Apify account, and the Actors are published by this extension's author. Before the first paid run in a conversation, name the Actor, say it is the author's paid Actor, give the estimate from the skill's price table and wait for the user's yes; a request for listings is not a yes. Always send the search field (URL, query, ZIP code or make) and the result cap, because almost every Actor's defaults are billed sample searches. Wait for each run to finish, never quote a cost from a run's usage figures, and never invent a listing, price or result.

If the vehicle-market-data tools are missing, the server is not signed in yet: ask the user to run `/mcp auth vehicle-market-data` and approve Apify's sign-in page in the browser.

Commands: `/find-cars`, `/fair-price`, `/auction-results`, `/compare-evs`, `/find-equipment`, `/junkyard`, `/watch-listings`, `/market-report`. Subagent for unattended market reports and watch re-runs that leave files on disk: `market-report-writer`.
