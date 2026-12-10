# Keep source timestamps when stitching a hearing or episode transcript

A transcript from several video files can have three clocks: the position inside each original file, the position in a stitched playback file, and the position in the real session. Keep all three separately. A clip at the right point in an edited playback can still be cited at the wrong time in the original session.

## Store offsets with the clip, not the transcript text

For each kept segment, record `source_id`, `source_in_ms`, `source_out_ms`, `assembly_in_ms`, and an independently verified `session_in_ms` if one exists. Keep the raw source cue and link. If no session anchor is known, return `null` for the session citation. Do not assume the next source immediately follows the previous one.

For unchanged playback speed and a cue within the kept range, subtract `source_in_ms` from the source cue position. Add that difference to the assembly or verified session start. A cue entirely outside the kept range has no position in that cut. If a cue straddles a cut, clip its displayed boundaries but keep its unchanged source cue for audit. If clips have multiple cuts or speed changes, map each kept segment separately.

## Check with these synthetic positions

- A keeps source 0–120,000 ms, starts at 0 in both clocks.
- B keeps source 5,000–65,000 ms, starts at 120,000 in the stitched file and at 150,000 in the session. That leaves a 30-second interval between the kept source intervals on the session timeline. Label the interval **not covered by these files**, not silent.
- C keeps source 0–80,000 ms, starts at 180,000 in the stitched file, and has no verified session start.

| Example | Source cue start (ms) | Stitched file (ms) | Session (ms) |
| --- | ---: | ---: | ---: |
| A | 75000 | `75000` | `75000` |
| B | 17000 | `132000` | `162000` |
| C | 8000 | `188000` | `null` |
| B-trimmed | 3000 | `null` | `null` |

If you generate the stitched file with [FFmpeg's concat demuxer](https://ffmpeg.org/ffmpeg-formats.html#concat), double-check file durations and actual boundary alignment. The demuxer shifts packet timestamps using those durations; the resulting file does not prove that no real-world time elapsed between recordings.

Keep your original exports before generating a joined subtitle or export. This is a synthetic timestamp check, not a live transcriber, hearing archive test, or proof of speaker identity.
