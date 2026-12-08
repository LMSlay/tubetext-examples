# Place an H5P video question after the spoken answer using SRT timestamps

Use timed captions as an editing reference for H5P Interactive Video. The timestamp inside an SRT cue tells you when caption text is displayed. It does not tell H5P where to put a question. An author still chooses the interaction's **Display time** and whether to **Pause**.

## Example: don't interrupt the second half of the explanation

This subtitle fixture is invented; it is not an Actor result or a published course.

```srt
1
00:00:12,000 --> 00:00:14,000
A backup keeps a separate copy.

2
00:00:14,100 --> 00:00:17,400
Sync mirrors changes, including deletions.

3
00:00:21,000 --> 00:00:23,000
Now let's set a retention policy.
```

| Authoring choice | Draft position | What to verify in the actual player |
| --- | --- | --- |
| Ask which method preserves a separate copy | 0:18, after both cues | The learner hears the second sentence before the question appears. |
| Pause for an answer | Display time 0:18–0:18, Pause on | Playback pauses; after answering or dismissing, it resumes normally. Check your installed H5P version. |
| Add a new-topic bookmark | Around 0:21 | Seek to the real start of the retention section, not just the first caption if visuals introduce it earlier. |

A pause at 0:14 would come before the distinction is complete. A time at 0:18 is only a draft: listen to the version embedded in the course and check roughly 10 seconds around the interaction. If a two-second intro was added, the original 0:18 anchor would shift to roughly 0:20 only if nothing else was cut. Use a fresh export or verify the timeline directly for edited sources. The last subtitle at 0:23 doesn't show where the video ends; silent footage may follow.

## Prepare the reference

1. Start with the exact video and caption language in the course. If you already have the original captions, use them. For a supported YouTube video you have permission to process, [TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers `includeSrt`; check the [documented SRT output](https://apify.com/tubetext/youtube-transcript-fast/output-schema). Check the output contains the intended cue before proceeding. This is a TubeText-maintained guide.
2. Mark the cue that completes each explanation, then put the question after it. If the answer is visible but not spoken, use the video itself to choose the time.
3. Set the interaction [in H5P's editor](https://h5p.org/tutorial-interactive-video). Preview before publishing, checking from continuous playback and after seeking to just before the question. Avoid reading the answer aloud through the interaction or exposing it in the prompt.

This is a manual workflow. It does not create an H5P package, install captions in H5P, access private LMS media, or automate question creation. The example was checked against the cue times and H5P's documentation, not played back in a live course.
