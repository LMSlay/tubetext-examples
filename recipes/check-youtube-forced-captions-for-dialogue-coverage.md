# Check whether a YouTube caption track covers the whole dialogue

A track can have the right language and still cover only a few scenes. YouTube's [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) describes forced tracks that play when no other track is selected, for example for dialogue in another language. It separately identifies automatic speech recognition (ASR) tracks. A file with valid time codes is not necessarily a full transcript.

### A made-up three-point playback check

| Time | What playback contains | What the export contains |
| --- | --- | --- |
| 00:15 | Ordinary dialogue in the primary language | Nothing |
| 03:00 | A brief scene in another language | Translated dialogue |
| 04:20 | A whistle that explains why a character stops | Nothing |

That file matches only one of the three points. Record it as **partial coverage**, not as evidence the rest of the video is silent. For accessibility, [YouTube's help](https://support.google.com/youtube/answer/2734796) also discusses non-speech information in caption files. These checks flag obvious holes; they don't certify an entire file.

1. On video you own or can review, record the audio selection first. If dubbed audio and original audio both exist, a matching language label alone doesn't say which audio was transcribed.
2. Record the video, source track, track kind and translation target where you can verify them. [YouTube's caption download documentation](https://developers.google.com/youtube/data/reference/rest/v3/captions/download) describes translating an existing track; it does not add dialogue absent from that track. The official download method requires permission to edit the video.
3. Compare a spoken line outside the translated scene, one within it, and an important sound. If a required cue is missing, look for a suitable full track or correct and review a draft using the authorized source audio. Do not call a transcript complete based on a label or on a few valid cues.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents transcript export. Check the returned text against your intended audio before republishing or quoting it. This static example is not a live Actor run or a claim the Actor exposes YouTube's official track-kind metadata or controls the player's default.
