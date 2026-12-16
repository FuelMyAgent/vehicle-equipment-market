---
description: "Search and compare used or new car listings by make, model and place, with price, mileage, dealer and when each price was fetched"
argument-hint: "<make> <model> [years] [under <price>] [max <mileage>] near <ZIP | city | country>"
---

Search car listings using the `used-car-search` skill from this plugin for: $ARGUMENTS

Work out the make, model, place and any year, price, mileage, fuel or seller-type limits. Choose the sites with the skill's routing file (CARFAX and CarMax in the US, AutoScout24 in Europe, Trade Me in New Zealand, YallaMotor in the Gulf and Egypt) and say what is not covered. Send the search field and the cap in every input, since each Actor bills a sample search without them. Before the first paid run in this conversation, name the Actors, say they are paid Actors published by this plugin's author and billed to the user's Apify account, give the estimate from the price table and wait for a yes. Then run, wait for every run to finish, read the datasets, apply the user's limits to every source, and present the summary and listings table with each price's kind, the fetched time, the note that prices are listing snapshots and not offers or valuations, and the Apify cost line. Never buy, reserve or contact a seller, and never show private sellers' names, plates or phone numbers. If the model or place is missing, ask for it.
