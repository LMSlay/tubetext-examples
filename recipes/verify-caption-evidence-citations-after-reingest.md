# Verify caption evidence citations after re-ingesting a track

Import the same approved caption track twice. Check that a search result still points to the same video, track and time interval, and that the second import doesn't create duplicate passages. Use a local fixture to test this without accessing a live channel.

## Fixture and expected results

| Input | What to check |
| --- | --- |
| Same video, track, revision and cue boundaries | A second import returns the same citation IDs and passage count. |
| Same video and timestamps, different language or track | The new citations are distinct; a search result identifies the right track and language. |
| Revised caption text or timing | New searches return the active revision. A historical citation either resolves to the original retained revision or says it's unavailable; it must not quietly display new text as old evidence. |
| Empty result, blocked access or temporary provider failure | Record distinct outcomes. A temporary or permission error is not evidence that captions don't exist. Do not publish that failed attempt as a successful revision. |

Keep the original video ID, track identifier, source revision, language, start/end time and evidence status with the passage. If you generate citation IDs yourself, use an identity scoped to the video and track revision, not just a filename, cue text, or timestamp. Use a deterministic cue ID or ordinal to distinguish same-time cues. Keep the status unchanged on repeated imports: finding a passage in a caption does not verify what the speaker claimed.

For a live test, use only a channel and caption track you are permitted to access. Keep the live check separate from the local fixture and do not put credentials or private caption text into test output.

This workflow was prompted by [YouTube Investigator #1](https://github.com/misarescu/youtube-investigator/issues/1). Ten synthetic assertions checked repeat IDs/counts, track separation, revision switching, the unverified label and one failed import. No live YouTube API, OAuth, search ranking, provider error categories, or external MCP was tested.
