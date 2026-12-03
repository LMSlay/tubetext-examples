# An empty Google Flights result does not prove there are no flights

I maintain TubeText. This is a static workflow example, not a live fare check or Actor run.

A [public weekly smoke test](https://github.com/jarixhew-bit/skills-github-pages/issues/844) reported zero rows along with timeouts and an error on the Google Flights page. That is evidence of a failed lookup, not proof that nothing flies on that route. Separate the **lookup status** from the **number of matching offers**.

| Synthetic lookup | Report to the traveler | Store in the price history |
| --- | --- | --- |
| Timeout or upstream error; zero rows | Couldn't check this search | Error with timestamp; no price |
| Completed search; zero matching results under stated filters | No matching offers found in this search | Empty observation; no price |
| Completed search; offers returned | Report observed options and scope | Timed quotes with route and filters |

Keep origin and destination airports, local travel dates, passenger count, cabin, stops, seller market and currency with each record. If a connectivity or page error occurs, rerun your known control separately if authorized. A working control doesn't prove the original route has no service. Do not fill missing data with zero dollars or treat a previous quote as current.

[Google Flights’ own help](https://support.google.com/travel/answer/2475306?co=GENIE.Platform%3DDesktop) describes result filters and booking handoffs. [TubeText’s Google Flights Actor](https://apify.com/tubetext/google-flights-scraper/output-schema) documents fare snapshots, route summaries and calendar rows. Check the result type before counting itineraries; empty output has no special meaning by itself. This recipe does not verify completeness, passenger inventory or the cause of the reported error. [Check pricing before running](https://apify.com/tubetext/google-flights-scraper/pricing).
