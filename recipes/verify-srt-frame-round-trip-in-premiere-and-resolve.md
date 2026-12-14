# Verify SRT start and end frames after importing into Premiere and Resolve

If captions look right in the tool that exported them, check them again in the editor that will deliver the video. SRT records elapsed time in milliseconds, not frame addresses. An editor has to place those times on its own timeline. A caption that survives import can still arrive a frame early, a frame late, or disappear at a cut.

[Adobe's SRT import instructions](https://helpx.adobe.com/uk/premiere/desktop/add-text-images/insert-captions/import-caption-file-from-third-party-service.html) and [Blackmagic's Edit page](https://www.blackmagicdesign.com/products/davinciresolve/edit) document support for importing timed text. They are not a guarantee that two versions of two editors make the same boundary choices.

## Compare against a known edit

1. Create a short, constant-frame-rate test clip with a visible frame counter and at least one hard cut. Keep the source clip, exact export revision and original cue timings together. Use the editor's saved sequence rate, for example 30000/1001 rather than interpreting the displayed “29.97” as an exact decimal. Record the timeline origin and whether labels are drop-frame or non-drop-frame. Those labels do not change the elapsed length of a frame.
2. Mark the expected **first visible frame** and **first frame without the cue** independently of the SRT. Include a zero-start cue, one short cue, adjacent cues at a cut, and an example late enough to catch drift. For adjacent cues, identify the wording expected on both sides of the cut.
3. Import the same SRT into a copy of the delivery sequence in each editor. Align it at the intended media start, not at an arbitrary playhead location. Step frame by frame at both endpoints and write down what actually rendered. If a platform is only a review or export target, test its real delivery path too.
4. Record app/version, cut, timeline rate and origin, cue identifier, expected and actual endpoint frames, and whether the cue stayed readable. A cue passes only if both endpoints match and the expected text survives. When adding a VFR test, first map media timestamps to the conformed timeline. Do not assume that source frame number divided by a nominal frame rate is that mapping.

## Static example, not an editor result

At 30000/1001 fps, zero-based frame 1 starts at 33.3667 ms and frame 61 at 2035.3667 ms. A cue intended for frames 1 through 60 could be serialized as 33–2035 ms. A **hypothetical** importer that floors both endpoints to the containing frame would return frame 0 and first-off frame 60. Under that same toy assumption, 34–2036 ms returns frame 1 and first-off frame 61. These are arithmetic examples, not a recommendation to offset all captions or a claim about either editor. Check how the actual editor displays the fixture before changing the file.

| What you see | Check before changing captions |
|---|---|
| All cues offset by the same amount | Track placement, clip in-point, and sequence origin |
| Nearest cuts differ by one frame | File-to-frame conversion and first-off convention, using the fixture |
| Offset grows across the sequence | Exact rate, source/sequence clock, conform and VFR mapping |
| Words match but a short cue vanishes | Imported duration and target minimum; inspect surrounding frames |
| Premiere passes, Resolve does not | Record separate outcomes; reuse the same text and fix the target-specific handoff |

Keep the approved transcript when the failure is timing alone. Do not run transcription again just to fix the timeline origin or an import-rounding mismatch.
