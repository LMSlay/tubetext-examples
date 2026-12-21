# Compare Spotify release hours without treating a UTC report day as day one

A Spotify for Artists report date is a UTC day. It doesn't necessarily cover the first 24 hours after your release or campaign started. Spotify also [describes separate live and daily updates](https://support.spotify.com/us/artists/article/when-stats-update/); don't subtract one counter from the other to estimate missing plays.

### A synthetic comparison

| Campaign start | First 24 hours | Overlap with February 1 UTC |
| --- | --- | ---: |
| A: Jan 31, 8 p.m. PST | Feb 1, 04:00 UTC through Feb 2, 04:00 UTC | 20 hours |
| B: Feb 1, 8 a.m. PST | Feb 1, 16:00 UTC through Feb 2, 16:00 UTC | 8 hours |

Even with the same UTC report date, the campaigns contribute very different amounts of time to that date. If you only have daily buckets, compare equal sets of complete **post-start UTC days** (Feb 2 is the first UTC day that starts after either campaign above), and label that choice. Don't prorate daily totals to invent the first 24 hours.

1. Record the actual campaign start and its time zone. Set a separate elapsed time window for launch comparisons.
2. Match the data source, track and metric and record when you collected each value. With public cumulative counts, report a difference as a **change between observations**, not the exact number of plays that happened between those times.
3. If a value changes on a recheck, retain the earlier observation. [Spotify says offline streams count once the listener reconnects](https://support.spotify.com/us/artists/article/how-your-streams-are-counted/); a later change alone doesn't identify offline listening or its report date.

[Spotify's reporting time-zone notes](https://support.spotify.com/us/artists/article/time-zone-for-stats-in-spotify-for-artists/) describe its UTC day. [TubeText's Spotify Play Count Scraper](https://apify.com/tubetext/spotify-play-count-scraper) documents public all-time track counts you can compare as dated snapshots. It doesn't provide private Spotify for Artists day-level telemetry. This is a static example, not a live scrape or a guarantee of refresh timing.
