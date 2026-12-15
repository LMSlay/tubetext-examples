# Verify visual analysis when a video has no audio track

A video can have usable frames without an audio stream. For a question about on-screen behavior, separate container inspection, frame decoding, and speech processing. A transcript error alone does not establish the file's format or why a visual request failed.

## Use a matched set of synthetic clips

Make a short visual fixture with two distinguishable screen states and a known transition. Where supported, test four copies with the same visual sequence: no audio stream, a decodable silent stream, intelligible speech, and a damaged audio stream whose video can still decode. Verify the stream inventory and exact media duration with an authorized tool. Keep notes on player, version and format differences.

| Evidence | Expected handling for a visual-only request |
| --- | --- |
| Valid frames, no audio stream | Describe what is visible if that visual mode is supported; do not invent a transcript. |
| Valid frames, silent audio | Same visual check; do not conflate a silent track with no track. |
| Valid frames, damaged audio | If supported, answer from verified frames and say audio could not be decoded when relevant. |
| Video cannot be decoded | Do not infer the on-screen action from metadata, filename, or transcript. |
| Visual mode or format unsupported | State the limitation; authorized frames or screenshots can be an alternative if supplied. |

Check that each observation points to actual sampled frames or a verified time range. If a short transition falls between those frames, do not assert an exact time. A successful file upload, elapsed processing time, or speech transcript does not prove the visual analysis saw the event.

[Codex #67887](https://github.com/openai/codex/issues/67887) reports three failed visual-analysis attempts on one WebM screencast with no audio stream. The report does not establish why the attempts failed. This static TubeText checklist uses synthetic decisions; it does not reproduce that issue or claim any particular application or product supports those files.
