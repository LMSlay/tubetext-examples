# Verify captions stay visible when player controls hide

If a caption disappears with the play bar and returns when you move the pointer, check the player before replacing the transcript. A subtitle track can be selected while no caption is visible to the viewer.

## Reproduce with one approved cue

1. Use one short clip you are allowed to test. Attach an approved cue long enough to outlast the player's controls timeout, such as the WebVTT below if your player supports it. Start playback and explicitly select that track. Record the player/browser, display mode, track label and playback time.
2. During the **same active cue**, capture the video with controls visible, then let the controls disappear naturally. Capture again after the fade, before the cue ends. Bring the controls back and capture a third time, still before the cue ends. Restart with a longer cue if you missed that window. Record what appeared on the video, not just what the track menu said.
3. Let the cue end with CC still on. A blank picture after the cue ends is expected. Replay and turn CC off mid-cue; its absence is then expected. Repeat in fullscreen if you ship fullscreen playback. Use a real playback recording or timed screenshots if capture is permitted; a capture that excludes captions is not proof they were invisible on-screen.

```vtt
WEBVTT

00:00:02.000 --> 00:00:32.000
Caption visibility checkpoint
```

| What you observe | What to check next |
| --- | --- |
| The same active cue is visible in all three samples | It passed this controls transition in that display mode. |
| Visible → absent → visible; same cue active and CC selected | Investigate subtitle rendering or layout during the controls transition. Preserve the approved cue. |
| Wrong track, no active cue, or the cue already ended | Recheck track selection and timestamps before filing a display bug. |
| Track selected but no playback evidence | Not verified. The selected track or total cue count alone does not prove visibility. |

If the runtime exposes active cues, note their text and timing in each sample. If it does not, use the approved timing and playback clock to pick the observations; do not assume an empty API means no captions. A useful handoff includes the cue, three timestamps, viewer-visible evidence, track selection and whether fullscreen differed. If the cue is sound, re-exporting or retranscribing it does not fix a player that hides it.

Public example: [Amane #4](https://github.com/ZiPenOk/Amane/issues/4) reports a selected track remaining loaded while a subtitle layer disappears with the controls. The example here is a static QA procedure, not a reproduction in Amane or a verified player fix.
