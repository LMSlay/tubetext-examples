# Verify subtitle translation cache reuse without changing cue order

Open a video, translate the secondary subtitles, close the player, and open the same video again. Check both the subtitles you see and the number of translation requests. Matching text alone cannot tell you whether the second open paid to translate it again.

## Set up a small regression fixture

- Use a copy of an authorized subtitle track. Pick three cues at different times, with two cues that contain identical source text. Give each cue a stable ID or an index scoped to that exact track revision.
- Return the mock translation results in reverse order. Keep the original cue times, IDs and primary track unchanged. Reassemble by cue identity and source order, never by response order or subtitle text.
- Count translation requests at the worker or provider boundary. A playback request and a translation request are different signals. Save the completed result, restart the player, then verify that the same source revision, target language and translation settings load the same result with **zero** new translation requests. Check the two tracks separately in the player.

## Test invalidation and partial results

Change one input at a time: primary track, source revision, target language, or a setting that changes the translation. Expect a miss for the affected key, and confirm that a still-valid earlier key still opens from cache. A file path or video title alone cannot identify the source revision.

Make one translation batch omit a cue. It must not be stored as a completed result. The UI can show a partial result if it marks it clearly, but a later retry must be able to recover the missing cue without reordering the rest. Also test duplicate and unknown IDs in your implementation before accepting a batch.

This checklist is based on the requested player workflow in [Fresa #24](https://github.com/blackSnack/Fresa/issues/24). Ten checks used a synthetic cue list, reversed responses and an in-memory cache. They did not test disk persistence, a real player, a translation provider, or billing. Those require the close-and-reopen and request-counter checks above.
