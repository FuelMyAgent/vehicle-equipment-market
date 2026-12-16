---
description: "Compare electric cars' range, efficiency, battery, charging speed, space and list prices from EV Database"
argument-hint: "<model> [vs <model> ...] [in <UK | Germany | Netherlands | Europe>]"
---

Compare electric cars using the `ev-specs` skill from this plugin for: $ARGUMENTS

Work out the models and the market; for an open question such as "best EV under 45,000 euros", suggest a shortlist of 3 to 5 models and let the user adjust it. Plan one EV Database run per model with a non-blank query and a cap of 10. Before the first paid run in this conversation, name the Actor and runs, say it is a paid Actor published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, drop variants of other models, and present the comparison table with the fetched time, the note that range and consumption are EV Database estimates and prices are new-car list prices, and the Apify cost line. Offer used examples for sale through the `used-car-search` skill.
