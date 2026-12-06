# A chapter is in your podcast JSON but not in the player menu

I maintain TubeText. This is a static Podcasting 2.0 example, not a test of a particular player.

If a marker is present in the episode's chapter JSON but isn't a jump point, check its `toc` field before regenerating timestamps or buying another transcription. The [Podcasting 2.0 JSON chapter spec](https://podcasting2.org/docs/podcast-namespace/examples/chapters/jsonChapters) uses `toc: false` for a metadata-only marker. It isn't intended for the visible table of contents or jump controls. That differs from an absent time or an out-of-date chapter file.

```json
{
  "version": "1.2.0",
  "chapters": [
    { "startTime": 0, "title": "Opening" },
    { "startTime": 185.25, "title": "Room tone note", "toc": false },
    { "startTime": 310, "title": "Interview" }
  ]
}
```

On a player following this field, the 185.25-second marker won't have a menu item, but the 0- and 310-second chapters are eligible to appear. A transcript can still have a caption at 185.25 seconds: its visibility doesn't change the chapter flag.

1. Find the episode's [`<podcast:chapters>` link](https://podcasting2.org/docs/podcast-namespace/tags/chapters) in the public RSS and read the linked JSON. Make sure it's the exact episode and that timestamps use the released audio's clock.
2. If the flag is `false` and this marker is meant as a normal chapter, set it to `true` or omit it in the source you control. If it is metadata-only by design, leave it alone.
3. Check the corrected public JSON and then test the menu in your target app. If the flag is already true or absent, verify the app uses that RSS chapter source and has fetched the revised file. Don't infer compatibility or an exact refresh time from the spec.

Use an existing timed transcript to draft genuinely missing markers. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can supply timestamps and SRT for supported episodes; it doesn't set `toc`, publish chapter files, or update a player. For a different symptom, see [how chapter sources and transcript cues differ](podcast-chapters-vs-transcript-cues.md).
