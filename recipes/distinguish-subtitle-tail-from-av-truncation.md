# Distinguish a subtitle tail from truncated audio or video

A container's total duration can include time after the last picture or audible sample. Don't use a container-to-stream duration comparison by itself to discard a long export.

1. Keep the source and output until review is complete. Record the intended cut and the selected video, audio, and subtitle tracks. Measure their last visible frame, playable audio sample range, and last cue end on the same presentation timeline. Account for nonzero stream starts or edit offsets. If your probe shows only container duration or missing stream endpoints, mark that information as missing and inspect actual playback.
2. Compare like for like: the source picture against the output picture, and each required source audio track against its output. Check framing, the final spoken words, and the last few seconds of playback as well as the numbers. Matching duration still doesn't prove the original content survived.
3. Review subtitle tails separately. If the final cue extends beyond the picture and sound, verify whether the destination is supposed to preserve that timing, clip it at the intended cut, or require padding approved in advance. Check the last line in the destination player or validate the separate timed-text file as appropriate. Don't silently change a reviewed caption to make the validation green.
4. Set a tolerance from the actual timing precision and delivery format, not just a fixed number from a different workflow. If picture or sound is genuinely missing, or the ending couldn't be inspected, hold the output for review rather than accepting it because one duration matches. If only a subtitle tail explains the difference, apply the chosen caption policy before approving.

[movie-av1-converter issue #12](https://github.com/ivan-strogan/movie-av1-converter/issues/12) reports a source container 1.24 seconds longer than the reported audio and export, with the difference attributed to a final subtitle cue. The reported validator discarded the export. This case illustrates what to check; it is not independent verification of the encode or a claim that a fix shipped.

*TubeText*
