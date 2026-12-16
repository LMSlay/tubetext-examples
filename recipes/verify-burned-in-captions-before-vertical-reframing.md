# Check for burned-in captions before turning a landscape video vertical

A video can have no subtitle track and still have subtitles baked into its pixels. Before adding larger captions to a 9:16 edit, compare the source, the reframed edit before adding text, and the final export.

1. Use an authorized original and keep a copy intact. Pick a few times when the old captions are visible, including the longest line and a shot where the subject or caption sits close to the crop boundary. Keep those times consistent across comparisons, accounting for any cuts.
2. Disable selectable captions in the player and inspect the source frames. Text still visible may be baked into the video; confirm it in a frame or a clean player without overlays. An empty subtitle-track list only rules out a selectable track, not text in the image.
3. Inspect the 9:16 edit **before** adding new text. Look for the entire old line, leftover letters, or edges of a caption box. If cropping hides them, check that it hasn't cut off faces, on-screen instructions or other essential content. If the old text cannot be removed safely, use a clean master if available rather than covering it up by default.
4. Check the final export at the same moments with selectable captions off and on. Look for repeated lines, partial captions, and captions hidden by the delivery player's controls. Keep the approved accessibility track when required; simply turning captions off isn't a fix for text baked into pixels.

[ffmpeg-skill #902](https://github.com/kajisho5/ffmpeg-skill/issues/902) reports a duplicate line after vertical reframing even though a check saw no subtitle track. Eight synthetic decision cases covered track-only false negatives, uncertain frames and harmful cropping. No actual video, FFmpeg command, renderer or caption-removal method was tested.
