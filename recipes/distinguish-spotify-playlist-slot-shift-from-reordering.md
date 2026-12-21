# Tell a Spotify playlist slot shift from an actual reorder

An artist moving from slot 8 to 9 is not, by itself, evidence that a curator moved the track. Someone may have inserted a track first, or you may be looking at a different client sort.

1. Capture the same playlist twice in its **custom order**, not the artist-sorted view. Keep timestamps, market and access context; verify all pages are present. Record source item identity and occurrences instead of using titles as keys.
2. Separate added and missing occurrences. Compare the **relative order of retained occurrences**. If duplicate or unavailable items cannot be matched reliably, mark the affected comparison unknown.
3. Where present, save the [Spotify snapshot ID](https://developer.spotify.com/business/documentation/web-api/concepts/playlists) as a version reference. A changed ID does not tell you who did what. Spotify's [operation reference](https://developer.spotify.com/business/documentation/web-api/reference/reorder-or-replace-playlists-items) also distinguishes reorder from replacement; final snapshots do not prove which operation was used.

**Fictional examples:** A → B → C followed by X → A → B → C adds X ahead of the old tracks, with no change in their relative order. A → B → C followed by A → C → B shows a relative-order change, not proof that B specifically was moved. A different sort or an incomplete export should not enter either comparison.

The [TubeText Spotify scraper](https://apify.com/tubetext/spotify-play-count-scraper) is for public music-data research. Do not assume it exposes an exact snapshot ID, full custom-order history, or the curator's edit log. This is a static QA checklist, not a playlist modification or Actor test.
