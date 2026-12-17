# Verify cross-cue transcript search without losing the original seek time

A transcript can play correctly but miss a phrase in search if inline clock stamps split it. Keep the source captions unchanged. Build a separate searchable text view and preserve its mapping to the original timed cues.

## Synthetic fixture

The bracketed leading values here are timestamp markers in a known source format, not a general rule for every source:

```text
[0:00:12] We approved the coastal
[0:00:14] flood warning overhaul [7:30 p.m.].
[0:00:18] Next is the budget.
```

Store each parsed cue with the media ID and revision, original cue ID or ordinal, and the original start time in milliseconds. Keep an immutable copy of the source. In the derived search view, remove only the recognized timestamp prefixes, then join consecutive lines from this same transcript with one space. Retain character spans in the **derived** search text that point to their source cue IDs.

The query **coastal flood warning** should find one match in this fixture, spanning the 12,000 ms and 14,000 ms cues. Show both in the excerpt if useful, but clicking the phrase should request the first contributing cue at 12,000 ms rather than 14,000 ms. The text **[7:30 p.m.]** is spoken content here; it must survive. The index's tokens, normalization and offsets can differ from the displayed text, so verify the mapping rather than counting characters in the raw file.

## Check the real delivery path

1. Run a cross-cue phrase query and a same-cue control. Add a negative control split between different videos: the index must not glue separate media into a match.
2. Verify the matching cue IDs in the response, then click the result in the player. Confirm it selects the correct media revision, seeks to the original cue, and plays the start of the phrase. Record requested and actual seek separately if playback snaps to a nearby keyframe.
3. Check the displayed excerpt for bracketed spoken times, punctuation and names. Test a unrecognized or malformed prefix: flag it rather than stripping arbitrary bracketed text.
4. Rebuild a small set from retained originals, not from already-cleaned text. Repeat the rebuild and verify identical results. If other records store raw character offsets, rebuild or remap those references before switching versions; a successful search reindex does not fix those offsets.
5. If you need to suppress phrase matches across long pauses or speaker changes, set an explicit rule and add positive and negative tests. Do not silently flatten separate documents.

If the words and timing already exist, check parsing, indexing and seeking before paying to transcribe again. This is a static fixture, not a test of the project's migration or the TubeText runtime. TubeText can supply source transcript material where its existing tools support that source; it does not perform the indexing or player validation shown here.

[Open Navigator #4305](https://github.com/getcommunityone/open-navigator/issues/4305) documents this failure mode. A parsing fix was reported merged, but the issue was reopened for existing records; the fixture above is independent of that project.
