# Verify an Oral History as Data transcript after importing its CSV

A transcript can look right on the page and still send a reader to the wrong recording or to a sentence that was cut out. Check what a reader actually gets before publishing the collection.

[Oral History as Data's transcript guide](https://oralhistoryasdata.github.io/docs/content/prepare-content/transcript-preparation-overview.html) explains the CSV format. The filename stem matches the item's metadata `objectid`. Only `words` is required; `speaker`, `tags`, and `timestamp` are optional. Add timestamps only if you can check them against the media the site will play.

## Two fictional rows for a preview

If the metadata object ID is `demo_interview_01`, name this file `demo_interview_01.csv`. The words and times below are fictional; they don't describe any real recording.

```csv
words,timestamp
"We opened the workshop in spring, before the rain.",00:12
"The first repair took all afternoon.",01:04
```

## Check the page, then check playback

1. **Match all three versions.** Confirm the metadata ID, the CSV it loads, and the exact recording edit it plays. A matching filename links the transcript to a record; it does not prove the media behind that record is the right cut.
2. **Check the text first.** Open the preview as a reader. Compare the first and last entries with the approved transcript. Check that punctuation such as the comma stayed inside the same CSV field. If using speakers or topic tags, verify them against reviewed labels; don't guess missing attribution.
3. **Click at least two timestamps.** Pick identifiable lines near the beginning and end, and on either side of any known cut. Play enough after each click to hear the line. If the first timestamp is right and the later one is wrong, don't fix both by guessing a single offset. Check the edit and its clock.
4. **Treat text-only as a separate result.** If the words are approved and the timestamp evidence is missing, keep the approved text without unverified times, if text-only publication is permitted. If click-to-play is required, keep that item in preview until the recording and timestamps match.
5. **Check permission for both artifacts.** Permission to keep or transcribe a recording isn't automatically permission to publish the transcript, voice, or identifying metadata. Keep the approved master and check what the audience can actually access.

Reuse an existing approved transcript. If an authorized recording truly has no usable text, [TubeText's podcast and video Actor](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) lists timed transcript outputs for supported sources; treat those as drafts. This example is not an OHD import test and does not claim that TubeText produces OHD-ready CSVs or verifies publication permissions.
