# Keep the capture receipt when public playback disappears

A dead podcast player is evidence about access today, not evidence that a saved transcript was never valid. A working player can also point to a revised recording, so it doesn't automatically validate timestamps from an older transcript.

1. **Record what the text came from.** Keep the publisher URL, feed or video ID, capture time, the actual media reference if known, and whether the text was publisher-supplied or generated from audio. If you already have an authorized media copy, record its duration and fingerprint. Don't record secrets or authorization-bearing URL parameters.
2. **Check present status independently.** Distinguish current playback verified, absent from current feed, playback error, access restricted, and not checked. A feed entry and its media URL can fail separately. Don't label a single timeout “removed by publisher.”
3. **State what can be reproduced.** If you can verify a quote against the exact authorized capture, cite the capture time and timecode. If only a saved transcript remains, label it “transcript available; audio not rechecked.” If a replacement recording differs, do not transfer timestamps until you verify them in the replacement.
4. **Keep the rights decision separate.** Retaining or sharing media or transcripts requires appropriate authority. A valid old link, a 200 response, or an archival research purpose does not itself grant redistribution rights.

The [PodcastRE founders' interview](https://www.historians.org/perspectives-article/audio-for-the-ages-a-new-database-archives-podcasting-culture-october-2018/) describes why preservation copies and live podcast embeds are different, including changing ads in an existing episode. If you use [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) for an authorized capture, keep the resulting text separate from this replay and rights verification.

| Static evidence | Report |
| --- | --- |
| Same episode page now plays audio with a different opening | Old timestamp unverified against new cut |
| Player fails; exact authorized audio copy and quote match | Quote checked against saved capture, not current player |
| Player unavailable; only historic transcript survives | Transcript citation only, no independent audio check |
| Feed entry missing, alternate mirror not independently matched | Current feed absence only; don't assume all copies gone |
| Brief upstream timeout | Playback not confirmed, not publisher removal |

Static examples only; no access restriction bypass, archive creation or live Actor run was performed.
