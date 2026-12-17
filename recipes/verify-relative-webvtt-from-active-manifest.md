# Verify that a relative WebVTT file loads from the active manifest

If a subtitle track is selectable but shows nothing, check both **the URL the player fetched** and **the cue it displayed**. A track label in the menu proves neither.

## Build a small fixture

Use the active manifest URL `https://media.example.test/show/ep01/manifest.json` and an external subtitle reference `captions/en.vtt`. With standard [URL resolution](https://url.spec.whatwg.org/#url-parsing), that reference becomes `https://media.example.test/show/ep01/captions/en.vtt`, not a path relative to the page hosting the player. Use a different page path in the test so the two possible bases cannot accidentally give the same result. Use your actual manifest format; these are example values, not a manifest schema.

Serve this synthetic [WebVTT](https://www.w3.org/TR/webvtt1/) fixture from the expected file URL on a test server you control:

```vtt
WEBVTT

00:00:02.000 --> 00:00:04.000
EXTERNAL EN marker
```

Give inline cues and any second subtitle language different markers in the same interval.

| Fixture | What to verify |
| --- | --- |
| External only | The request goes to the manifest-relative URL and the external marker is visible at 3 s. |
| Inline only | The inline marker is visible; it does not depend on an external file. |
| Both | Use different markers and compare against the player's documented source preference. Do not guess the priority or accept duplicate markers as success. |
| Missing external, no inline cues | Record the failed request and verify that the previous track's marker does not remain visible. Check documented error behavior separately. |

Seek to 3 s after the track is ready and then to 5 s, outside the fixture cue. Switch languages and check the new marker, including after a seek. When switching manifests, repeat with a different subdirectory to catch stale use of the previous base. If the right URL succeeds but no cue appears, verify the response is actually WebVTT and check parsing, cue timing and track selection separately.

A [public reference-player report](https://github.com/bitbeamer/webvideo/issues/35) motivates this fixture. The URLs and markers are synthetic. This is an acceptance checklist, not a live test or fix for that player. TubeText subtitle exports can supply WebVTT inputs for supported sources; manifest resolution and playback belong to the destination player.
