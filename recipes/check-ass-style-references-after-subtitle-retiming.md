# Check whether ASS styles survived subtitle retiming

When you realign an existing ASS subtitle file, the output can keep its `.ass` extension and still lose styling. In [this retiming report](https://github.com/xy3/suba/issues/2), the input and output samples showed changed style definitions and dialogue references. That is different from a renderer substituting a font that isn't installed. The [libass format guide](https://github.com/libass/libass/wiki/ASS-File-Format-Guide) explains where style definitions and event styles are stored.

## Compare the files before comparing screenshots

1. Keep the input and retimed file separately. In both files, read the section's `Format:` before comparing fields. In `[V4+ Styles]`, compare the named definitions and the properties that matter for delivery, such as font, size, colors and alignment.
2. In `[Events]`, compare each paired `Dialogue:` row's style name and text against the source. Resolve the style name against the output's definitions. Preserve style-related override tags in the text if the task is timing only. Avoid parsing the dialogue text by splitting on every comma; it can contain commas.
3. Allow the expected start/end changes. Then spot-check a representative cue in the target renderer. If style definitions and references match but the rendering differs, check font availability or rendering behavior before calling it a data-loss bug.

| Fictional comparison | What it shows |
| --- | --- |
| `Narration` and `Foreign` retained, cue names retained, times changed | Style data passes this check. |
| `Narration` definition gone; cue still points to it | Missing definition; don't rely on a fallback. |
| Both named styles still present; a `Foreign` cue now points to `Default` | The cue's style assignment changed. |
| Definitions and references match; another machine draws a different font | Check installed fonts and renderer; this comparison does not show lost ASS data. |

If the source subtitle already has the words you need, fix the retiming or export step before paying to transcribe again. This is a static check, not a test of either renderer or retiming app. A [TubeText transcript](https://apify.com/tubetext/youtube-transcript-fast) can be a separate source of words or timing for supported input; this guide does not claim ASS generation, style recovery or retiming by TubeText.
