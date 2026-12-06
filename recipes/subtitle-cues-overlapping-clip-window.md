# Keep subtitle cues that cross a clip boundary

If a reviewer asks for the original-language captions from 01:30 to 02:30, filtering by **cue start time** drops the first line whenever it began before 01:30 but is still visible. Keep cues that overlap the clip instead, and decide whether the result is evidence about the original or subtitles for the cut.

## Select once, export two ways

Use a half-open window `[clipStart, clipEnd)`, in one unit such as integer milliseconds. For each timed cue, keep it when `cueStart < clipEnd && cueEnd > clipStart`. Reject malformed durations before this check. If your source gives start and duration, compute end as their sum after normalizing units. Keep the source track and language with each result; a preference is not proof that the returned track matches it.

- **Review evidence:** keep the original start, end and text, plus a flag for a cue crossing either boundary. When a cue crosses a boundary, a whole cue may contain words outside the clip. Do not claim that every word was spoken inside the selected window.
- **Standalone clip subtitles:** intersect the cue with the window and subtract `clipStart` from both timestamps: `max(cueStart, clipStart) - clipStart` and `min(cueEnd, clipEnd) - clipStart`. This trims display time, not words. If the cut falls mid-sentence, review the authorized audio or use independently verified word alignment before shortening the text. Never infer word timings from the cue length.

## Static check: source window 90–150 seconds

| Source cue (seconds) | Keep? | Clip-relative cue (seconds) |
|---|---|---|
| 87–90 | No; only touches the boundary | — |
| 88–92 | Yes; starts before the window | 0–2 |
| 110–114 | Yes | 20–24 |
| 148–153 | Yes; ends after the window | 58–60 |
| 150–153 | No; starts at the exclusive end | — |

If a valid source track has no intersecting cue, mark that distinction separately from “track unavailable” and “requested language not verified.” No result is not proof of silence. This example assumes a continuous cut with unchanged playback speed; edits or speed changes need a separate timeline map. For WebVTT cues containing inline timestamp tags, validate or rebase those tags too; these formulas alone only handle cue boundaries.

## Where the Actor fits

[YouTube Transcript Fast input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents `includeSegments` for start, duration and text. Use it on videos you are authorized to process; apply the window filter in your own export. Do not assume word-level timing or frame-accurate editor alignment. The rows above are synthetic: no Actor run, audio check or editor round-trip was performed. See [WebVTT cue timing](https://www.w3.org/TR/webvtt1/) for format rules.
