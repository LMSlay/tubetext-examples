# Review overlapping dialogue and meaningful sounds in video captions

A speech transcript can be accurate yet leave out the sound that makes a scene understandable. Conversely, inserting a sound label just because a visual action suggests it can invent an event that is not audible. Review overlapping speech and relevant non-speech cues against the actual audio track, rather than treating every transcript gap as silence.

## Why use a separate cue review?

The [W3C WCAG 2.2 prerecorded captions explanation](https://www.w3.org/WAI/WCAG22/Understanding/captions-prerecorded.html) includes understanding-critical sound effects and speaker distinctions alongside spoken content. The [DCMP captioning tip sheet](https://dcmp.org/learn/225-captioning-tip-sheet) addresses important effects occurring alongside dialogue, including placement to make both readable. For a particular deliverable, check its editorial specification and target player's formatting support.

A September 27, 2026 contribution to the [Whisper hallucination discussion](https://github.com/openai/whisper/discussions/1873) reports repeated erroneous words over mixed sounds and voice, and asks for a way to indicate overlapping material rather than invent a transcript. This is a user report, not an independently reproduced model error or a guarantee that overlap can be detected automatically.

The [W3C WCAG 3 issue about consistent captions](https://github.com/w3c/wcag3/issues/464) also identifies user needs for consistent speaker, language and sound information. It is an open drafting discussion, not a finalized conformance criterion.

## Collect a review candidate, not a new closed-caption master

For videos you are authorized to analyze, the [TubeText Video Breakdown Actor](https://apify.com/tubetext/video-breakdown-ai/output-schema) offers scene intervals and descriptions, visible text, spoken content, and sound metadata. Its [input schema](https://apify.com/tubetext/video-breakdown-ai/input-schema) describes an optional transcript using platform captions or speech recognition. These are review aids. The output is not documented as an exhaustive list of audio-event timestamps, names of speakers or certified accessible captions. Platform sound metadata does not establish an audible event or its timing.

Use a separate review log with these fields:

- approved delivery cut and selected audio/caption track identifiers;
- candidate interval on that exact cut's clock and type of suspected event;
- observed dialogue and independent sound evidence from authorized playback;
- existing caption text and its interval;
- source of the sound, whether that source is actually established, and whether its identity is already known to the viewer;
- significance for understanding, whether it overlaps speech, and whether the target player can show both clearly;
- reviewer decision and pending issues.

Do not infer an audible impact from a visible door movement, decide the speaker's real identity from a face, or infer the presence of a track from a platform label. If sound or speech isn't intelligible, record the uncertainty for a human reviewer. If the track cannot be listened to with permission, leave the candidate unverified.

## Six invented review intervals

The following intervals and observations are wholly fictional text fixtures. No audio, film or existing caption file is reproduced. In a real review, the observations must be supported by the authorized sound track.

| ID | Time in approved cut | Review observation | Existing captions | Decision |
|---|---|---|---|---|
| S1 | 00:04–00:07 | A character speaks while an audible offscreen bell interrupts them; the source and relevance are confirmed | Speech appears, no bell indication | Meaningful cue missing; preserve speech and add a synchronized sound label |
| S2 | 00:10–00:12 | Door moves visibly, actual audio could not be checked | No caption | Unverified; do not invent a door sound |
| S3 | 00:15–00:18 | Two overlapping voices, only one line intelligible | Both attributed to a named person | Check and correct attribution; do not guess the obscured words |
| S4 | 00:21–00:24 | An audible alarm is important and already accurately signaled | Sound indication matches event and speech remains readable | Keep; do not duplicate a cue from another track |
| S5 | 00:27–00:29 | A faint background tone is verified but unrelated to understanding the scene | Dialogue present | Apply the requested editorial spec; do not displace meaningful speech |
| S6 | 00:31–00:34 | A relevant unidentified offscreen noise occurs, later revealed on screen | Caption names the future source | Avoid revealing information before the sound can be identified; mark only what is established |

S1 is not resolved by concatenating the effect label after the dialogue ends. Preserve the temporal relationship. For example, if the spoken interval is [4, 7) seconds and the verified bell occurs [5, 6), their intersection is [5, 6), one second. In an editable cue format they may be represented as simultaneous events if the target format and renderer can present both. Test the rendered result without relying on coincidental overlap of text boxes. If a target does not support this display, a qualified caption editor should choose a compliant presentation that retains the information and temporal meaning.

## Final acceptance is on the actual delivered cut

Listen through the authorized final sound track, compare with the delivered captions, and review cue significance, timing, readability, source attribution and placement. Compare the delivered player with and without captions. Keep an existing accessible-caption track intact when producing a separately labeled dialogue-only derivative; never erase meaningful cues in the original just to simplify text analysis.

Report precisely which candidate intervals were checked, which were corrected and which are still uncertain. Completion of an ASR export is not evidence that all important cues are present or that a version has passed accessibility review.

This is a static QA recipe, not an Actor run, an automated audio-event detector, a substitute for a caption professional, or a statement of legal or accessibility conformance.
