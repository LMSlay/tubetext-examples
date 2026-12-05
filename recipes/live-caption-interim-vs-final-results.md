# Why a live caption repeats when the speaker only said it once

A speech recognition stream can report a growing guess about one utterance. If you append every update to your saved transcript, one sentence becomes several duplicates. Keep the current guess in the preview; only commit the finalized result to the export.

## Worked example (fictional events, no API or Actor run)

| Result for the same utterance | Preview | Saved transcript |
| --- | --- | --- |
| Interim: “We open” | We open | Empty |
| Interim: “We open on” | We open on | Empty |
| Final: “We open on Friday.” | We open on Friday. | We open on Friday. |

An utterance that later genuinely repeats those words is a second entry. Do not deduplicate by matching the text. When the client can identify that a finalized event is a replay, suppress it by its stream and result identity instead.

- **Browser speech recognition:** In a single session, treat `event.resultIndex` as the lowest changed position in `event.results`; replace affected interim results, remove stale preview entries when the array shrinks, and keep finalized results separate. Don't append the entire result array on every callback. See [the Web Speech API community draft](https://webaudio.github.io/web-speech-api/#dom-speechrecognitionevent-resultindex).
- **Other services:** Read the provider's final-result contract. For example, [Google Cloud Speech-to-Text](https://docs.cloud.google.com/speech-to-text/docs/reference/rest/v2/StreamingRecognitionResult) defines `isFinal` for a given portion of audio. Don't assume it has the browser's indexing scheme or treat a stability score as final.
- **Export checks:** Replay the three events above; expect one saved sentence. Try the same final event again, then a new utterance with identical words; expect one additional sentence only for the new utterance. A disconnect before any final result should show unconfirmed text separately, not save it as final. If creating subtitles, use actual media-aligned times, not event arrival times.

If the task is to export subtitles for an **existing published YouTube video**, rather than capture a live microphone, check for its source caption track first. [TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) documents batch export including SRT for supported video URLs. It is not a live speech-recognition service. Check [pricing and the AI fallback policy](https://apify.com/tubetext/youtube-transcript-fast/pricing) before running it.
