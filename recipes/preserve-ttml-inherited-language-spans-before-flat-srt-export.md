# Preserve TTML inherited language spans before exporting plain SRT

A caption track labeled English can contain Spanish speech, a quotation in French, or an untagged name. A plain SRT export can preserve every character and timestamp while losing which language applies to each span. Do not silently turn the file's default language into a claim about every word or the source audio.

## Read the source hierarchy first

[TTML2, §8.2.9](https://www.w3.org/TR/ttml2/#content-attribute-xml-lang) uses XML language identification; the root must declare `xml:lang`, and closer declarations override enclosing ones. An explicit empty value clears the inherited language. See [XML 1.0, §2.12](https://www.w3.org/TR/xml/#sec-lang-tag). This is associated with the text, not proof of which language was spoken or how the subtitle was produced.

Synthetic, minimal example (all spoken lines and times invented):

```xml
<tt xmlns="http://www.w3.org/ns/ttml" xml:lang="en">
  <body><div xml:lang="en-GB">
    <p begin="1s" end="4s">She said <span xml:lang="es">hasta mañana</span> and waved.</p>
    <p begin="5s" end="7s" xml:lang="fr">Bonjour <span xml:lang="">X7</span> !</p>
    <p begin="8s" end="10s">See you soon.</p>
  </div></body>
</tt>
```

| Cue | Text run | Effective content language |
| --- | --- | --- |
| 1 | She said (including trailing space) | en-GB |
| 1 | hasta mañana | es |
| 1 | and waved. (including leading space) | en-GB |
| 2 | Bonjour (including trailing space) | fr |
| 2 | X7 | unknown / unspecified |
| 2 | ! (including leading space) | fr |
| 3 | See you soon. | en-GB |

In particular, the text *after* a child span is in its parent's scope. It does not inherit the preceding child's override. Unknown is not English and does not trigger automatic translation.

## Human-readable SRT

```srt
1
00:00:01,000 --> 00:00:04,000
She said hasta mañana and waved.

2
00:00:05,000 --> 00:00:07,000
Bonjour X7 !

3
00:00:08,000 --> 00:00:10,000
See you soon.
```

Keep the original TTML. If downstream search, translation routing or accessibility QA depends on language, retain a separate cue-to-text-run map (source-file identity, cue locator, ordered text, effective tag or null). Do not insert tags into the visible SRT or split simultaneous text into overlapping extra cues just to retain metadata. A single subtitle language choice is a track-level preference, not a replacement for this map.

## Check the markup before paying for another transcript

1. Verify the root, namespace and nearest explicit language for each text run; retain exact regional tags.
2. Preserve the order of inline text, including the text following a child. Do not infer language from a short code, a person's name, or punctuation.
3. Confirm rendered cue timings and visible text separately. Real TTML may have timed spans, layout rules, whitespace rules, metadata, images and regions; this simplified example is not a complete TTML converter.
4. Compare the SRT with the authorized source caption and keep a separate unknown/mixed-language flag rather than re-labeling the entire track. If the actual source audio language matters, check audio provenance independently.

For authorized YouTube URLs needing a readable transcript, [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers preferred caption languages, optional SRT and raw timed segments, and optional AI fallback. The selected language and returned source are useful for routing, but the documented SRT/segment fields do not promise TTML markup, span-level language inheritance or automatic identification of code-switching. Turn off AI fallback when only existing captions are wanted; review the [pricing and output documentation](https://apify.com/tubetext/youtube-transcript-fast) before a live request. No live Actor or media request was made here.

The example is a static language-scope and text-order QA fixture, not evidence of a particular player's rendering or a TubeText execution.
