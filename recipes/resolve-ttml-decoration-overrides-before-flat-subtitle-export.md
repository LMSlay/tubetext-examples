# Resolve TTML decoration overrides before flat subtitle export

Underline, strikethrough and overline can carry important editorial or presentation distinctions, but they are not dialogue characters. TTML's decoration inheritance is more precise than treating a nested span's decoration attribute as a full replacement for its parent's decoration.

The [TTML2 specification, section 10.2.43.1](https://www.w3.org/TR/ttml2/#style-attribute-textDecoration) explains that the three decoration components inherit independently. Turning off one does not automatically remove the other two. A converter that flattens styling must preserve text and timestamps, and identify any intentional loss of styling.

## Small invented fixture

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling" xml:lang="en">
  <body><div>
    <p begin="1s" end="3s"><span tts:textDecoration="underline lineThrough overline">Review <span tts:textDecoration="noLineThrough">draft<span tts:textDecoration="noUnderline"> code</span> now</span>.</span></p>
    <p begin="4s" end="6s"><span tts:textDecoration="underline overline">Check <span tts:textDecoration="noUnderline noOverline">plain<span tts:textDecoration="lineThrough"> mark</span> again</span>.</span></p>
  </div></body>
</tt>
```

Assume no other style, layout or timing constraints. Read the inherited components separately, including after returning from a nested span. In the following table, Y means the decoration applies to that exact text run; N means it does not. Spaces at the run boundaries are intentional, although omitted from the table labels for readability.

| Run | Underline | Strikethrough | Overline |
|---|---|---|---|
| Review | Y | Y | Y |
| draft | Y | N | Y |
| code | N | N | Y |
| now | Y | N | Y |
| First period | Y | Y | Y |
| Check | Y | N | Y |
| plain | N | N | N |
| mark | N | Y | N |
| again | N | N | N |
| Second period | Y | N | Y |

A child that suppresses strikethrough still inherits underline and overline, and stepping back into its parent restores the parent's values. Do not remove a struck-through word from a transcript solely because of its visual style; whether it represents spoken text, an editorial change, or a correction requires separate evidence.

## Plain text export

If the approved destination is a plain SRT file with intentionally omitted presentation styling, the literal characters and two original cue times remain:

```srt
1
00:00:01,000 --> 00:00:03,000
Review draft code now.

2
00:00:04,000 --> 00:00:06,000
Check plain mark again.
```

This loses decorative distinctions. Do not label the result a presentation-equivalent TTML conversion. Preserve the original TTML (or a validated destination format preserving the required features), record the style loss and verify the receiving player if decoration conveys meaning. An SRT player's optional styling support does not prove it supports every TTML decoration or its nested inheritance.

## Audit before re-transcribing

- Preserve original captions and the exact source revision.
- Resolve inherited style components independently, then restore the parent state at the close of each span.
- Separate text from decorative markup; preserve punctuation and spacing.
- Compare the original cue times with the destination cue times.
- If the destination needs all visual distinctions, inspect a representative rendering rather than claiming equivalence from plain text.
- An unfaithful renderer or converter is not evidence that the original dialogue is missing. Only consider new transcription when the text itself needs correction and the media is authorized.

[TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) supports transcript and timed subtitle outputs according to its current input schema, but this illustration does not assert that the Actor ingests TTML or resolves its decorative style rules. Use the source caption file for style-preserving conversion.

This is a static synthetic fixture, not a full TTML processor, media rendering, or Actor run.
