
What's Here

* A reasonable (but incomplete) numerical simulation framework (in Python) for modelling the human settlement of Mars.
* The simulations are stored in SQLite databases so that analysis is not locked into tools that must come from the project
* A (re-)start of data visualisations is under way - these are in R (not Python)

I'm calling this a "Framework" because it's intended to be a discussion generator, all the variables are random, so we with the same high level inputs (i.e. 20 settlers arriving on a regular basis) we should see different possible outcomes if we run the simulation multiple time - rather than anointing one set of parameters as the *gold* standard. That gives us options of seeing how the different scenarios handle accidents, outages etc.


The results are reproducible - given the same input `random-seed` the same data _should_ be generated - only the simulation_id will be different... A simulation can also be continued, so if it's initially started with an end-date of 10Solyears, once complete the mission can be further run until 20, or 100 Solyears. This is handled by storing the random state in the database so we can pick up from where it left off...


The framework models individual humans and resources, so for example we can simulate a named pair of humans forming a relationship and having children, which will trigger additional resource consumption. For resources we can model issues with (one of many) water recycling plants and how that effects the water availability.


Modelling resources will have a significant impact on performance as we are modelling individual interactions of the supply/demand on a daily (Sol) basis..
