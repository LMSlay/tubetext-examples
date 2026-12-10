# Fix native WebVTT caption contrast without re-exporting the file

If the captions appear at the correct times but are hard to read over a bright shot, first identify what draws them. A browser can render a WebVTT track over the video, a custom player can draw its own HTML overlay, and burned-in subtitles are already part of the picture. A rule for one of these surfaces does not necessarily affect the others.

## Test the right surface

- **Native track:** While the cue is visible, try changing its foreground and background with `video::cue` in the page stylesheet.
- **Custom overlay:** Inspect the actual DOM element drawing the caption. Apply the test rule to that element rather than assuming it uses `::cue`.
- **Burned in:** Turn off the subtitle track. If the text still appears in the footage itself, changing the track or the page stylesheet will not restyle those pixels.

For a native track, try this temporary high-contrast rule:

```css
video::cue {
  color: white;
  background-color: black;
}
```

Pause on the same cue over a light shot and then a dark one. Keep the cue text and timing unchanged so you can see whether the style solved the problem. The [WebVTT specification](https://www.w3.org/TR/webvtt1/#the-cue-pseudo-element) defines which CSS properties apply to native cues. If a property such as `margin` has no effect, that does not mean the track failed to load.

Check the actual playback surface you ship. Browser or OS caption preferences and an embedded player's own rendering may change the result. A browser-compatibility badge for the selector cannot verify your particular player, full-screen mode, or an in-app browser.

This is a static troubleshooting example, not a tested player integration. If you only have a public source video and no track text, the [YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast) can supply transcript text for the next step. Styling cannot recover words or timestamps that are absent from the input.
