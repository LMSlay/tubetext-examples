# Verify that description timestamps seek in an offline video

A timestamp can look right and still do nothing. Chapters on the seek bar, timestamp text in the description, and links in a transcript are separate controls. Test the one your audience will actually use in the delivered player.

In [openZIM YouTube issue #494](https://github.com/openzim/youtube/issues/494), a contributor reported that the player had working chapter markers, but clicking the 00:12 label in the description of an offline video did not seek. That's one reported setup, not a claim about every archive or browser.

## Use a fixture you can verify without the internet

Use a short video you own with unmistakable landmarks near the beginning, middle and end. For a synthetic 40-second fixture, use three large cards and matching spoken labels starting at 0, 12 and 30 seconds. Choose fixture-specific tolerances up front: for example, within one second and on the expected card. Include a second fixture with the same labels but a different scene at 12 seconds to catch links routed to the wrong video.

| Check in the delivered player | Pass condition |
| --- | --- |
| Description label with pointer | The intended local video reaches the expected position and shows the expected scene. |
| Same label with keyboard | Focus reaches it, and the control activates via its documented keyboard behavior. |
| Chapter marker and transcript link, if shipped | Each surface passes on its own. A working chapter does not prove anything about the description link. |
| Nonzero starting position | Start at 25 seconds before trying 00:12; otherwise you can mistake the existing position for a successful seek. |
| Out-of-range or invalid labels | The label is inert or explicitly unavailable; it must not silently jump to another asset. |
| Offline dependency check | Run the actual delivery artifact in a clean test profile with external network access disabled. A local archive server may still be allowed. Verify the seek doesn't rely on a cached remote player or a YouTube redirect. |

Use [the browser's media seeking behavior](https://html.spec.whatwg.org/multipage/media.html#seeking) to interpret the result. A link changing color, a changed address fragment, or an immediate progress-bar update does not prove that the player finished seeking. When the player exposes a seek-completion event, wait for it, then check the time and scene; otherwise record the observable player position and preview after they settle.

## Record the failure you actually saw

Keep a row for the archive build, player and browser version, media ID and revision, control surface, input method, intended time, actual time and scene, and any external request. Mark unavailable surfaces separately from failures.

- **Description label inert, chapter works:** investigate how the description control is rendered or connected. Re-transcribing does not make it clickable.
- **Time correct, scene wrong:** check the asset version and whether the export trims or retimes the source. Don't copy a source timeline onto an edited export without checking the mapping.
- **Link opens a remote page:** that is navigation, not an offline seek. If local seeking isn't supported, keep a clearly labeled textual timestamp rather than implying a working link.

Transcripts and chapter timestamps can supply time references. They don't implement or validate navigation in your archive. This checklist is a synthetic acceptance procedure, not a tested patch for openZIM or another player.
