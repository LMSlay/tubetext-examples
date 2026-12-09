# Keep full episode coverage when a Spotify transcript upload hits the file limit

Spotify's [creator transcript help](https://support.spotify.com/us/creators/article/managing-episode-transcripts-on-spotify/) lists VTT or SRT, timestamps for sync, and a maximum file size of 5 MB. Transcript editing isn't available to every show or in the creator mobile app. Check availability and actual bytes separately from the caption language or the length of the recording.

1. If you can access the native VTT, download an untouched copy. Check the edited file's byte size, format and timestamps before uploading; filename extensions and line counts don't measure size.
2. If a converted file is much larger, check for accidentally duplicated blocks, embedded metadata unrelated to the timed captions, or a non-text export. Save a clean timed text copy with the intended encoding. Keep needed speaker and sound cues.
3. Compare the first, a middle and the last cue against the full recording. A smaller file that lost the final segment is not a successful conversion. Don't upload part one expecting Spotify to assemble later parts; the published instructions describe selecting a file for the episode, not merging uploads.

**Fictional example:** An edited file shrinks below the limit, but its last cue is at 31:42 while the recording continues with speech until 46:10. Restore the missing cues before re-uploading. If a clean full transcript still exceeds the limit, retain it separately and check with the host about a supported delivery option rather than publishing an incomplete file as a full transcript.

For a supported public RSS or Apple Podcasts episode you may process, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can provide an editable starting subtitle file. Verify it against the exact Spotify recording, which may differ. It doesn't upload to Spotify or override show eligibility, the file limit or RSS capabilities. No live upload or Actor run was used for this example.
