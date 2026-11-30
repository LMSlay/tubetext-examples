# Keep text-only Reels in an on-screen text export

A spreadsheet filter that requires a nonempty spoken transcript can silently drop music-only Reels with useful titles, offers, and instructions written on the video. Keep separate eligibility checks for spoken and visual text.

### Route saved rows by the field you need

1. Keep a row in the **on-screen text review** when it has a Reel URL or shortcode and nonempty `onScreenText`. Label the text as extracted from frames, even if `transcript` is blank. Do not use it as timed dialogue or put it into speech subtitles.
2. For **spoken text analysis**, look for a nonempty `transcript` with a compatible row status. Keep separate `lyrics` and post `caption` fields out of the spoken-text column.
3. Keep errors, skips, and empty OCR fields in a separate coverage view. An empty field doesn't tell you whether the video had no text, OCR was disabled, or the relevant frame wasn't captured. Check the original authorized Reel before drawing that conclusion. Don't include profile or run-level status rows as Reel rows.

| Fictional saved row | On-screen review | Spoken-text review |
| --- | --- | --- |
| A: no speech, OCR says “Ends Sunday” | Keep as visual text | Not a speech result |
| B: dialogue present, OCR empty | No verified frame text in export | Keep the spoken transcript |
| C: video unavailable, both fields empty | Report as unavailable, not as text-free | Report as unavailable |

See the [TubeText output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) for fields and statuses. If you still need new OCR, [`includeOnScreenText`](https://apify.com/tubetext/instagram-reels-transcript/input-schema) is off by default and can return text on music-only Reels. It has a separate event when text is found. For example, three on-screen-text events, no transcript or extra-minute events, and one applicable Actor Start add up to **$0.00605** at the [published Free tier rates](https://apify.com/tubetext/instagram-reels-transcript/pricing), before credits. That is an assumed event breakdown, not what three arbitrary Reels will cost.

This is a fictional saved-output example, not a live run or a guarantee of OCR coverage.
