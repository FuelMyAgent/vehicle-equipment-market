---
description: "Check a car's or machine's price against comparable listings and auction results, with median, middle half, sample size and fetched times"
argument-hint: "<year> <make> <model> [trim], <mileage or hours>, <place> [at <price>]"
---

Run a fair-price check using the `fair-price-check` skill from this plugin for: $ARGUMENTS

Work out the year, make, model, trim, mileage or hours, country and the price the user is weighing. Plan the comparable sample with the skill's method file (for example CARFAX 40 plus CarMax 20 in the US, AutoScout24 50 in Europe, Rock & Dirt 40 for US equipment). Before the first paid run in this conversation, list every planned run with its rows and cost and the total, say they are paid Actors published by this plugin's author and billed to the user's Apify account, and wait for a yes; the yes covers exactly those runs. Then run, wait for every run to finish, pick comparables by the method's rules, and give the sample size, the median and middle half per kind of price (never mixing asking prices, bids and results), where the user's price falls, the caveats, the fetched times and the Apify cost line. Under 5 comparables, list them instead of a range. Never call the result a valuation or say what the user should pay.
