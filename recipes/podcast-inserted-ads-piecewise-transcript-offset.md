# Check inserted-audio boundaries before shifting podcast transcript times

If transcript highlights are correct at the beginning but drift after a break, check whether the listener received the same audio version. A single time offset cannot fix audio that was inserted or replaced only partway through the episode.

## Fictional episode

| Same spoken landmark | Editorial audio | Listener audio |
| --- | ---: | ---: |
| Introduction | 0:20 | 0:35 |
| First question | 2:30 | 2:45 |
| Answer after the midroll | 8:10 | 8:55 |

Here the listener version has a 15-second intro insertion, then a 30-second midroll insertion. The first two landmarks are +15 seconds; the answer is +45. A global +15 shift leaves the answer 30 seconds early. This example assumes the underlying speech is otherwise identical.

1. Match the exact episode and identify both audio deliveries. Spot-check the same phrase before and after the break, not just episode title or total duration.
2. If you control both versions and know the edit boundaries, map only the unchanged segments and leave the inserted or replaced spans explicitly unmapped. Keep the original timestamps alongside the mapped timestamps; don't force a cue across two discontinuous segments.
3. If you cannot establish the version or the boundaries, don't present generated times as exact links into every listener's playback. Work with a stable authorized source or label the offset unknown.

[Apple Podcasts for Creators](https://podcasters.apple.com/support/5316-transcripts-on-apple-podcasts) documents that dynamically changed portions may not display in its transcript. That is a platform behavior, not proof of what happened on a specific episode. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) documents optional timestamped text, segments, and subtitle files for supported sources. Its output times do not establish a universal timeline for differently delivered audio. TubeText Labs maintains that Actor. This is a static fictional example; no episode was downloaded or run.
