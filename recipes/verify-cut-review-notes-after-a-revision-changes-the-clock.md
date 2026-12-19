# Verify cut-review notes after a revision changes the clock

A review link can stay the same when the cut inside it changes. Keep every timestamp tied to the version the reviewer saw. Moving a note to a later cut is a new mapping decision, not a rewrite of the original record.

Store the review link, exact version or filename, timeline start, frame rate and timestamp format, note, and a scene or spoken anchor. For each transferred note, keep both offsets and whether a person verified the new anchor. Do not mix frame-count and wall-clock positions without declaring the conversion.

| Synthetic revision | What to do with the note |
| --- | --- |
| A three-second slate is inserted before the old 00:12 cue; the same line now plays at 00:15. | Keep the original at 00:12 and verify the new 00:15 anchor on the revised cut. |
| The slate was added, but two seconds are trimmed before a later old 00:30 cue. | Check the new anchor rather than shifting the entire timeline by three seconds. If otherwise unchanged, expect 00:31. |
| The reviewed shot is replaced by another product shot. | Hold the note for the reviewer; a matching timestamp does not mean the concern or approval carries forward. |
| The note uses a frame number but the new export has a different frame rate or start timecode. | Identify the original clock and exact shot before calculating a new seek position. |
| Both versions share a review URL and the old asset can't be reopened. | Keep the old note as reference-only until the exact source version is recovered. |

A [Bon Jovi documentary editor describes using exact-timecode notes and maintaining revised cuts](https://blog.adobe.com/en/publish/2024/05/28/editing-producing-legend-in-thank-you-goodnight-bon-jovi-story) in a vendor-hosted interview. It is workflow evidence, not a guarantee about all review links.

For an external visual reference on a documented public URL, see [TubeText Video Breakdown](https://apify.com/tubetext/video-breakdown-ai). A public analysis output is not an approval record and does not migrate private review notes. The fixtures above are synthetic; no live file, compare tool or Actor was run.
