# Verify YouTube replay captions after a livestream

A working CC button during a livestream is not proof that the replay has the same captions. [YouTube documents](https://support.google.com/youtube/answer/6373554?hl=en) that its live automatic captions don't remain after the broadcast; the replay can get a separately generated track. That's a statement about YouTube's automatic captions, not every live-caption source.

## Match the replay, track, and review

1. Open the exact published replay, not a scheduled stream, a highlight or a rebroadcast. Record its video ID and which cut or edition you found. Verify the intended spoken or translated language on the replay itself.
2. Select the actual track. If you have authorized metadata, record the track ID, language, kind and last-updated time. [YouTube's caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) distinguishes `ASR` from `standard`; a standard track alone is **not** evidence of human review. Likewise, an old review doesn't cover a replacement track. Tie approval to the current track revision or to the exact caption file with a review record.
3. In the replay, check a known spoken passage near the start, one after a cut or handoff, and the last known spoken passage. Compare both wording and timing, and seek in from earlier and later positions. This catches common gaps and timing drift, but spot checks don't prove full coverage. For a full-coverage requirement, review the complete spoken program against the track.

## Record what you can actually deliver

- **Approved exact revision:** the approved source, replay, and language match, and the required coverage has been checked.
- **Track present, review unverified:** usable for an explicitly labeled draft if permitted, not for a handoff that requires approved captions.
- **Missing or incomplete:** record which track or interval is missing. Request the authorized file for this exact replay, or wait and recheck if the publisher says it's still processing. Do not silently substitute a private meeting recording, newly generated captions, or official minutes.

If you already use [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/input-schema) to inventory accessible captions, `preferManualCaptions` is a preference, not proof of review. To look for an existing track only, explicitly set `aiFallback: false` and inspect the returned source and language when available. Retrieval can still incur [Actor charges](https://apify.com/tubetext/youtube-transcript-fast/pricing). Treat a missing result as unavailable through that check, not proof that captions never existed.

Static example; no playback, API call, or transcription run was performed.
