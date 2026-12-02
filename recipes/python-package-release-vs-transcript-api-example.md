# Check the output contract before replacing a Python transcript library with an API

A Python example that calls a hosted transcription service is not a drop-in replacement for an installed caption library. Before changing your workflow, write down what the next step reads from the current output: language, cue start and duration, original subtitle file, or plain text.

1. **Match the installed package and release.** Read the name and version from your dependency lockfile. Open that release on PyPI and follow its documentation or source link. [PyPI's metadata guide](https://docs.pypi.org/project_metadata/#project-links) distinguishes author-provided links from verified links. Verification at upload does not establish that the linked docs describe your installed release.
2. **Compare one representative video and one failure case.** Use authorized public material if testing a hosted public-video tool. Check the required language and timestamp units, whether segments or SRT are requested, and what a missing transcript looks like. Don't send private media to check a public integration.
3. **Keep a small adapter at the boundary.** In the fictional example below, an existing editor expects cue durations in integer milliseconds. Convert unambiguous seconds in the adapter, validate each cue, and leave its timing unknown if the service only returned plain text. Don't silently interpret every number as seconds; confirm the actual schema and units first.

| Fictional backend response | Adapter result |
| --- | --- |
| Cue start 1.250 s and duration 0.600 s | start 1,250 ms, duration 600 ms |
| Text only, no timing | Text retained, timing missing; no timed cue passed to the editor |
| Requested language absent | Report language missing, rather than silently replacing it with another language |

The [TubeText Python examples](../python/) call hosted Actors through the Apify client; the [YouTube Transcript Fast input](https://apify.com/tubetext/youtube-transcript-fast/input-schema) documents optional raw segments and SRT. Check [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) if you decide to run it. The rows above are sample adapter contracts, not the Actor's response schema or results from a migration test.
