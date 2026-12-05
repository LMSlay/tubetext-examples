# A clickable Apple Podcasts timed link isn't a transcript cue

Use a transcript to locate a mention, then add the destination and the time through a supported publishing surface. A line in SRT or WebVTT does not, by itself, create a link on Apple Podcasts.

[Apple’s timed links guide](https://podcasters.apple.com/support/5536-links-on-apple-podcasts) documents creator-supplied links to supported Apple services, including Apple Podcasts. You can provide the timestamp and hyperlinked text in the episode description, or have a supporting host supply it through the RSS `podcast:chapters` tag. Don't assume a generic external URL in the transcript becomes a timed link. An editable transcript, a chapter marker, and a timed destination are [separate parts of your publication](podcast-chapters-vs-transcript-cues.md).

## Fictional cross-promotion check

1. A rough transcript puts the mention of a second show at **12:14**. The approved audio puts it at **12:44** after an edit. Listen to the released episode and use **12:44**, not the draft timestamp.
2. Verify whether listeners should land on the second show's page or the specific episode being mentioned. In the published episode description, use actual hyperlinked text for that destination with the confirmed timestamp. A transcript file with the same text is not the publishing step.
3. Open the released episode in Apple Podcasts. Look for the link around the mention and in **From This Episode** when it appears. Check both when it appears and where it opens. Do not assume the host's preview, the transcript file, or a timestamp in a different player proves this worked.

Apple also describes separate, automatically detected podcast links for eligible English-language shows and supported software. A missing auto-link doesn't prove the mention was absent or that the transcript needs regenerating. Private RSS feeds aren't processed for this catalog feature.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can supply a draft timestamp for supported public audio. It doesn't edit Apple Podcasts descriptions, write those RSS links, or verify published taps. This is a static example; no show was edited and no Actor was run.
