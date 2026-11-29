# Add a missing subtitle cue without overwriting the original transcript

If you hear words that are missing from automatic transcription, keep the original transcript and make the correction in a separate subtitle export. Record what you heard, where you heard it, and which video edit you reviewed. That lets the next reviewer distinguish a manual correction from speech the model returned.

## A worked example

Your source recording has a clip from `00:10.000` to `00:16.000`. In edit v2, that clip begins at `00:30.000` and plays at normal speed. You listen to the source and hear “Press save now” from `00:12.200` to `00:13.400`. The draft missed it.

For that particular clip occurrence, the review range is `00:32.200–00:33.400` in the edited video. At normal speed, subtract the source clip start and add the edit's clip start. If the clip also appears elsewhere, choose the occurrence you actually reviewed; do not insert the line at both automatically.

In the **review copy** of the WebVTT file, insert this block between cues in start-time order. Check that you are not overwriting or unintentionally overlapping existing dialogue.

```vtt
manual-001
00:00:32.200 --> 00:00:33.400
Press save now.
```

Keep a separate correction record alongside the draft and export:

| Field | Example |
| --- | --- |
| Source and range | `camera-a-original.mov`, 00:12.200–00:13.400 |
| Edit and occurrence | v2, clip occurrence 3, 00:32.200–00:33.400 |
| Original transcript | `draft-v1.vtt`, kept unchanged |
| Change | Inserted `manual-001`; text and time range chosen by a listener |
| Review | Replayed the target range and neighboring cues in the v2 export |

If the line crosses a cut, has unclear wording, or comes from a speed-adjusted clip, inspect the edited playback rather than using the example's offset. If the video edit changes, check the correction against the new version before reusing it. Keep the record separate from displayed subtitle text, whether the editor preserves WebVTT cue IDs or strips them.

- [WebVTT specification: cue identifiers and timings](https://www.w3.org/TR/webvtt1/#webvtt-cue-block)
- [Related: trim WebVTT cues to a clip's boundaries](webvtt-trim-to-clip-boundaries.md)

This is a synthetic workflow example, not an Actor run or a test in Final Cut. If you need a first speech draft for a public video you are authorized to use, see [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) for available outputs and pricing. The manual change and playback check are separate steps.
