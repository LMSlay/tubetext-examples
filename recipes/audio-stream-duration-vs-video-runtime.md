# Check whether the audio ends before the video

If a transcript stops well before the video ends, first check the audio track you actually sent. A video can keep showing slides or an end card after its audio stream has ended. It can also carry a full-length stream containing silence. Those look similar in the transcript but call for different checks.

## Compare the stream and the file

For a local copy you are allowed to inspect, list the audio streams and the container duration:

```sh
ffprobe -v error -select_streams a \
  -show_entries stream=index,start_time,duration:format=duration \
  -of json input.mp4
```

The `format.duration` field describes the container; the `stream.duration` fields refer to the selected streams. If there are several tracks, match the stream index to the one your exporter sent, rather than picking the longest. Compare the stream start and end on the same timeline. Some formats omit a duration or estimate it, so missing metadata does not prove the track is short. Inspect the exact exported audio or play it near the cutoff before drawing a conclusion.

## Check the last few seconds of audio

- **Video 6:00; audio from 0:00 to 4:45; last cue at 4:43.** Inspect 4:43–4:45. The missing 1:15 of video runtime does not itself imply missing speech.
- **Video and audio both 6:00; last cue at 4:43.** Listen to the sampled audio after 4:43. If someone is still speaking, check the extraction and transcript before asking for a retranscription. If the rest is silence or music, keep that separate from missing speech.
- **Wrong language or commentary track.** Fix the stream selection first. A longer transcript from the wrong track is not better coverage.

These are made-up examples, not a live run. For an existing public-video transcript, compare its final cue to the audio before treating the video runtime as a coverage denominator. See the [official ffprobe options](https://ffmpeg.org/ffprobe.html#Main-options) and the [public-video transcript tool](https://apify.com/tubetext/youtube-transcript-fast).
