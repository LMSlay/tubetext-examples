# Verify subtitle tracks before delivering an offline video package

A [December 25, 2026 Stremio issue](https://github.com/Stremio/stremio-bugs/issues/3071) reports that a paying Supporter user could view a preferred Turkish external subtitle online but could not find that subtitle after downloading the video on Android. Repeating the download did not solve it. The issue is open; neither the cause nor an eventual fix or refund has been established. [Stremio's plan page](https://addons.stremio.com/plans) lists download management, but that does not establish all external subtitle tracks are supported offline on every client.

This is a useful acceptance-test pattern for your **own or explicitly authorized media and subtitle files**, not instructions to download someone else's content or a fix for Stremio.

## Requested, available, downloaded and rendered are different states

Android's [Media3 downloading guide](https://developer.android.com/media/media3/exoplayer/downloading-media) shows how selected adaptive-media tracks are included in a download request; the playing media item must match the downloaded subset. Its [MediaItem documentation](https://developer.android.com/media/media3/exoplayer/media-items#sideloading-subtitle-tracks) describes separate subtitle URI, MIME type, language and optional selection flags. The default source factory has limitations, including sideloading for multi-period DASH. This documents one developer API rather than establishing any specific third-party player's implementation.

Check separate external subtitle files as separate assets. A default language preference changes neither the file bytes nor the supported playback formats.

## Fictional manifest for an owned training video

| Asset | Media revision | Track | Language | Local file checked? | Network-off playback accepted? |
|---|---|---|---|---|---|
| Training video | V2 | Video | — | Yes | Yes |
| Approved subtitles | V2 | SUB-EN-2 | en | Yes | Yes |
| Approved subtitles | V2 | SUB-TR-2 | tr | No — remote URI only | No |
| Earlier subtitles | V1 | SUB-TR-1 | tr | Yes | No — wrong revision |

Requirement: V2 with English and Turkish. **That package fails acceptance.** Video and English are locally available; the desired Turkish V2 file is not. V1 Turkish is a distinct artifact, not a replacement. Seeing `tr` in a menu or online does not pass the offline requirement.

Keep a source/version manifest alongside the authorized files. Include media identifier, revision, observed duration, actual local byte size and digest, track identifier, language tag, MIME or container type, source/approval revision, local availability, and required/optional status. Do not mark remote references as downloaded or use fabricated digests. Preserve the approved text and original timing.

## Acceptance checklist

1. Confirm that the media and each required language track can be copied and delivered under your rights and authorization. Verify the target device/player/format limits.
2. Ensure the exact version of the video and each required subtitle is present locally. Verify bytes and digest against your manifest. Distinguish adaptive stream selections from separately stored subtitle assets; neither is guaranteed by the other.
3. Open the delivered package with network access disabled, not just while the video is buffered. Verify that the expected track appears and can be selected without contacting a remote server.
4. Restart the player or device as appropriate and repeat the offline check. For each required track, test start, middle and end plus at least one seek around a subtitle boundary. Confirm language, legibility, timing and correct media revision.
5. Record missing assets, unsupported formats, mismatched version and failed rendering separately. A file existing on disk is necessary for a sidecar delivery, but it is not proof that the player renders it.
6. Mark the package accepted only when all required tracks pass. Optional tracks do not silently substitute for a missing required one.

For a simple test file from your own training content, use original sample lines like “Open the lesson settings” and “Save the practice file.” You need no copyrighted third-party subtitle file to demonstrate the distinction.

## Where transcript generation fits

[TubeText Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) documents transcription of supported, authorized audio/video links, optional timestamps and subtitle-formatted outputs. It can provide source-language text/timing to a downstream workflow. It is not an offline video packager, player, subtitle download manager, arbitrary target-language translator, or playback acceptance test. Use a separately authorized translation/review workflow for another language and keep its own revision.

The example's lesson is to verify each requested, authorized media and subtitle asset locally before handing it off. Follow the relevant provider terms and rights; see [Stremio's terms](https://addons.stremio.com/tos) for its own service. No live app test, downloading, translation, or paid transcription was performed for this example.

*TubeText Labs — static acceptance checklist, not a tested implementation or a workaround for any third-party service.*
