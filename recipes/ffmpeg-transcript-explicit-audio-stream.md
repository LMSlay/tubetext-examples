# Check which audio track you’re about to transcribe

A video can contain dialogue, a dub, and commentary as separate audio streams. If a local FFmpeg extraction has no explicit stream map, its [automatic selection rules](https://ffmpeg.org/ffmpeg.html#Automatic-stream-selection) can favor a stream with more channels. A successful WAV export doesn't prove it contains the intended dialogue.

Use `ffprobe -v error -select_streams a -show_streams -of json input.mkv` to list the channels, stream indices, and available language, title, or disposition labels. Listen to a short excerpt of each plausible track using media you are authorized to process. Labels can be wrong. Then map the confirmed stream explicitly; `-map 0:a:0` selects the first audio stream in the first input, whereas `-map 0:2` selects absolute stream index 2. Do not assume that the index in one file is correct for the next file.

### Local test with two artificial tones

Both inputs last one second. Neither output audio stream in the Matroska example is flagged default. The first is a mono 440 Hz stand-in for the main track, the second a stereo 880 Hz stand-in for an alternate track.

```sh
ffmpeg -v error -y \
  -f lavfi -i 'sine=frequency=440:duration=1' \
  -f lavfi -i 'aevalsrc=0.1*sin(2*PI*880*t)|0.1*sin(2*PI*880*t):d=1' \
  -map 0:a:0 -map 1:a:0 -c:a pcm_s16le \
  -metadata:s:a:0 title='Main mono' -metadata:s:a:1 title='Alt stereo' \
  -disposition:a:0 0 -disposition:a:1 0 -default_mode passthrough sample.mka
ffmpeg -v error -y -i sample.mka auto.wav
ffmpeg -v error -y -i sample.mka -map 0:a:0 main.wav
```

FFmpeg 7.1.5 exported the stereo 880 Hz track automatically and the mono 440 Hz track when explicitly mapped. Channel counts and zero-crossing counts confirmed both outputs. This does not test a player’s default choice, spoken-language recognition, or how any hosted Actor selects an embedded track.

If you need a transcript after checking the track, [TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents direct audio-file URLs. Use it only for media you're allowed to send to a hosted service; you can use local transcription instead for private audio. TubeText Labs maintains the Actor. No real media or Actor was run here.
