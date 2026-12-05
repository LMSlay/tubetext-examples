# Compare podcast transcript lookup with generating a transcript

Decide what is missing before comparing costs. A lookup tool retrieves text that already exists; an audio transcription tool creates text from audio. A cheaper lookup is not a replacement when no usable authorized transcript exists.

| Situation | Example approach | Example cost |
| --- | --- | ---: |
| The publisher supplies an authorized, matching transcript in the required format | Reuse it directly from the publisher | No Actor events |
| You want automated retrieval across supported sources and a transcript is found | [locaihost Podcast Transcripts](https://apify.com/locaihost/podcast-transcripts/pricing), one delivered transcript and one start | $0.00505 |
| No usable transcript; generate from a supported public RSS episode | [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/pricing), 60 transcribed minutes, 60 processing minutes, one start, no speaker labels | $0.301 |
| No usable transcript; compare another RSS-to-audio workflow | [amanatools Podcast Transcription API](https://apify.com/amanatools/podcast-transcription-api/pricing), one billed episode and 60 billed minutes | $0.485 |

USD examples use the listed Apify Free plan event rates checked December 5, 2026, before credits. Rates and requirements can change; these are hypothetical charges, not invoices or accuracy tests.

If the transcript exists but lacks timestamps, don't count it as equivalent to a timed output. Check episode identity, language, version, and whether the expected ending is present. If you need selection by title or date, or a particular subtitle format, compare that separately rather than assuming all generators provide it. TubeText Labs maintains the TubeText Actor.

Related: [Inventory publisher transcripts](podcast-transcript-inventory-vs-guessed-url.md) and [reconcile charged events](podcast-transcript-estimate-processed-minutes.md).
