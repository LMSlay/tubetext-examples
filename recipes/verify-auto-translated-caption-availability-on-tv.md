# Verify auto-translated caption availability on TV

A TV player can fail to show captions even when the publisher has an auto-generated source track. Check source availability, translated text, track selection and display as separate steps. Re-transcribing the audio won't fix a player that already has access to the right text but cannot select or render it.

[Electric Eel issue #214](https://github.com/cygnusx-1-org/electriceel/issues/214) reports that another TV app showed auto-generated and translated captions while Electric Eel did not. It doesn't identify the exact videos or app release. This is the reporter's comparison, not a reproduction or a compatibility claim.

## Make the comparison useful

1. Use an approved example video with a known source track. Record the exact video, playback account scope if relevant, source and target locale, expected cue and timestamp, and TV device/app versions. Compare the same video revision and target language in both players.
2. Confirm a nonempty auto-generated source track is retrievable in the authorized workflow. Treat access errors and provider failures separately from a confirmed missing track. Compare the source text at a known cue, not just the name shown in a menu.
3. Request the target locale only via a supported, authorized route. Check actual translated cue text and timestamps. A language in a selector might be an offered target, not a fetched translation. Do not label source-language text as a successful translation or silently substitute a different regional variant.
4. In the destination client, make sure the translated track is selectable and selected. Verify that its expected words appear at the cue in actual playback and disappear in intervening silence. If the track is available but doesn't appear, keep the result separate from a fetch/translation failure; check subtitle display and rendering.
5. Retain an approved source track or sidecar when the destination does not support the target mode. Describe that fallback as a separate artifact, not evidence that the TV menu works. Do not start another paid transcription solely to diagnose the TV client.

## Synthetic acceptance cases

These cases are decisions, not tests run on a television or remote service.

| Fixture | Expected decision |
| --- | --- |
| Source track is missing after a confirmed lookup | Report unavailable source, not failure to display a known track |
| Source fetch is rate limited | Report fetch failure; don't infer absence |
| Source track is present, target language isn't offered | Report target unavailable through that route |
| Menu shows target but fetching translation fails | Report translation availability failure |
| Translation response contains the untranslated source words | Hold language validation |
| Target label is right but speech/cue times come from another cut | Hold source and timing validation |
| Translated track exists but is missing in the TV selector | Isolate track exposure/selection |
| Selected translated track is blank at the known cue | Isolate display and timing after selection |
| Known translated cue is visible at the right time on the TV | Pass that device/version/locale case |
| Comparison player used a different video revision | Repeat with matched source before diagnosing |
| Sidecar renders with a different compatible app | Record sidecar success separately from TV-client support |
| User declines paid ASR and compatible source text exists | Retain the existing text; don't start a new ASR job |

Record evidence for the furthest stage that actually passed. In particular, an available source track is not proof of translated text, and a selected track is not proof of visible captions.
