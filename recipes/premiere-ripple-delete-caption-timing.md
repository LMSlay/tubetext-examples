# Fix Premiere captions after a ripple delete

If your captions match the original footage but go out of sync after a cut, check which timeline the SRT describes before transcribing again.

## Try two anchors around the cut

Duplicate the sequence and choose one line on either side of the planned removal. In this synthetic example, the timeline starts at zero, playback speed is unchanged, and the cut removes exactly two seconds.

| Cue in original sequence | Edit | Expected cue in final video |
| --- | --- | --- |
| 00:03–00:04, “Start here” | Remove 00:07–00:09 | 00:03–00:04 |
| 00:12–00:14, “Save the clip” | Same cut | 00:10–00:12 |

The cue before the cut should stay put. If you shift the entire SRT by two seconds, that first line becomes early. If a cue spans the cut, play what remains and trim, split, or remove the cue to match the words that are still audible.

## Check the caption track and the exported file

1. Check Sync Lock on the relevant audio and video tracks. Adobe documents it for operations such as ripple deletes and trims. Separately check where the subtitle cue actually lands after the cut; don't assume the caption track moved because the audio did.
2. If you imported an SRT, Premiere put the cues on a caption track. Reimporting the original SRT at the beginning of the edited sequence can put the original timestamps back. Keep the source SRT separately and change the cues in the final sequence.
3. Export the active caption track as an SRT sidecar. Play it with the exported—not the source—video, and spot-check a line before and after each cut and one near the end.

If the words are already right, fix the timing for the final sequence first. The example above is an expected timing check, not a test in an installed Premiere build.

Sources: [Adobe: Sync Lock](https://helpx.adobe.com/nz/premiere/desktop/edit-projects/change-clip-sequence/sync-lock-to-prevent-changes.html), [import a caption file](https://helpx.adobe.com/ie/premiere/desktop/add-text-images/insert-captions/import-caption-file-from-third-party-service.html), [export caption tracks](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-caption-tracks.html).
