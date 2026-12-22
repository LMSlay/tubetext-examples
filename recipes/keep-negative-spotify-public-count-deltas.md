# How to report a Spotify track count that drops

If a Spotify track's displayed total drops, keep the drop in your export. It is a net change in what you observed, not a record of negative plays.

## Compare like with like

Record the exact track URI, the source showing the number, the metric name and the UTC capture time. Compare captures only when those identifiers and metric definitions match. Do not stitch a new URI onto an old one after a distributor migration just because the title matches. Keep a missing observation blank, not zero.

| Fictional capture (UTC) | Displayed all-time count | Observed change since previous capture |
| --- | ---: | ---: |
| Monday 12:00 | 10,000 | Not applicable |
| Tuesday 12:00 | 10,060 | +60 |
| Wednesday 12:00 | 10,045 | −15 |

Report Wednesday as **−15 observed**, not zero or 15 lost plays. Had Tuesday been missing, report **+45 across Monday to Wednesday**, not a daily estimate.

## Keep the cause separate

[Spotify says offline plays are counted after the listener reconnects](https://support.spotify.com/us/artists/article/how-your-streams-are-counted/), and [public counts are adjusted to remove confirmed artificial activity](https://support.spotify.com/us/artists/article/third-party-services-that-guarantee-streams/). Neither rule identifies the cause of an individual change in your export. If you're the artist, compare your private Spotify for Artists data for the same recording and period separately; don't use a public snapshot to estimate missing royalties.

[TubeText's Spotify Play Count Scraper](https://apify.com/tubetext/spotify-play-count-scraper) is for public snapshots. Comparing them gives the change in the displayed total between observations, not the number of plays that happened on a calendar day. This example is static and was not run against Spotify or the Actor.
