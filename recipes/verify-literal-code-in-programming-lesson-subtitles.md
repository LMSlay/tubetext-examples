# Keep literal code visible in programming-lesson subtitles

When a lesson says “type `<b>`,” the brackets are part of the lesson. When an editor marks a cue bold, the tag is a formatting instruction. Check those two cases separately before publishing a WebVTT track.

| Approved source | Expected in the target player |
| --- | --- |
| `Use <b> for bold` | The three characters `<b>` are visible, not applied as formatting. |
| `x < y && y > z` | Both comparisons and both ampersands remain visible. |
| `Show &amp; exactly` | The literal five-character sequence `&amp;` is visible, not a single ampersand. |
| A cue with a deliberately assigned speaker or style | The intended annotation is preserved separately from literal code in the cue text. |

Use the same approved cue list for both formats. In WebVTT, escape literal text at the point where it becomes a cue payload. A raw `&amp;` from the lesson needs to become `&amp;amp;` in the file so one decoding pass shows the original text. Don't apply a blanket replacement to the entire file: cue IDs, timing arrows, and intentionally authored formatting are outside that operation.

Compare the parsed text and timestamps before and after export. Check that the SRT export didn't change as a side effect, then open both files in the actual delivery player. A text editor showing the correct file bytes doesn't prove the player renders the intended symbols.

[AI Mentor #1084](https://github.com/akash-gupta343/Ai_Mentor/issues/1084) reports this failure in coding-lesson cues. Ten synthetic string assertions checked literal round trips and unmodified timestamp text. They did not use a real caption parser, browser playback or the reported application's serializer.
