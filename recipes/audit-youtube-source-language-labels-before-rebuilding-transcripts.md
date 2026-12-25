# Audit YouTube source-language labels before rebuilding a transcript archive

A video can have English speech in its original recording, a Spanish label for that recording, and a second English-language AI dub. A search for English captions could still return English text, without proving which audio was actually spoken by the creator.

A [creator reported this exact mismatch](https://www.reddit.com/r/YouTubeCreators/comments/1ybxroc/youtube_is_marking_my_videos_languages_as_spanish/). Removing generated dubs reportedly removed the unwanted label and English AI voice, but the underlying original-track language remained incorrect. Another participant reported over 300 affected videos. These are self-reports, not verified platform defects or measurements of lost engagement.

## Separate the four language records

| Record | What it means | Evidence |
| --- | --- | --- |
| Intended original speech | Language actually used in the source recording | Owner's authorized source, with a representative spoken passage reviewed |
| Video metadata | Declared original audio language, separately from title/description language | Owner's Studio settings or authorized YouTube Data API metadata |
| Selected playback audio | The track a reviewer explicitly selected and heard | Track label, original/dub, observation time and a listening check |
| Exported caption | Language, source and text of the returned transcript | Caption record and inspected timestamped text |

The [YouTube video resource](https://developers.google.com/youtube/data/reference/rest/v3/videos) distinguishes `snippet.defaultAudioLanguage` from `snippet.defaultLanguage`. The latter describes the title and description rather than the spoken language. These metadata values should not be treated as an independent measurement of the recording. A [caption resource](https://developers.google.com/youtube/data/reference/rest/v3/captions) also has its own language, track kind and status; its audio-track type (primary, commentary, descriptive or unknown) is not a unique identifier for every language dub. Authorized caption metadata should not be confused with downloaded caption text.

## Make a small exception report first

Use content you own or have permission to process. Record video ID, observation date, original source language (if independently reviewed), declared audio language, selected audio label, returned caption language and source. Preserve the previous record; do not relabel it in place. If you cannot review the original source, use **unverified**, not an inferred language from the video's title, region or channel default.

Fictional examples (not scraped output):

| Declared audio | Observed original | Export language | What to do |
| --- | --- | --- | --- |
| es | en | en | Flag source-label conflict even though the export language matches |
| es | unknown | en | Request source verification; do not infer the original is English |
| en | en | es | Possible intended translation; check the translation record rather than calling it a metadata error |
| en | en | en | Candidate for source review; language agreement alone is not proof of the exact track or content |
| en | en | missing | Separate missing captions from language mismatch |
| en (title es) | en | en | Title language differs; not by itself an audio-label conflict |

For an owner, [YouTube's correction instructions](https://support.google.com/youtube/answer/6304325) explain how to change the original language of an existing upload; future subtitles translated by YouTube will use that source language, while already published and draft subtitle tracks are left unchanged. [Automatic dubbing guidance](https://support.google.com/youtube/answer/15569972) says incorrectly declared original language can affect dubbing and changing it can cause dubs to be regenerated. Review each affected track and its publication setting separately, verify a small pilot before changing a large archive, and record the actual result. Do not assume changing the default for future uploads repaired earlier ones or removed every existing dub.

## Review exported captions without rebuilding everything

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast/input-schema) accepts preferred caption languages in order, uses an original automatic-caption fallback when no preference matches, and has paid AI fallback for videos without captions enabled by default. Its [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema) identifies the transcript language, source and status; [its README](https://apify.com/tubetext/youtube-transcript-fast) additionally describes available caption languages and translation metadata when present. A row labeled `ok` does not independently establish the declared audio language, actual original speech, or the specific selected dub. No documented input selects a particular alternate audio recording for transcription.

For an authorized small caption-only audit, explicitly disable `aiFallback`, keep a bounded list of affected video IDs, and retain actual returned language and source. This still may incur transcript and Actor Start fees; check the [current pricing](https://apify.com/tubetext/youtube-transcript-fast/pricing). Disabling fallback does not guarantee a preferred caption exists or that the original matching metadata is correct. An existing "Only new videos" workflow is designed to skip previously delivered videos, not identify which old transcripts require review after a metadata correction. Store the affected IDs and review decisions in your own manifest; do not submit the full archive again just because a source label changed.

If the old export is already independently verified and still corresponds to the intended recording, retain it. If a correction changes the caption source or the intended recorded voice, review the changed evidence and version the resulting artifact. Keep prior observations and replace only the versions that actually need rebuilding. A translation that reads correctly can still be unsuitable for a verbatim source quotation.

Related: [checking caption versus dub provenance](verify-audio-dub-vs-caption-translation.md) and [rechecking an already quoted dub when its wording changes](recheck-a-quoted-youtube-dub-after-the-audio-changes.md). This guide targets incorrectly declared original-language metadata before a bulk repair. It is a static checklist; no actual audio, caption download, API run, language detection or Studio changes were performed.
