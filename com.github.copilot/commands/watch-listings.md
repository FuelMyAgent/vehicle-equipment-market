---
description: "Run a saved car, auction, equipment or junkyard watch and show only what changed since last time, or save a new one"
argument-hint: "<saved watch name> | <search to save as a new watch>"
---

Run a listing watch using the `listing-watch` skill from this plugin for: $ARGUMENTS

If a saved watch of that name exists (`vehicle-watch-<name>.json` in the working folder, or attached in chat), load it; otherwise build a new one from the search with the user, with newest-first sorting where the source has it. Work out the cost of one run from the price table. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate per run and wait for a yes; never exceed the per-run budget saved with the watch without a new yes. Then run with the saved inputs, wait, compare with the listings seen before, write the report (new listings, price changes, auction updates, and missing listings only when both runs were complete), update the saved file and give the Apify cost line.
