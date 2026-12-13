# Verify subtitles are off at every stage of a clip export

A job can skip lyric recognition but still burn old lyrics into the video from a cached result. Verify the saved choice, the work performed, and what the viewer actually receives.

## Check three things separately

1. **The saved choice.** Use the normal submission path with optional lyrics explicitly off. Check the stored job setting after a retry or restart. Include an older request that leaves the setting out; it should retain the documented default, not silently switch to off.
2. **The optional work.** Check that the off job didn't start lyric recognition, including in retry paths. Use stage logs or counters scoped to the exact job, and verify they are populated with an on control. An empty log or a rendering flag alone doesn't prove the stage was skipped.
3. **The final artifact.** Start with an authorized fixture that already has cached lyrics and a distinct, unrelated title. Inspect the actual export for burned-in lyrics at known cue points, inventory embedded tracks, and check the files or links delivered with it. A sidecar present in the working directory isn't delivered unless it is actually included or linked. Keep the original audio, unrelated titles, and any required accessibility captions separate from the optional lyric setting.

| Fictional control | Expected outcome |
| --- | --- |
| Lyrics on; cue says “Silver moon” and the title says “Behind the scenes” | The intended lyric and title appear as expected |
| Lyrics off with old cached “Silver moon” cues | No optional recognition and no optional lyric text in delivered pixels, tracks, or sidecars; title remains |
| Same off job after retry | The saved off setting still applies to both stages |
| No setting on a legacy request | Its documented default still applies |

If the lyric words are already burned into the input video, an export toggle alone cannot remove them. Use a clean authorized source if one exists. Report the stage that failed rather than rerunning transcription or deleting other caption assets.

[Off-beat's API change](https://github.com/andr3eee1/off-beat/pull/236) illustrates the boundary: it persists the per-job setting and skips recognition, but that change alone did not wire the render step. This checklist isn't a test of the latest release or a guarantee about billing.
