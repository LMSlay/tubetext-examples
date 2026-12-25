# Audit the time it takes a video to deliver its title promise

A [December 2026 creator feedback discussion](https://www.reddit.com/r/aitubers/comments/1yo0hcy/comment/19ubuppohda83/) illustrates a useful distinction: reviewers believed a statistics-video opening introduced the promised new question clearly, but argued that a recap delayed the actual explanation. One reported that the main topic began around four and a half minutes into the video. These are reviewers' observations, not a verified media audit or evidence that retention improved after editing.

The mere appearance of a title's keyword, a compelling hook and a substantive answer are three different events. Record evidence for each before deciding what to edit.

## Separate the content timeline from performance

| Evidence | What it can tell you | What it cannot establish |
| --- | --- | --- |
| Recorded title/thumbnail and their revision date | The viewer-facing expectation | What every viewer understood or saw |
| Spoken or visible introduction | When the promise is first meaningfully stated | When the promised value was actually delivered |
| Reviewed demonstration, explanation or reveal | Where substantive delivery starts and, if applicable, finishes | Retention or sales improvement caused by that section |
| Authorized owner analytics | Observed audience behavior within a selected period | A causal explanation from the public content alone |

The [TubeText Video Breakdown output schema](https://apify.com/tubetext/video-breakdown-ai/output-schema) lists optional `title`, `durationSeconds`, `hook` (roughly the opening three seconds), `keyMoments`, `structure`, `shots`, `pacing`, `transcript` and status/error fields. Those are useful for proposing timeline markers. They are not guaranteed precise first-frame timestamps, and they do not measure private audience retention. A label such as `payoff` is a candidate for human review, not a verified fulfilled promise.

[YouTube's audience-retention guidance](https://support.google.com/youtube/answer/9314415?hl=en) defines the Intro metric separately: it describes the audience still watching after the opening 30 seconds. The first three seconds of a content-analysis field are not that metric. YouTube says more granular second-by-second retention is available for dates from November 25, 2026 onward; earlier periods can be less detailed. Highlighted moments depend on detection and minimum video length/view volume; absence of a highlight is not evidence that no problem exists.

## Build a review sheet

1. Use your own or otherwise authorized material. Preserve the video version and the exact title/thumbnail version that your audience saw. If you cannot match historical metadata to the analytics period, label that uncertainty. Do not infer which title an individual viewer saw.
2. Write down the concrete promise in your own words. If the title promises a demonstration and an explanation, record them as separate requirements. A word match in a transcript is not enough.
3. Mark where the promise is stated, where setup or recap starts and ends, where substantive delivery begins and where it is completed. Use transcript timing and visual evidence where available; use manual review of the matching authorized video when precise timing matters. When a marker is uncertain, record an interval or missing value instead of inventing a frame.
4. Classify detours: useful prerequisite, optional recap, unrelated tangent, or unclear. A long setup is not automatically bad if the promised explanation depends on it. The goal is to identify a testable editing hypothesis, not impose one duration on every topic.
5. Separately compare owner-authorized Analytics for the exact video and reporting period, including the Intro percentage, retention near the reviewed sections, traffic source and audience segment where available. Watch for delayed reporting and changes in audience mix. Don't use public views or engagement rate as a substitute.
6. Decide on an owner-approved edit or chapter clarification only after reviewing the relevant material. Validate the revised timeline and title together. A subsequent improvement without a controlled comparison is not proof that one change caused it.

## Fictional example

The video, title and timestamps below are invented. No actual creator material was downloaded, analyzed or edited.

Title promise: show how a small change to a puzzle's rules changes its answer.

| Time range | Reviewed role | Explanation |
| --- | --- | --- |
| 00:00–00:09 | Opening hook | Introduces the puzzle |
| 00:10–00:29 | Promise stated | Explains which rule will change, not the answer |
| 00:30–04:29 | Setup / recap | A different earlier example and background |
| 04:30–06:00 | Substantive delivery | Explains the alternate rule with an example |
| 06:00–06:20 | Completion candidate | Result and conclusion, human review required |

The promise-to-start delay is 260 seconds (270 − 10), while playback-start-to-delivery is 270 seconds. A strong opening indication at 10 seconds does not reduce the latter to 10 seconds. If the introduction were edited to bring the substantive section to 00:45, the new playback-start-to-delivery would be 45 seconds; the fictional difference would be 225 seconds. This calculation predicts no retention change. The Intro metric and the audience retention at 04:30 are both **unknown** here.

If the exact onset occurs somewhere in a reviewed shot from 04:25 to 04:35, report the range rather than claiming frame-exact 04:30. When a title promises two distinct outcomes, keep one marker per outcome. Do not treat an initial teaser for the second as completion of both.

## Static acceptance checks

- Capture the actual video and metadata revision.
- Record promise stated, substantive start and fulfillment separately.
- Distinguish opening hook from the owner-only 30-second Intro metric.
- Compute delays only for compatible, reviewed timestamps.
- Preserve an unknown or bounded time rather than guessing an exact onset.
- If the promised result is not verified, keep completion unknown.
- Do not infer private retention from a public play or engagement count.
- Treat an ordering improvement as a hypothesis, not a guaranteed retention or revenue increase.

This is a static content-review worksheet. No Actor was run, no retention analytics were accessed, and no video, title, thumbnail or channel was modified.
