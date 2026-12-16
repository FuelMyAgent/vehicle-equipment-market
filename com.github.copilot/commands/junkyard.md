---
description: "Find cars at Pick-n-Pull self-service salvage yards on Row52 by make, model, years and ZIP code, for pulling used parts"
argument-hint: "<make> [model] [years] near <ZIP or postal code> [within <miles>]"
---

Search salvage yards using the `salvage-yard-search` skill from this plugin for: $ARGUMENTS

Work out the make, model, year range, ZIP or postal code and radius (50 miles unless the user says otherwise). Send `make` or `zipCode` in every input, since the Actor bills every make at every yard without them, and sort by newest arrivals. Before the first paid run in this conversation, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for the run to finish, check that the returned models match (Row52 drops an unknown model name), and present the cars by yard with the row, date set out, VIN and link, each yard's address, hours and parts price list link, the note that yards remove cars without notice, the fetched time and the Apify cost line.
