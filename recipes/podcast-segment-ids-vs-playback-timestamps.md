# Keep podcast passages citable without putting timestamps on every line

Use two views of the **same transcript revision**: a compact Markdown or Notion reading copy with short passage IDs, and an on-demand table that resolves each ID to the matching audio and playback time. This is a formatting change; it doesn't require a new transcription if the existing export already has verified timings.

## Worked example (fictional, no Actor run)

Reading copy for episode `ep-42`, audio revision `audio-a`, transcript revision `r1`:

- `S00001` We switched to weekly releases in June.
- `S00002` The first month was an experiment.

Keep this lookup separately:

| Episode | Audio / transcript revision | Passage | Start–end |
| --- | --- | --- | --- |
| ep-42 | audio-a / r1 | S00001 | 00:12.400–00:15.100 |
| ep-42 | audio-a / r1 | S00002 | 00:15.100–00:18.300 |

If an editor asks for the first quote, return the audio revision and `00:12.400`, then listen to that point before publishing. An ID by itself is not an audio timestamp, and another episode or transcript revision can reuse the same ID.

## Checks before replacing the reading copy

1. Save the original time-aligned export untouched. Assign IDs to its passages once, then derive both views from that mapping. Preserve spoken times and dates in the text.
2. Verify every displayed ID resolves exactly once within the episode and revision. Check first, last and boundary passages; keep the actual cue boundaries rather than estimating from word counts. If the only source is untimed text, label timing unavailable.
3. You can re-render the same export for Markdown, Notion or a new layout without rerunning ASR. If the feed audio changes, or you merge/split passages, make a new revision and keep the old map for old citations. Don't silently make old IDs point somewhere new.

Start with a timed transcript you already have permission to use. If none is available and the audio is authorized for processing, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents timed exports for supported podcast links; check its [pricing](https://apify.com/tubetext/podcast-transcript/pricing) before starting. The episode/revision IDs and lookup above are a downstream convention, not native fields promised by the Actor. [WebVTT’s format reference](https://www.w3.org/TR/webvtt1/) explains timed cues; a Markdown reading copy does not replace a caption track.
