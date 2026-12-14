# Translate an SRT without changing its timestamps

If the source subtitles already match the approved video, translate only their text. Keep the cue numbers, start and end timestamps, and blank lines that separate cues out of the translation step.

In [Offline Translator issue #398](https://github.com/DavidVentura/offline-translator/issues/398), a user reports that pasting an entire SRT for translation can turn the timeline delimiter `-->` into `->`. That can leave readable text but an unusable subtitle file. It is one reported failure, not a claim that all translators or versions behave this way.

## Keep the timeline separate from the text

1. Keep the original SRT unchanged. Parse the approved source into cues. For each occurrence, keep its original number, timing line, and position in a private reference. Give the text a unique ID, even if two cues have the same words.
2. Translate the text and return one result per ID. Only send material to an authorized destination. If extra context is needed, supply it separately; don't translate timing lines as part of the prose.
3. Rebuild in the original cue order. Match by ID, not by response order or text similarity. Reject missing, duplicate or unknown IDs. Review blank results and replace accidental empty lines within text with appropriate cue-safe wrapping; don't allow them to introduce new blocks. Preserve the original timing scaffold and leave valid overlaps alone.
4. Parse the rebuilt file. Compare cue count and **ordered** start/end pairs with the original. In the intended player or importer, check cues around a cut, repeated dialogue, and the end. Review language and reading speed separately: valid timestamps alone don't guarantee a usable translation. If timing really needs to change, make a separate reviewed edit.

For example, the first two lines below are kept exactly as approved; only the last line is replaced:

```srt
12
00:00:07,250 --> 00:00:09,600
Close the window, please.
```

An arrow in dialogue is not the same as the delimiter on a timing line. Don't replace symbols globally. For YouTube, use its [basic plain UTF-8 SRT format](https://support.google.com/youtube/answer/2734698); other destinations can have different requirements.

If your source is a TubeText SRT export, keep it as the reference. A translation that corrupts file structure calls for rebuilding from that reference, not spending again to transcribe the audio.
