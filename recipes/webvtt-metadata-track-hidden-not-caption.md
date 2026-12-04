# Read WebVTT metadata cues without showing them as captions

A WebVTT file can load successfully but still be silent on screen. That's correct for a `kind="metadata"` track: its cue text is for scripts. If your goal is to display spoken lines, use a separate caption or subtitle track. If your goal is to trigger a panel for the current segment, enable the metadata track in `hidden` mode, not `disabled`.

## Minimal same-origin fixture

Save this as `segments.vtt` next to a page and an authorized video longer than five seconds. The two cues are fictional application labels, not transcripts.

```vtt
WEBVTT

00:00:02.000 --> 00:00:05.000
intro_panel

00:00:05.000 --> 00:00:07.000
examples_panel
```

Serve the files from the same local HTTP origin and use `text/vtt` for the VTT response. The example logs the active labels without injecting them as HTML. Start playback or seek after the track loads.

```html
<video controls src="example.mp4">
  <track id="segments" kind="metadata" src="segments.vtt">
</video>
<script>
  const element = document.querySelector("#segments");
  const track = element.track;

  element.addEventListener("load", () => {
    console.log("Loaded", track.cues?.length, "metadata cues");
  });
  element.addEventListener("error", () => console.warn("Track failed to load"));
  track.addEventListener("cuechange", () => {
    const labels = Array.from(track.activeCues ?? [], cue => cue.text);
    console.log("Active:", labels);
  });

  track.mode = "hidden";
</script>
```

| Position after loading | Expected active metadata | Expected on-screen caption from this track |
| --- | --- | --- |
| 1 s | None | None |
| 3 s | `intro_panel` | None |
| 5 s | `examples_panel` | None |

The transition at 5 s uses the start-inclusive, end-exclusive interval. On a seek, compute the current state from `activeCues` rather than assuming every intervening cue fired. This is a test for state at the current time, not for a once-per-event billing or analytics counter.

If you get no cues, check the actual mode and load result before editing the VTT. Disabled tracks are ignored for active-cue processing, and the browser won't fetch a disabled track just to activate its cues. If it fails to load in hidden mode, [inspect the actual track response](webvtt-check-hosted-track-response.md). For speech captions, attach a different file with `kind="captions"` and the correct language. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) can produce optional VTT for supported materials, but it does not generate these application labels or wire up the player.

Static fixture and expected results only; no browser playback or Actor run performed. Sources: [HTML text track modes](https://html.spec.whatwg.org/multipage/media.html#text-track-mode), [active cue algorithm](https://html.spec.whatwg.org/multipage/media.html#time-marches-on), and [WebVTT metadata cues](https://www.w3.org/TR/webvtt1/#webvtt-metadata-cues).
