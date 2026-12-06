# Check podcast playback seeking before regenerating timestamps

If a podcast streams from the start but neither the scrubber nor transcript links can jump ahead, test an ordinary player seek first. A correct cue tells the player *where* to go. It does not make the URL or player seekable.

## Separate the player, file, and cue

1. Pick one public episode you own or have permission to test. Match the RSS enclosure to the audio the player actually opens. Keep the episode ID, final audio host, and media revision; do not paste signed query parameters or credentials into a bug report.
2. Try the same manual scrubber seek and cue click at a known spoken phrase. Compare fresh streaming playback with local playback of the **same audio**. If neither streaming action moves but the same cue works on the local copy, debug the stream or player first. If the scrubber moves but only the cue goes to the wrong place, check cue parsing and episode revision first.
3. Check small HTTP ranges on the audio enclosure itself, not the RSS XML or episode web page. On a modern curl, run the following against your authorized public media URL (the example domain is a placeholder):

```sh
curl --location --max-redirs 5 --max-time 8 --max-filesize 2097152 \
  --range 0-1023 --dump-header - --output /dev/null \
  'https://media.example.invalid/episode.m4a'
```

Check the **final** response. A valid `206 Partial Content` with `Content-Range: bytes 0-1023/...` confirms this probe was served; it does not prove the mobile player can seek throughout the file. For a second probe, choose a later small range known to be inside the object length. A final `200 OK` can mean the path ignored the Range header, even if it advertises `Accept-Ranges`. A `416` can mean the requested offsets are outside the file; recheck the length and revision rather than labeling the host broken. Byte offsets are not playback seconds.

| Fictional observation | Check next |
| --- | --- |
| Both streaming seeks stay at 00:10. The local copy lands on the expected line. The final audio URL responds with 200 to a valid range. | Check redirects, range handling on the delivery path, and whether the player can load that format. Keep the transcript. |
| Small ranges return 206, but the stream's scrubber still won't move. | Check the player's reported duration and seekability, the container or index, and a second playback client. The range result doesn't establish the cause. |
| The scrubber lands at 02:30 and plays the expected line; the transcript click seeks to 00:02. | Check the cue parser's time units and the timestamp it sends before changing the file or retranscribing. |

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/output-schema) can provide timed text for eligible RSS and Apple Podcasts episodes. It doesn't configure your media host or fix playback seeking. Use an existing aligned transcript if you have one; running the Actor can incur charges. This is a static diagnostic, not a test of the example URL, a particular player, or the Actor.

Sources: [Apple Podcasts feed validation](https://podcasters.apple.com/support/829-validate-your-podcast) · [RFC 9110 HTTP range requests](https://www.rfc-editor.org/rfc/rfc9110.html#section-14).
