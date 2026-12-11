# Map a Bubble transcript response without starting a paid run

The [Bubble API Connector](https://manual.bubble.io/help-guides/integrations/api/the-api-connector) sends a real request when you initialize a live call. If that call starts an Apify Actor, an editor test can create a run. To map fields without going live, use Bubble's manual call response with a fictional payload.

## Map the specific response you intend to use

For a one-video result list, a minimal static example based on the [TubeText YouTube example output](https://apify.com/tubetext/youtube-transcript-fast) is:

```json
[
  {
    "videoId": "mock-video-001",
    "transcript": "This is fictional caption text."
  }
]
```

1. Enter the sample as a **manual call response**. Check that the editor treats this shape as a list of items and that the fields are text. If your screen needs extra fields, model them from the published response for the exact endpoint, not from a different API call.
2. Keep the **start** action separate from the **read** step when using asynchronous runs. A run-creation response represents the run, not its transcript list. Use a separate fixture for that response, save the original run ID, and read that run's result only after success. If it's unclear whether the start action went through, resolve the first attempt rather than starting again.
3. Keep live credentials in a server-side private authentication configuration. Use no real token, subscriber media, or live destination in an example. Control who can trigger a paid workflow; don't make it anonymous.

| Fictional result to check | Expected display |
| --- | --- |
| One matching item has nonblank transcript text | Show that transcript. |
| List is empty or item text is blank | Show an explicit no-result message, not success. |
| Returned run exists but is still running | Show pending; don't start a duplicate. |
| Another item's video ID matches a different request | Don't display it for this request. |

Manual response mapping is not a production test. Before going live, confirm the actual success and failure shapes with an authorized, bounded check; check [Actor pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) separately. No Bubble account, paid request, or live environment was used here.
