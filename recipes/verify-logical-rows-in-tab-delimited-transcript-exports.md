# Verify logical rows in tab-delimited transcript exports

Before importing a transcript as labels or time-coded rows, check that every source segment produces exactly one record in the destination format. Tabs and embedded line breaks inside text can create extra fields or rows. A valid-looking time field can still place a label a thousand times too far into the timeline.

## Why format matters

The [pinned WhisperX writers](https://github.com/m-bain/whisperX/blob/8d8e43bf3698dd1df4b011c0f1a8dd1d468ae365/whisperx/utils.py#L394-L432) use different contracts. The TSV writer emits a header and integer milliseconds. The Audacity writer emits headerless rows in seconds, optionally prepending the speaker label to the text. Both writers at that snapshot replace tabs in transcript text but don't remove embedded line breaks. [WhisperX #1526](https://github.com/m-bain/whisperX/pull/1526) and [Whisper #2931](https://github.com/openai/whisper/pull/2931) propose changes for related export behavior; that does not establish what an installed version does. The [Audacity label format](https://manual.audacityteam.org/man/importing_and_exporting_labels.html) uses tab-separated times in seconds for standard labels; a point label can have equal start and end times. Save the label fixture as a UTF-8 plain-text `.txt` file for that import.

## Check the exported file and the import

1. Keep the source transcript and its original line breaks. Make a separate flat export from the same media revision and unchanged cue times. If line breaks are meaningful to the reader, offer a richer format separately instead of flattening the only copy.
2. In a format that can't represent embedded line breaks, replace CRLF, CR, LF, and literal tabs with safe separators in each text field. Validate any speaker prefix or other caller-controlled label too. Don't replace the record delimiters or alter time fields after serialization. A quoted multiline CSV has different rules; don't assume a tab importer honors CSV quotes.
3. Parse the output using the destination's exact header, field count, and time units. Match each row back to its expected source segment. Fail on extra rows, unexpected fields, missing rows, invalid ranges or wrong timing. Allow only the documented rounding tolerance.
4. Open the actual destination with a short fixture and check an early and a later label against the intended media. Do not infer success from row count or a file extension. A seconds-versus-milliseconds error can leave the row count unchanged. If the import fails, rebuild the derived file from the saved transcript before paying to transcribe again.

## Fictional fixture

Take two segments at 0.750–2.125 seconds and 22.375–24.500 seconds. The first contains two text lines, “Open the settings” and “Pick English”; the second includes a literal tab between “Confirm” and “changes”. The examples below use actual tabs. Each has two data rows.

WhisperX-style TSV:
```tsv
start	end	text
750	2125	Open the settings Pick English
22375	24500	Confirm changes
```

Audacity-style labels:
```tsv
0.75	2.125	Open the settings Pick English
22.375	24.5	Confirm changes
```

Expected: two labels in the review project, the second starting near 22.375 seconds. Passing this fixture checks format and placement, not transcript accuracy. This workflow doesn't require TubeText or claim that TubeText exports either of these exact formats.

Related: [quoted multiline CSV and logical record counts](transcript-csv-multiline-record-count.md) and [Audacity review regions](audacity-transcript-review-region-labels.md).
