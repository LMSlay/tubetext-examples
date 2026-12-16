# Check burned caption size in the deployed render

A configured font size is not the height of the letters in the finished video. Build, font fallback and scaling can make the same setting look different on different renders. Check the exact export users will see.

1. Choose approved test cues with a short line, two lines, and characters that expose an incorrect font fallback. Render through the actual deployed build and presets. Include landscape and portrait if both ship. Record the renderer version, applicable font settings and output dimensions, and save the same cue frames from the reference and candidate exports.
2. At each known cue time, measure the visible ink bounds in pixels on a frame at its original export dimensions. Be consistent about whether the measurement includes the stroke, shadow or only glyphs. For two lines, check both individual glyph height and total block height. Use a placement-specific approved range; do not convert an editor's font-size value directly to physical video pixels.
3. Check that both lines stay within the intended viewing area, with no overlapping interface or cropped letters. Play the result at the intended viewing size. Correct dimensions do not guarantee legibility if contrast, wrapping or timing makes the text hard to read.
4. When a build differs, compare exact builds and font selection before adjusting global size. Keep the approved text and timing. If you change font configuration or rendering, rerun the affected layouts on their target environments; a fix in one container does not prove portability.

| Synthetic observation | Review decision |
| --- | --- |
| Configured size 40, measured glyphs 10 px below this layout's approved minimum | Fail the export-size check. |
| First line is readable but the second falls outside the safe area | Fail the placement check. |
| Width and height match the reference, but a fallback drops accented glyphs | Fail content/legibility review. |
| Bounds, contrast, wrapping and playback are acceptable | Pass the sampled scenes for that exact preset. |

[facet #153](https://github.com/kayiik/facet/issues/153) reports smaller caption ink in a pinned FFmpeg build and an environment-specific result. This checklist is static: it does not reproduce the report or prescribe a universal font fix or minimum pixel height.
