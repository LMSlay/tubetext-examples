# Map a source shot timestamp to the right place in an edited video

A shot note at 00:08.200 belongs to the file analyzed. If the editor trims the clip or uses it twice, it does not become a single marker at 00:08.200 in the final cut. [OpenTimelineIO's time-range guide](https://github.com/AcademySoftwareFoundation/OpenTimelineIO/blob/main/docs/tutorials/time-ranges.md) distinguishes a clip's source range from its range in the parent track.

For a simple forward clip at normal speed, find each placement that includes the source point. Use half-open ranges: the in point belongs to the clip, but the out point does not. Then add the point's offset from the source in to the clip's timeline position.

| Fictional placement of the same source | Source range | Timeline start | Source point 00:08.200 appears at |
| --- | --- | --- | --- |
| Main scene | 00:06.000–00:09.000 | 00:12.000 | 00:14.200 |
| Recap | 00:08.000–00:09.500 | 00:22.000 | 00:22.200 |
| Earlier cutaway | 00:01.000–00:04.000 | 00:03.000 | Not present |

Keep the source file ID or version, its time origin, the edit version and the clip instance together. A redelivered export or alternate cut may have different placements. If you have only the final export, review that export directly; the source timestamps alone cannot recover its edit. For a shot interval, intersect it with each used source range first. Retimes, reverse playback, transitions and nested timelines need the actual edit mapping, not this simple offset.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) documents timecoded shot evidence for supported authorized public videos. Use those notes to locate events on the analyzed video and verify the placement in your editor. An analysis timestamp is not an OTIO project or an automatically editable cut. All times above are fictional; no editor import, video or Actor was run.
