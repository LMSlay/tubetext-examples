# Benchmark speech transcription only for videos that need it

If your goal is to summarize spoken content, start with a usable authorized caption track. An accessible title or video description is not a transcript, and a caption lookup failure does not prove the video has no caption track.

Make three buckets: usable captions, audio needed and authorized, and skipped or unverified. Keep the reason when a video is skipped, particularly for inaccessible tracks or audio that cannot leave your device.

**Fictional pilot:** Twelve saved talks would total six hours, but nine have usable existing captions. The three remaining talks account for 80 minutes. If policy permits local audio processing for all three but only 20 minutes may leave the device, compare local and cloud on that same 20-minute subset. Do not divide an 80-minute local job by a 20-minute cloud bill. Keep the other 60 minutes local or skipped.

For the local route, count wall-clock time from opening authorized media to usable text, peak memory, and missing or unusable output. [whisper.cpp's benchmark documentation](https://github.com/ggml-org/whisper.cpp#benchmarks) distinguishes its encoder benchmark from running a model against an audio file. For a hosted route, count charged minutes, start fees and retries; output language and timestamp quality should be checked on the same inputs.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents returning text, timestamps or SRT on supported public videos. Its AI fallback is on by default. Turn it off if you intend a caption-only experiment; the hosted caption step itself is not a local-processing promise. Review [the current prices](https://apify.com/tubetext/youtube-transcript-fast/pricing) rather than assuming retrieval is free. TubeText Labs maintains the Actor. No model or Actor was run for this example.
