# Reuse the original transcript when you only need to redo cleanup

Changing punctuation or section titles should not require uploading the same audio for transcription again. Keep the raw result and the reading copy separate, so a failed cleanup or a revised prompt doesn't erase usable work.

## Decide which step changed

| Change | What to reuse | What to rerun |
| --- | --- | --- |
| Change heading style or fix punctuation | Original timed transcript for the same source version and language | Cleanup only |
| Change the questions for a summary | Existing transcript; reuse cleanup if its conventions still fit | Summary only |
| Audio was edited, or the target language or speaker settings changed | Preserve the old export for comparison | Check whether you need a new transcript for the intended audio and settings |

Before repeating work, confirm that the stored transcript actually covers the requested recording. For a feed episode, a stable episode ID does not prove its audio is unchanged; also check the media version or, when you have the authorized file, its checksum. Preserve timings, source-language information and any speaker-enabled output you already received. A reading copy is not a replacement for the original subtitle file.

## Keep separate receipts for separate stages

For example, a fictional recording has a saved transcript from run `DEMO-T1`. Your heading-only cleanup failed. On the second attempt, read the same saved transcript and run only cleanup. In your notes, mark transcription **reused, no new transcription call**, not **free**. The first run may already have cost money, and the fresh cleanup may have its own cost. Keep a missing price or usage record as **unknown**, not zero.

If you use [TubeText Podcast to Text](https://apify.com/tubetext/podcast-transcript), check its [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) and keep your original result or export before processing it downstream. This recipe describes handling saved data in your own workflow, not an Actor cache guarantee. To recover a lost run response, start with the [original-run recovery guide](apify-mcp-recover-actor-run-after-timeout.md). The example above is synthetic; no Actor or cleanup service ran.
