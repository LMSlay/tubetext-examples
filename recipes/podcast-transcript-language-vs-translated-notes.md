# Keep a podcast transcript in the spoken language and write notes in another

If an episode is spoken in Spanish but the team reads English, set two languages in the workflow: **Spanish for the source transcript** and **English for the notes**. Changing the notes language should not replace the original transcript or change which audio its timecodes refer to.

## Worked example (fictional)

- **Source transcript, Spanish at 12:40:** “Queremos probarlo en mayo, pero aún no hay fecha confirmada.”
- **English notes:** The team wants to try it in May; no date is confirmed. (Source: 12:40.)
- **Not an equivalent note:** “Launches in May.” It removes the speaker’s uncertainty.

Store the episode and audio revision with the transcript. Store the notes language and the source segment or time beside each item you may need to verify. Treat English renderings as translations or summaries, not verbatim English quotes.

## Checks before sharing

1. Use the publisher’s authorized timed transcript if it already matches the audio. Don’t regenerate it just to change the notes language. The [Podcasting 2.0 transcript tag](https://podcasting2.org/docs/podcast-namespace/tags/transcript) can identify an alternate-language transcript via its language attribute, but a summary is not a replacement accessibility track.
2. Spot-check a date, name, number and qualification against the source audio; for a mixed-language episode, preserve the words actually spoken and flag uncertain passages instead of silently normalizing them to one language.
3. Keep the timed transcript separate from the reading notes. A note can cite a confirmed time, but it doesn't gain accurate subtitle cues just because it mentions that time.

When no suitable transcript is available, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents spoken-language detection and timed export for supported podcast links. This example uses it only as a possible source-transcript step, not as a claimed notes-translation feature. Check [pricing](https://apify.com/tubetext/podcast-transcript/pricing) before running. No Actor was run for this example.
