# Verify meeting subtitle exports when segment end times are missing

If a meeting transcript has start times but some segments have no usable end, keep measured times separate from estimated display times. An estimated end can make a cue playable, but it doesn't show when the speaker actually stopped.

1. Save a copy of the approved transcript and recording. Make a short fixture with a measured end, a missing end before a later start, two segments with the same start, and a final segment with no end. Rename one speaker in the source. Check that the export uses the approved new name and doesn't change the words or cue order.
2. Review the fallback policy before export. The next strictly later cue can give a provisional end if it falls within the media. It may include a long silence, so confirm it against playback. Don't use a next start that is equal to or earlier than the current cue. If the final end can't be reviewed against a reliable media duration, leave it marked for review instead of silently inventing a measured endpoint.
3. Parse both files and compare the same cues. In SRT, check numbering and comma-separated milliseconds. In WebVTT, check the `WEBVTT` header and dot-separated milliseconds. Verify that ends follow starts, that cues stay within the media, and that speaker labels survive in the target editor. Preserve legitimate overlap where the delivery format supports it.
4. Check the uncertain cues against the actual meeting media before delivery. If an export format can't carry an estimated-time flag safely, retain that flag in a separate review record instead of inserting it into the speaker's caption.

[Ouvira #241](https://github.com/davimatosms/ouvira-app/issues/241) proposes SRT/VTT meeting export. This checklist uses nine synthetic end-time decisions, including invalid ends, same-start cues and a final cue without a measured end. It did not run Ouvira, test file parsing or playback, or validate an actual recording.
