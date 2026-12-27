# Spotify playlist history versus observed snapshots

If you need an earlier playlist version, start with the account owner's restoration options, not a current public play count. A current track list is not historical evidence.

[Spotify's playlist help](https://support.spotify.com/us/article/save-recover-playlists/) distinguishes the history of edits to playlists you created or collaborate on (a 30-day history) from recovering a playlist deleted within 90 days. These are separate recovery paths. Check the current account's eligibility and visible versions before assuming either will work.

## What can a saved snapshot establish?

For future comparisons of authorized public metadata, the [TubeText Spotify Play Count Scraper](https://apify.com/tubetext/spotify-play-count-scraper) supports playlists and track-level cumulative plays. Its [input schema](https://apify.com/tubetext/spotify-play-count-scraper/input-schema) caps playlist tracks at 100 and limits coverage to what the embed lists. The [output schema](https://apify.com/tubetext/spotify-play-count-scraper/output-schema) documents track metadata and available play counts, not an account's edit log, historical version permissions or an exact restoration manifest.

Separate owner-maintained, authorized playlist inventories from bounded observations. Retain the playlist identity, timestamp in a fixed time zone, source, coverage and relevant version or ordered occurrences if independently established. Do not overwrite an older record when a later one is incomplete.

## Worked example, fictional records

Assume the following records on December 27, 2026. These are invented track labels, not real Spotify data.

| Requested date | Evidence actually saved | Decision |
|---|---|---|
| Nov 15 | Complete owner-maintained inventory, ordered A, B, A, C | Historical inventory available for manual comparison; native restoration not proven |
| Nov 25 | No observation and no visible native version | Unknown; cannot interpolate from adjacent dates |
| Dec 10 | Owner sees an eligible version in native History | Owner may review the preview and decide whether to restore |
| Dec 20 | Bounded public observation A, C with cap 2 | Partial observation; not an entire playlist or proof that B was removed |

Nov 15 is 42 days earlier, Nov 25 is 32, Dec 10 is 17, and Dec 20 is 7. The 90-day deleted-playlist rule does not turn an older edit into a recoverable version. Even if a later snapshot repeats the same tracks, it cannot prove that no changes happened in the gaps. Preserve the two A occurrences in the independent owner inventory; a unique-track count would describe three tracks, not four ordered entries.

For ongoing analysis, use permitted sources and record where each observation ends. Missing rows and capped samples are unknown outside the observed scope. Do not infer exact historical edits, membership beyond the cap, listening activity or private account data from play counts.

This static example is a coverage and recovery checklist, not a Spotify backup service, account action or live Actor run. It neither downloads music nor restores a playlist.
