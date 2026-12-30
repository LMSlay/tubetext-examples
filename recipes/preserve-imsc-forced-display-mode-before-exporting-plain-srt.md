# Preserve IMSC forced-display mode before exporting plain SRT

Some subtitle masters combine ordinary captions with translations of signs or other dialogue that must remain visible in a particular playback mode. Flattening the entire document into one SRT file can erase that distinction, even when every timestamp is correct.

## Inspect resolved styles rather than guessing from text

IMSC 1.3 defines the inherited styling property `itts:forcedDisplay` in section 8.4.5. Its initial value is false. It applies to several content and region elements, so a cue can receive its computed value through style resolution rather than carrying the attribute directly. A presentation processor accepts the application-controlled `displayForcedOnlyMode` parameter; when unset its value is false. In forced-only mode, content with a computed false forced-display value is not visibly rendered. Marking an element as forced does not override independent visibility, timing, or layout restrictions.

Sources: [IMSC Text Profile 1.3, forcedDisplay](https://www.w3.org/TR/ttml-imsc1.3/#itts-forcedDisplay), [IMSC 1.2](https://www.w3.org/TR/ttml-imsc1.2/). The standard describes how forces affect presentation; the application decides when that mode is selected. Region backgrounds may remain visible independently of text. Do not infer text presence solely from a background rectangle.

## Two target outputs from the same fictional master

The table below contains already-resolved values and active intervals from a hypothetical subtitle master, not XML or a full implementation of TTML style processing.

| ID | Interval (seconds) | Text | Computed forced | Otherwise visible |
|---|---|---|---|---|
| sign | [2,7) | EXIT | true | yes |
| voice | [4,6) | Take the stairs. | false | yes |
| hidden | [3,5) | Equipment note | true | no |
| door | [8,9) | [door closes] | false | yes |

Normal mode (forced-only false) retains sign and voice when active; it also retains the door cue. Forced-only mode retains the sign but not the nonforced captions. The hidden note remains invisible in both. End times are excluded in this fixture.

For a plain text SRT reading copy under the first mode, one could make these intervals:

| From | To | Text |
|---:|---:|---|
| 00:00:02,000 | 00:00:04,000 | EXIT |
| 00:00:04,000 | 00:00:06,000 | EXIT + Take the stairs. |
| 00:00:06,000 | 00:00:07,000 | EXIT |
| 00:00:08,000 | 00:00:09,000 | [door closes] |

Here the plus sign denotes two active strings, not literal caption text. Such a flat copy loses original region placement and composition. The separate forced-only reading copy is simply the 2–7 second EXIT cue. Neither SRT encodes the IMSC application's conditional display behavior. Selecting a file or marking a track as forced is a separate packaging and playback decision; do not promise automatic selection across players.

## Verify the existing source before transcribing again

For authorized sources, [TubeText YouTube Transcript](https://apify.com/tubetext/youtube-transcript-fast/output-schema) provides text/timed segments and optional SRT, with caption or AI provenance as available. It does not promise the original IMSC document, computed forced-display styles, exact layout, or a mixed forced/full-track mux. A new speech transcription cannot recover an on-screen translation unless that evidence is captured and reviewed separately.

Keep the authorized timed-text master and source media where available. Resolve inherited styles and intervals before conversion; preserve the forced flag, intended mode, track language and media identity in an external QA manifest. Export a full or forced-only copy only when the recipient explicitly knows which one is needed. Test the actual player with the relevant audio/subtitle selections and seeks, not just a parser's text list. Verify translated signs, dialogue, sound cues and region backgrounds independently.

This static example checks twelve time/mode combinations, including overlap, hidden forced content, normal versus forced-only visibility, and the exclusive end. It does not validate an IMSC renderer or perform an Actor run. Retain a human-approved source and verify target-player behavior before delivery.
