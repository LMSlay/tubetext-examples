# YouTube audio-language watch time is not subtitle-language usage

A Spanish audio track and Spanish captions are two independent choices. YouTube describes an audio-language breakdown of views and watch time for multilingual audio, and separately lists a **Top subtitle/CC languages** report in the Audience tab. A high value in one is not evidence of a high value in the other.

- **Audio language:** use it to examine playback of the original and dubbed audio on videos you manage. YouTube may default to a preferred audio track; playback does not necessarily mean the person manually chose it. [YouTube multilingual audio](https://support.google.com/youtube/answer/13338784)
- **Subtitle/CC language:** use this report to check which subtitle languages appear in the audience breakdown. Read its actual metric and scope. It doesn't establish which audio tracks those viewers heard, whether viewers downloaded text, or which languages a particular video has available. [YouTube Audience reports](https://support.google.com/youtube/answer/9314416)
- **Text availability:** open the exact video's subtitle picker and distinguish a provided caption track from automatic translation. A subtitle-language report is not a manifest of the current track files.

## Two identical totals, different overlaps

In a synthetic set of 100 view sessions with complete instrumented data, 30 had Spanish audio and 20 had Spanish subtitles. Those 20 subtitle sessions could all be among the 30 audio sessions, or none could overlap. Both cases have the same separate totals. This is a counting example, not an assertion that Studio gives a joined session-level export.

When comparing languages, use the same content scope and date range if possible. If one report is channel-wide or using watch time while the other shows views, leave them separate. Do not use the smaller count as an overlap or treat suppressed/missing data as zero. High usage is a reason to investigate, not proof that adding a dub or captions caused the change.

If you need a Spanish reading copy for a specific authorized video, check [the actual track and returned language](youtube-auto-dub-caption-language.md). [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast) can extract accessible public caption text; it does not provide private YouTube Studio usage data or audio/subtitle intersections. Static example; no Studio account or Actor run.
