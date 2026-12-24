# Reconcile localized video deliverables against the approved cut and scope

A video production can have an approved full-length edit and a shorter promotional version. The same target language can require two writing systems, a specific dubbed audio version, or a distinct timed-text role. An SRT with the right file name can still belong to the wrong cut.

This is a static handoff worksheet for producers and localization teams working with media they own or are authorized to review. It is not a dubbing tool, an IMF validator, or a broadcast compliance certification.

## Why the cut matters

In an [Ofcom decision from September 2023](https://www.ofcom.org.uk/siteassets/resources/documents/about-ofcom/bulletins/broadcast-bulletins/2023/issue-481/ofcom-decision---casualty-drama?v=330117#page=1), the optional subtitles included language that did not occur in the aired soundtrack. The regulator found a breach. A valid subtitle track and an otherwise approved episode were not enough. The decision does not establish that an older cut was the actual cause.

For professional delivery, [Netflix's dialogue-list scope](https://partnerhelp.netflixstudios.com/hc/en-us/articles/360000427707-Dialogue-List-Scope-of-Work) calls for updating the dialogue list to the final picture version. Its [conformance workflow](https://partnerhelp.netflixstudios.com/hc/en-us/articles/52854972115987-Originator-Studio-Conformance) distinguishes realignment from reviewing new, changed and removed dialogue. A timing shift alone cannot resolve a content change.

[MovieLabs' November 2026 practice for IMF](https://docs.movielabs.com/md/manifest/practices/manifest-imf/) explains how a composition-specific playlist references audiovisual components. Component reuse can avoid duplicate work, but the resulting presentation needs its own valid association. This worksheet does not implement that format.

## 1. Establish the expected set before counting files

For each contractual master, record:

- approved scope revision and acceptance criteria;
- asset and cut identifier, duration, edit revision, actual source byte hash or an equivalent trusted composition identifier;
- spoken/dubbed language, target subtitle locale and writing system, role and output format;
- approved source audio and subtitle file identities, supplier delivery date, proofing status, and release authorization.

Treat a writing-system requirement separately from a spoken-language requirement. For example, an approved Mandarin dubbing track might be paired with both simplified- and traditional-written Chinese subtitles, if the actual contract calls for this. Do not infer that two subtitle scripts require two different voice tracks, or that either is a Cantonese dub.

Use only the currently approved scope; preserve superseded requests as history. If the contract is changed, compare which deliverables were added, removed or changed. Do not silently reuse the previous acceptance or discard a previously approved file.

## 2. Compare the actual file and the referenced cut

Retain the delivered file hash and the cut/track identity it was produced and reviewed against. Verify the actual contents with the intended playback settings, including the start, middle, end and edit points. Verify each relevant segment after a cut changes; sampling is not a guarantee of full-language or accessibility quality.

If captions were approved for the original full version, neither identical program title nor a matching target locale proves they fit the short version. A new visual edit can also be the same duration as the earlier edit. Reuse a component only if the intended composition and its review context are established. Check any shared source against the actual edited presentation; do not simply transplant timestamps or remove the final cues.

For multi-input transcodes, [AWS MediaConvert's documented audio selector defaults](https://docs.aws.amazon.com/mediaconvert/latest/apireference/jobtemplates-name.html) can use a default input track when an expected selector is absent. Output language metadata can also be configured separately from input language. This is a useful example of why a successful encode and the expected tag do not prove that each segment contains the correct spoken language.

## 3. Keep a deliverable ledger

### Fabricated example (not a real media package)

Scope R2 asks for both full edit F2 and short edit S2, with Mandarin dub, simplified subtitles and traditional subtitles for each. The earlier approved request R1 used an older short edit S1 and specified a different spoken-language track for one deliverable.

| Expected R2 item | Delivered evidence | State |
|---|---|---|
| F2 Mandarin audio | Matching F2/approved audio, review complete | Accepted for this example |
| F2 simplified subtitles | F2, matching locale and reviewed file | Accepted |
| F2 traditional subtitles | F2, correct metadata but content not reviewed | Awaiting review |
| S2 Mandarin audio | S1 track; same duration, old edit identity | Wrong cut |
| S2 simplified subtitles | S2 metadata; old S1 review only | Awaiting correct-cut review |
| S2 traditional subtitles | No file | Missing |

A seventh file for the superseded R1 spoken language is recorded in history as outside R2 scope; it cannot substitute for the short Mandarin audio.

There are six required items, two accepted, two awaiting review, one wrong cut, and one missing. Five expected rows have a candidate and one additional legacy file exists, for six observed files total. The file count happens to equal the requirement count, yet four requirements are not accepted. Track extra files and duplicate exports separately from the denominator. Change approval deliberately when a corrected delivery is reviewed; do not count an unreviewed retry as new accepted work.

## Where TubeText fits

[TubeText Any Video & Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript) can produce transcript and optional subtitle-format material from supported, authorized inputs. See the [public output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema). Its detected language and text/timing fields are evidence for a text review, not a contractual manifest, cut identifier, complete multi-track inventory or human acceptance certificate.

Use already available transcripts if they are tied to the exact source. If a file is missing, an optional new transcription of the correct authorized source might be useful; it does not translate, conform and certify the entire delivery by itself. Confirm the actual source audio, use the provider's current pricing, and obtain an authorized language reviewer where required. No Actor, translation, audio/video renderer or media asset was run in preparing this example.
