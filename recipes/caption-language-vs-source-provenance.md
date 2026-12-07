# Tell the caption language apart from the language actually spoken

A catalog filter for “Portuguese subtitles” can correctly return two titles while only one of them has Portuguese audio. Use separate fields for caption language, selected audio language, and whether the cue text is a transcription or a translation.

[The HTML standard](https://html.spec.whatwg.org/multipage/media.html#the-track-element) defines `srclang` as the text track's language. The `subtitles` kind can contain either transcription or translation. Even `kind="captions"` describes how the track is used, not who made it or whether the licensed source permits redistribution.

## Same track label, different result

These are synthetic catalog records. The declared tracks can both look like this:

```html
<track kind="subtitles" srclang="pt" label="Português" src="pt.vtt">
```

| Title | Spoken audio (selected edition) | Publisher's track description or audio check | Store as |
| --- | --- | --- | --- |
| A | Portuguese | Verified Portuguese dialogue is rendered in Portuguese | Same-language captions |
| B | English | Verified English dialogue is rendered in Portuguese | Translated subtitles |
| C | Unknown | Only the Portuguese track tag is known | Portuguese subtitles; origin unknown |

1. Key the record by episode or video ID, audio edition or track, and caption track. A dub can change the audio language without changing either the title ID or the subtitle label.
2. Verify the selected audio and compare a matching dialogue cue. Prefer the publisher's explicit description of the track, especially for multilingual audio or an alternate edit. Keep unknown cases for review; do not infer track provenance or redistribution rights from a language code or a filename.
3. Filter for “has Portuguese text” using the caption language. Filter for “Portuguese speech with matching captions” using independently verified audio and track relationship. A subtitle-language filter alone will include B and C.

For eligible YouTube URLs, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) can export timed transcript text. Use it as an input to compare against the selected audio, not as evidence that a publisher supplied or licensed the result. If you're specifically comparing existing captions, check the documented AI fallback setting before running. This guide checks synthetic labels only; no video, browser player, or Actor was run.
