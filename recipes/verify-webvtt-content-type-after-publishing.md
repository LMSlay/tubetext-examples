# Verify WebVTT content type after publishing

An upload receipt can show the right file while the player's URL serves the wrong media type or stale bytes. Verify the delivered response before replacing an approved subtitle file.

[Pollinations issue #22365](https://github.com/pollinations/pollinations/issues/22365) reports incorrect MIME metadata in a mocked upload. [BigBlueButton issue #27007](https://github.com/bigbluebutton/bigbluebutton/issues/27007) reports a separate case at the delivery layer: caption responses returned plain text rather than the documented type. Neither shows that every player rejects the same response. [WebVTT defines the media type as `text/vtt`](https://www.w3.org/TR/webvtt/#text-vtt).

1. Start with a short authorized UTF-8 VTT file and an expected cue. Preserve its approved revision or byte hash. Note the upload metadata as one observation, not as proof of delivery.
2. From the authorized player session, inspect the actual GET for that track. Confirm that the final response has a usable body, that its media type is `text/vtt` (a charset parameter is not a different media type), and that the decoded body matches the approved file. Check for a stale revision, a login page returned with status 200, and redirects to unexpected content. A HEAD response or a 304 without a verified cached body does not establish which cues the client received.
3. In the target player, select the track and check the expected cue at its timestamp. Write down the HTTP result and playback result separately. Correct headers do not prove playback, and one player displaying a cue does not make a wrong header correct.
4. If the bytes are right but the type is wrong, check your publishing and serving configuration before spending on transcription or changing the cues. If the bytes are stale, verify the exact served revision before changing the approved source. Keep signed URLs and credentials out of notes, and do not make a private track public to debug it.

For a fictional `training.en.vtt` expected to show “The light turns green” at 12 seconds, a successful upload but a final response containing an HTML login page is a delivery failure, not a caption-generation failure. A `text/vtt` response with the right bytes but no cue in the target player is a separate playback investigation.

This is a verification checklist, not a deployed fix or live playback result.
