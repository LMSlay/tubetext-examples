# Check the written script of a Chinese podcast transcript before retranscribing it

A transcript can be in Chinese and still use the wrong writing system for its intended readers. A feed marked `zh-Hant` is not proof that the text delivered to a listener is Traditional Chinese.

A [Pocket Casts iOS report](https://github.com/Automattic/pocket-casts-ios/issues/3299) from June 2025 described Taiwan podcast feeds marked `zh-Hant` and `zh-TW` whose transcripts appeared in Simplified Chinese. The issue was still open when checked in December 2026. This is a report about that app, not a reproduced failure or a TubeText bug. A proposed four-case regression check in the thread is not a completed test.

## Keep these four facts separate

- **Feed declaration:** `zh-Hant` identifies Chinese written in Traditional script; `zh-TW` identifies Chinese associated with Taiwan, without an explicit script subtag. The [W3C language-tag guide](https://www.w3.org/International/articles/language-tags/index.en) distinguishes language, script, and region.
- **Publisher file:** when an episode links to a transcript, inspect the actual body. Under [Podcasting 2.0](https://podcasting2.org/docs/podcast-namespace/tags/transcript) a missing transcript language attribute defaults to the feed's declaration. That rule describes metadata, not the characters returned or the behavior of every player.
- **Generated text:** recorded speech and written form are separate. A speech recognizer may report `zh` while producing Traditional, Simplified or mixed text. Neither a country nor a script label proves which spoken variety was recorded.
- **Delivery:** note the intended script and locale, which file or generated transcript was displayed, app version and UI language. Check the visible text rather than renaming the file or assuming the app converted it.

## Small inspection checklist

Use one exact episode and preserve its original audio identity, transcript bytes and timecodes. For a publisher-provided file, read the file before generating a replacement. In a generated-only case, compare an exported sample against the rendered player copy.

The following are **invented short samples**, not product output or a live reproduction:

| Feed / file declaration | Observed sample | Requested output | Decision |
|---|---|---|---|
| `zh-Hant`, inherited | 今晚歡迎大家收聽 | Traditional | Sample matches; verify the full text |
| `zh-Hant`, inherited | 今晚欢迎大家收听 | Traditional | Script mismatch; inspect file or generated source |
| `zh-TW`, inherited | 今晚欢迎大家收听 | Traditional | Region alone did not establish script |
| `zh-Hans`, explicit file | 今晚欢迎大家收听 | Simplified | Sample matches; no script-only reason to repeat ASR |
| `zh`, no file language | 大家好 | Traditional | Indeterminate: characters shared by both forms |
| `zh-Hant`, explicit file | 歡迎大家收听 | Traditional | Mixed sample; review names, quotes and the written variant |

If the words are accurate but the requested written form differs, consider a separate, reviewed text conversion for material you are authorized to edit. Keep the source transcript intact, retain each cue's start and end, and review names, Taiwan/Hong Kong vocabulary, ambiguity and quotations. A script conversion is not a translation into a different spoken language and is not proof of recognition accuracy. If the recognized words are wrong or missing, correct the affected text against the audio; do not solve a content error by changing a language tag.

When the standalone file is correct but the player displays something else, first identify its source and settings. See [how to check which transcript file a player picked](podcast-rss-transcript-language-selection.md). Do not repurchase the same audio simply because the app shows a different script.

## Where TubeText fits

[TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) can generate text from supported public podcast audio with optional SRT, VTT and timed segments. Its [public input schema](https://apify.com/tubetext/podcast-transcript/input-schema) provides no documented Traditional/Simplified output selector. Its documented automatic language detection does not guarantee a particular Chinese script or repair Pocket Casts. Choose the output form you need and validate a small authorized sample before processing a long archive. Check the [current pricing](https://apify.com/tubetext/podcast-transcript/pricing) before any run; transcription and applicable start charges are distinct.

This is a static inspection aid. No player, audio, Actor, conversion service or recognition model was run.
