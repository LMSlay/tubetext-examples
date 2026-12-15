# Verify caption burn-in for audio-only input

A burned-in caption is part of a video frame. An MP4 filename or a successful job status does not prove that a video stream, let alone a visible caption, was produced. If the source is audio-only, the workflow must either use an approved visual background or deliver a clearly labeled audio-and-sidecar result instead.

[MOSS-Transcribe-Diarize issue #67](https://github.com/OpenMOSS/MOSS-Transcribe-Diarize/issues/67) reports an audio-only input with burn-in selected producing an audio-only MP4 despite a success indication. The reporter describes checking the streams. This guide does not reproduce the behavior, infer the root cause, or confirm a fix.

## Keep output modes separate

1. Inspect the input streams. Record the source revision, intended audio track, intended captions, and whether the input has actual video rather than cover art attached as a still image.
2. Decide which result was requested: a subtitle sidecar for a compatible player, captions embedded as a selectable track, or captions rendered into video frames. If audio-only burn-in is unsupported, report that before spending. Creating video from a static background is a separate output choice: agree on the background, dimensions and use permissions.
3. Inspect the exact output. For burn-in, check it has both the expected video and, when requested, the intended audio track. Inspect frames at a moment inside a known cue, a moment between cues, and near the end. Disable selectable caption overlays to make sure the observed text is actually in the pixels.
4. Verify what the recipient receives. The preview may still overlay the original subtitle file while the final export is blank. Open the delivered revision without any local sidecar loaded and check the expected words, the corresponding speech, and timing. Compare overall duration to the source; don't approve a partial result as complete.
5. Keep valid sidecar/transcription output if the video render fails, when retention rules permit. Diagnose the rendering or packaging problem before re-running transcription. Count retry charges only from actual usage evidence.

## Synthetic acceptance cases

These fixtures model decisions; no actual media or renderer was run.

| Fixture | Expected result |
| --- | --- |
| Audio-only input requests a sidecar and exact cues are delivered | Accept as audio plus sidecar, not burned video |
| Audio-only burn-in is unsupported, with no approved background | Stop the burn-in request explicitly |
| Audio-only input with approved background yields video and expected visible cues | Accept after checking timing and audio |
| File ends in MP4 but contains only audio | Fail the burn-in check |
| Container includes only a cover image, not an exported moving stream | Do not treat the cover as captioned video |
| File has a video stream but nothing visible at an expected cue | Hold the render; check the exact cue and mode |
| Text appears only while selectable captions are enabled | Do not label it burned-in |
| Captions show in the editor preview but not in delivered playback | Hold the delivered revision |
| Visible caption matches but the audio track is the wrong language | Hold the deliverable and verify track identity |
| Frames show cues but captioning is out of sync with audio | Review timing before approval |
| Final portion of media is truncated | Hold the export even if the first cue passes |
| Render failed but a valid approved subtitle file already exists | Keep the file; retry only the authorized render |

Record the source revision, output mode, stream inventory, verified cue times, and exact exported file. A passing burn-in check needs visible text in the delivered frames, not just usable text in another file.
