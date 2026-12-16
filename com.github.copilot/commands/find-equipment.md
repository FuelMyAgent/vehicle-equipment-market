---
description: "Find and compare heavy equipment and machinery for sale or at auction, or Caterpillar specs, with price, hours and fetched times"
argument-hint: "<machine or make and model> [years] [max hours] [in <US state | country>] [auctions | specs]"
---

Find equipment using the `equipment-prices` skill from this plugin for: $ARGUMENTS

Work out the machine, make and model, place, and whether the user wants dealer listings, auctions or Cat specifications. Choose the sources with the routing file (Rock & Dirt and Machinery Trader in the US, MachineryZone in Europe, Machineseeker for industrial machines, IronPlanet and AuctionTime for auctions, Caterpillar for specs) and build each input from the contract; when a needed filter is not documented, ask the user to filter on the site and paste the URL. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, keep sale listings apart from auction lots, rentals and wanted ads, and present the summary and table with the fetched time, the snapshot note and the Apify cost line. Never bid, buy or contact a dealer, and never show phone numbers or emails.
