# Keep subtitle offsets sortable in a spreadsheet

A cue's start is elapsed playback time, not a clock time of day. When flattening a timed transcript to CSV, keep the original cue label as text and add an integer column for sorting, filtering, and subtraction. Do not reconstruct exact timestamps from cells your spreadsheet has already reformatted.

```csv
source_id,cue_index,start_label,start_ms,end_ms,text
clip-demo,1,00:00:09.250,9250,10400,First example
clip-demo,2,00:01:02.005,62005,63450,Second example
clip-demo,3,01:02:03.004,3723004,3724800,Final example
```

1. Parse first. [WebVTT's timestamp rules](https://www.w3.org/TR/webvtt1/) describe timestamps as seconds and fractions of a second on the playback timeline. For the explicit hours form above, calculate `(((hours × 60 + minutes) × 60 + seconds) × 1000) + milliseconds`. SRT uses a comma before the milliseconds; use a format-aware parser instead of splitting the whole subtitle on commas.
2. In Excel import the CSV via **Data → From Text/CSV → Transform Data**. Set `start_label` and `source_id` to **Text** before an automatic type-conversion step changes them. Set the two millisecond columns to **Whole Number**. [Microsoft's CSV guidance](https://support.microsoft.com/en-us/excel/get-started/import-or-export-text-txt-or-csv-files) explains that opening a CSV directly uses default input formats.
3. Verify first and last cues before exporting. The second cue above starts at 62.005 seconds and lasts 1,445 milliseconds. Sort by source, numeric start, and cue index; if timing is missing, leave it blank rather than converting it to zero. Keep the untouched subtitle file for editors who need the original format.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents raw segments and SRT for supported public videos. This table is an illustrative downstream CSV, not the Actor's default schema, a spreadsheet import test, or a fresh Actor run.
