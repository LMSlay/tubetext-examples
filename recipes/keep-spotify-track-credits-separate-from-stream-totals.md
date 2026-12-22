# Spotify play-count reporting for tracks with multiple credited artists

A label may want to see which collaborations are attracting streams. A track credited to two artists can appear in both artist reports without representing two sets of streams.

## Keep the track and its credits separate

The [TubeText Spotify Play Count Scraper](https://apify.com/tubetext/spotify-play-count-scraper) documents track-level cumulative `playcount` and an `artists` array. Its example includes four credited artists on one track. [Spotify's track reference](https://developer.spotify.com/business/documentation/web-api/reference/get-track) also distinguishes the artists of an album from those of an individual track.

A long-running [your_spotify discussion](https://github.com/Yooooomi/your_spotify/issues/193) illustrates a real reporting choice: whether a multi-artist recording belongs to the first artist, all artists, or a combined group. That discussion concerns personal listening statistics, not TubeText or royalty allocation.

1. Store one track-level observation per verified track ID and observation time. Preserve its Spotify link.
2. Store the track-to-artist relationship separately. Retain all artists supplied; do not use the first artist as an automatic sole owner. The documented `artists` example has names, so resolve artist IDs only when supported by reliable additional metadata. Identical names can refer to different artists.
3. For an artist's *associated track* report, include each matching track once. The result means plays on observed tracks associated with that artist, not individual or exclusive artist streams.
4. For a combined roster total, count each distinct verified track once, even if both collaborators are on the roster. Keep alternate releases and track identity uncertainty explicit; deduplication across different IDs requires separately verified evidence.
5. Do not use track credits as rights ownership, contractual royalty percentages, or payment data.

## Fictional example

All three observations have the same collection time and verified distinct fictional IDs.

| Track ID | Credited artists | Observed cumulative plays |
|---|---|---:|
| A1 | Artist A, Artist B | 1,000 |
| A2 | Artist A | 300 |
| B1 | Artist B | 200 |

- Artist A's associated tracks: 1,300.
- Artist B's associated tracks: 1,200.
- Distinct track total across the two-artist roster: 1,500.
- Summing artist-associated reports gives 2,500, overstating the distinct track total by 1,000.

An intentionally equal-weight internal allocation would assign 800 to A and 700 to B. That is only a chosen analytical convention. It says nothing about real streaming royalties or ownership.

For a recurring report, apply the same identity, observation interval and credit rules to each collection. Missing counts and unknown credits should stay visible; don't change the roster total by silently substituting zero or inventing a credit. Artist monthly listeners are a different measure; do not add or infer them from track streams.

This is a static reporting example, not a live Actor run or a promise of complete artist or royalty metadata. Review the [current collection pricing](https://apify.com/tubetext/spotify-play-count-scraper/pricing) before scheduling.
