# Refresh an Obsidian transcript without overwriting your notes

Keep the generated transcript in its own Markdown file. Embed it in a hand-written note rather than asking an importer to rewrite the note. A bad export can then be rejected without touching your annotations.

This example uses fictional data. It is not an Obsidian plugin, and no vault or paid Actor was run.

## One note you edit and one file you generate

In `Study/Interview notes.md`, add an [Obsidian embed](https://obsidian.md/help/embeds) once:

```md
My takeaway: verify the example before citing it.

![[Generated/fixture-video--en-US--captions-main#Transcript]]
```

In the separate generated file, keep a stable `## Transcript` heading. Refreshing that file updates the embedded view without rewriting the study note. An embed follows the current content; for a citation that needs to stay reproducible, link to a separate immutable version instead.

## Validate the exact file before switching versions

1. Read a saved, authorized [TubeText YouTube export](https://apify.com/tubetext/youtube-transcript-fast/output-schema) or the dataset of an [exact existing Apify run](https://docs.apify.com/api/v2/actor-run-dataset-items-get). Start with a fixture. Do not rerun an Actor to repair a local formatting problem.
2. Match the video ID, returned locale, and source (`captions` or `ai`). Add your own track label if multiple tracks need separate notes; don't assume the export includes a stable track ID. If the locale is missing or differs from the one in the target filename, stop or review it instead of relabeling it.
3. Require a successful row and usable text. Missing transcripts, empty text and errors leave the known-good file intact. Save a candidate snapshot and its digest before replacing the generated companion. If another version was written since you read the file, compare it; an exact replay is a no-op and a conflicting update calls for review.
4. Allow writes only to the intended generated file, never the study note. Treat caption text as data and render it as literal text or escape formatting as appropriate. A caption line must not add a new Markdown heading, file embed, or other control syntax to the generated document. Add video time links only from verified timestamps; don't invent timing from untimed text.

Twelve offline fixture checks covered source, locale and video mismatches, authored targets, missing or blank content, failed rows, stale versions, identical replay, and conflicting or newer versions. They check the update decision, not Obsidian Sync or a real vault.
