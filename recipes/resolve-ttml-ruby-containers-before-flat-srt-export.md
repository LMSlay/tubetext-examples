# Resolve TTML ruby containers before flat SRT export

Japanese or multilingual captions can contain small reading or explanatory annotations alongside the main caption. In a TTML2 file these roles can be specified on spans using `tts:ruby`. Simply concatenating every XML text node may transform an annotation into apparent spoken dialogue.

## Identify the actual ruby structure

The [TTML2 ruby specification](https://www.w3.org/TR/ttml2/#style-attribute-ruby) distinguishes the main text (`base`), explanatory or phonetic text (`text`), optional grouping containers (`baseContainer` and `textContainer`), and fallback delimiters. In ordinary ruby rendering the delimiter is not shown; fallback mode presents the annotations inline with delimiters. A renderer can apply computed styling, not just literal attributes on a span.

When multiple bases and annotations are grouped, retain their container boundaries. TTML2 explicitly leaves the association undefined for unequal numbers of base and annotation items. Two annotation containers may also provide readings on different sides of a common base. Do not concatenate them or arbitrarily distribute one reading across two bases.

## Static fragments

This invented example uses the TTML2 styling namespace `http://www.w3.org/ns/ttml#styling`. Assume that the enclosing cue is active from 2–5 seconds. The XML is a fragment, not a complete conformant TTML document.

```xml
<p begin="2s" end="5s"><span tts:ruby="container">
<span tts:ruby="baseContainer"><span tts:ruby="base">青</span><span tts:ruby="base">空</span></span>
<span tts:ruby="textContainer"><span tts:ruby="text">あお</span><span tts:ruby="text">ぞら</span></span>
</span></p>
```

Expected base-only text for a flat reading copy: `青空`. Preserve the group and the annotation items `あお` and `ぞら` in structured metadata. Do not append them as a second utterance. A phonetic reading copy could show a reviewed grouped annotation, but it is not a speech transcript. Do not assign individual time ranges to the readings: only the sample cue interval is known.

| Synthetic case | Base items | Annotation items per group | Flat export decision |
|---|---:|---|---|
| Single base with one pronunciation | 1 | 1 | base text; keep annotation |
| Two bases, two annotations | 2 | 2 | preserve both group orders |
| Two bases, one annotation item | 2 | 1 | association unresolved; retain source |
| One base, two separate annotation containers | 1 | 1 and 1 | retain each container and position |
| Fallback delimiter around a reading | 1 | 1 | do not count delimiter as extra speech |

For the fourth case, the two explicit annotation groups must be evaluated separately, including their computed placement. In horizontal or vertical layouts the relative positions are not necessarily the same screen direction. If container roles or associations cannot be resolved, retain the original and flag the cue; don't silently drop the reading from the accessible master. A plain transcript or flat SRT is a derivative and may lose ruby styling.

## Use existing text when appropriate

[TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast) documents caption or AI source, transcript, timestamped text and optional SRT. Keep the source label with the exported rows. This is not a promise of TTML2/IMSC parsing, ruby extraction, layout preservation, or word-level alignment. If a publisher supplies an authorized TTML master, process its ruby roles independently of a text API rather than ordering speech recognition just to reproduce an annotation and its intended placement. A genuine new speech transcript still requires an authorized source and review.

Sources checked 2026-12-30: [W3C TTML2, ruby](https://www.w3.org/TR/ttml2/#style-attribute-ruby) and [IMSC 1.2 feature support](https://www.w3.org/TR/ttml-imsc1.2/). Confirm the specific document profile and receiving renderer. This is a static teaching example; no media, Actor or production converter was run.
