# Review multicam camera switches without losing the master audio

A timed transcript can help an editor locate a change of speaker or a pause. It cannot decide whether another camera is in sync, whether the speaker's first syllable survives an edit, or whether a name graphic has finished. Use transcript times to build a **review list**, not an automatic cut list.

## Prepare the review copy

Duplicate the project before editing. Identify the approved master audio angle or mix, the original media revision, and the transcript source. In a synchronized multicam edit, keep that audio active for picture-only switches. Apple explains [separate video and audio switching in Final Cut Pro](https://support.apple.com/en-my/guide/final-cut-pro/ver23c76c9c/mac).

Before copying a transcript timestamp into a timeline marker, confirm its mapping against playback. A source-file offset is not necessarily a project time. Mark uncertain mappings as unknown. Protect the full graphic interval where a speaker's name must remain visible, not just the first frame; a different camera may obscure or contradict the graphic.

## Build a picture-switch review list

This fictional checklist assumes an interview project with a name graphic protected from 00:00 up to 00:04, a verified master audio mix, and already synchronized angles except where noted. The seconds are review locations in the project, not frame-accurate cuts.

| Marker | Candidate location | Separate evidence | Decision |
| --- | --- | --- | --- |
| A | 00:02 | Name graphic still protected | Hold picture |
| B | 00:06 | Transcript line begins; actual pause not checked | Review boundary |
| C | 00:08 | Pause heard, selected camera aligned, master audio retained | Candidate picture-only switch |
| D | 00:12 | Switch would also activate camera B microphone | Hold; preserve master audio |
| E | 00:15 | Alignment of selected camera unknown | Hold; verify sync |
| F | 00:18 | Repeated phrase appears to be a retake | Review take identity separately |

Only C is ready for editor consideration. Even there, replay several seconds on either side before committing: hear the first and last words, confirm the same audio remains active, inspect the picture and overlays, and ensure lip sync. A visible picture cut need not interrupt continuous speech. A duplicate phrase inside a genuine answer is not proof of a bad take.

When removing a confirmed retake, preserve the original project and explicitly map the revised timeline before reusing downstream markers. Retake removal changes the program's content or duration; switching a camera does not have to do either. Recheck the delivered revision at normal playback speed and compare the audio routing and graphics to the approved version. Keep unverified markers as review notes only; do not guess missing word or frame times.

## What TubeText can provide

[TubeText Any Video Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) lists transcript text and timed sentence lines for supported media you are authorized to process. Those can be used as initial search locations. If you already have a reliable native transcript, reuse it. This guide is a static, fictional review workflow, not an Actor run, camera synchronization, audio editing, automated FCPXML generation, or a live Final Cut Pro integration.
