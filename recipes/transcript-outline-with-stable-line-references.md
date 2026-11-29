# Give a transcript outline stable line references

When a workflow needs just one passage, send a compact outline first. Keep the full timestamped text in an authorized, access-controlled file, and fetch only the referenced lines when the task needs a quote.

## Keep the outline and transcript tied to the same version

1. Save the exact bytes of a UTF-8 reading copy. Record the source video or episode ID, actual caption language, whether the track is automatic if known, and a [SHA-256 checksum](https://docs.python.org/3/library/hashlib.html) of the saved file. If you standardize line endings or strip headers, do it **before** computing the checksum and building the outline. Keep the original timed subtitle track separately.
2. Count physical file lines from 1, including blank lines. Editor soft wraps are not new lines. Use inclusive line spans and name that convention. Actual publisher chapters and local review windows should have distinct labels. A gap with no caption is not proof the clip had no speech.
3. Before retrieving a quote, verify the checksum matches the one in the outline. If the file was edited, a different language selected, or the checksum disagrees, rebuild the outline from the new file instead of reusing the old line numbers. If a file was removed or access expired, report it as unavailable; don't substitute guessed text.

## A small example

These are four synthetic lines of a saved reading copy:

```text
[00:00] First check what the meter displays.
[00:12] Then record the units.
[00:25] For the second test, change the range.
[00:39] Keep the raw observations.
```

| Outline entry | Inclusive line span | First cue |
| --- | --- | --- |
| Meter and units | 1–2 | 00:00 |
| Second test and recordkeeping | 3–4 | 00:25 |

“Then record the units” can be retrieved as line 2 of this version. Insert a heading at line 1 and the old numbers are invalid even if all spoken words are unchanged. For a clip or a quote that matters, confirm the source playback and timing rather than relying on the outline.

[TubeText’s YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents a timed text field and optional SRT for supported videos. Reuse an existing authorized export first. The outline, line numbers, checksum and storage/retention policy are downstream decisions: the Actor does not supply this file-index contract. If you need to obtain a new track, review [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing), including the start event and the optional AI transcription charges. No Actor or storage service was used for this example.
