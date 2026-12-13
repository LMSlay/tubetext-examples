# Verify that a subtitle sidecar reaches the target player

An SRT can be on disk and play in the server's web app, yet never reach a TV player. Before commissioning another transcript or changing the video, find the first place where the approved subtitle track disappears.

[Catfyn issue #1](https://github.com/coderastic/Catfyn/issues/1) reports an external SRT missing from one client's menu while embedded subtitles worked. The [client's pinned source](https://github.com/coderastic/Catfyn/blob/d64354e9119db9291d756877a44b0d8dd409fb07/src/catfyn.rs#L319-L337) shows a separate playback-info request for external subtitle loading. That is a path to check, not a confirmed diagnosis of the report.

1. **Storage and discovery.** Verify the selected video revision and the approved sidecar's filename, language suffix and folder. Check the server's [naming and layout rules](https://jellyfin.org/docs/general/server/media/movies/#external-subtitles-and-audio-tracks). A file beside another version of the same movie is not evidence for the version playing now.
2. **Metadata and loading.** Check whether the server advertises the track for that source revision and whether the target client can retrieve and import it with ordinary authorized playback. Keep request failure separate from an empty response. Don't paste private stream links, authorization headers or signed URLs into ticket comments.
3. **Menu and playback.** In the actual target player, select the track, seek to a known cue and confirm the expected text appears at the expected time. Check another cue later in the file. Menu visibility alone is not playback confirmation.
4. **Controls.** Record whether a known embedded subtitle works in that client and whether the same external sidecar works in a reference client. Those are useful controls, not substitutes for successful sidecar playback on the target.

Example: in a synthetic training clip, the approved English SRT should display “Close the green hatch” at about 12 seconds. If the web player shows that cue but the target TV never lists the external track, first check source selection and track delivery. Leave playback unverified until that client displays the approved cue. Keep the original subtitle and video unchanged while diagnosing.

This is a verification checklist, not a live player test or proof that a specific client supports every subtitle format.
