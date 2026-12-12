# Keep Reels transcripts in NiFi FlowFile content

An HTTP 200 can still leave you with invalid JSON if your flow reads a truncated response attribute. In [Apache NiFi InvokeHTTP](https://nifi.apache.org/components/org.apache.nifi.processors.standard.InvokeHTTP/), the response-body attribute limit defaults to 256 bytes when you set **Response Body Attribute Name**. A transcript can exceed that limit before it looks long on screen.

This is a static recipe for importing an existing TubeText transcript export. All examples are fictional; no Actor or live NiFi deployment was run.

## Read the correct response

1. Use a saved authorized export or get the dataset of the [exact completed Apify run](https://docs.apify.com/api/v2/actor-run-dataset-items-get). Confirm the run and dataset identity first. Use the read-only dataset route, not `run-sync` or a “last run” URL. Some Apify GET routes can start runs.
2. For InvokeHTTP, leave **Response Body Attribute Name** unset, leave **Response Body Ignored** at `false`, and read the `Response` FlowFile's **content**. Leave transcript text outside attributes. Keep any credential in sensitive configuration and do not copy it to a FlowFile, URL or log.
3. Confirm `invokehttp.status.code` is 200 and the content parses as the expected JSON array. An error response or wrapper object should enter an error path. Keep the known source identity with the response and reject a mismatch. Do not decide that a 401, 429, or 5xx means the video has no speech.
4. Read `shortcode`, `status`, `language`, and `transcript` from the [Reels output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema). Separate usable text from empty output, no-speech outcomes, and budget stops. Check the returned row, not just the run status, before indexing.

## Replay only after the read

Save a validated snapshot in private storage. Keep the exact run, source slot and artifact version, and compare a digest on recovery. Reuse the same bytes after a partial write; flag a digest conflict instead of replacing prior results. Apply the same checks to repeated downstream writes.

[NiFi provenance replay](https://nifi.apache.org/nifi-docs/user-guide.html#replaying-a-flowfile) sends a FlowFile back to the connection that fed the component which emitted the selected event. Check the destination before replaying. Prefer a downstream step that reads the validated snapshot and cannot call a paid start route. Restrict provenance and content access; keeping the text out of attributes does not make the stored content public-safe.

Ten offline assertions checked a 703-byte mixed-language JSON response, a truncated copy, 401/429/503, unexpected response shape, usable versus missing text, and separate no-speech and budget-stop outcomes. The scenario verifies the parsing boundary only, not live NiFi behavior or billing.
