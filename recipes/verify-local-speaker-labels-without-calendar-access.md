# Verify local speaker labels without calendar access

A microphone channel identifies the audio source, not the speaker. In an ad-hoc call, a user should not have to grant calendar access or expose their system account name just to label their own reviewed turns.

1. Use an authorized test call with calendar access off. Choose a safe display label such as “Host”. Have the user explicitly confirm which turns the label covers. Record the mapping and approved audience; a setting for one call is not permission to expose the label in every shared export.
2. Try a single local speaker, a shared microphone, and a short remote reply audible on both tracks. Compare the same timestamps across channels to find possible spill. More speaking time, lower overlap or a microphone input label can guide review, but don’t use them as proof of identity.
3. Keep manual labels on the turns they were approved for; do not overwrite them when a fresh export or calendar sync runs. Give uncertain voices generic labels. Verify the export with the intended sharing settings and check that no operating-system name, calendar name or email was copied into it without approval.

| Test condition | Expected result |
| --- | --- |
| One reviewed local voice with an approved name | That label appears on its confirmed turns. |
| Two voices share one mic | Unconfirmed turns remain generic. |
| Remote echo is audible on the mic | Do not relabel it as the local speaker. |
| The user previously set a label | Preserve it across the next export. |
| No approved label | Use a generic speaker name. |

[FluidVoice #1588](https://github.com/altic-dev/FluidVoice/issues/1588) reports repeated manual renaming in calls without a calendar link and extra labels when the microphone picks up call audio. This is a static QA checklist; it does not test FluidVoice or assert that overlap alone can identify a speaker.
