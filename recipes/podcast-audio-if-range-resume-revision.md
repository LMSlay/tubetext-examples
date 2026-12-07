# Resume a podcast audio download without mixing two revisions

After a podcast host replaces an audio file, the enclosure URL may look the same. If you append bytes from the new file to an old partial download, the result may have the expected length but contain the wrong episode audio. Check the revision before blaming the transcript.

## Worked example: the byte count can be right and the file wrong

Imagine that a feed points to an 8-byte teaching fixture, not real media. A download of the old version (`ABCD1234`, ETag `"episode-v1"`) stopped after `ABCD`. The new version is `WXYZ9876`, also 8 bytes.

Ask for the remainder only if the server still has the old representation. Save the exact URL, strong ETag and byte count from the original response, and use the same representation (including content encoding):

```http
Range: bytes=4-
If-Range: "episode-v1"
```

| Response | What to do |
| --- | --- |
| Verified single-range `206` for bytes `4-7/8` of the same representation | Append `1234`; result `ABCD1234`. Check offset, response body size and the total. If the response exposes a contradictory validator, don't append. |
| `200 OK` containing `WXYZ9876` | Write a fresh file, don't append. A server can ignore Range even without a revision change. |
| `416`, incorrect range, changed encoding, or no trustworthy prior validator | Revalidate and start a fresh full download if needed. Don't accept a same-length file as proof that it is the same revision. |

Without the revision check, appending `9876` yields `ABCD9876`: still 8 bytes, neither version. Appending a full `200` body yields `ABCDWXYZ9876`, not a valid resume. The arithmetic and byte joins here were checked offline; no server or media file was tested.

For public or authorized audio, recheck playback and make sure an existing publisher transcript matches that edition before paying to transcribe it again. Store private or signed links only where authorized. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents RSS and Apple Podcasts inputs for generating transcripts and timed output; it doesn't validate your partial download. TubeText Labs maintains that Actor. No Actor run was performed.

Source: [RFC 9110 §13.1.5 (If-Range)](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.5) and [§14.4 (Content-Range)](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.4).
