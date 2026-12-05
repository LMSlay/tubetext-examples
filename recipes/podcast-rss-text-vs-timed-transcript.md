# Check that a podcast captions link actually contains timecodes

A podcast episode can have a readable transcript and still lack working captions. Before retranscribing, check what the declared captions URL actually serves.

1. Match the intended RSS item, enclosure version and language. For each [`podcast:transcript` tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript), record its URL, declared MIME type and whether it says `rel="captions"`. That relation tells a consumer to expect timecodes. It does not generate them.
2. For a public or publisher-authorized URL, inspect the returned body. For a declared WebVTT file, look for the `WEBVTT` header and parse a few start/end cue pairs; check one against playback. A success status or a `.vtt` filename isn't proof that the body is valid timed text.
3. If the body is plain prose, preserve it as the readable transcript and fix the timed link or file separately. Reuse a verified timed export for the same audio when available. Don't add artificial timestamps or change a file's extension to make it look timed.

**Synthetic example:** The English transcript link returns a readable paragraph, but the English captions link declares `text/vtt` and returns the same paragraph. Keep the English transcript. Replace the second link or its file with real cues before assessing player compatibility. This is a file or publication problem, not proof the spoken content needs another transcription run.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents timestamps and optional SRT output. It does not host or repair the RSS link, and the destination app still needs to support whatever timed format is supplied. TubeText Labs maintains the Actor. This is a static checklist, not a player or Actor run.
