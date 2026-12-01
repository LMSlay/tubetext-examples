# Use a YouTube SRT when CapCut Mobile has no subtitle import

CapCut's [subtitle import help](https://www.capcut.com/help/how-to-import-subtitles) says its phone app does not directly import subtitle files. Import in CapCut Web or Desktop first, then open the synced project on the phone if your account and project support Cloud Sync.

1. Get an SRT for the **same edit** of a video you own or have permission to use. For your own YouTube upload, start with [YouTube Studio's subtitle download](https://support.google.com/youtube/answer/2734705). For supported public, authorized sources, [TubeText's YouTube subtitle output](https://apify.com/tubetext/youtube-transcript-fast/output-schema) is another option; check [usage pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing) before running. Save the SRT field itself as UTF-8 with real line breaks, not the surrounding JSON.
2. On CapCut Web, put that video on the timeline and use **Captions → Upload caption file**. Select the SRT and check that it creates individual editable text clips. Confirm the first and last captions against the audio before trimming.
3. Save the project to your CapCut cloud workspace and open it using the same account on the phone. Verify both caption clips are editable. If the app doesn't show the synced project or captions, continue on Web/Desktop instead of trying to import the SRT directly on mobile.
4. Keep the original SRT outside CapCut. Display, editing, and exporting a standalone subtitle file are different operations; don't assume the phone project can round-trip the imported file.

A fictional two-cue file to check line breaks and elapsed times:

```srt
1
00:00:01,200 --> 00:00:02,800
Abre el proyecto.

2
00:00:05,400 --> 00:00:08,100
Comprueba el último subtítulo.
```

If the cut starts two seconds later than the source, the remaining cues refer to the wrong timeline; a source cue before that cut may no longer belong in the project. Check the final edit before publishing. TubeText Labs maintains the linked Actor. This example was checked against the documentation; no Actor, CapCut project, or mobile sync was run.
