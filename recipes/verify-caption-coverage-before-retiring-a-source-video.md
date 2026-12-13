# Verify caption coverage before retiring a source video

“No captions found” is only as reliable as the inspection behind it. If a tool checked a few windows, the result says nothing about the gaps. A video can also carry captions inside the video stream without listing a separate subtitle track. [FFmpeg frame documentation](https://www.ffmpeg.org/doxygen/trunk/group__lavu__frame.html).

| What you found | What you can conclude |
| --- | --- |
| No captions in the windows you actually inspected | Nothing was observed there; coverage elsewhere is unknown. |
| A verified cue inside the video stream | The source contains captions; completeness and delivery preservation are separate. |
| Decode failed, media type unsupported or a sidecar unavailable | Unknown for the affected source or signal. |
| Complete relevant inspection on the exact source revision found no captions of the supported types | Record the inspected scope. This is not authorization to delete the source. |

For a fictional 12-minute master, an important cue appears at 11:05. A successful inspection that ends at minute 10 cannot rule it out. Adding an end sample could catch that cue and still miss another that falls between samples. [An issue in the zaentrum schemas project](https://github.com/zaentrum/schemas/issues/6) describes examples of both gaps; these are the reporter's findings, not a reproduced benchmark.

Keep the original while coverage is unknown. Log the actual inspected ranges, exact source revision, caption types covered and anything unsupported. Track in-band captions, selectable tracks, separate caption files and text burned into frames separately.

If captions matter, check the authorized delivery copy in its intended player. Verify the same edit, language and track role; seek to known cues, including any short late cues, and confirm timing and meaningful non-speech information. Preserve the approved caption asset. An automatically generated speech transcript does not prove that the original captions survived. Source retirement remains a separate decision under your retention policy.

This is a static review checklist. It does not run a decoder, certify accessibility or approve any deletion.
