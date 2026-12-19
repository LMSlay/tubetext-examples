# Check that timed captions preserve the source text in Chinese and Japanese

A transcript can be intact even when the timed cues omit text. [Transformers issue #51851](https://github.com/huggingface/transformers/issues/51851) documents this on a particular alignment path. Its [upstream fix](https://github.com/huggingface/transformers/pull/51946) was merged, which does not tell you which version a deployed pipeline uses.

For the same media revision and language, compare the approved untimed text with the visible text from the timed cues in playback order. Remove only formatting syntax, and declare any ignored characters beforehand. NFC can reconcile canonically equivalent Unicode. Do not fold simplified into traditional Chinese or discard all punctuation by default. Use language-appropriate units; counting whitespace-separated words is not sufficient.

Synthetic comparison: the approved text is `天気は晴れ。漢字を確認。`. With whitespace and sentence punctuation explicitly ignored:

| Timed cue text after joining | Result |
| --- | --- |
| `天気は晴れ 漢字を確認` | Text matches; timing still needs checking |
| `天気は晴れ 字を確認` | Missing character; flag the alignment |
| `天気は晴れ �字を確認` | Replacement character; check encoding and alignment |
| `天気は晴れ 漢漢字を確認` | Unexpected repeat; inspect overlap or cue duplication |

Report the first differing span and the nearby cue timestamps. Keep the approved original. Do not invent a timestamp for missing text; recover the span with an authorized source or label it incomplete. Sample alignment against playback separately; textual parity does not prove correct timestamps.

For [TubeText's per-item transcript export](https://apify.com/tubetext/any-video-podcast-transcript), apply this only when you have a corresponding sidecar for the same input and source language. This is a four-case offline comparison; it does not establish that TubeText uses this tokenizer or that a given live export passes.
