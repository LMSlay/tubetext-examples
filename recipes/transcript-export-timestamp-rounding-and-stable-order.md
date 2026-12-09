# Keep transcript rows in order when displayed timestamps tie

A transcript can show two lines at `00:12` without duplicating a cue. The label may hide milliseconds. And even two cues with exactly the same start time can be distinct, for example in separate positions in a caption track.

## Check the rows before merging them

This is a fictional export. The clock column drops fractional seconds for display.

| Source cue | Start (ms) | End (ms) | Clock | Text |
| --- | ---: | ---: | --- | --- |
| 58 | 12,120 | 12,640 | 00:12 | First, open the report. |
| 59 | 12,690 | 13,050 | 00:12 | Then check the date. |

Sorting on the clock alone ties the two rows. Grouping on it can erase the second line. For one track and one source revision, keep the original cue index and millisecond timestamps. Sort by `start_ms` and then `source_cue_index`. Format the friendly clock last. When mixing tracks, keep the track identifier and language; don't treat translated or overlapping cues as repeats.

The [SQLite SELECT documentation](https://sqlite.org/lang_select.html) leaves the order undefined when all sort keys tie. The [WebVTT cue timing rules](https://www.w3.org/TR/webvtt/#webvtt-cue-timings) allow equal start offsets, so a full-precision start time still isn't a unique cue ID.

## Before re-exporting

1. Search for one repeated display time in the raw file. Check start, end, track and source order.
2. Export twice from the same source revision. Both rows should still exist and appear in the same order. If exact starts tie, use the retained source order when it is known; don't invent an earlier speaker.
3. For a replayed import, check source identity, track, revision and cue identity before dropping a row. If the only remaining value is a rounded timestamp, revisit the original export rather than guessing the lost timing.

This fixture is a paper check, not a live TubeText or player test. See also [rolling captions versus exact duplicates](youtube-rolling-captions-vs-exact-duplicates.md).
