# Reconcile late publisher transcripts without losing older episodes

A podcast's audio feed can move on before an episode's transcript appears. A [podcast publisher's report](https://www.reddit.com/r/podcasting/comments/1uepq6o/how_to_make_transcripts_more_useful_more/) describes a library of more than 500 episodes, about 300 human-corrected transcripts, and a transcript RSS view that exposes only the newest 20 posts. Their audio and written versions are published separately. This is a report about that publisher, not evidence that every host has a 20-item limit.

For listeners who only need to find an episode within one show, [Apple Podcasts Search in Show](https://podcasters.apple.com/support/5612-iOS-27-whats-new-for-apple-podcasts) may already be enough. The workflow below addresses an independent, authorized archive when the audio list and transcript publication list have different coverage.

## Keep two independent inventories

* Create an episode manifest from the authorized audio catalog or retained feed snapshots. Store a stable show/episode key, original publication time, exact audio revision and playback link. Do not delete a manifest row because it has fallen off the latest feed.
* Keep the transcript inventory separate: discovery time, source and format, language, import outcome, exact media revision, and review status. The [podcast namespace transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) can point to multiple files for a single item; those files are not automatically multiple episodes.
* A missing transcript link or a temporary publisher placeholder is **pending**, not a reviewed empty transcript. A bounded feed response is not proof that older documents are absent. Revisit unresolved manifest rows through authorized archive pages or exports, even if the audio feed no longer shows them.
* Reuse an authorized, applicable publisher transcript first. Retain its reviewed content, link and provenance. If speech recognition is needed for missing material, generate a separate draft with explicit permission and budget. Never overwrite reviewed text with an automatic draft.
* When the publisher's transcript arrives later, match the episode and actual audio cut before promoting it. Keep prior revisions for audit; do not copy its timestamps to a different cut. A changed URL or HTTP response alone is insufficient to establish the match.

## Synthetic reconciliation example

Assume an audio manifest of five known episode IDs and a transcript feed showing only the latest two entries. The episode and revision matches in this example have been independently verified.

| Episode | First observation | Later reconciliation |
| --- | --- | --- |
| A | Reviewed publisher transcript retained locally, not on latest feed | Keep A; falling off the feed is not deletion |
| B | Publisher placeholder; missing text | Publisher releases reviewed text; add it without an ASR run |
| C | Authorized ASR draft from an earlier run | Matching reviewed publisher file arrives; preserve draft, promote reviewed version |
| D | Transcript import failed | Pending retry; no indexed content |
| E | Publisher file present but belongs to a different cut | Hold as unmatched; do not attach its times to E |

Initially A and C have usable text (one reviewed, one draft). After the second pass A, B and C have reviewed text: **3 of 5 known episodes**, not full coverage. D and E are unresolved. The number of ASR requests in the second pass is zero. If another feed contains unknown older episodes, the total library size is still unknown.

For an archive owner, these are useful acceptance checks: A survives a bounded scan; placeholders remain pending; B can arrive after its audio entry disappeared; C's draft and reviewed version remain distinguishable; D and E never become confirmed no-matches; a second identical scan adds no duplicate transcript or automatic transcription request. This is a static fixture, not a live archive test.

## Where TubeText fits

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) accepts supported RSS feeds, Apple Podcasts links and direct audio sources, with optional time-coded text, SRT, WebVTT and segments. The [input schema](https://apify.com/tubetext/podcast-transcript/input-schema) documents a newest-N limit and optional `onlyNewEpisodes` tracking of already processed links per feed. That tracking is not a publisher transcript arrival monitor, a guarantee of complete historical archive coverage or a content-version comparison.

Use it only for selected missing authorized recordings. Preserve the publisher's original reviewed files outside the transcription queue, and check the [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) and applicable run fees before submitting. Store the returned status and media provenance before indexing; do not interpret missing output as silence or a zero search hit. No Actor run, media download, publisher integration or search benchmark is demonstrated here.
