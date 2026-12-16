# Verify caption presets across project resolutions

A named caption preset should keep the intended appearance when exported through different entry points. Copying pixel values from one project into another can make a caption too large or place it outside the intended region.

1. Prepare two vertical projects with different frame heights, such as 1080 and 1920 pixels. Use identical approved cue text and timing and one custom font available to both renderers. Apply the same named preset via the command line and via the integration being tested, without substituting hand-entered pixel values.
2. Within each resolution, compare the applied style and confirm the text, timing, and original font are unchanged. Across resolutions, compare font size and outline thickness as fractions of frame height if the preset is designed to scale that way. Define the tolerance for integer rounding before checking. Verify color, anchor and safe-area placement separately; line wrapping may legitimately change with available width.
3. Render frames from the same cue, including its longest line. Check actual glyph shape, clipping, highlight contrast, and position against the player controls and safe area. An equal saved style does not prove the intended font loaded or that the render fits.
4. If one entry point differs, record the project dimensions, preset name, entry point, and observed output. Preserve the approved captions. Fix preset application before copying another project's absolute values or replacing the transcript.

[TandemCut #148](https://github.com/OnurrUgur/tandemcut/issues/148) describes a demo where the CLI scaled a named preset while the MCP path relied on hand-entered values. This checklist is a static reference, not a release claim or a report of actual renders.

*TubeText*
