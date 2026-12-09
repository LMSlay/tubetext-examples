# Review a video credit at its actual playback size

A credit can be visible in a full-size export but illegible in a narrow embed, a GIF, or a mobile feed. A text detector reading the master doesn't establish that a viewer can read the published version.

## Check the surface that ships

| Fictional evidence near 00:04 | Finding |
| --- | --- |
| 1,080-pixel-wide master, 24-pixel rendered credit letters | The credit is present in the master. |
| Same shot shown 300 pixels wide, with no crop | A proportional scale would make the letters roughly 6.7 pixels high before compression. Readability still needs a visual check. |
| A feed crops the bottom of the clip | Width alone won't explain a missing credit. Check what part of the frame is visible. |

Check the shipped version at its normal display size, without zooming. Compare the beginning and end of the credit, and check it over the busiest background. Keep four observations separate: text present in the source, visible after cropping and overlays, legible at playback size, and shown long enough to read. Record the last two with an observed time span and target surface. Don't invent a universal pixel or duration requirement.

If only a low-resolution preview is available, report “not legible in this preview” rather than “credit missing.” Preserve the required credit in the authorized output; for an owned page, add actual text alongside the player when you can. [W3C's Images of Text explanation](https://www.w3.org/WAI/WCAG22/Understanding/images-of-text.html) explains why real text is easier to adapt. It is not a minimum font-size rule for this video example.

This is a paper check, not a render, accessibility audit, or Actor test. See also [checking a brief on-screen overlay](video-breakdown-brief-overlay-frame-sampling.md).
