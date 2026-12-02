# Inventory podcast transcripts before generating missing ones

A missing transcript link in RSS and a failed guess at a publisher URL do not prove an episode has no transcript. These are different observations. Build an episode-by-episode inventory before paying for a fallback. The [Podcasting 2.0 transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) is attached to the RSS item and can link several versions, including plain text and timed files.

### Three fictional episodes

| Episode | Evidence found | Archive action |
| --- | --- | --- |
| A | Publisher links an English VTT from the exact RSS item; cues match the audio | Keep the timed source and its URL |
| B | No RSS tag; guessed URL returns 404; official episode page links a plain-text transcript | Keep publisher text; mark verified timed source as not found |
| C | No link in the checked feed and episode page; no transcript verified | Record which sources were checked; use fallback only if audio use is authorized |

1. Record show, exact episode URL, RSS item GUID when present, audio version, language, source URL, and check date. Look for both the RSS field and the official episode page. A `404` describes that exact URL, not the whole publisher archive.
2. Keep plain reading text and timed captions distinct. Check actual cues and a few audio excerpts before marking a timed file usable, especially after an edit or ad insertion. For file validation see [checking what a transcript URL serves](podcast-transcript-file-type-vs-mime.md).
3. Keep provenance when filling a gap: publisher text, publisher timed file, or generated transcript. Public access by itself does not establish permission to redistribute. A generated file is not a publisher record.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a fallback for eligible public episode audio you are authorized to process, not evidence that a publisher transcript is missing or that the full catalog has been inventoried. Review [usage pricing](https://apify.com/tubetext/podcast-transcript/pricing) first. TubeText Labs maintains the Actor. No live audio, feed run or billable work was used for the example.
