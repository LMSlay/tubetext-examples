# Rebase subtitles when joining noncontiguous video clips

A subtitle file follows one specific recording and timeline. If you cut pieces from that recording and join them, the original cue times won't match the new video. You can reuse existing timed captions instead of transcribing again if you know the exact source revision and cut ranges. This method is for 1× hard cuts only, without fades, overlaps on the output timeline, speed changes, or per-clip offsets.

## Keep an explicit cut list

Record the source media ID and revision, the subtitle language, and each kept start and exclusive end in milliseconds, in **output order**. Use actual cut boundaries from the final exported edit; frame-aligned boundaries can differ from requested decimals. Keep the original subtitle file separately. Do not use captions from another recording or audio version.

For each kept source range `[a,b)`, its output start is the sum of durations of the earlier kept ranges. For each source cue `[s,e)`, compute:

```text
lo = max(s, a)
hi = min(e, b)
if hi > lo:
    cue_start = output_start + lo - a
    cue_end   = output_start + hi - a
```

Keep the cue text and line breaks. A cue crossing a cut is clipped. A cue that only touches a boundary is omitted for that range. A cue from a repeated source region appears again on the later output segment. Validate `b > a` and `e > s`, sort resulting cues by output time, and renumber SRT entries. Don't copy a page, frame, or chunk number in place of a timestamp.

## Check an example

Join `[60,74)` and `[302,313)` seconds. The second segment starts at 14 seconds in the new cut, so the original cue `[303,304.5)` becomes `[15,16.5)`. A cue `[73.5,74.8)` is clipped to `[13.5,14)`. A cue `[100,102)` disappears. A cue crossing the start of the second segment appears only for its retained portion.

## Verify before burning in

- The example's output duration is 25 seconds. No cue should start before zero, end beyond the export or have zero duration. Keep enough precision for your video/export format.
- Preview captions just before and after each splice and near the final line. A correctly rebased cue can still be unreadable, obscured, or omitted by the rendering setup.
- Make an editable subtitle file first; then check the rendered export separately if you burn captions into the picture. Avoid replacing the original full-length captions.

Start from authorized original captions or an existing [TubeText transcript export](https://apify.com/tubetext/youtube-transcript-fast/api). This is a static timeline example, not a live export, new integration, or claim that TubeText edits or burns in subtitles. The [Digital Samba issue](https://github.com/digitalsamba/agent-video-toolkit/issues/311) is a real example of the problem; the [WebVTT spec](https://www.w3.org/TR/webvtt1/) documents timed cues.
