# Did a voice agent actually play the words it generated?

A generated reply, a transcript shown to the caller, and the audio delivered at the receiver are different pieces of evidence. Interruption makes the distinction especially important.

Two reports filed against LiveKit Agents 2.0.0b3 on December 24 describe related but distinct cases: [streaming speech generated ahead of playback](https://github.com/livekit/agents/issues/9493) and [interrupted prerecorded speech supplied to `say`](https://github.com/livekit/agents/issues/9474). They are reports, not an independently verified reproduction or a claim about every version. The second report also illustrates why a correct-looking caption is not sufficient to establish the state of conversation history.

The [LiveKit transcription documentation](https://docs.livekit.io/agents/multimodality/text/) describes synchronization with audio output. Treat this intended behavior separately from measured behavior in your deployment.

## Collect evidence before comparing

Use a synthetic test call or audio you are authorized to record and process. Keep sensitive recordings and signed media URLs out of public logs and examples.

| Evidence | What it establishes |
|---|---|
| Generated text and generated audio | Intended content, not what played |
| Client playback events and interruption timestamp | Output state of that client on its clock |
| Authorized receiving-side audio recording | Audio captured at the receiver, subject to recording quality |
| Captions and stored conversation history | What the respective interfaces recorded |
| Caller response | A response, not proof of comprehension |

Preserve turn ID, recording version, source clock and alignment uncertainty. A recording of audio before the output buffer is not a receiving-side recording. If a receiving-side clip is missing or interrupted by overlapping speech, mark those portions unknown rather than assuming silence or the absence of words.

## Static example: distinguish generated from captured

Assume a fictional test turn contains nine tokens:

`Your package will arrive tomorrow before noon at reception`

The receiving-side recording confirms the first four tokens at an interruption around two seconds. The full history has all nine. In this deliberately simplified example, the recorded prefix is "Your package will arrive"; the five remaining tokens are present only in the generated/history evidence. Do not treat the full sentence as a delivered notification.

| Case | Generated tokens | Confirmed captured tokens | Generated-only tokens in this test | Status |
|---|---:|---:|---:|---|
| Clean uninterrupted capture | 9 | 9 | 0 | matched |
| Verified, complete capture through interruption | 9 | 4 | 5 | mismatch |
| Missing receiver recording | 9 | unknown | unknown | insufficient evidence |

Confirm the recording covers the entire relevant output window before calling the suffix unplayed. If the recording stops prematurely, or the speaker overlaps the agent, the unconfirmed suffix has unknown status. Use token order or aligned segments, not merely word counts; a substitution can preserve the count but change the content.

## Where TubeText fits

For an already recorded, authorized audio or video file available through a supported direct media link, [Podcast Transcript & Video to Text](https://apify.com/tubetext/any-video-podcast-transcript) can produce text and timestamped output for offline comparison. Inspect the [input](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) and [output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) and review uncertain transcription segments against the audio.

The Actor does not capture live calls, measure a client's speaker buffer, inspect internal agent history, fix the reported framework issues, or determine whether a person heard or understood a message. Do not upload private recordings without appropriate permission and approved processing arrangements. Consult current [pricing](https://apify.com/tubetext/any-video-podcast-transcript/pricing) before running.

This is a static workflow illustration using invented text and counts. No LiveKit reproduction, Actor run, recording capture, or paid integration test was performed.
