# CEA-608 pop-on captions: check display time before exporting plain SRT

A broadcast archive can contain caption characters before the audience sees them. Treating the arrival of those characters as the subtitle start can expose the next caption too soon. This is distinct from converting SCC frame timecodes into elapsed milliseconds.

## A small, synthetic example

Consider a single CEA-608 channel in pop-on mode, starting with both memories empty. All example times are already mapped to the same video timeline. This is a conceptual event ledger, not actual SCC bytes.

| Media time | Event | On-screen caption after event |
|---|---|---|
| 00:00:01.000 | Compose "First result" off screen | none |
| 00:00:02.000 | End-of-caption command swaps memories | First result |
| 00:00:03.000 | Erase non-displayed memory, then compose "Second result" there | First result |
| 00:00:05.000 | End-of-caption command swaps memories | Second result |
| 00:00:07.000 | Erase displayed memory | none |

The visible intervals are [2,5) and [5,7) seconds. A reading-copy SRT that approximates these text changes is:

```srt
1
00:00:02,000 --> 00:00:05,000
First result

2
00:00:05,000 --> 00:00:07,000
Second result
```

The first composition time is 1 s, not its 2 s display start; the second composition time is 3 s, not its 5 s display start. Exporting [1,3) and [3,7) instead would show the second result while the first is still visible. There are five logical events but only two visible text intervals.

## What to check before delivery

- Keep the original authorized caption stream and a copy of the associated video. Decode each channel independently using a suitable caption decoder; retain the media timebase.
- Render or inspect the display state after commands, not just the sequence of received text. Distinguish the non-displayed memory from the currently visible memory.
- Compare a frame before and after the memory swap or erase. On a clip, account for any display state already established before the clip starts.
- Do not apply this pop-on illustration indiscriminately to roll-up or paint-on captions. Those modes can change the visible rows or characters incrementally.
- Plain SRT is for the displayed text and approximate timing, not full preservation of broadcast position, colors, modes, channels, or control data. Keep the richer source for broadcast restoration and review playback in the actual destination.

The [W3C text-track conversion proposal](https://dvcs.w3.org/hg/text-tracks/raw-file/default/608toVTT/608toVTT.html) describes mapping visible CEA-608/708 changes, rather than hidden composition, to WebVTT cues. It is historical conversion guidance, not a claim that any specific current browser or decoder perfectly reproduces broadcast captions. [YouTube's supported caption format documentation](https://support.google.com/youtube/answer/2734698?hl=en) distinguishes basic, unstyled SRT from SCC, which carries CEA-608 data.

## Where a transcript API fits

For available captions on a video you are authorized to process, the [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) [input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers optional SRT and caption segments with timing. The segments are parsed text and timing, not a documented raw CEA-608 decoder output. Do not reconstruct a hidden buffer, command stream, or exact broadcast presentation from those fields. If the job requires broadcast fidelity, procure the original authorized broadcast caption file and validate with the media. If the job needs a reading-copy subtitle, compare the returned intervals with the video; preserve provenance and review before publication.

This is a static example with synthetic timestamps. No live caption or Actor test, playback certification, or production change is claimed.
