# Turn an existing video breakdown JSON into a copy-ready editor brief

If you already have a completed video breakdown, you may only need a readable handoff for an editor. Reformat the existing result before paying for another inference. A document of text and timestamps is not a contact sheet of actual video frames.

[TubeText Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai/output-schema) documents the hook, source URL, shot ranges, narration, visible text and CTA. The [public shortened output example](https://apify.com/tubetext/video-breakdown-ai#output-example-shortened) includes separate `on_screen_text` and `spoken` fields for a shot; its CTA is empty. A formatter can preserve those fields without manufacturing a call to action. The actual shortened example is not a full video or a playback validation.

## A minimal handoff contract

| Item | Copy from an existing result | If unavailable |
| --- | --- | --- |
| Reference | Exact source URL, duration, known media/version identity | Mark unverified |
| Opening observation | `hook.text` and `hook.type` when returned | Unknown |
| Timed observations | `shots` start/end, shot description, spoken and on-screen text separately | Missing or invalid ranges held |
| Call to action | Existing `cta` | Not supplied (not proof there is none) |
| Visual evidence | Authorized actual still from the matching source and position, if independently available | No still supplied |
| Capture scope | Verified run mode and available cut evidence | Unverified; do not infer measured cuts |

Keep successful per-video rows separate from errors, skipped inputs and any `account_summary` row. A channel summary is not another video shot. The public README also says captioned long YouTube videos can use a sampled visual/caption fast path without measured cuts or the audio track. If that mode ran, say so instead of representing a sampled interval as a verified complete edit.

## Fictional editor handoff built from one existing-shaped row

The following notes are newly invented for a neutral product demonstration, not a scraped video or a proprietary script. Assume a 14-second source with the listed observations and four supplied ranges; no actual images were included.

> Source: authorized reference A; exact revision to confirm  
> Duration: 14 seconds  
> Hook: notebook opens flat; demonstration  
> CTA: not supplied  
> Capture mode: unverified

| Valid range | Framing | Visible text | Spoken text |
| --- | --- | --- | --- |
| 0–3 s | Close | Not supplied | See how it opens. |
| 3–8 s | Wide | Lies flat | Not supplied |
| 8–14 s | Medium | Not supplied | Not supplied |

A supplied range of 14–15 s lies beyond the 14-second source duration, so hold it for correction rather than importing it into the brief. This leaves three usable timed notes and one unresolved range. Do not extend the duration or infer silence where the spoken field is blank.

**Stills: not supplied.** If the editor actually needs a visual board, obtain the required frames from footage they can lawfully use and confirm the exact source revision, frame timing, permissions and correspondence with each note. Existing text cannot verify a particular frame, image resolution or pixel-level change.

## Use the brief as a reference, not a final cut

Keep the original dataset and evidence separately from an editable brief. For each supplied reference, choose what to verify against authorized playback, then write an original creative concept. No claim is made that a hook drove conversions or that the source can be copied. If you require verified frames, exact cut alignment, or an edit-ready asset, a text-only handoff does not fulfill that requirement.

This static worksheet from TubeText demonstrates deterministic formatting, not a new Actor feature, a generated still, a paid run, video playback, or a customer performance claim. Review actual charges in the [current pricing page](https://apify.com/tubetext/video-breakdown-ai/pricing) before obtaining a fresh analysis.
