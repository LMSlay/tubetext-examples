# Check the subtitle timeline across API pages

If you are building one SRT or WebVTT file from several responses for the same recording, a continuation cursor proves there is another page. It does not prove the next page uses the same clock. In [Voxbento issue #1472](https://github.com/fossasia/voxbento/issues/1472), the reported export restarts playback time and SRT numbering on each page and can leave a cue overlapping the next page's first cue.

## Two-page acceptance check

Keep the exact recording ID and selected range, plus the source timestamps for each cue. In this synthetic example both pages come from a range beginning at source time 10:00:00:

| Page | Number in final SRT | Source interval | Final playback interval |
| --- | ---: | --- | --- |
| 1 | 1 | 10:00:00–10:00:02 | 00:00:00.000–00:00:02.000 |
| 2 | 2 | 10:00:02–10:00:03 | 00:00:02.000–00:00:03.000 |

1. Follow the documented cursor until there is no next page. Stop on a repeated cursor or unexpected recording ID, and report the export as incomplete.
2. Check the second page against the source timestamps, not its local zero. If trustworthy absolute timestamps or documented page offsets are unavailable, do not infer an offset from the previous page's last cue end.
3. Serialize once from the reconciled cues. For SRT this means one continuous sequence; for WebVTT use one file header and preserve cue settings or file-level styling if the source supplies them. Do not treat optional WebVTT cue identifiers as SRT numbers.
4. For a single subtitle track expected not to overlap, compare the last cue of every page with the next page's first cue; report the overlap instead of silently trimming approved text. Exported pages intended to be separate clips can legitimately have separate zero points. Label them as separate assets.

Static checks for this example: continuous time and numbering pass; a restarted number, a restarted clock, and an unintended boundary overlap each fail. This is an acceptance check, not a test against the hosted Voxbento service or a fix for it.

For a supported public video or podcast input, [TubeText Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) exposes an `includeSrt` option. Treat each result as a sidecar for that media item. It is not a connector to Voxbento sessions, and separate media results do not share a clock by default.
