# Verify approved captions and chapters on audio-only publishing

A published audio item can play while its approved WebVTT or chapter markers were lost during delivery. Check each artifact through the publication path before replacing or retranscribing it.

## Make two matched test items

Use authorized synthetic audio with two named chapter boundaries and a few recognizable spoken cues. Supply the same approved captions and chapter metadata to an audio-only item and a video item using that audio. Match edit points, language and publish settings. Record versions of the media and assets so an older delivery cannot accidentally pass the test.

1. **Ingest:** Confirm each approved asset was accepted and attached to the correct item. A caption file does not prove the chapter asset was attached.
2. **Trim:** Confirm both assets still exist after editing. Check cue timing and chapter boundaries against the trimmed rendition. If either control adds an intro, measure the full timeline rather than assuming the same offset in both paths.
3. **Publish:** Compare the saved assets with the selected delivery entries and their URLs. A workflow may select only assets produced by a video-only step; surviving intermediate files are not proof of publication.
4. **Play:** Open the same public or authorized learner-facing item. Check that the correct caption track can be selected, an early and late cue actually render, and the chapter controls seek to the intended audio. Verify delivery behavior separately from what the admin preview shows.

If an approved file survives trimming but is absent from delivery, investigate the publish selection before commissioning new text. If it is in delivery but cannot be selected, check the player's load and support. If it is visible but early or late, verify trimming, intro and version offsets before changing source captions.

[Opencast #8514](https://github.com/opencast/opencast/issues/8514) describes a possible video-branch-only publication dependency identified by workflow inspection, not a reproduced deployment. This static TubeText checklist uses synthetic states and does not claim an Opencast fix or integration.
