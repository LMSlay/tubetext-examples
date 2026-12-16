# Verify a transcript panel in short and landscape viewports

An empty-looking cue list does not necessarily mean the captions failed to load. Keep the same approved track and check whether the panel actually has space to show it.

1. Use an authorized fixture with enough cues to require scrolling. Confirm track identity, cue count and one known cue in a tall desktop window. Repeat with the same media and track in portrait mobile, short desktop, and landscape mobile layouts. Useful starting sizes are 1400×900, 390×700, 1024×500, and 700×390 logical pixels.
2. When no cues are visible, compare the parsed or loaded cue count with the list's measured height. A loaded track in a zero-height list is a layout failure. A list with nonzero height can still be unusable: verify that at least one cue is visible and can be reached without losing essential controls.
3. Play across several cue changes and seek to a cue below the fold. If follow-playback is enabled, verify that the cue list scrolls within itself without moving the outer panel or hiding the track selector and editing controls. Repeat after resizing while playing.
4. Use the keyboard and touch controls in the actual delivery browser. Verify focus stays visible, manual scrolling remains possible, and controls can still be reached. If follow-playback is optional, test both settings. Keep the approved transcript intact; fix layout or navigation before considering a new transcription.

[BYU yvideo-py #710](https://github.com/BYU-ODH/yvideo-py/issues/710) reports a loaded list collapsing at short viewport heights and an outer wrapper moving during cue changes. This static checklist does not independently reproduce the browser behavior or claim a released fix.

*TubeText*
