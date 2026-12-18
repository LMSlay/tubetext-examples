# Verify a YouTube subtitles-only preset before batch export

For a subtitles-only preset, success means two things: the plan contains no video or audio download, and the resulting files contain only the requested caption track. A successful exit, a language label in the UI or an empty output folder by itself doesn't verify either.

## Test the effective plan

Use a small public or authorized sample with one track you expect, one item with only another language, and one without captions. In a yt-dlp-based interface, inspect the effective arguments after saved settings and preset defaults are applied. `--simulate` is a dry run, not a subtitle export. In the separate export plan, `--skip-download` prevents video download while allowing requested sidecar files; select `--write-subs` and the intended `--sub-langs`. Enable automatic subtitles only when acceptable. Remove audio extraction and media post-processing inherited from other presets. See [yt-dlp's options](https://github.com/yt-dlp/yt-dlp#usage-and-options).

| Case | Expected behavior |
| --- | --- |
| Requested caption track is available | Plan the selected subtitle only. On export, check actual language and a nonempty subtitle file. |
| Another language is available | Mark the target track missing; don't deliver that other language under the requested label. |
| No captions are available | Record no captions, leave the media export empty, and do not start transcription implicitly. |
| A saved audio preset is still selected | Reject or clear the conflicting options before the batch starts. |

A dry run creating no files is normal. After a separately authorized small export, inspect a clean destination for subtitle files and unexpected media, then compare the saved track with the requested language. Record per-video status so that a partial batch doesn't look complete.

## If exporting through TubeText instead

[TubeText's YouTube Transcript input](https://apify.com/tubetext/youtube-transcript-fast/input-schema) offers `includeSrt: true` and an ordered `languages` preference. Explicitly set `aiFallback: false` if you intend to use existing captions only. Treat the requested language as a preference, then check the returned language, status, source and nonempty SRT using the [output schema](https://apify.com/tubetext/youtube-transcript-fast/output-schema). An existing platform-generated caption is different from an AI fallback transcription. If human captions are required, verify the track separately rather than assuming the preference proves authorship.

These are acceptance cases, not a live download test. The hosted export does not modify the local CLI preset or establish what that CLI downloads.
