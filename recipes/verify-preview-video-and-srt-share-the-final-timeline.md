# Verify preview, video, and SRT against the same final timeline

Use the approved subtitle text and start/end times on the final edit as your reference. Check the editor preview, exported MP4, and SRT separately. A subtitle can look right in preview and still be seconds early in the export.

1. Pick a short fixture with at least two chapters. Include a cue near a cut, a cue later in the second chapter, and narration containing an abbreviation and an ellipsis. Record the expected start, end, and wording before exporting.
2. Make the timeline explicit. If chapter two starts at 6.000 s and the local cue spans 0.200–0.700 s, expect 6.200–6.700 s in the final cut. A cue at 0.200 s suggests a missing offset; 12.200 s suggests it was applied twice. Verify both endpoints; don't align the whole file by eye.
3. Inspect the MP4 with the intended caption mode. For burned-in captions, step through frames around both boundaries. For a selectable subtitle track, enable the correct track and check it in playback. Load the exported SRT by itself against the same MP4; avoid displaying the selectable and external tracks together.
4. Set your time tolerance before comparing, using the export's timestamp precision and visible frame cadence. Save text and timing differences separately from visual differences. Spaces introduced by wrapping are usually a layout difference, but missing words, changed punctuation, or a different cue boundary deserve review.
5. Check narrow and wide preview widths and the actual destination player. For captions burned into the picture, check clipping and collisions with controls or graphics. Don't require an external SRT player to reproduce the preview's wrapping.

If one output fails, name that output and preserve the approved captions. For a timing drift, inspect timeline mapping and re-export before considering any transcription changes.

[Aula issue #1643](https://github.com/lucasavila00/aula/issues/1643) documents separately handled caption layout and chapter shifts across outputs. This checklist is a static reference, not a test or release claim for Aula or any hosted service.

*TubeText*
