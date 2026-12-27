# A podcast transcript link exists, but your website cannot read it

A transcript that has already been published is different from a transcript that needs to be generated from audio. A failed browser import is not sufficient evidence that the document does not exist.

The [Podcasting 2.0 transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) identifies an episode's transcript resource and format. [Captivate's documentation](https://help.captivate.fm/en/article/podcast-transcription-faqs-1yi8x7q/) describes adding existing SRT files to episodes and including transcript links in the feed. A file's URL need not be derived from the episode's title or GUID.

## Diagnose the delivery path first

1. Locate the intended RSS item using the episode identity. Record the actual transcript URL, language, declared format and audio revision, rather than constructing a filename from the title.
2. Check the publisher's permitted export or documented web integration. If your website's JavaScript reports a generic network error, inspect the browser's diagnostics: [MDN explains](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) that cross-origin restrictions can prevent scripts from reading a response and the script may not receive the reason. This is not proof of a missing asset. Ask the publisher or your own hosting administrator for a supported integration or an authorized copy. Do not bypass browser controls, authentication or publisher restrictions.
3. Check actual document contents, not only the filename or HTTP success. A login page or error response is not SRT. Match the language, expected episode and audio revision before approval. Preserve the publisher's original file and mark any later transcription separately.
4. Use new speech recognition only if an authorized review confirms no usable copy, you have permission to process the audio, and the cost is approved. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts supported RSS, Apple Podcasts or public audio inputs and generates transcripts. Its public documentation does not establish publisher transcript retrieval or CORS repair. A fresh speech-recognition job will not fix an existing website integration.

## Fictional acceptance worksheet

| Episode | Evidence from a permitted check | Decision |
| --- | --- | --- |
| A | Tag exists; browser reports CORS failure | Integration pending; not missing |
| B | Tag exists; resource reports 403 | Access pending; stop and seek authorized export |
| C | No tag on the current item | Inventory incomplete; check authorized publisher archive |
| D | Owner provides approved SRT; language and audio revision match | Reuse the verified document |
| E | Resource returns 200 but contains a login page | Not a transcript; access pending |
| F | Approved SRT belongs to an older audio cut | Hold for version reconciliation |
| G | Authorized inventory confirms no usable transcript, but speech recognition budget not approved | Wait for decision |
| H | Same confirmed absence, permission and budget approved | Eligible for separate transcription job |

Only D is a completed transcript import, and only H is eligible for new speech recognition. The other six remain unresolved, not empty transcripts; no transcription request has actually been sent. Save both import and generation status so the same browser failure cannot trigger repeated charges.

This is a static decision fixture, not a browser, publisher integration, or paid Actor test. TubeText Labs maintains the linked Actor.
