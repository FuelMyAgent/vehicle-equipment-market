---
description: "Build a market report for a car model or machine type (listings, price ranges, auction results, regions) and save it as Markdown and CSV"
argument-hint: "<year range> <make> <model> | <machine type> in <place>[, <place> ...] [budget in USD]"
---

Build a vehicle or equipment market report for: $ARGUMENTS

Plan the parts with this plugin's skills: current listings per place with the `used-car-search` or `equipment-prices` skill, price ranges from the same rows with the `fair-price-check` method, finished auction results with the `car-auctions` skill when the car is an enthusiast model, and EV specs with the `ev-specs` skill for an electric car. Show the run plan as a table (part, Actor, rows, runs, estimated cost) with the total, say that the Actors are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; never exceed the budget the user gives. After the runs finish, write `market-report-<subject>-<YYYY-MM-DD>.md` (summary, price ranges per place and kind with sample sizes, auction results, notable listings, what was not covered, fetched times, Apify cost) and `listings-<subject>-<YYYY-MM-DD>.csv` in the working folder, or as downloadable files in chat. Finish with the key figures and the file paths. For an unattended or scheduled report, hand the approved plan and budget to the `market-report-writer` agent.
