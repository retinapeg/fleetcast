I built FleetCast to answer a simple question about Manhattan yellow taxis. If I know how many pickups a zone had in the last half-hour, can I make a better forecast than just repeating that count?

I used January trips to pick the 20 busiest Manhattan zones and kept the last two weeks of February aside for testing. Across 13,440 forecasts, the boosted trees missed by 10.83 pickups on average, counting errors in either direction. Repeating the previous count missed by 14.29.

I checked those averages by recalculating them from the saved forecasts and observed counts. One assumption matters if I ever use this live. Each forecast relies on the previous half-hour’s count arriving on time. The trip records let me check forecast accuracy, but they can’t tell me whether anyone would have waited less for a cab.
