# Use transcript timestamps as review regions in Audacity

A transcript can tell an editor where to listen. An Audacity label can take them to that position, but it is not a subtitle file or proof the audio was reviewed.

## Choose a point or a region

Audacity's standard labels are UTF-8 text with tab-separated start time, end time, and label text. Time values are seconds into the project. A point has equal start and end values. A region has a later end time.

Save the following as `transcript-review-labels.txt` with literal tabs:

```text
12.400	12.400	Check the product name
33.100	37.800	Verify the quoted sentence against the audio
```

Import the labels text into the project with the matching audio. Select the first label to check a specific point and the second to replay the selected passage. Keep review labels on their own track.

## Catch the timeline mismatch

If a clip starts 12 seconds into the source, a source cue at 33.1 seconds lands at 21.1 seconds on the unedited clip's timeline. Apply that offset only when the clip is a continuous excerpt. After cuts or speed changes, verify against the new timeline instead of subtracting a single offset.

For a handoff, record which audio version the labels refer to. Check one early label and one near the end. Keep an SRT separately when captions are the deliverable; review labels don't replace it. In Audacity's multiple-file export, only the uppermost label track determines the label-based splits, so don't put a review track above the intended split track.

This is a static example. If you already use [TubeText's Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript), adapt its timestamped segments to the three-column format above; the Actor doesn't return Audacity label files.

Sources: [Audacity label import/export format](https://manual.audacityteam.org/man/importing_and_exporting_labels.html) · [Creating and selecting labels](https://manual.audacityteam.org/man/creating_and_selecting_labels.html).
