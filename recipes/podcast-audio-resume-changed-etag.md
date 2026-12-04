# Don't resume a podcast audio download across an ETag change

A podcast enclosure URL can stay the same even when the host replaces its audio. If a download broke halfway through, don't append bytes from a new representation to the partial file just because the URL and total byte count still match. Check the source before trying to fix a truncated or out-of-sync transcript.

## Check what the resume actually returned

Save the original response's strong `ETag` with the partial file, if the server supplied one. For an authorized download, a resume request can pair the next byte offset with the original validator:

```http
Range: bytes=4000-
If-Range: "edit-a"
```

A server that evaluates the conditional range ignores the range if the validator no longer matches. A server can ignore the range for other reasons too. Treat a full `200 OK` response as a separate download; never append it. If there is no usable validator, take a fresh copy rather than guessing that two pieces came from the same audio. A weak ETag (prefixed with `W/`) cannot be used in `If-Range`.

| Fictional result | Safe interpretation |
| --- | --- |
| `206`, `ETag: "edit-a"`, `Content-Range: bytes 4000-9999/10000`, 6,000 bytes received | The exact saved prefix has 4,000 bytes and the confirmed continuation covers the remainder. Inspect the assembled copy before use. |
| `200`, `ETag: "edit-b"`, 10,000 bytes | Same total length as before, but a different representation. Save it separately and verify playback and cue alignment. |
| `206`, first returned byte 3999, or mismatched validator | Don't append. Investigate the response or fetch a fresh complete copy. |
| `416` | That request didn't provide a continuation. Check the advertised total and the local file; don't mark the local copy complete based on status alone. |

After obtaining a complete file, compare the actual media duration and at least one near-end spoken reference against the transcript. If the transcript belongs to an older edit, preserve that original pair and keep the new file separate. Conversely, a transport error isn't a reason to regenerate an already-matching transcript. [See how to distinguish enclosure byte count from duration](podcast-rss-enclosure-bytes-vs-duration.md).

For an authorized public episode whose matching timed transcript is genuinely missing, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) is a separate transcription option, not a validator or repair tool for partial downloads. Don't put signed or subscriber feed URLs in an issue report.

Sources: [RFC 9110 If-Range](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.5), [Content-Range](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.4), and [206 response handling](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.3.7). Static example only; no live download or Actor run.
