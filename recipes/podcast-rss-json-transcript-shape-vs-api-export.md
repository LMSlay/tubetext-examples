# Check the JSON inside a podcast transcript link before wiring up search and seek

An API export and a publisher's transcript can both be JSON and still be different documents. If your podcast player's search index is empty after a successful download, check the shape before rerunning speech recognition.

## Start with one episode you can play

Read the episode item's `podcast:transcript` links from the feed. Match the XML namespace, not just the prefix. The [Podcasting 2.0 transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) permits multiple links and declares their MIME type; neither an HTTP 200 nor `application/json` confirms the playback data your app expects. Use a known episode and select a track in the intended language.

Compare these **fictional** responses, both valid JSON:

```json
{"version":"1.0.0","segments":[{"startTime":12.75,"endTime":15.0,"body":"Close the east gate."}]}
```

```json
[{"status":"ok","title":"Night watch","transcript":"Close the east gate."}]
```

The first follows the [Podcast Namespace JSON example shape](https://github.com/Podcastindex-org/podcast-namespace/blob/main/docs/examples/transcripts/transcripts.md#json) and carries a seek point at 12.75 seconds. The second can populate a text-search result but supplies no sentence seek point. Renaming the file or setting `rel="captions"` does not convert it. Don't silently set the missing timestamp to zero.

## Give the importer three separate outcomes

1. **Timed transcript:** For a supported JSON shape, validate that a segment has usable text and a finite, nonnegative start in seconds. If the end is present, it must not be before the start; don't invent duration when absent. Accept SRT or VTT through the appropriate parser instead.
2. **Text only:** Index usable text if your app supports it, but disable the cue-level jump. Keep the source type visible rather than passing text through the timed parser.
3. **Unsupported or unavailable:** Store a reason such as unknown schema or fetch failure. Try another publisher-supplied track for the same episode before considering a transcription job.

To spot incorrect time units, search the fictional example for “east gate,” tap it, and expect your playback adapter to request 12.75 seconds (12,750 ms only if the player uses milliseconds). On real media, check one early and one late cue against the audio your app will actually play. This separates a correct parser from a transcript that describes a different edit.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a paid generation option for supported, authorized public RSS or Apple Podcasts audio lacking a usable transcript. The listing documents optional SRT and WebVTT. A dataset JSON export is not a published Podcast Namespace JSON transcript; if you need that format, map and validate it separately, or import the supported subtitle output. Check the [current event prices](https://apify.com/tubetext/podcast-transcript/pricing) before generating. The examples above are static fixtures, not an Actor run or a player-compatibility test.
