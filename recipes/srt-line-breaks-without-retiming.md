# Fix awkward subtitle line breaks without changing when captions appear

If a subtitle breaks in the middle of a name or phrase, fix the line break **inside the same cue**. That changes how the text wraps, not when the subtitle starts or ends. Splitting one cue into two timed events is a different job and needs an audio check.

## Worked example (fictional SRT)

Before:

```srt
12
00:00:08,400 --> 00:00:12,400
Before exporting, open the
subtitle settings.
```

After:

```srt
12
00:00:08,400 --> 00:00:12,400
Before exporting,
open the subtitle settings.
```

The words, order and four-second display window are identical. The new break keeps the verb phrase together. There is no blank line between the two lines of caption text; a blank line separates SRT cue blocks.

## When wrapping is not enough

- If both lines still overflow, try a different break and preview the actual font and screen size. Don't assume text of a fixed character count always fits. Use the delivery platform’s rules where provided; [Netflix’s timed-text guide](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617-Timed-Text-Style-Guide-General-Requirements) is one example, not a universal SRT requirement.
- Rewrapping doesn't give the viewer any extra reading time. If the text is too fast even with a natural wrap, flag it for a separate shortening or retiming pass against the audio.
- Keep the original subtitle file. For a wrapping-only edit, compare the cue count, start/end times and text after normalizing only line breaks. Preview an affected cue in the actual player before delivery.

Use an authorized source caption file if you already have it. [TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) documents optional SRT output for supported YouTube videos; wrapping and QA are downstream steps, not a claimed editor feature. Check [pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before running. No video or Actor was run for this example.
