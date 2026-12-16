---
description: "Look up Cars & Bids results, live Bring a Trailer auctions or Copart salvage lots for a car, with bids, results and fetched times"
argument-hint: "<make> <model> [years] [finished | live | salvage] | <auction link>"
---

Look up car auctions using the `car-auctions` skill from this plugin for: $ARGUMENTS

Work out the car and whether the user wants finished results (Cars & Bids, or Bring a Trailer links they paste), live auctions (Bring a Trailer, Cars & Bids) or salvage lots (Copart). Send the URL or query and the cap in every input. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, read the datasets, label every amount by kind (sold for, high bid not sold, final bid with sale not confirmed, current bid, Copart estimate), and present the summary and table with the fetched time, the snapshot note and the Apify cost line. Never bid, register or sign in, and never show seller usernames. Say that Bring a Trailer's archive cannot be searched by the Actor.
