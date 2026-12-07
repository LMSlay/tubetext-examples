# Mark language changes in a bilingual HTML transcript

An English page can contain a Spanish sentence without translating it or redoing the transcription. Add a language tag to the part that changes, so compatible assistive technology can use the right pronunciation rules.

[W3C's Language of Parts explanation](https://www.w3.org/WAI/WCAG22/Understanding/language-of-parts.html) distinguishes passages in another language from proper names, technical terms, and other exceptions. [Technique H58](https://www.w3.org/WAI/WCAG22/Techniques/html/H58) shows how HTML's `lang` attribute marks a language change. A CSS class or a colored badge doesn't set the element's language.

## Fictional example

On an English episode page, assume the page already declares `<html lang="en">`. The host switches to Spanish for one complete sentence at the fictional time below:

```html
<p><a href="#quote-82">01:22 in the transcript</a></p>
<p id="quote-82">
  First, check the recording.
  <span lang="es">La copia de ayer no incluye la entrevista.</span>
  Then save the original file.
</p>
```

The surrounding English inherits the page language. Only the Spanish sentence overrides it. The link jumps to a passage in this document, not to a media player's timestamp. A separately approved translation should be labelled as a translation rather than replacing the source words.

## Verify before publishing

- Listen to the exact section and confirm where the switch starts and ends. The language of a whole episode is not evidence about each passage.
- Check the resulting HTML after publishing: some editors strip inline attributes. Inspect both the language attribute and the surrounding inherited language. Test the resulting page with your readers' browser and assistive-technology combination; installed voices and context can change what is spoken.
- Keep this reading copy separate from player subtitles. Marking a span in HTML does not set the subtitle track language or change any timestamp.

[TubeText Podcast Transcript's schema](https://apify.com/tubetext/podcast-transcript/output-schema) documents `transcript`, `timestampedText` and a row-level `language` field. The HTML here is a downstream authoring example, not an Actor output or proof of automatic word-level language identification. No recording, Actor, or screen reader was run for this example.
