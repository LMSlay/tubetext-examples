# Map isolated podcast speaker tracks onto the published episode clock

Transcribing individual interview tracks can make speaker review easier, particularly when guests overlap or use different languages. But the tracks' timestamps are not automatically the timestamps listeners see after the editor removes a passage, inserts an introduction, or publishes a different audio edition.

## 1. Preserve each layer

- **Source evidence:** keep the authorized source track ID, recording version, verified participant assignment and original timestamp interval. A track label is evidence about its assigned participant, not proof that every word on that track was spoken by them; bleed and overlapping voices still require review.
- **Edit evidence:** record how each track aligns to a common recording clock, and preserve the approved edit decisions. If there is resampling, speed change, a duplicate excerpt or an unknown offset, a simple additive mapping is insufficient.
- **Publication evidence:** identify the particular final media version (for example, asset ID plus checksum, edition and duration), the final timing of the approved utterance, and the chapter title approved by the editor. Keep earlier versions separately.

The [TubeText Podcast Transcript input schema](https://apify.com/tubetext/podcast-transcript/input-schema) describes RSS, Apple Podcasts and direct audio links. It documents optional `includeSegments` with second-based start/duration, `includeSrt` and `includeVtt` (off by default); timestamped text defaults on. Optional `speakerLabels` is a beta estimate based on text and dialogue patterns, not acoustic speaker verification. It may assign only one label to a sentence with multiple speakers. An existing publisher-approved transcript tied to the exact final media may be a better starting source than a fresh transcription. Use only audio and transcripts that you are authorized to process.

## 2. Worked time-map example (fictional episode)

Assume an 1,860-second master recording. Host track H starts at master time zero; guest track G starts three seconds later. The editor inserts 10 seconds of introduction before the recording and removes two master-clock intervals: [120, 150) and [360, 375). There are no speed changes or rearrangements in this example.

The final audio is 1,825 seconds (30:25). For a retained master time, add the 10-second introduction and subtract only the duration of cuts before that time. For a guest-track timestamp first add the verified three-second offset. Treat each cut as a half-open interval: its start is removed and its end resumes the retained recording.

| Source | Source time | Master time | Final time | Result |
| --- | ---: | ---: | ---: | --- |
| H | 0 | 0 | 10 | Source beginning, not chapter zero |
| H | 120 | 120 | — | Removed |
| H | 150 | 150 | 130 | First retained instant after the cut |
| G | 597 | 600 | 565 | Retained |
| H | 1,250 | 1,250 | 1,215 | Retained |
| H | 118–122 | 118–122 | Review | Crosses the edit boundary |

A guest segment at local 595–604 maps to final 563–572 seconds, and a host segment at master 601–605 maps to final 566–570. Their overlap is real in these fictional data. Preserve both intervals and review the final mix before approving speaker attribution or a quotation. Do not force one speaker label onto all content in a mixed sentence.

## 3. Draft chapters only for the reviewed final version

Suppose the editorial review confirms topic boundaries at final 0, 565 and 1,215 seconds. An illustrative [Podcast Namespace JSON chapters](https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/examples/chapters/jsonChapters.md) file is:

```json
{
  "version": "1.2.0",
  "chapters": [
    {"startTime": 0, "title": "Introduction"},
    {"startTime": 565, "title": "Interview Method"},
    {"startTime": 1215, "title": "Closing Discussion"}
  ]
}
```

Start times are seconds in the final audio, not recording timecodes. The example titles are invented. Use the release version the listener will receive, and verify each chapter jump in that player. [Apple's chapter guide](https://podcasters.apple.com/support/5482-using-chapters-on-apple-podcasts) describes author-provided chapters via description, RSS or file metadata, and English-only automatic chapter creation for eligible full and bonus episodes. Its editorial guidelines cover duration, title length and starting at zero. Verify what the actual player supports rather than assuming an automatic chapter is available in every language.

For a multilingual segment, preserve the recorded language expectation, model-detected language and human-reviewed text as separate values. For example, expected Galician but detected Portuguese should remain a review item, not be silently relabeled or translated. A chapter title should accurately describe its subject in the intended audience language rather than reproduce a plausible but unverified model guess.

## 4. Release checks

1. Reject an automated citation or chapter derived from a deleted passage. Review a sentence crossing an edit before splitting or linking it.
2. Confirm the chapter starts are in ascending order within final duration, and that the intended section is actually audible there.
3. Review participant names, technical words and language changes against the authorized track or approved source; preserve unresolved overlaps.
4. Recheck after late edits and after the host finishes processing replacement audio. The same episode URL is not proof the previously reviewed media is still served.
5. Treat free, subscriber and dynamically inserted audio as separate timing contexts where relevant. [Apple's transcript documentation](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) notes limitations when inserted audio changes; do not promise one timestamp list is correct across versions.
6. Keep exportable source segments and subtitles, reviewed text, chapter manifest, and the media/version linkage for handoff. A successful upload alone does not demonstrate correct chapter playback.

Ten local static checks validated the fictional time mapping and overlap, deletion, and duration boundaries. No actual audio was downloaded, transcribed, edited or published, and no Actor was run. This guide describes a downstream editorial workflow; TubeText does not claim to align multiple tracks or generate a verified chapter release automatically.
