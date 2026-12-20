# Count one Spotify track once across two playlist exports

If the same track appears in two playlist exports, each row can show the same cumulative play count. Those rows prove separate observed placements, not separate piles of plays.

The [TubeText Spotify Play Count Scraper](https://apify.com/tubetext/spotify-play-count-scraper) documents track play counts as all-time streams, including when the input is a playlist. It is not a playlist-attribution report. Keep two tables:

- **Placement observations:** one row per playlist, track, and capture time. Keep the input playlist with each capture and the original observed track link or verified track identity when available. Don't assume the export reports the track's full placement history. If you capped the export or it failed, a missing row doesn't prove removal.
- **Track observations:** one row per verified track and aligned observation window. A match on title alone isn't enough, and different links can represent linked recordings. If a track's identity or the snapshot times can't be reconciled, leave the rows separate and don't publish a deduplicated total.

## Fictional example

One verified track has 1,000 all-time plays on Monday and 1,300 on Thursday. It appears in both playlist A and playlist B in both captures.

| Statement | Supported? |
| --- | --- |
| Two playlist placements were observed in each capture | Yes |
| The track count increased by 300 between the two observations | Yes |
| The two playlists produced 600 additional streams combined | No; that doubles the same track change |
| Each playlist contributed 150 streams | Unknown; the public track total cannot allocate the change |
| The track had 300 new listeners | Unknown; plays are not people |

For an artist you are authorized to manage, use [Spotify for Artists' source-of-streams report](https://support.spotify.com/de-en/artists/article/source-of-streams/) to find the attribution that report supports. Even that does not prove what would have happened without the playlist or the ad. This is a static example, not a live export or proof of campaign ROI.
