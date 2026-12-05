# Put a collapsible transcript below a video without losing its captions

Keep two outputs: the **timed caption track** for people watching the video and the **readable transcript** for people reading the page. A collapsed section is a way to present the transcript, not a replacement for the player's closed-caption track. [W3C's transcript guidance](https://www.w3.org/WAI/media/av/transcripts/) also explains when to add essential visual information to a reading copy.

## A two-cue example

Suppose the same caption starts at 00:05 and finishes at 00:09 over two cues. In the timed file, keep both cues and their boundaries. In the reading copy, join the sentence and optionally retain 00:05 as the reference time. Don't deduce punctuation, change a number, or invent a speaker from the cue boundary.

A small GitHub Markdown example, using [its documented collapsible-section markup](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/organizing-information-with-collapsed-sections):

```html
<details>
<summary>Read the video transcript</summary>

**00:05** Open the export menu and choose CSV.

</details>
```

On a web page you control, attach a WebVTT file to an HTML video player with a [text track](https://developer.mozilla.org/en-US/docs/Web/API/WebVTT_API). An embedded third-party player manages its own captions; adding text beneath the embed does not change what it renders. Check that the player still offers captions and that the text is reachable by keyboard. If a document exporter strips the disclosure element, keep a visible link to the reading copy outside it. For automatically imported captions, render the text safely as text, not raw HTML, and keep the original timecoded file available.

For supported and authorized public YouTube sources, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/input-schema) can return SRT or timestamped segments. Preserve those timings; convert to WebVTT separately if that is what the player requires. TubeText is an optional source of captions, not the document or player renderer. This is a synthetic markup example, not a browser test or an Actor run.
