# Isolate an audio batch failure before setting a duration cap

In [Codex issue #68686](https://github.com/openai/codex/issues/68686), a reporter got a transcript from a short mono M4A, while longer stereo recordings sent with a summary request failed. That comparison changed three variables. It is evidence of a failure, not a measured time limit.

Start with permitted test audio and one small known-good excerpt. Confirm the selected stream decodes; record the file revision, selected stream, codec, sample rate, channel layout, duration, prompt mode and tool version. If you run requests, set a cost ceiling first. This checklist has no provider calls.

| Check | Change from control | Keep fixed | If the behavior changes |
| --- | --- | --- | --- |
| Duration | Use a longer prefix of the same source | Stream layout, sample rate, codec, prompt mode and tool version | Duration is a candidate within this setup; repeat and vary length around the failure before setting a cap |
| Channels | Compare the same excerpt encoded as mono and stereo | Duration, codec, sample rate, prompt mode and tool version | Check stream handling; a single encoding comparison does not prove a provider-wide limit |
| Prompt mode | Request transcript alone versus transcription and summary combined, if both are supported | Identical file bytes, stream, settings and tool version | Separate the two steps and check which stage loses output |

For each run, record whether the tool returned the transcript, whether coverage actually reaches the file's end, and whether the summary failed after a transcript was available. A general error can hide multiple failure modes. Do not retry a successful transcript solely because a downstream summary failed. When changing several variables is unavoidable, document the confound instead of naming a cause.

[TubeText Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) has a per-item transcript export for supported media; it is not a repair for the Codex attachment flow and this example does not establish TubeText's limits or real-world success. Keep private recordings in the environment approved for them.
