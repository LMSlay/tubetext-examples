# Check whether a transcript is ready but missing from the user's view

“Still processing” can refer to several different things: the upload, transcription, creation of a viewable item, or the view itself. Don't pay to transcribe again just because the list is empty.

In an [Omi production report](https://github.com/BasedHardware/omi/issues/27655), the maintainer found recordings that already contained transcribed speech but hadn't appeared as conversations. This was an assembly and delivery problem in that system, not evidence that another transcription run would help. The checklist below is general and does not diagnose a TubeText issue.

## Trace an exact recording through three checkpoints

| Checkpoint | Evidence to record |
| --- | --- |
| Upload accepted | Stable recording ID, media revision, and acceptance timestamp. A successful upload response does not prove speech was processed. |
| Transcript ready | Completed status plus a readable, nonempty transcript tied to that recording and its revision. “Not checked” is different from “missing.” |
| Published to the intended view | Destination ID, link or page, and a read check using the intended audience's access. An internal object can exist without showing up for that audience. |

- **Transcript ready, published item absent:** Keep the artifact. Inspect routing, indexing or assembly for that recording; retry only the failed delivery stage if safe.
- **Transcript ready and destination exists, but user cannot see it:** Check workspace, filters and permissions. Don't broaden access to make it appear.
- **Unclear whether transcript exists:** Reconcile the original job and artifact lookup. Access denied or an unavailable connector is not evidence that it's missing.
- **Confirmed no usable transcript:** Review the error and applicable charge before authorizing a new job. If delivery of one item blocks later items, isolate and record that failure before continuing eligible items, without marking the failed item complete.

If checking a [TubeText YouTube run](https://apify.com/tubetext/youtube-transcript-fast), match the result to the original run and URL before debugging the destination. This is a static checklist; no production account, paywalled artifact, or paid transcription run was used.
