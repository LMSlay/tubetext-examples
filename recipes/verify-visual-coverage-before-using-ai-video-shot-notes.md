# Verify visual coverage before using AI video shot notes

A transcript can tell you what was said. It cannot prove what was visible. An analysis can return plausible timestamps even when the visual input was missing or when the model didn't sample the moment you're reviewing.

## Record what you verified

| Claim | Evidence required |
| --- | --- |
| Spoken quote | Hear it in the original audio at the cited time; store the correct recording version |
| Text on screen | See the words in that exact cut, not in the ad copy or transcript |
| Visual action or object | Check the frames at the relevant interval; record what is and isn't visible |
| Something never appears | Review the relevant full scope; sparse samples can't prove absence |
| Video invisible to the analyzer | Record access or input coverage as unknown; don't assume the video has no scenes or try to bypass restrictions |

Save the original media ID, an exact version or cut, and a time range you can replay. If a title is too short to read at a sampled frame, inspect the clip directly. If you cannot reach the original lawfully, leave the claim unverified.

## Read returned evidence narrowly

[Gemini's video documentation](https://aistudio.google.com/docs/video-understanding#agentic-video-understanding) describes frame sampling and, for supported agentic requests, selective inspection. Where the response exposes [usage broken down by modality](https://aistudio.google.com/api-reference/interactions-api#Resource:Interaction), zero video input and missing modality details are not the same thing. A positive video count doesn't identify which seconds were inspected or validate a claim.

If you're using [TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema), check the returned status and, where present, the duration, shots and transcript. Keep a shot note as a draft until checked against the original. An empty or missing shots field isn't proof that an event never happened. Do not expect the output to include raw frames or provider modality logs.

**Fictional example:** An ad transcript says “free shipping.” The shot notes also say a “24 hours only” banner appears at 00:02. The words in the transcript are one claim; the banner is another. If the original clip can't be played at 00:02, report the banner as unverified, even if the analysis returned a timestamp. If you later verify the banner, that verifies the specific visual claim, not every second of the clip.

This is a static review workflow. It does not submit media, retry inaccessible videos, or measure the accuracy of either service.
