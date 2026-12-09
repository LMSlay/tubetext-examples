# Review Hebrew and English in one WebVTT subtitle without reversing the text

In a mixed-language recording, a caption can contain the right words and times but place punctuation or an English term unexpectedly in the player. Check the recognition, timing and display separately. Do not reverse Hebrew letters in the transcript to make a screenshot look right.

### Fictional review cue

```vtt
WEBVTT

00:00:12.000 --> 00:00:15.000
&rlm;PDF הוא פורמט נפוץ.
```

The example means “PDF is a common format.” It intentionally starts with a Latin acronym even though the sentence is Hebrew. The initial right-to-left mark tells WebVTT to treat the line as right-to-left. The stored word order, speech, and cue times stay the same. The [WebVTT specification](https://www.w3.org/TR/webvtt1/) explains that the first strong directional character normally controls the line's base direction and documents the `&rlm;` and `&lrm;` escapes as overrides. Don't add them to lines that already display correctly.

1. **Words:** Have a reviewer who understands both languages check an actual language switch, a name and a number against the authorized audio. A wrong word or missing phrase is a recognition issue.
2. **Display:** Open the final subtitle in its target player, not just in a plain-text editor. Check the line's reading direction, term and punctuation without altering timestamps. Verify text-copy and search if you publish a transcript view; keep original text separately if that view strips control marks.
3. **Timing:** Seek into the cue and check it against the speech. A display correction neither changes when a cue becomes active nor proves timing is correct.

Use the same acceptance checks when comparing hosted and local transcription on a small authorized sample. A successful export alone does not demonstrate bilingual accuracy or human review. For supported public videos, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) documents timestamped text and subtitle output; check the selected language, actual format and rendered result before relying on it. Fictional cue; no player, paid API or customer recording tested.
