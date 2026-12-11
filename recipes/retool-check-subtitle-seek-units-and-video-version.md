# Check subtitle seek units and video version in Retool

When a clicked subtitle jumps to the wrong point, first check the timeline and the unit. This can be a player binding issue, not a transcript error.

1. Bind a cue to the exact source video and edit version. A different cut may have a different timeline even if its title and duration match. In a table, pass the selected cue's stable record, not its visible row position.
2. Parse the [SRT timestamp](https://www.loc.gov/preservation/digital/formats/fdd/fdd000569.shtml) into one internal unit. `00:00:12,345` is 12.345 seconds or 12,345 milliseconds. This check assumes an ordinary nonnegative cue strictly before the known end of the recording.
3. Test the installed player with a public 60-second fixture containing a visible marker. [Current classic Retool docs](https://docs.retool.com/classic-apps/reference/components/video#videoseekto) document milliseconds for `seekTo`; an [older Retool staff post](https://community.retool.com/t/additional-attributes-for-video-player/4746) described seconds, so don't copy the old example without checking. Apply the verified conversion once. If the edit, time, or duration is unknown, keep the caption readable but disable the jump.

For an existing [TubeText export](https://apify.com/tubetext/youtube-transcript-fast/output-schema), keep timing from the actual SRT or timed chunks. Plain transcript text alone doesn't give a seek time.

```js
function cueMs(cue, video) {
  if (!cue || cue.videoId !== video.id || cue.version !== video.version) return null;
  const m = /^(\d{2}):([0-5]\d):([0-5]\d),(\d{3})$/.exec(cue.start || "");
  if (!m || !Number.isFinite(video.durationMs)) return null;
  const [, h, min, sec, ms] = m.map(Number);
  const start = ((h * 60 + min) * 60 + sec) * 1000 + ms;
  return start < video.durationMs ? start : null;
}
const video = { id: "v1", version: "edit-B", durationMs: 60000 };
const cue = { videoId: "v1", version: "edit-B", start: "00:00:12,345" };
const checks = [
  cueMs(cue, video) === 12345,
  cueMs({ ...cue, version: "edit-A" }, video) === null,
  cueMs({ ...cue, videoId: "v2" }, video) === null,
  cueMs({ ...cue, start: "00:01:00,000" }, video) === null,
  cueMs({ ...cue, start: "" }, video) === null,
  cueMs({ ...cue, start: "00:72:01,000" }, video) === null
];
if (checks.some(x => !x)) throw Error("Unexpected seek decision");
```

These six static checks use fictional IDs. They don't run Retool, measure playback precision, or call a service.
