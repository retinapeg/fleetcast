I built FleetCast to answer a simple question: in a busy Manhattan taxi zone, how much better can I predict the next half hour of pickups than if I just repeat the last count?

I counted yellow-taxi pickups by zone and half hour, trained on January records, and used the first half of February to choose a model. I saved the rest of February for the final comparison. Across 13,440 forecasts, my forecasts were off by 10.83 pickups on average, counting misses in either direction. Repeating the previous count gave an average error of 14.29 pickups.

I checked both scores by recalculating the errors from the saved predictions and observed counts. The assumption I’d test next is timing: each forecast uses the previous half hour’s count as soon as that interval ends. A live feed could arrive later.
