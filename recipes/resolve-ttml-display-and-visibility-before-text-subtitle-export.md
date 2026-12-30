# Resolve TTML display and visibility before text subtitle export

An XML document may contain words that are not visible to a viewer. Extracting all descendant text from a `p` element, or deleting every span whose initial style is hidden, can create a subtitle that reveals content too early or drops content that later becomes visible.

The [W3C TTML2 specification, section 10.2](https://www.w3.org/TR/ttml2/#styling-attribute-vocabulary) defines two distinct styling properties:

- `tts:display` controls participation in composition. A display-none ancestor suppresses the subtree even if a descendant specifies auto.
- `tts:visibility` inherits, and an explicit visible descendant can override hidden visibility; hidden elements still participate in layout.
- Both can change over time through discrete animation. Resolve applicable styling and timing first. An initial value alone does not describe the whole cue.

## Synthetic timing fixture

This fragment is invented for a QA worksheet; assume a visible region, normal opacity, media-relative seconds, no external style references, and a parallel time container. All spans are active over the parent interval. Text tokens are labels, not a reference recording.

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:tts="http://www.w3.org/ns/ttml#styling"
    xml:lang="en">
  <body><div>
    <p begin="2s" end="6s">
      <span tts:display="none">
        OMIT <span tts:display="auto">STILL OMIT</span>
      </span>
      <span tts:visibility="hidden">
        HIDDEN <span tts:visibility="visible">READY</span>
      </span>
      <span tts:visibility="hidden">
        <set begin="1s" dur="2s" tts:visibility="visible"/>
        CHECK
      </span>
    </p>
  </div></body>
</tt>
```

At elapsed 2 seconds the parent becomes active. The last span's local 1-second offset corresponds to media time 3 seconds, with the discrete change lasting until 5 seconds in this fixture. A simplified text-only export of visible tokens, ignoring geometric spacing, would expect:

| Media interval (end excluded) | Visible tokens |
|---|---|
| 0–2 s | none |
| 2–3 s | READY |
| 3–5 s | READY CHECK |
| 5–6 s | READY |
| 6 s onward | none |

If the deliverable is plain SRT approximating the displayed text, split it at 3 and 5 seconds; do not export OMIT, STILL OMIT, or HIDDEN. Keep the original XML: the output cannot preserve the spacing occupied by hidden-but-laid-out elements, advanced styles, positioning, and other presentation behavior. If building a reading transcript rather than a display-state subtitle, preserve occurrence provenance separately rather than treating each repeated display state as newly spoken dialogue.

## Verify before paying for another transcript

1. Check the original TTML profile, actual region selection, effective style inheritance, referenced styles, animation timing, and any further visibility-affecting property.
2. Compare expected visible tokens just before and after each temporal boundary with the destination player or a conformant reference renderer. A valid XML file or a valid SRT timestamp is not proof of faithful display.
3. If exact presentation matters, retain the timed master and a supported renderer; only create a labeled approximation when permitted. A hidden token is not proof that the audio contained no speech.
4. If authorized source speech is genuinely missing, decide separately whether speech transcription is needed.

The [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents optional `includeSrt`, `includeSegments`, and `includeTimestampedText` in its [input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema). These are transcript derivatives, not a general TTML presentation renderer. Keep source, language, original video identity and exported revision separately; do not infer display behavior from the transcript output.

This is a synthetic QA example. No real player, TTML conversion engine, Actor, or live media was tested.
