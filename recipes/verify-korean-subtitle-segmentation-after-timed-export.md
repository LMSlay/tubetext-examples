# Check Korean subtitle segmentation after a timed export

A good plain-text transcript can become a bad subtitle file. In [FunASR issue #4075](https://github.com/modelscope/FunASR/issues/4075), a user reports that the same Korean recording produced readable plain text, but the timed outputs broke words and put nearly two minutes into one cue. That report concerns one specific setup, not all Korean transcription.

## Compare the timed and untimed outputs

1. Keep the approved plain text and the original timed export. Check that both refer to the same recording edit, language and audio track. Comparing a Korean translation with a Korean transcript of different audio can look like a segmentation error.
2. Read adjacent cues together. Look for split words, punctuation inserted inside a word and missing or repeated phrases. A fluent reviewer should decide whether a break changes the text. Don't strip punctuation wholesale: a quotation, ellipsis, acronym or multilingual phrase may need it.
3. Check duration and timing separately. Flag a cue that exceeds the delivery specification, then listen to recover its boundaries. A valid timestamp range can still contain multiple speakers or unrelated phrases. Useful word timings, where available and verified, can assist retiming; do not infer a word boundary from every model token.
4. Build a corrected copy and play it with the final media. Listen around several repaired joins, including the ending. Verify the cue actually displays at the intended time and that all approved speech is still represented.

| What you see | What to do |
| --- | --- |
| Readable text but an unusually long cue | Find natural divisions in the audio; don't allocate equal seconds per character. |
| Word appears broken across two cues | Read and listen across both before joining or moving text. |
| Correct words in both exports but reading speed is too fast | Review cue duration and layout using the actual delivery spec. |
| Text exists but timing is absent or unrelated to the recording | Keep the text and mark timing as unverified until aligned. Don't invent timecodes. |

[WebVTT](https://www.w3.org/TR/webvtt1/) defines timed cues but does not validate Korean wording. Use your destination's Korean instructions: [Netflix's guide](https://partnerhelp.netflixstudios.com/hc/en-us/articles/216001127-Korean-Timed-Text-Style-Guide) distinguishes translated subtitles and Korean SDH; its requirements don't automatically apply to other platforms.

If the authorized recording truly lacks usable text, [TubeText's audio and video transcript Actor](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) lists draft transcript and subtitle outputs for supported sources. It does not fix another tool's cue segmentation or certify delivery. This checklist is not a live run.
