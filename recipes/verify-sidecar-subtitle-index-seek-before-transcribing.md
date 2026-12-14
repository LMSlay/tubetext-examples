# Verify a sidecar subtitle can be searched and opened at the right time

If a video already has usable captions, try indexing those before transcribing it again. [vidsearch #169](https://github.com/Md-Sifat-Bin-Jibon/vidsearch/issues/169) requests adjacent SRT/VTT ingestion for speech search; that request is not evidence the feature has shipped.

## Test both the search and the seek

1. Match the caption file to the exact video cut, language and track kind. Record revisions or checksums if available, the playback time origin and any offset. A matching filename is a useful hint, not evidence. Don't assume an accessibility caption, translation and verbatim transcript are interchangeable.
2. Check the file's cue timings against playback before ingestion, at least early and late in the same cut. Keep start and end times as well as the text; don't flatten to paragraphs if the goal is a seekable index. [The WebVTT specification](https://www.w3.org/TR/webvtt1/) defines cue timing and permits overlaps in relevant track kinds. Preserve valid overlapping cues rather than assigning their words to a single slot.
3. Use a sidecar ingestion path only if the indexer actually supports it. Record which file, revision and language it used. Indexing the file name or displaying the file in a player doesn't establish that cue text entered the search index.
4. Search for a known caption-only phrase near the start and another near the end, then open each hit in the intended player. Confirm the exact video is opened and the phrase is audible or appropriately represented at the seek location. A match in the wrong language, a title-only hit or a hit with no usable seek does not pass. If an audio-only phrase is not present in a translated or intentionally abbreviated file, record that limit rather than claiming complete speech search.

| What failed | Fix that part first |
|---|---|
| Same basename, different cut | Find the sidecar for the delivery cut; don't force a global offset |
| Text is correct in the source file, but search returns nothing | Check parser, index job and language filters before re-running speech recognition |
| Search finds the words, but the player jumps early or late | Check source/target clock, offset and seek interpretation |
| An approved file works in playback but the indexer can't import it | Use an authorized import path that preserves timing, or keep it as a separate searchable companion |
| Some desired speech is missing from every authorized caption file | Review the affected range; transcribe only what's missing if the workflow permits |

**Static example:** A phrase in an edited clip starts at 00:07:36.240. The index returns the right words from a different revision at 00:07:42.240. The hit passes text lookup but fails provenance and playback. Use the matching revision and rerun index validation, not a paid transcription by default.
