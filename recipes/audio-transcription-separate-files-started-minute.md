# Estimate transcription costs when every file starts a new billed minute

Before uploading a batch of short clips, ask whether minutes are rounded **per successful file** or **after adding the batch**. The same amount of speech can lead to different usage even without changing the model.

## Fictional batch

Take 20 clips of 3 seconds each. Assume every clip contains speech and returns usable output.

| Input | Total duration | Units if rounded up per successful file |
| --- | ---: | ---: |
| 20 separate clips in one run | 60 seconds | 20 started minutes |
| One 60-second file | 60 seconds | 1 started minute |

For example, the public [Gramsesh Transcriber output schema](https://apify.com/gramsesh/transcriber/output-schema) describes started minutes for successful files and zero minutes for other statuses. Its [pricing page](https://apify.com/gramsesh/transcriber/pricing) has a separate run-start event. Sending 20 separate clips in one run avoids repeated starts, **not** repeated file rounding. Twenty separate runs may add 20 start events.

- Add minutes from delivered rows and reconcile the separate run-start charges. Zero minute units on a silent result do not establish a zero-cost run.
- Keep the files separate if you need independent IDs or exact clip-local times. If you join ordinary owned clips, save their boundaries first: a cue at combined second 7 belongs to clip 3 at local second 1 in this example. Check cues that cross boundaries and model context changes rather than counting merged outputs as automatically equivalent.
- Verify the endpoint, output type and input rights before comparing services. For supported public podcast episodes, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/pricing) has its own transcript, processing and optional-feature terms; the table above is **not** a quote for that Actor. TubeText Labs maintains that Actor.

This is a static calculation, not an upload, a vendor benchmark, or a measured invoice.
