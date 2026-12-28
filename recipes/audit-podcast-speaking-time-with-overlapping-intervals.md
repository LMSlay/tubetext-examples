# Audit podcast speaking-time totals when speaker intervals overlap

An interview producer may want the share of an episode occupied by each voice, not just a readable transcript. Those are different deliverables. Before putting a speaking-time chart in a report, check the underlying intervals, how overlap is counted and what the denominator represents.

## A 12-second fictional reference

These are manually defined **audio-verified reference intervals for the example**, not output from an actual service. Use half-open intervals `[start, end)` in seconds.

| Row | Start | End | Attribution |
| --- | ---: | ---: | --- |
| 1 | 0 | 6 | A |
| 2 | 1 | 3 | A (duplicate coverage of the first interval) |
| 3 | 4 | 8 | B |
| 4 | 8 | 9 | speech, attribution unresolved |
| 5 | 10 | 12 | A |

If you simply add all lengths, the total is 15 seconds in a 12-second clip. That is not 15 seconds of elapsed audio.

1. Take the interval union for each **confirmed** speaker: A occupies 8 seconds (0–6 and 10–12); B occupies 4 seconds. Row 2 does not add elapsed speaking time.
2. The two confirmed voices overlap for 2 seconds (4–6). The union of confirmed intervals is therefore 10 seconds, not 12.
3. One additional second contains speech with unconfirmed attribution. All verified speech covers 11 elapsed seconds; the remaining 1 second is a gap in the reference (9–10). In a real incomplete export, a gap is not necessarily silence.
4. Against the full 12-second clip A is present 66.7%, B 33.3%, and unassigned speech 8.3%. These are separate occupancy percentages, not mutually exclusive shares of a pie. A and B together are present for 83.3% of the clip, and all verified speech covers 91.7%.

If the report instead needs a mutually exclusive timeline, use five bins: A only = 6s, B only = 2s, both A and B = 2s, unassigned speech = 1s, gap = 1s. These bins sum to 12s and the method does not allocate overlapping speech to just one speaker. Do not use an unidentified interval to invent another person.

## Before accepting a chart

- Freeze the exact source audio version and duration. Confirm the unit of each timestamp, and reject negative lengths or intervals beyond that version's duration.
- Keep the original segment text and anonymous labels even if some timing ranges overlap. Merge intervals only in the derived duration calculation for a confirmed same speaker; this is not deduplicating the transcript text.
- Check who is speaking by listening to the overlapping portions and unresolved spans in the authorized audio. Overlap between *caption display intervals* alone does not prove simultaneous voices.
- Label the denominator (entire media duration, verified speech union, or person-seconds). Do not silently switch it between episodes or normalize occupancy values to a pie. If the recording or labels leave gaps, mark unknown coverage rather than reporting an exact acoustic speaking share.

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) provides draft speaker labels when requested; its [input schema](https://apify.com/tubetext/podcast-transcript/input-schema) says the beta estimates attribution using transcript wording and conversational turns, with a single label possible for more than one voice in a sentence. This is useful for navigating a readable draft, not proof of an acoustic speaking-time breakdown or separate overlapping speaker intervals. Timestamped text and the optional raw segments can help locate the audio for human checking; the documented segment format does not promise overlapping speaker identities. If verified per-speaker intervals are essential, obtain a suitable audio annotation or diarization workflow and validate its output before calculating duration.

The [W3C WebVTT specification (candidate recommendation draft)](https://www.w3.org/TR/2026/CRD-webvtt1-20260520/) allows subtitle cue intervals to overlap. That is a formatting rule, not evidence that two people spoke simultaneously.

Static arithmetic example by TubeText Labs, not a live Actor, audio or diarization test. Use only media that you are authorized to process.
