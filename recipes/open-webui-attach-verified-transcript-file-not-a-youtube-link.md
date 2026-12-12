# Use a verified transcript file when a YouTube link imports no text in Open WebUI

A citation or attached card can appear even when the text you need is missing. If a YouTube link won't import captions, attach a transcript you have permission to use and check what Open WebUI actually extracted. This is a manual fallback, not a fix for the built-in YouTube loader.

## Make one small text file

Start with your own transcript or an existing export, such as a completed [TubeText YouTube Transcript API](https://apify.com/tubetext/youtube-transcript-fast/api) result. Check the media ID, version if known, language, and whether the text is actual speech. If the export has timed cues, keep each timestamp on the same line as its words. If it only has plain text, don't invent times. Retain the original caption file separately.

Fictional UTF-8 example, `demo-en.txt`:

```text
Media: Demo workshop, recording A
Language: en
[00:04:12] Use the blue tray for parts that need a second check.
[00:07:29] We finish with a count before closing the lid.
```

For a private recording, check who can access the chat or knowledge base and whether your deployment sends file data to external extraction, embedding, or model providers. Use a fictional or approved extract if you can't verify that.

## Attach, then verify the text

| Need | Path |
|---|---|
| One conversation | In the chat, use **+ → Upload Files**, select the TXT file, and wait for processing. |
| Reusable across chats | With permission, add the file in **Workspace → Knowledge**. Once it's processed, open the file and choose **Indexed text** to see what it extracted. Attach just that file or the intended knowledge base to the chat. |

First ask: “In `demo-en.txt`, quote the line about the blue tray and give its timestamp exactly as written.” Check the filename, quote and time against the source. In a knowledge base, look for the line in **Indexed text**, not just the preview. Then spot-check a later cue. A correct answer to one question does not establish full transcript coverage.

- If the expected line is missing from the extracted text, check media and language, verify the export locally, and attach the correct file. An empty file, a description-only result, or the wrong edit will not be fixed by a different prompt.
- If the line exists in indexed text but isn't retrieved, try the exact phrase with just that file attached. For a short file, use **Full text** if the deployment exposes it. With relevant-passage retrieval, only selected chunks may reach the model.
- If the source has no timestamp, say so. A citation's page or chunk number isn't a media timestamp.

The example is synthetic and was checked offline; no file was uploaded to a live Open WebUI instance. See [Knowledge & Documents](https://docs.openwebui.com/features/knowledge/) and [Knowledge Bases](https://docs.openwebui.com/features/knowledge/knowledge-bases/) for UI and permission details.
