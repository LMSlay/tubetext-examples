# Verify YouTube captions after a Studio audio edit

The link can stay the same when the content changes. [YouTube Studio's editing help](https://support.google.com/youtube/answer/2902117) distinguishes trimming a segment, erasing a song while trying to preserve other audio, and muting all audio in a segment. Don't reuse a prior transcript solely because the video ID is unchanged.

| Current replay | Caption check |
| --- | --- |
| Segment removed | Check the last cue before the edit, first audible cue after it, and a later anchor. Don't apply a blanket offset without checking the actual cut. |
| Music erased and some dialogue remains | Listen to what actually survived; align cues with the retained words instead of assuming all dialogue remained. |
| All audio muted in the segment | Don't present old speech captions as current audible speech. Verify what resumes at the boundary. |
| Edit or captions still processing | Record pending and recheck; don't claim the speech was removed or start paid transcription from an uncertain revision. |

For a live replay, label any earlier live-caption capture separately. [YouTube's automatic-caption guidance](https://support.google.com/youtube/answer/6373554) says a live automatic track is not retained as the replay automatic track, which can differ.

For a fictional review, the public replay is silent at 02:00–02:12 but yesterday's SRT still has words there. Keep that SRT as a labeled historical record if authorized. Check the current selected caption track before publishing a current transcript. The [TubeText YouTube transcript input](https://apify.com/tubetext/youtube-transcript-fast/input-schema) can help export an available track but does not certify that a Studio edit has propagated through media and captions. This is a manual QA checklist, not a live edit or Actor test.
