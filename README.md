# TubeText examples

Code examples, n8n workflows and multi-step recipes for the [TubeText Labs](https://apify.com/tubetext) Actors on Apify.

*Maintained by the author of these Actors.* Apify's [free plan](https://apify.com/pricing) includes $5 of monthly usage credit, no credit card needed. This is account credit, not a separate free tier for each Actor. Check each Actor's Pricing tab before running for current event prices and any applicable start or platform charges.

## Call any Actor in one request

Get your API token in Apify Console → Settings → API & Integrations, then:

```bash
export APIFY_TOKEN=...   # never commit your token
curl -s -X POST "https://api.apify.com/v2/acts/tubetext~youtube-transcript-fast/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.youtube.com/watch?v=aircAruvnKk"]}'
```

The response is the dataset as JSON: one item per video, product, ad, review and so on. For long runs, start the run asynchronously (`POST /v2/acts/<actor>/runs`) and read the dataset when it finishes. See [`python/`](python/).

## Folders
- [`python/`](python/) – minimal Python scripts using the official `apify-client`.
  - [Check the output contract before replacing a Python transcript library with an API](recipes/python-package-release-vs-transcript-api-example.md)
- [`recipes/`](recipes/) – multi-Actor pipelines (chain one Actor's dataset into another).
  - [Find the original Apify dataset when a Pipedream result has no inline output](recipes/pipedream-apify-empty-output-dataset.md)
  - [Recover the original Apify run after an MCP timeout](recipes/apify-mcp-recover-actor-run-after-timeout.md)
  - [Reconcile a repeated Apify pay-per-event response](recipes/apify-ppe-retry-count-vs-posted-events.md)
  - [Check a Substack research archive before restarting an unfinished export](recipes/substack-archive-recover-unfinished-export.md)
  - [Choose a Substack post catalog or a source-linked research archive](recipes/substack-catalog-vs-source-linked-packs.md)
  - [Verify a public Substack post missing from the publication archive](recipes/substack-public-post-missing-from-archive.md)
  - [Distinguish a Substack topic tag page from archive coverage](recipes/substack-publication-tags-vs-full-archive.md)
  - [Verify a Substack quote when the email and edited web post disagree](recipes/substack-email-vs-edited-web-version.md)
  - [Check whether a public Substack fold survives an article export](recipes/substack-collapsible-block-vs-email-preview.md)
  - [Move your own Substack to Blot without publishing paid posts](recipes/substack-to-blot-migration-vs-public-research.md)
  - [Count source dataset items before expanding subtitle rows](recipes/apify-transcript-dataset-pagination-vs-export-rows.md)
  - [Choose the Apify run endpoint that returns the data you expect](recipes/apify-actor-run-response-shapes.md)
  - [Read a saved Apify CSV in pandas without losing literal NA or source IDs](recipes/apify-saved-csv-pandas-literal-na.md)
  - [Keep subtitle offsets sortable in a spreadsheet](recipes/subtitle-csv-spreadsheet-timecode-vs-seconds.md)
  - [Flag a subtitle that parses correctly but is too fast to read](recipes/subtitle-reading-speed-vs-valid-timecodes.md)
  - [Retrieve saved subtitle fields without loading the full transcript into chat](recipes/apify-read-existing-subtitles-without-full-transcript.md)
  - [Check why a VS Code Copilot session cannot see a configured MCP tool](recipes/vscode-copilot-mcp-configured-but-tools-missing.md)
  - [Find a missing comments tool by checking the copied Apify MCP URL](recipes/apify-mcp-comments-missing-from-copied-config.md)
- [`n8n/`](n8n/) – importable n8n workflows (HTTP Request node, no community nodes needed).

## Find an n8n workflow by task

[Setup, costs and verification scope](n8n/README.md) · Templates use built-in nodes; downloads are free, Actor/service execution can incur charges.
- [YouTube + TikTok links → transcript text](n8n/youtube-tiktok-transcripts.json) · Separate successful content and diagnostics.
- [Video hooks + shot lists → Google Sheets](n8n/video-hooks-shot-lists-to-sheets.json) · AI analysis, not proof of ad performance.
- [Known YouTube channels → weekly statistics sheet](n8n/youtube-channel-stats-weekly-to-sheets.json) · Review schedule, destination and optional Social Blade costs.
  - [November 16 counting change: TV co-views and weekly public totals](recipes/youtube-weekly-views-co-viewing.md)
  - [Avoid summing YouTube unique viewers across videos](recipes/youtube-public-views-vs-unique-viewers.md)
- [Taobao + AliExpress + TikTok Shop → sourcing shortlist](n8n/sourcing-price-table-taobao-aliexpress-tiktokshop.json) · Native-currency prices, not landed cost or profit.

## AI agents (ChatGPT, Claude, Cursor)
Every Actor can be used as a tool through the [Apify MCP server](https://mcp.apify.com), for example `https://mcp.apify.com/?tools=tubetext/youtube-transcript-fast`. There is also a [Dify plugin](https://marketplace.dify.ai/plugin/tubetext/tubetext).

## All Actors

To choose tools by task before trying an example, browse the [TubeText product catalog](https://tubetext.dev/catalog/).

**Transcripts**

- [YouTube Transcript Scraper](https://apify.com/tubetext/youtube-transcript-fast) – videos, Shorts, playlists and whole channels to text; Whisper AI when there are no captions
  - [Distinguish YouTube playlist additions from video release dates](recipes/youtube-playlist-added-date-vs-video-published-date.md)
  - [Map exported playlist transcripts by stable video ID](recipes/youtube-playlist-transcript-keyed-by-video-id.md)
  - [Decide whether a YouTube watch link means one video or a whole playlist](recipes/youtube-watch-url-video-vs-playlist-scope.md)
  - [Tell an Apify Actor 404 apart from a missing YouTube transcript](recipes/apify-actor-404-vs-missing-video-transcript.md)
  - [YouTube livestreams: scheduled start vs actual start](recipes/youtube-live-scheduled-vs-actual-start.md)
  - [Why YouTube live captions differ from a replay transcript](recipes/youtube-live-captions-vs-replay-transcript.md)
  - [Avoid saving interim live caption guesses as duplicate final subtitles](recipes/live-caption-interim-vs-final-results.md)
  - [Set the caption language in a YouTube embed before exporting subtitles](recipes/youtube-embed-caption-language-vs-export.md)
  - [Why Chrome shows captions when YouTube has no transcript](recipes/chrome-live-caption-not-youtube-transcript.md)
  - [Identify masked words in YouTube auto-caption exports](recipes/youtube-caption-masked-words.md)
  - [Tell a transcript summary from a title-and-description preview](recipes/youtube-summary-captions-vs-metadata.md)
  - [Budget YouTube caption quota and shortlist videos before transcription](recipes/youtube-caption-quota-shortlist.md)
  - [Keep the original YouTube caption download before making an SRT](recipes/youtube-caption-download-source-format-vs-converted.md)
  - [Separate auto-synced subtitle timing from speech-generated caption text](recipes/youtube-caption-timing-vs-text-origin.md)
  - [Separate a listed YouTube caption track from permission to download it](recipes/youtube-caption-list-vs-download-permission.md)
  - [Check WebVTT cue placement after conversion to SRT](recipes/webvtt-cue-position-vs-srt.md)
  - [Remove caption overlap without filling silent gaps](recipes/youtube-caption-overlap-without-filling-gaps.md)
  - [Avoid dropping 61–180 second YouTube Shorts from a channel inventory](recipes/youtube-shorts-three-minute-filter.md)
  - [Budget caption lookups separately from delivered transcripts](recipes/youtube-caption-lookup-vs-delivery-cost.md)
  - [Compare monthly caption credits by usable timed output](recipes/youtube-caption-subscription-credit-budget.md)
  - [Set a per-source limit and a run budget for channel captions](recipes/youtube-channel-caption-budget-vs-source-limit.md)
  - [Export a newly added subtitle language without redoing the channel](recipes/youtube-language-backfill-skip-seen.md)
  - [Match YouTube comment timestamps to caption cues before cutting highlights](recipes/youtube-comment-timecodes-to-caption-cues.md)
  - [Separate timestamped comment counts from YouTube viewer retention](recipes/youtube-comment-timestamp-counts-vs-viewer-retention.md)
  - [Fix video chapters drafted from transcript cues](recipes/youtube-chapters-vs-transcript-cues.md)
  - [Choose raw YouTube or TikTok comment rows vs an audience report](recipes/youtube-tiktok-comments-raw-vs-analysis.md)
  - [Triage public TikTok questions without treating the export as your inbox](recipes/tiktok-public-comments-vs-inbox-queue.md)
  - [Separate disabled YouTube comments from a confirmed empty sample](recipes/youtube-comments-disabled-vs-no-comments.md)
  - [Tell YouTube Top comments apart from a most-liked export](recipes/youtube-comment-like-count-vs-helpful-sort.md)
  - [Compare reported YouTube replies with replies actually exported](recipes/youtube-thread-reported-vs-exported-replies.md)
  - [Check whether a YouTube comment was edited or genuinely new](recipes/youtube-comment-edited-vs-new.md)
  - [Report comment mentions separately from replay peaks](recipes/report-comment-mentions-separately-from-replay-peaks.md)
  - [Distinguish YouTube live chat replay from video comments](recipes/youtube-live-chat-replay-vs-video-comments.md)
  - [Give a transcript outline stable line references](recipes/transcript-outline-with-stable-line-references.md)
  - [Check missing rounds before reporting an esports comeback](recipes/esports-round-score-gaps-before-comeback-analysis.md)
  - [Get the transcript for a YouTube time range](recipes/youtube-share-timestamp-transcript-range.md)
  - [Check whether subtitles are embedded in an MP4 or saved next to it](recipes/check-embedded-vs-sidecar-subtitles.md)
  - [中文字幕导出卡住时，先查字体再决定是否重转录](recipes/cjk-srt-font-rendering-before-retranscribing.md)
- [TikTok Transcript Scraper](https://apify.com/tubetext/tiktok-transcript) – TikTok captions plus Whisper AI, SRT and timestamps
  - [Keep TikTok video IDs intact when importing CSV into Excel](recipes/keep-tiktok-video-ids-as-text.md)
  - [Check whether a TikTok share link is a photo slideshow before retrying speech transcription](recipes/tiktok-photo-slideshow-vs-video-transcript.md)
  - [Separate TikTok editor captions from speech and visual text in an export](recipes/tiktok-auto-captions-vs-creator-captions.md)
  - [Keep TikTok Stitch transcripts separate from their original posts](recipes/tiktok-stitch-transcript-vs-original-video.md)
- [Instagram Reels Transcript](https://apify.com/tubetext/instagram-reels-transcript) – reel links or @usernames to text with Whisper AI
  - [Distinguish Reel post captions, speech and on-screen text](recipes/instagram-reel-caption-vs-transcript.md)
  - [Choose a Reel embed or a speech transcript](recipes/instagram-reels-oembed-vs-transcript.md)
  - [Identify a tool shown in a Reel without a link](recipes/instagram-reels-identify-tools-from-caption-and-ocr.md)
  - [Monitor newly posted Reels without counting old pinned videos](recipes/instagram-reels-monitoring-publication-date.md)
  - [Keep Reel publish dates separate from shortlist and export dates](recipes/instagram-reels-posted-vs-first-seen.md)
  - [Turn selected public Reels into a transcript digest](recipes/instagram-reels-selection-transcript-digest.md)
  - [Add on-screen text to a shortlist of already transcribed Reels](recipes/instagram-reels-cache-ocr-upgrade.md)
  - [Keep text-only Reels in an on-screen text export](recipes/instagram-reels-keep-ocr-only-results.md)
  - [Budget Reel transcript extra minutes per clip](recipes/instagram-reels-extra-minutes-per-clip.md)
- [Podcast & Video Transcript](https://apify.com/tubetext/any-video-podcast-transcript) – podcast RSS / Apple Podcasts, X, Facebook, Loom, Twitch and audio files to text
  - [Find a line in a Vimeo transcript or download the existing subtitle file](recipes/vimeo-transcript-view-vs-download.md)
  - [Troubleshoot Vimeo automatic captions in the wrong language](recipes/vimeo-auto-captions-wrong-language.md)
  - [Repair a missing transcript section without shifting later captions](recipes/repair-transcript-gap-with-source-time.md)
  - [Spot a transcript that looks complete but skips the middle](recipes/transcript-interior-coverage-gap.md)
  - [Fix an SRT import offset in Final Cut Pro](recipes/final-cut-pro-srt-relative-vs-absolute.md)
  - [Check SRT cue ends against the actual media duration](recipes/check-srt-cue-end-against-media-duration.md)
  - [Convert TTML frame offsets to SRT using the effective rate](recipes/ttml-frame-timecode-to-srt-milliseconds.md)
  - [Remap source subtitles after repeating or trimming a clip in Final Cut Pro](recipes/final-cut-remap-source-cues-after-recut.md)
  - [Fix subtitle drift after speeding up idle time in a tutorial](recipes/remap-srt-after-speeding-up-tutorial-idle-time.md)
- [Facebook Video Transcript](https://apify.com/tubetext/facebook-video-transcript) – public Facebook videos and Reels to text with Whisper AI
- [X (Twitter) Video Transcript](https://apify.com/tubetext/twitter-x-video-transcript) – X/Twitter video posts to text with Whisper AI
- [Bilibili Video Transcript](https://apify.com/tubetext/bilibili-video-transcript) – Bilibili (B站) videos to text with Whisper AI, plus optional English summaries
  - [Distinguish an English Bilibili summary from translated subtitles](recipes/bilibili-english-summary-vs-translated-subtitles.md)
  - [B 站 CC 字幕、语音稿和弹幕怎么选？](recipes/bilibili-transcript-vs-danmaku.md)
  - [核对 B 站多 P 课程的字幕覆盖](recipes/bilibili-multipart-transcript-coverage.md)
- [Podcast Transcript](https://apify.com/tubetext/podcast-transcript) – podcast RSS feeds and Apple Podcasts episodes to text with Whisper AI
  - [Keep long podcast transcripts from disappearing in spreadsheets](recipes/podcast-transcript-spreadsheet-cell-limits.md)
  - [Keep podcast passage IDs in a reading copy and resolve playback times on demand](recipes/podcast-segment-ids-vs-playback-timestamps.md)
  - [Keep podcast transcription language separate from translated notes](recipes/podcast-transcript-language-vs-translated-notes.md)
  - [Check podcast timestamps after an audio edit or ad insertion](recipes/podcast-transcript-audio-version-timestamps.md) (fictional worked example, no Actor run)
  - [Check Apple Podcasts timestamps in both free and subscriber audio](recipes/apple-podcasts-free-vs-subscriber-audio-timestamps.md)
  - [Share a verified Spotify podcast quote: tracking link versus timestamped player](recipes/spotify-podcast-quote-share-link-vs-embed.md)
  - [Check if a corrected Spotify transcript is distributed through RSS](recipes/spotify-transcript-visible-vs-rss-distribution.md)
  - [Tell embedded podcast chapters, RSS chapter files, and transcript cues apart](recipes/podcast-chapters-vs-transcript-cues.md)
  - [Check why chapter edits have not appeared in Apple Podcasts](recipes/apple-podcasts-chapter-refresh-vs-generation.md)
  - [Publish an Apple Podcasts timed link separately from a transcript cue](recipes/apple-podcasts-timed-links-vs-transcript.md)
  - [Fix a Spotify chapter title without mistaking it for a discovery hook](recipes/spotify-chapter-hooks-vs-chapter-titles.md)
  - [Distinguish EPUB Media Overlays from timed transcripts](recipes/epub-media-overlay-vs-audiobook-transcript.md)
  - [Debug podcast transcript jumps during casting](recipes/podcast-transcript-seek-during-cast.md)
  - [Check which transcript a podcast app picked before regenerating it](recipes/podcast-rss-transcript-language-selection.md)
  - [Check what a podcast transcript URL actually serves](recipes/podcast-transcript-file-type-vs-mime.md)
  - [Inventory publisher podcast transcripts before generating missing ones](recipes/podcast-transcript-inventory-vs-guessed-url.md)
  - [Distinguish a podcast source article from its spoken transcript](recipes/podcast-article-vs-spoken-transcript.md)
  - [Verify a spoken number before copying it from a transcript](recipes/verify-spoken-numbers-against-timed-transcript.md)
  - [Check the lesson recording against the correct handout page](recipes/lesson-recording-quote-vs-handout-page.md)
  - [Match a podcast transcript to the main or alternate RSS enclosure](recipes/podcast-rss-alternate-enclosure.md)
  - [Separate podcast enclosure bytes from audio duration](recipes/podcast-rss-enclosure-bytes-vs-duration.md)
  - [Check the ETag before resuming a podcast audio download](recipes/podcast-audio-resume-changed-etag.md)
  - [Check which YouTube video matches revised podcast RSS audio](recipes/youtube-rss-podcast-replaced-audio.md)
  - [Reuse a matching transcript after moving a podcast to a new host](recipes/podcast-host-migration-deduplicate-episodes.md)
  - [Tell a podcast RSS GUID apart from its page and audio links](recipes/podcast-rss-guid-vs-episode-link.md)
  - [Find a public RSS source behind a Pocket Casts share link](recipes/pocket-casts-follow-link-vs-public-feed.md)
  - [Check whether a podcast RSS redirect lands on the right feed](recipes/apple-podcasts-rss-redirect-wrong-destination.md)
  - [Separate a podcast RSS import lock from a missing transcript](recipes/podcast-rss-lock-vs-transcript.md)
  - [Keep Buzzsprout transcript timestamps when backing up a show](recipes/buzzsprout-backup-txt-vs-timed-transcript.md)
  - [Check what a latest-episode podcast schedule missed](recipes/podcast-latest-episode-schedule-coverage.md)
  - [Check why Apple Podcasts downloaded a different episode from the newest RSS item](recipes/apple-podcasts-follow-download-vs-rss-latest.md)
  - [Check duplicate audio URLs when an episode is missing in Apple Podcasts](recipes/apple-podcasts-duplicate-enclosure-url.md)
  - [Why YouTube's dubbed audio and transcript use different languages](recipes/youtube-auto-dub-caption-language.md)
  - [Replace one YouTube dub without reuploading the video](recipes/youtube-replace-dub-audio-without-replacing-video.md)
  - [Separate YouTube audio-language watch time from subtitle usage](recipes/youtube-audio-language-vs-subtitle-analytics.md)
  - [Keep the original caption when a translation request fails](recipes/youtube-caption-translation-failure-vs-track-missing.md)
  - [Fix a Subtitle Editor handoff before regenerating captions](recipes/youtube-subtitle-editor-original-language.md)
  - [Check why YouTube viewers still see the old subtitles after a Studio edit](recipes/youtube-studio-draft-vs-public-caption.md)
  - [Check old transcript timestamps after trimming a YouTube video without changing its URL](recipes/youtube-studio-trim-same-url-transcript-timestamps.md)
  - [Check the video license before republishing a YouTube transcript](recipes/youtube-creative-commons-license-vs-public-video.md)
  - [Use a YouTube SRT when CapCut Mobile has no subtitle import](recipes/capcut-mobile-youtube-srt-import.md)
- [YouTube caption API 403: distinguish download access from missing subtitles](recipes/youtube-caption-api-permission-vs-missing.md)
- [Fix a YouTube caption update targeting an automatic track](recipes/youtube-asr-caption-replace-vs-manual-track.md)
  - [Find a spoken phrase within an Apple Podcasts show](recipes/apple-podcasts-search-in-show.md)
  - [Correct one guest name in an Apple Podcasts transcript](recipes/apple-podcasts-search-in-show-missing-guest-name.md)
  - [Troubleshoot a missing Apple Podcasts transcript](recipes/apple-podcasts-transcript-not-showing.md)
  - [Check an episode's Apple Podcasts explicit label before redoing a transcript](recipes/apple-podcast-episode-explicit-flag-vs-transcript.md)
  - [Select the full podcast episode rather than its trailer or bonus](recipes/podcast-full-episode-vs-trailer.md)
  - [Estimate podcast transcription cost using all charged events](recipes/podcast-transcript-estimate-processed-minutes.md)
  - [Reuse the original transcript when redoing cleanup](recipes/reuse-transcript-for-cleanup-without-retranscribing.md)
  - [Show subtitles without replacing the Apple Podcasts video](recipes/apple-video-podcast-transcript-vs-subtitles.md)
  - [Attach separate WebVTT language tracks to a web player](recipes/webvtt-separate-language-tracks.md)
  - [Make WebVTT speaker names readable where needed](recipes/webvtt-voice-span-vs-visible-speaker.md)
  - [Check the actual response when hosted WebVTT subtitles do not load](recipes/webvtt-check-hosted-track-response.md)
  - [Read active WebVTT metadata cues without showing captions](recipes/webvtt-metadata-track-hidden-not-caption.md)
  - [Check a missing WebVTT cue before re-transcribing](recipes/webvtt-cue-settings-import-check.md)
  - [Fix one wrong Microsoft 365 video caption without re-transcribing](recipes/microsoft-365-replace-one-caption-cue.md)
  - [Open the cited YouTube moment from a Dify answer](recipes/dify-open-cited-youtube-timestamp.md)
  - [Test whether Dify can retrieve the passage from an indexed transcript](recipes/dify-transcript-indexing-vs-retrieval-test.md)
  - [Distinguish growing captions from exact duplicate cues](recipes/youtube-rolling-captions-vs-exact-duplicates.md)
  - [Make a readable WebVTT copy without inventing punctuation](recipes/webvtt-reading-copy-without-punctuation.md)
  - [Check which WebVTT timestamps survive an SRT export](recipes/webvtt-inline-timestamps-vs-srt.md)
  - [Check a YouTube URL alias before retrying an n8n transcript](recipes/n8n-check-youtube-input-result-links.md)
  - [Join n8n transcript results by video ID instead of row order](recipes/n8n-transcript-merge-item-linking.md)
  - [Separate n8n HTTP success from transcript delivery](recipes/n8n-transcript-http-status-vs-success.md)
  - [Reconcile an Apify run before retrying a timed-out n8n request](recipes/n8n-apify-timeout-before-retry.md)
  - [Keep zero-row transcript diagnostics before n8n Split Out](recipes/n8n-apify-empty-array-before-split-out.md)
  - [Trim WebVTT cues to the boundaries of a video clip](recipes/webvtt-trim-to-clip-boundaries.md)
  - [Inspect embedded MP4 subtitle tracks before retranscribing](recipes/ffmpeg-embedded-subtitles-before-asr.md)
  - [Trace a shifted WebVTT subtitle to its HLS timestamp map](recipes/hls-webvtt-timestamp-map.md)
  - [Align live transcript timestamps with a screen recording](recipes/transcript-time-offset-to-recording.md)
  - [Add a missing subtitle cue without overwriting the original transcript](recipes/correct-missing-caption-without-overwriting-source.md)
  - [Choose a speaker-label workflow for mixed podcast audio or separate tracks](recipes/podcast-speaker-labels-mixed-audio-vs-tracks.md)

**Video & ad analysis**

- [Video Breakdown AI](https://apify.com/tubetext/video-breakdown-ai) – hook analysis, shot list, cut pacing, products shown and script of any TikTok, Reel or YouTube video
  - [Check whether an AI video breakdown covers the ending](recipes/check-video-analysis-ending.md)
  - [Separate YouTube's paid-promotion label from the actual sponsor segment](recipes/youtube-paid-promotion-label-vs-sponsor-segment.md)
  - [Keep TTS performance directions separate from spoken transcript text](recipes/tts-performance-directions-vs-spoken-transcript.md)
  - [Compare YouTube thumbnail CTR with watch time in A/B tests](recipes/youtube-thumbnail-ctr-vs-watch-time-ab-test.md)
  - [Check preview coverage even after a successful FFmpeg job](recipes/video-preview-chunk-coverage-vs-exit-status.md)
  - [Check what a game trailer shows in its first five seconds](recipes/game-trailer-first-five-seconds-evidence.md)
  - [Why Vimeo review comments stay with the old version after a restore](recipes/vimeo-restored-version-timecodes.md)
  - [Compare a YouTube Shorts cover with the first playback seconds](recipes/youtube-shorts-cover-vs-opening-hook.md)
  - [Check whether the spoken hook survives the final trim](recipes/video-hook-quote-after-trim.md)
  - [Choose a clickable route from a YouTube Short to a related tutorial](recipes/youtube-shorts-related-video-vs-description-links.md)
  - [Compare Shorts public views without mistaking them for engaged views](recipes/youtube-shorts-public-views-vs-engaged-views.md)
  - [Check for one-channel dominance in a Shorts hook sample](recipes/youtube-shorts-channel-balanced-hook-sample.md)
  - [Check Shorts eligibility in Studio instead of summing public views](recipes/youtube-shorts-ypp-eligibility-vs-public-views.md)
  - [Write a breakdown in English while retaining source-language offer evidence](recipes/video-breakdown-translate-analysis-retain-quotes.md)
  - [Estimate video breakdown batch cost before choosing a proxy mode](recipes/estimate-video-breakdown-batch-cost.md)
  - [Screen a batch, then storyboard only the clips an editor needs](recipes/choose-video-breakdown-or-storyboard.md)
  - [Check whether video captions omit essential visual information](recipes/video-descriptive-transcript-vs-captions.md)
  - [Keep player captions when adding a collapsible transcript](recipes/collapsible-video-transcript-vs-caption-file.md)
  - [Write and verify timed text for a silent release demo](recipes/silent-release-demo-notes-vs-timed-text.md)
  - [Separate a product shown in a video from its YouTube Shopping tag](recipes/youtube-shopping-tag-vs-video-product.md)
  - [Separate the platform sound label from the audible cue](recipes/video-breakdown-sound-label-vs-audible-track.md)
  - [Compare TikTok Top Ads for the same campaign objective](recipes/tiktok-top-ads-compare-one-objective.md)
  - [Read TikTok Top Ads’ 0–100 graph without comparing raw clicks](recipes/tiktok-top-ads-relative-performance.md)
  - [Separate TikTok paid placements from creator disclosures](recipes/tiktok-commercial-library-ads-vs-other-content.md)
  - [Separate video edit pacing from story beats](recipes/video-edit-cut-rate-vs-story-beats.md)
  - [Check cuts against actual frame times in variable-frame-rate footage](recipes/video-variable-frame-rate-shot-timestamps.md)
  - [Map a source shot timestamp to each placement in an edit](recipes/video-shot-source-vs-edit-timeline-timecode.md)
  - [Check stored MP4 dimensions against visible orientation](recipes/video-rotation-metadata-vs-visible-orientation.md)
- [Video Ad Analyzer](https://apify.com/tubetext/video-ad-analyzer) – analyze competitor Meta and YouTube video ads from brands, domains or existing video links. Get hooks, offers, CTAs, scripts and shot breakdowns.
  - [Shortlist videos before running dataset analysis](recipes/video-ad-analyzer-shortlist-before-analysis.md)
  - [Build an ad inspiration library and verify claims before reuse](recipes/video-ad-reference-library-verify-claims.md)
  - [Verify the price card in a finished video ad before publishing](recipes/video-ad-visible-price-vs-transcript.md)
  - [Check in-feed safe zones even when the video size is correct](recipes/tiktok-ad-safe-zone-vs-video-dimensions.md)
  - [Separate TikTok Spark post engagement from paid campaign results](recipes/tiktok-spark-post-engagement-vs-paid-results.md)
  Before running: review the [public output sample](https://apify.com/tubetext/video-ad-analyzer), then follow the [review-first creative brief walkthrough](https://dev.to/lmslay/turn-competitor-video-ads-into-an-original-creative-brief-with-source-links-27if).
  - [Analyze a fixed shortlist from a Meta Ad Library export](recipes/meta-ad-analyzer-fixed-shortlist.md)
  - [Decide whether a competitor ad tracker is worth paying for](recipes/meta-creative-swipe-file-vs-tracker.md)
  - [Track new Google Ads creative IDs separately from new videos](recipes/google-ads-video-vs-creative-ids.md)
  - [Separate the Google Ads advertiser from the displayed payer](recipes/google-ads-advertiser-vs-payer.md)
- [Meta Ad Library Video Ads](https://apify.com/tubetext/meta-ad-library-videos) – any brand's Facebook and Instagram video ads with video URL, ad copy, CTA and landing page
  - [Group ads by landing page without losing creative variants](recipes/meta-ad-library-landing-page-vs-creative.md)
  - [Check why an ad is missing from the next Ad Library export](recipes/meta-ad-library-missing-from-next-snapshot.md)
  - [Compare Meta Ad Library countries without guessing targeting](recipes/meta-ad-library-country-filter-vs-targeting.md)
  - [Tell a Meta Ad Library ID apart from creative variants](recipes/meta-ad-library-id-vs-creative-variants.md)

**Social, apps & trends**

- [YouTube Channel Analytics](https://apify.com/tubetext/youtube-channel-analytics) – subscribers, recent video performance, Social Blade grade, ranks and estimated earnings
  - [Interpret rounded YouTube subscriber counts before calculating growth](recipes/youtube-subscriber-rounding-vs-growth.md)
  - [Separate YouTube playlist Total views from views in the playlist](recipes/youtube-playlist-views-vs-views-from-playlist.md)
  - [Keep channel histories together after a YouTube handle change](recipes/youtube-handle-change-channel-id.md)
- [Bilibili Scraper](https://apify.com/tubetext/bilibili-scraper) – Bilibili (B站) keyword search, popular board, top-100 ranking, video stats and creator (UP主) followers – no login
- [China Trending Topics](https://apify.com/tubetext/china-trending-topics) – Douyin, Weibo, Baidu, Toutiao and Bilibili hot-search boards in one run, in English – plus an optional AI briefing on why topics trend
  - [Compare two Weibo hot-search exports](recipes/assets/weibo-rank-comparison/) (38-second fictional demo, captions, and transcript)
- [WeChat Article Scraper](https://apify.com/tubetext/wechat-articles-scraper) – WeChat 公众号 articles by keyword or link: full text, English titles and optional English summaries
- [Google Play Reviews + AI Insights](https://apify.com/tubetext/google-play-reviews-ai) – Android app reviews by star rating, country and language, plus an AI report of complaints and praise
  - [Compare Google Play complaint samples when exports hit a limit](recipes/compare-capped-google-play-review-samples.md)
  - [Distinguish an app review export count from the AI report sample](recipes/app-reviews-ai-report-sample-vs-export.md)
  - [Treat missing App Store detailed analytics rows as unknown, not zero](recipes/app-store-analytics-detailed-missing-vs-zero.md)
  - [Separate edited Google Play reviews from newly observed reviews](recipes/google-play-review-edits-vs-new-review-count.md)
  - [Group Google Play reviews by app version, not just review date](recipes/google-play-review-version-vs-release-date.md)
  - [Triage crash reviews against the right Android vitals cohort](recipes/google-play-crash-reviews-vs-android-vitals.md)
  - [Check review device evidence separately from current Play install eligibility](recipes/google-play-review-device-vs-install-eligibility.md)
  - [Separate Google Play testing feedback from public reviews](recipes/google-play-beta-feedback-vs-public-reviews.md)
  - [Preserve the original text when translating Google Play reviews](recipes/google-play-review-original-text-vs-translation.md)
  - [Compare Google Play review samples across languages in one country](recipes/google-play-reviews-compare-languages-in-one-country.md)
  - [Measure visible Google Play replies without inventing response times](recipes/google-play-review-reply-coverage-vs-response-time.md)
  - [Choose Google Play's recent reviews API, monthly CSV or public competitor sample](recipes/google-play-review-api-vs-monthly-csv.md)
  - [Follow the Google Play review page token, not the store rating count](recipes/google-play-reviews-next-page-vs-total-ratings.md)
  - [Decode Play Console CSVs without losing replies or non-English text](recipes/google-play-review-csv-reply-encoding.md)
  - [Separate the displayed app-store rating from a written-review sample](recipes/app-store-rating-vs-written-review-sample.md)
  - [Separate Google Play review flow completion from submitted reviews](recipes/google-play-review-flow-completed-vs-submitted.md)
  - [Audit an App Store rating reset without losing older review evidence](recipes/apple-app-store-rating-reset-vs-written-reviews.md)
  - [Distinguish a pending App Store reply from a visible one](recipes/apple-review-reply-pending-vs-public.md)
  - [Separate Apple app-version reviews from reviews written after a release](recipes/apple-app-store-reviews-version-vs-date.md)
  - [Compare App Store phased rollout with measured version usage](recipes/apple-phased-release-review-denominator.md)
  - [Monitor new app reviews separately from changes to older reviews](recipes/app-reviews-only-new-vs-reply-audit.md)
- [Steam Reviews Scraper + AI Insights](https://apify.com/tubetext/steam-reviews-scraper) – public Steam review text and optional AI analysis
  - [Audit crash mentions before counting software bug reports](recipes/steam-review-crash-keyword-audit.md)
  - [Segment Steam reviews by hours played when written](recipes/steam-review-playtime-cohorts.md)
  - [Compare a Steam Deck compatibility badge with player feedback](recipes/steam-deck-compatibility-vs-review-sample.md)
  - [Separate new Steam reviews from edits to old reviews](recipes/steam-review-edits-vs-new-reviews.md)
  - [Separate Early Access reviews from launch feedback](recipes/steam-review-early-access-vs-current-release.md)
  - [Track Steam Early Access flag changes after a review edit](recipes/steam-early-access-flag-after-review-edit.md)
  - [Separate Steam review language, developer replies, and score label locale](recipes/steam-review-language-vs-developer-reply.md)
  - [Separate Steam language-specific scores from review counts in an export](recipes/steam-review-language-score-threshold-vs-review-count.md)
  - [Deduplicate Helpful and Recent Steam review samples before indexing](recipes/steam-review-dedup-helpful-recent.md)
  - [Keep large Steam review IDs exact when parsing JSON](recipes/steam-review-id-json-number-precision.md)
  - [Separate Steam helpfulness votes from the number of issue reports](recipes/steam-review-helpfulness-vs-issue-frequency.md)
  - [Budget Steam review exports separately from AI reports](recipes/steam-reviews-vs-ai-report-budget.md)
  - [Check an export before moving to Steam GetAppReviews](recipes/steam-reviews-api-migration-checklist.md)
  - [Set both Steam review date bounds before comparing releases](recipes/steam-review-date-range-needs-both-bounds.md)
  - [Resume a Steam review export without skipping a page](recipes/steam-review-cursor-resume.md)
  - [Compare Steam review score cohorts during an off-topic activity window](recipes/steam-review-off-topic-filter.md)
  - [Separate Steam purchase reviews from the free-copy disclosure](recipes/steam-review-purchase-vs-free-copy.md)
  - [Separate a refunded Steam review from the game's refund rate](recipes/steam-review-refunded-vs-negative.md)
  - [Distinguish Steam Deck review cohorts from compatibility badges](recipes/steam-deck-review-filter-vs-compatibility.md)
  - [Check the Steam app ID before comparing Playtest feedback with public reviews](recipes/steam-playtest-vs-main-game-reviews.md)
  - [Keep archived demo reviews separate after a Steam store redirect](recipes/steam-demo-app-id-vs-base-game-reviews.md)

**E-commerce & travel**

- [TikTok Shop Product Scraper](https://apify.com/tubetext/tiktok-shop-product-scraper) – US TikTok Shop prices, items sold, stock per SKU and shop stats
  - [Shortlist store listings before collecting SKU prices and stock](recipes/tiktok-shop-listing-cards-and-sku-snapshots.md)
  - [Track sold counters without calling the change net sales](recipes/tiktok-shop-sold-counter-vs-net-units.md)
  - [Tell a TikTok Shop price-range change from a selected SKU price change](recipes/shop-price-range-vs-selected-variant.md)
  - [Distinguish a missing product row from an explicit out-of-stock result](recipes/product-stock-missing-row-vs-out-of-stock.md)
- [AliExpress Search Scraper](https://apify.com/tubetext/aliexpress-search-scraper) – AliExpress search results by keyword: price, items sold, rating, shipping, badges
  - [Compare displayed sold labels without inferring daily orders](recipes/aliexpress-sold-count-lower-bound.md)
- [Google Hotels Scraper](https://apify.com/tubetext/google-hotels-scraper) – hotel prices for any destination and dates, per booking site and as a 90-day price calendar
  - [Distinguish a rounded nightly rate from the displayed stay total](recipes/google-hotels-nightly-vs-stay-total.md)
  - [Compare hotel fees per stay, per night, or per person](recipes/google-hotels-fee-per-stay-vs-per-night.md)
  - [Compare monthly lodging quotes with exact stay totals](recipes/long-stay-monthly-vs-nightly-price.md)
  - [Compare a hotel stay total with what you pay today](recipes/hotel-pay-now-vs-pay-at-property.md)
  - [Check the currency you'll be charged for a hotel stay](recipes/hotel-display-currency-vs-charge-currency.md)
  - [Compare hotel cancellation deadlines for matching rates](recipes/google-hotels-compare-cancellation-deadlines.md)
  - [Keep different rates for the same hotel room](recipes/hotel-room-type-vs-rate-plan.md)
  - [Compare hotel breakfast coverage and per-meal cost](recipes/hotel-breakfast-property-amenity-vs-rate-inclusion.md)
  - [Check if a hotel price mismatch is actually a different itinerary](recipes/google-hotels-price-mismatch-vs-wrong-itinerary.md)
  - [Compare arrival-date and stay-through hotel minimum nights](recipes/google-hotels-arrival-minimum-vs-stay-through.md)
  - [Compare hotel offers with the same adult and child occupancy](recipes/google-hotels-child-ages-vs-guest-count.md)
  - [Deduplicate properties across overlapping hotel searches](recipes/google-hotels-dedup-by-property-not-destination.md)
  - [Compare public hotel rates without treating member rates as public](recipes/google-hotels-public-vs-member-rates.md)
- [Taobao & Tmall Product Scraper](https://apify.com/tubetext/taobao-tmall-scraper) – Taobao/Tmall products by Chinese or English keyword, category or URL: CNY prices, shops and seller scores
  - [Shortlist Taobao products with an explicit free-shipping label](recipes/taobao-free-shipping-flag-vs-checkout.md)
  - [Separate verified Tmall listings from unknown platforms](recipes/taobao-verify-tmall-only-shortlist.md)
- [Alibaba & Yiwu Supplier Finder by Image](https://apify.com/tubetext/alibaba-yiwu-image-search) – product photo in, similar Alibaba.com and Yiwu wholesale listings out: price, MOQ, supplier, country and rating
  - [Compare supplier image matches at your planned order quantity](recipes/supplier-photo-compare-moq-unit-price.md)
  - [Google Merchant Center: distinguish pack price from per-item price](recipes/google-merchant-multipack-vs-unit-price.md)
  - [Match Merchant Center prices by variant ID, not item group](recipes/google-merchant-item-group-vs-variant-id.md)
  - [Normalize Google Shopping unit prices across different volume bases](recipes/google-shopping-normalize-volume-price.md)
  - [Check a Google Shopping sale window before flagging a price mismatch](recipes/google-merchant-sale-window-timezone.md)
  - [Separate an observed sale price from a Google Shopping badge](recipes/google-shopping-sale-price-vs-sale-badge.md)
  - [Check which Shopping items count toward a promotion](recipes/google-shopping-promotion-eligible-items.md)
  - [Compare annual subscription quotes without carrying over monthly add-ons](recipes/subscription-annual-quote-vs-monthly-addon.md)
  - [Check whether a corrected Shopping price means the feed is fixed](recipes/google-merchant-automatic-update-vs-feed.md)
  - [Compare Google Shopping member-only and public prices](recipes/google-shopping-member-vs-public-price.md)
  - [Check the return policy for the exact Google Shopping offer](recipes/google-shopping-return-policy-vs-store-default.md)
  - [Separate Google Shopping preorders from backorders](recipes/google-shopping-preorder-vs-backorder.md)
  - [Separate Shopping destination exclusions from stock](recipes/google-shopping-excluded-destination-vs-stock.md)
- [Amazon Product Search Scraper](https://apify.com/tubetext/amazon-product-search-scraper) – Amazon search results and product pages: price, rating, reviews, monthly sales signal, badges and specs
  - [Track coupon visibility separately from listed Amazon prices](recipes/amazon-coupon-vs-listed-price.md)
  - [Compare Amazon Featured Offers with delivered prices](recipes/amazon-featured-offer-vs-lowest-price.md)
  - [Distinguish an Amazon seller from the offer's shipper](recipes/amazon-sold-by-vs-ships-from.md)
  - [Compare the price of the exact Amazon child ASIN](recipes/amazon-parent-asin-vs-buyable-variant-price.md)
  - [Separate Amazon niche demand from a current ASIN price](recipes/amazon-niche-demand-vs-asin-offer-snapshot.md)
  - [Compare Amazon Renewed offers within the same condition](recipes/amazon-renewed-asin-vs-condition.md)
  - [Compare Amazon Subscribe & Save with the one-time price](recipes/amazon-subscribe-save-vs-one-time-price.md)
  - [Compare Amazon Typical Price with its price-history graph](recipes/amazon-typical-price-vs-price-history.md)
  - [Reconcile a receipt with a saved public offer](recipes/amazon-receipt-price-vs-offer-history.md)
  - [Check Amazon multipack unit prices without fetching every detail page](recipes/amazon-shortlist-details-unit-price-budget.md)
  - [Compare Amazon ratings without double-counting shared variant reviews](recipes/amazon-compare-same-variant-asin.md)
  - [Keep Amazon rating counts separate from written complaint samples](recipes/amazon-rating-count-vs-written-review-coverage.md)
- [idealo Price Scraper](https://apify.com/tubetext/idealo-price-scraper) – public merchant offer snapshots across six idealo markets
  - [Compare offers by total including shipping](recipes/idealo-compare-price-including-shipping.md)
  - [Keep store pickup prices out of a delivered-price comparison](recipes/google-shopping-delivery-vs-store-pickup-price.md)
  - [Separate replacement parts from complete products before comparing prices](recipes/shopping-replacement-part-vs-full-product.md)
  - [Verify an idealo delivery estimate before a fixed deadline](recipes/idealo-delivery-window-vs-order-cutoff.md)
  - [Estimate idealo costs per product and market rather than rows](recipes/idealo-estimate-product-market-checks.md)
  - [Match the exact idealo product variant before comparing country prices](recipes/idealo-compare-exact-variant-across-markets.md)
  - [Reconcile a WooCommerce variation separately from the amount paid](recipes/woocommerce-variation-label-vs-order-total.md)
  - [Verify that the sale card links to the discounted Shopify variant](recipes/shopify-sale-card-variant-deep-link.md)
  - [Keep wrong product matches out of a price history](recipes/keep-wrong-product-matches-out-of-price-history.md)
  - [Tell a structured product offer from an aggregate price range](recipes/product-jsonld-offer-vs-aggregate-price.md)
  - [Distinguish a product price's expiration from when it was last checked](recipes/product-price-valid-until-vs-last-checked.md)
- [Gas Prices Scraper](https://apify.com/tubetext/gas-prices-scraper) – public station fuel-price observations in the US and Canada
  - [Compare station prices without mixing gallons, liters, or currencies](recipes/compare-us-canada-station-fuel-prices.md)
  - [Rank recent card-only fuel prices without using cash fallbacks](recipes/gas-prices-cash-vs-credit.md)
- [Google Flights Scraper](https://apify.com/tubetext/google-flights-scraper) – flight prices for any route, a cheapest-day calendar and low/typical/high price insights
  - [Compare local flight times and elapsed duration](recipes/google-flights-local-times-vs-duration.md)
  - [Compare nearby-airport fares with ground transfer cost](recipes/google-flights-airport-vs-city-transfer-cost.md)
  - [Compare flight emissions without ranking the route-relative labels](recipes/google-flights-relative-emissions-vs-kg.md)
  - [Compare one-way fares with the same checked bags](recipes/google-flights-compare-fares-with-bags.md)
  - [Compare self-transfer prices with through-ticket prices](recipes/google-flights-self-transfer-vs-through-ticket.md)
  - [Count codeshares as one flight without discarding fare choices](recipes/google-flights-codeshare-vs-distinct-flight.md)
  - [Compare the seller behind Best and Cheapest flight prices](recipes/google-flights-cheapest-tab-vs-seller-checkout.md)
  - [Compare flight totals when bags differ outbound and on the return](recipes/google-flights-overhead-vs-checked-bag-total.md)
  - [Distinguish a 24-hour airfare hold from a cancellation refund](recipes/google-flights-24-hour-hold-vs-refund.md)
  - [Match the passenger count before comparing flight prices](recipes/google-flights-match-passenger-count.md)
  - [Distinguish an empty fare lookup from no flights](recipes/google-flights-empty-result-vs-no-flights.md)
  - [Separate airfare budget alerts from a historical baseline](recipes/google-flights-alert-threshold-vs-median.md)
  - [Distinguish Google Flights price alerts from the Price Guarantee](recipes/google-flights-price-guarantee-vs-price-alert.md)
  - [Compare Google Flights savings badges with absolute prices](recipes/google-flights-flight-deals-badge-vs-lowest-fare.md)
  - [Verify the return flight behind a round-trip price alert](recipes/google-flights-verify-round-trip-return-pair.md)
  - [Tell Any dates alerts apart from fixed Google Flights quotes](recipes/google-flights-any-dates-vs-fixed-alert.md)
  - [Match the display currency and booking market before comparing fares](recipes/google-flights-currency-vs-booking-market.md)

## Issues
Found a bug or want a feature? Open an issue on the Actor's Apify page, or here.
