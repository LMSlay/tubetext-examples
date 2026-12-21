# Check a Spotify playlist placement in two markets

If a promotion report says your track was added in one country and removed in another, check whether Spotify actually changed the playlist. The same slot can point to an original catalog track in one market and resolve to a different, playable copy in another. Spotify calls this [track relinking](https://developer.spotify.com/business/documentation/web-api/concepts/track-relinking).

## What to record before calling it an add or removal

- **Placement:** the playlist link, observation time, playlist snapshot ID and row position if available, and original track link or URI. Keep repeat occurrences as separate positions. If the playlist changed while you were comparing it, rerun the comparison against a consistent version before attributing the difference to market.
- **Playback:** effective market and returned track link, plus any playability or restriction fields. Per the [Spotify playlist reference](https://developer.spotify.com/business/documentation/web-api/reference/get-playlist), an authenticated user's country can take precedence over the requested market. Don't report the query country as observed country when you can't verify it.
- **Link type:** When Spotify returns `linked_from`, its URI identifies the original track and the outer track URI identifies the returned copy. If your data source does not preserve the original when a substitution is suspected, mark the comparison unknown rather than guessing from a title or artist match.
- **Verdict:** separate a playlist position that changed, a position unchanged with a market replacement, and a position still present but not playable in the checked market. A restriction in one market does not prove global removal or that anyone listened.

**Illustrative example:** An unchanged snapshot has the original track A at position 12. The UK observation returns A. The US observation returns B with its original set to A. The evidence shows one placement and two market-specific responses, not one add plus one removal. If the US row is missing or the pairing can't be proven, report “not confirmed” rather than counting it as a removal.

TubeText maintains this guide. The [Spotify Play Count Scraper schema](https://apify.com/tubetext/spotify-play-count-scraper/output-schema) documents a track URL and play count but does not promise playlist snapshots, original and resolved URLs, or effective-market verification. Don't use those output rows alone as evidence of placement or territorial playback. This walkthrough uses fictional IDs. No live Spotify data or Actor run was used.
