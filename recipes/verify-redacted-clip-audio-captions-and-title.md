# Check a redacted clip's audio, captions, and title separately

Removing words from a subtitle file does not remove them from the soundtrack. Trimming a spoken sentence can also change its meaning even if each remaining caption is accurate. A [published clip-review specification](https://github.com/AutomatestHQ/chaos-engine/issues/963) asks editors to test these separately.

1. **Pin the original and the exact export.** Mark the source interval and the matching interval in the final cut. Keep the restricted source and notes in approved storage. Do not copy confidential text into a publish checklist, analytics event, or public issue.
2. **Listen with captions off.** Check the marked interval plus surrounding words in the actual delivered file or a restricted preview. Listen to each audio track that recipients can select. If anything intended for removal remains audible, hold the clip even if the SRT is clean.
3. **Check every visible text surface.** Inspect baked-in words, the main and alternate subtitle files, and any platform-generated captions or transcript shown in the intended player. Recheck the delivered version when the platform finishes processing.
4. **Read the title against the source and the export.** Check who did what, attribution, qualifications, and words such as “not.” If a trim reverses the meaning or strips its essential context, recut or reword before release. A polished subtitle is not a substitute for this review.

| Synthetic case | Release decision |
| --- | --- |
| The placeholder is removed from captions but audible | Hold: fix the audio. |
| Primary audio is clean but the alternate audio is not | Hold: fix or remove the affected track. |
| Audio is clean but old captions still show the placeholder | Hold: replace or remove the affected text. |
| Source says “We did not approve”; cut or title says “We did approve” | Hold: restore the meaning. |
| Approved title, playable audio tracks, and all visible text match the reviewed export | Pass these checks only; follow any other required editorial or privacy review. |

A timestamped transcript, such as [TubeText's YouTube transcript segment export](https://apify.com/zovo-one/tubetext-youtube-transcript-scraper/input-schema), can help locate review windows for authorized material. It does not remove speech, confirm what is visible in the published player, or authorize release. This checklist uses invented examples; no media was redacted or uploaded.
