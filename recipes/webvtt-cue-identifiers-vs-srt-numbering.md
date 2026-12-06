# Preserve WebVTT cue identifiers separately from SRT numbering

If a subtitle file still looks right after conversion, a deep link or annotation can still break. A WebVTT cue identifier such as `intro-sponsor` can be used by player code; the `2` on an SRT block is typically its export position, not the same identity.

## Static example

| Original cue ID | Times | Original order | SRT order after dropping the first cue |
| --- | --- | --- | --- |
| `intro-greeting` | 00:00:02.000–00:00:04.000 | 1 | dropped |
| `intro-sponsor` | 00:00:06.000–00:00:08.000 | 2 | 1 |
| `interview-start` | 00:00:12.000–00:00:15.000 | 3 | 2 |

A transcript link to `interview-start` should still target 12 seconds. Reusing its former number `3` after the export could select nothing or a different cue if more cues follow. The times shown assume the audio wasn't edited: dropping one subtitle cue alone doesn't cut the audio.

## Preserve references when converting

- Keep the original WebVTT. If another system needs SRT, export it separately. Record which source file/track and source cue ID map to each exported block, along with its times; scope identifiers by track and by source version. Test one lookup for a kept cue and one for a removed cue.
- Validate explicitly supplied cue IDs for uniqueness within each WebVTT file. When concatenating files, namespace colliding IDs and update links deliberately; don't deduplicate interrupted lines merely because their IDs match.
- Some cues have no ID. Don't invent a source ID from their visible number or text. Keep a source-scoped ordinal and timing as audit evidence, or mint a separate destination ID with an explicit mapping.

The [WebVTT specification](https://www.w3.org/TR/webvtt1/) describes optional identifiers and their uniqueness inside a file. The [HTML text track API](https://html.spec.whatwg.org/multipage/media.html#dom-texttrackcuelist-getcuebyid) returns the first matching cue for an identifier, or null for no match or an empty identifier. A first match is not evidence that the reference is unique.

Maintained by the author of the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript), which documents optional SRT and WebVTT outputs. This is a downstream checklist, not a promise that the Actor supplies persistent cue identifiers or preserves them through conversion. No Actor or player was run for this synthetic example.
