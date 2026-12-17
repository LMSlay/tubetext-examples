# Check that subtitle formatting preserves acronyms and names

A recognizer can return the right words and a later formatting step can still damage them. Compare the raw text, the formatted text, and the text in the final SRT or WebVTT for the **same** cue.

| Synthetic raw cue | Allowed delivery example | Reject |
| --- | --- | --- |
| NASA uses iPhone | NASA uses iPhone. | Nasa uses iphone. |
| Test the API with eBay | Test the API with eBay. | Test the api with ebay. |
| iOS works here | iOS works here. | Ios works here. |

1. Use a synthetic input at known cue times. Record the exact protected tokens and expected casing, including at the start of a cue.
2. Compare each stage against the approved spelling. Allow punctuation edits the project calls for; do not make the comparison case-insensitive and accidentally hide renamed tokens.
3. Parse the actual delivered subtitle file, not just the editor preview. Confirm cue text and timing. If spoken-word recognition returned the wrong text, fix that separately; if the formatter or exporter changed it, investigate that stage without rerunning transcription.
4. If an approved glossary intentionally modifies a spelling, record that explicit exception and recheck the delivered file. Save no real speech or private glossary entries for this fixture.

Static checks only, inspired by [pyVideoTrans #1552](https://github.com/jianchang512/pyvideotrans/issues/1552). The issue reports one processing path; this guide neither runs that app nor verifies a fix.
