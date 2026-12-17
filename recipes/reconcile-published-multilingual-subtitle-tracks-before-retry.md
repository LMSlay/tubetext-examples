# Reconcile published subtitle tracks before retrying a multilingual upload

A scheduler can report failure even though the destination received a track. Check the actual video and re-submit only what is missing. Keep the reviewed subtitle files independent of the publishing tool.

## Synthetic expected state

One authorized video, V-17, should have these two reviewed tracks:

| Locale | Intended display name | Text at 00:00:05 |
| --- | --- | --- |
| en-US | English (reviewed) | The blue gate |
| es-ES | Español (revisado) | La puerta azul |

Record the destination video ID, expected locale and display name, revision, and cue checksum or equivalent content identifier in your own publishing checklist. The Spanish file is a reviewed translation in this example, not a new speech transcript. An auto-caption track or auto-translation with a similar language label does not stand in for either reviewed file.

## Check the destination before every retry

1. **Read per-video tracks using authorized access.** On YouTube, [captions.list](https://developers.google.com/youtube/v3/docs/captions/list) returns track metadata, not subtitle text. The [caption resource](https://developers.google.com/youtube/v3/docs/captions) distinguishes locale, name, type, draft status and processing status. Keep the actual track ID when found and check against the expected video. Don't assume a filename identifies what viewers will see.
2. **Treat processing and draft states separately.** A syncing track is not missing. A serving track that is still a draft is not visible to the public. For a failed track, check the recorded reason before retrying it. If a response timed out, refresh the destination before re-submitting; if the track outcome remains unknown, mark it unknown and wait rather than racing another insert.
3. **Reconcile one track at a time.** If the English track serves and the Spanish track is genuinely absent, queue only the Spanish one subject to approval. If an existing track has the wrong version, fix the matched track through the supported workflow instead of accumulating duplicates. Don't touch unrelated tracks. Re-run the reconciliation and require no additional upload when both intended tracks are present.
4. **Verify playback with the intended audience access.** Open the actual video, select each intended language, and look for the marker near five seconds. Track metadata alone cannot prove which file or cue text is served. For platforms without separate uploaded tracks, don't pretend the scheduler or embedded captions can provide selectable locale tracks; confirm the actual destination's capabilities.

[OpenPost #620](https://github.com/getopenpost/openpost/issues/620) requests precisely this kind of per-destination reconciliation and was open when checked. The example is fictional and no destination upload, API call or TubeText run was performed. TubeText can supply source transcripts for supported media; the guide does not imply it translates these tracks or uploads them into either platform.
