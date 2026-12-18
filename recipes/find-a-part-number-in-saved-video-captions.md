# Find a part number in saved video captions

A saved-video search should open the moment a speaker says the part number, not simply open the video. Start with caption files you are authorized to index. Keep each hit attached to its source video, actual caption language, track and first matching cue.

## Index the small facts that make a hit usable

- **Keep the original cue.** Store video ID, track ID, actual language, start and end in milliseconds, and the original text. Use a normalized copy for search, not for the displayed quote.
- **Allow a split identifier.** Search adjacent cues on the same track once, so a cue ending in `MX-` followed by one starting with `421` can match `MX-421`. Require a small gap and match identifier boundaries, so `MX-4210` is not a hit for `MX-421`.
- **Seek to the first cue in the match.** If the two cues start at 75.400 s and 76.100 s, use 75.400 s for the original source timestamp. The [YouTube embedded player's integer start parameter](https://developers.google.com/youtube/player_parameters#start) can start at an earlier keyframe. Keep the precise cue timestamp visible even if the player starts at 75 s or earlier.
- **Keep three empty states distinct.** Say “no hits in indexed captions,” “not indexed,” or “no caption track in this language.” A serial number that only appears on the screen will not turn up in spoken-caption search.

| Synthetic cue pattern | Expected result for MX-421 |
| --- | --- |
| Same video and track: `use MX-` followed shortly by `421 primer` | One hit at the first cue |
| Same track: `use MX-4210` | No exact identifier hit |
| Adjacent timestamps, but different videos or tracks | Don't join |
| Same track, separated by a long gap | Don't join |
| Captions not yet imported | Show unindexed, not no hits |

## Where to get the cues

Reuse existing SRT, WebVTT or timed JSON first. If you use [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast), its public input docs describe `includeSegments: true` and `aiFallback: false` for requesting the existing caption segments without the AI fallback. Store the language actually returned, not just the order requested in `languages`. Google's [official caption download API](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) requires permission to edit the video; a viewable video is not the same as an authorized caption export.

[BenchBook #103](https://github.com/jvanlint/BenchBook/issues/103) describes the saved-build-video use case. The table is a local example, not a BenchBook integration, live Actor run or claim about playback accuracy.
