# Preserve the source subtitle when exporting a translated playback copy

When you translate a large video collection, a player may prefer a subtitle beside the video with a matching basename. That convenient playback name must not be the only surviving copy of your reviewed source text.

A [pyVideoTrans user reported an in-place batch translation overwriting their original English SRT](https://github.com/jianchang512/pyvideotrans/issues/743) in February 2025. The maintainer explained that the option intentionally substitutes translated content in the same file so the video player can load the new language. This establishes the behavior explained for that version, not a claim about every current editor. There was no verified recovery of the original. More recently, [a viewer seeking translated captions for roughly 100 hours of recordings](https://www.reddit.com/r/software/comments/1ymqk50/bestinexpensive_appsoftware_to_simultaneously_add/) received suggestions to use separate subtitles instead of re-encoding every video. The request has no confirmed successful delivery or purchase.

## Keep the editorial master separate from the playback slot

Example for an authorized recording with a reviewed English subtitle and requested Chinese translation. Paths and version labels below are fictitious.

| Artifact | Purpose | Replacement policy |
| --- | --- | --- |
| `master/A01/source-en-v1.srt` | Reviewed source text and timing | Never replace by a target-language file |
| `master/A01/target-zh-v1.srt` | Reviewed Chinese translation derived from source-en-v1 | Keep a separate version; preserve source reference |
| `play/A01/lesson.mp4` | Authorized video for playback | Unchanged |
| `play/A01/lesson.srt` | Disposable copy for the current viewing language | Replace only from a verified, reviewed master |

The playback slot is allowed to change languages; the master is not. If your player supports choosing a file manually, select the intended SRT instead of modifying a master to satisfy automatic naming. [VLC's subtitle documentation](https://docs.videolan.me/vlc-user/desktop/3.0/en/basic/subtitles.html) describes loading an external text-and-timestamp file without modifying the video; matching-name behavior depends on the player and settings. Hardcoding the captions is a separate rendering task ([Subtitle Edit burn-in documentation](https://subtitleedit.github.io/subtitleedit/features/burn-in.html)).

## Before and after the translation job

1. Save the original SRT and its byte hash in a separate, verified archive outside the translation tool's output directory. Record the approved source revision, target language and present playback-copy hash. Check that the source archive can actually be reopened before proceeding.
2. Translate a disposable copy, or explicitly select a separate output folder. In-place means content can be replaced, not merely saved beside the original. Verify the source hash after the job. If a new target file is empty, incomplete or in the wrong language, do not replace the playback file or the master.
3. Verify the target against the intended source. A translation may change cue segmentation: [pyVideoTrans #1134](https://github.com/jianchang512/pyvideotrans/issues/1134) describes unexpected merged cues. A different cue count is a review flag, not automatically an error or proof of complete coverage. Check the temporal span and the meaning through affected boundaries.
4. Only copy the reviewed target into the playback slot. Reopen in the intended player and verify a few beginning, middle and end passages. If wrong, restore the previously verified playback copy from its master.

## Recover without pretending the lost file is reproducible

If the only source subtitle was overwritten, stop further writes to that file. Look for an intact authorized prior version, backup, original editor export or saved transcript dataset. Identify which revision it is before declaring recovery. If none exists, do not rename the translation back to the source language or call machine back-translation the original. With an available and authorized source recording, a new transcription is a **new** version: previous editorial corrections may not be recoverable.

[TubeText Any Video / Podcast Transcript](https://apify.com/tubetext/any-video-podcast-transcript/input-schema) can return source-language transcript text, optional SRT, WebVTT and segments from supported remote URLs or an authorized dataset. It does not document an arbitrary target-language translation option, file-backup service or rendered video output. For a local-only/private archive, a local editor may be a better fit; do not upload private media without permission. Its [output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) includes detected language, status and billed minutes; inspect the actual file, not status alone.

Transcribe only genuinely missing source artifacts. If the source is intact but the target translation or playback copy is missing, retry that stage rather than charging for the same audio again. For example, 100 hours is 6,000 minutes, but [the Actor charges each started minute](https://apify.com/tubetext/any-video-podcast-transcript/pricing): 60 files of 59m59s plus 60 files of 40m01s total exactly 100 hours, and count as 6,060 billed minutes if all deliver. At the displayed Free-plan primary rate of $4 per 1,000, that is $24.24 before processing, Actor Start, downstream translation, review and rendering. It is an illustrative primary-event estimate, not a quote or actual run.

Related: [avoiding collisions across different recordings](check-same-stem-transcript-outputs-before-batch-delivery.md). This checklist addresses a different failure: intentionally reusing the *same* playback filename across languages without losing the master. No actual recording, subtitle, speech recognition, translation, playback or paid run was performed.
