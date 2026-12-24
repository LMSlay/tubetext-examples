# Audit translated SRT against approved source cue boundaries

A translated caption file can have the correct words but still introduce a new caption crossing an editorial cut. Before accepting a whole translated feature or course, compare the translated file against the **approved caption track for the same edit**, then review any deliberate timing changes.

## Inputs

- Export each approved source-language track separately from your editor. Keep its original file, track identity, edit/version identifier and time origin.
- Produce a translated track from that specific export, not from a fresh speech-to-text pass. Preserve a mapping of source cue IDs to target cues while translating. Ordinary SRT sequence numbers can be renumbered by an editor; use them as identities only if the mapping is explicitly preserved.
- Use the exact final edit and its verified shot or scene boundaries when checking visual timing. Keep language and track scope separate. Do not send confidential footage or captions to third-party services without authorization.

Adobe's [Translate captions documentation](https://helpx.adobe.com/premiere/desktop/add-text-images/insert-captions/translate-captions.html) describes creating a translated caption track from existing captions, including imported SRT. It does not establish that every source cue boundary will remain unchanged. [Export caption tracks](https://helpx.adobe.com/premiere/desktop/render-and-export/export-files/export-caption-tracks.html) documents the available output types; choose the required format for delivery rather than assuming every SRT contains all accessibility metadata.

## Compare without automatically retiming

The following invented data uses integer milliseconds, source cue IDs preserved by a translation manifest, and an independently confirmed scene cut at 4000 ms.

| Source ID | Approved interval | Proposed target interval | QC result |
| --- | --- | --- | --- |
| 1 | 0–1800 | 0–1800 | Timing unchanged; text still needs review |
| 2 | 2000–3900 | 2000–4200 | Changed end; newly crosses cut |
| 3 | 4100–6000 | missing | Missing source mapping |
| 4 | 6100–7900 | 6100–7900 | Timing unchanged |
| 5 | none | 8100–9000 | Extra target cue; requires mapping |

Compare each track separately. Reject duplicate source IDs in a supposed one-to-one mapping; preserve missing and extra IDs as explicit review results. Detect reordered cues. For a proposed cut at time `c`, a cue crosses it only when `start < c < end`; merely touching the boundary is not a crossing under this screening rule. Confirm the editor's actual frame and interval convention before delivery.

A changed cue is a **review item**, not necessarily a defect. Translation can require more time or different segmentation. An approved one-to-many or many-to-one edit needs an explicit mapping and a reviewer decision, not a blind positional comparison. For the example above, the result is one changed boundary, one missing cue, one extra cue and one cut crossing. A reviewer should watch and listen to the sequence, check the translation and reading speed, and approve or revise the target track. Apply client-specific language and accessibility guidelines. Netflix's [timing guide](https://partnerhelp.netflixstudios.com/hc/en-us/articles/360051554394-Timed-Text-Style-Guide-Subtitle-Timing-Guidelines), for instance, permits certain dialogue to span shot changes and allows retiming for readability; those are delivery-specific rules, not universal SRT validation.

## Where TubeText fits

If authorized source material has no usable caption file, [TubeText YouTube Transcript & Subtitles API](https://apify.com/tubetext/youtube-transcript-fast) can return a text transcript and an optional SRT. Its [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) exposes the language, source, status and SRT; it does not document an immutable source-to-translated cue mapping or an editor sequence track identifier. Selecting an available caption language is not the same as translating an approved cue track. If you already have an approved SRT, start with it instead of paying to regenerate it. Check [current input and pricing](https://apify.com/tubetext/youtube-transcript-fast/input-schema) before running; optional AI fallback and platform start charges can apply.

For authorized rendered reference videos, [Shot-by-Shot Video Analysis](https://apify.com/tubetext/shot-by-shot-video-analysis) exposes shot start/end estimates in seconds from scene detection. The product documentation says that short shots and flash frames can be removed or merged. Its boundaries are review candidates, not a replacement for the locked editorial timeline or frame-accurate delivery validation. Do not join source-video timecodes to an edited program without verifying the timeline mapping.

This is a static QC workflow and synthetic example, not a live Actor, translation, video editor or accessibility-compliance test. It uses no private footage and does not require an Actor run.
