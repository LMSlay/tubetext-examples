# Check TTML xml:space and forced line breaks before SRT export

A caption text can look correct in an XML editor and still appear with unwanted line breaks or joined words after conversion. Before retranscribing, check the authored text structure and white-space semantics.

## Keep the source and rendering interpretation distinct

The [TTML2 specification](https://www.w3.org/TR/ttml2/) establishes how white-space treatment is inherited or overridden. With the default mode, ordinary line feeds become spaces and ordinary consecutive spaces collapse in presentation. With preserve mode, line feeds and successive spaces have different treatment: they are retained. A `br` element explicitly requests a break in the visual presentation regardless of whether incidental XML formatting also contains line feeds. The root's absent `xml:space` is treated as default.

Do not blindly trim each inline span, concatenate only the text of child elements, or use a single whitespace-normalizing expression on the whole flattened file. Those shortcuts can remove word boundaries and speaker separation. Preserve cue timing independently from these text decisions.

## Small synthetic examples

Fragments below assume ordinary text, a single resolved active paragraph, horizontal writing, and no independently timed spans. The excerpts omit surrounding TTML document markup. Expected strings illustrate the authored logical text or forced breaks before any automatic wrapping; they do not prescribe a complete TTML renderer.

| Fragment | Expected logical result |
|---|---|
| `<p>Good   morning</p>` with inherited default mode | `Good morning` |
| `<p xml:space="preserve">Good   morning</p>` | `Good   morning` (three spaces) |
| `<p>Good<span> morning</span></p>` | `Good morning`, not `Goodmorning` |
| `<p>Alice: Ready.<br/>Bob: Yes.</p>` | Two authored lines |
| Literal line feed between "Good" and "morning" in default mode | One ordinary word separator |
| The same literal line feed with preserve mode | Authored line break |

In a subtitle file targeted at a format such as SRT, you might intentionally normalize redundant spacing; document that as a conversion policy, keep the original layout-capable file, and do not erase explicit line breaks carrying meaning by accident.

A plain SRT payload for the fourth example, using an invented unchanged timing interval:

```srt
1
00:00:05,000 --> 00:00:07,000
Alice: Ready.
Bob: Yes.
```

If an XML parent declares preserve mode, a descendant can override it with default. Determine the effective value before deciding what to do. XML parsing does not itself guarantee the finished visual layout, and wrapping by the receiving player is a separate operation. Use a proper timed-text processor for complex cases including regions, timed inline spans, bidirectional text and profile-specific styles. Verify the actual recipient playback, not only file parsing.

## Where TubeText fits

[TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/output-schema) documents timed transcript and optional SRT material for supported YouTube videos. It does not establish arbitrary TTML ingestion or faithful TTML layout conversion. If your authorized source already has accurate words and cue timing, check formatting before paying for another transcription. This checklist is a static synthetic example; no production Actor, renderer, or live conversion was tested.

References checked 2026-12-29: [W3C TTML2, core vocabulary and xml:space](https://www.w3.org/TR/ttml2/), [XML 1.0 white space handling](https://www.w3.org/TR/xml/#sec-white-space).
