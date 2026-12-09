# Handle an undetermined MKV audio language before transcription

An audio track marked `und` may contain clear speech. The tag says the language is undetermined, not that the track is silent or English. Sending `und` as though it were a supported transcription language can prevent an engine or its wrapper from detecting the language.

## Keep the source tag and the engine hint separate

| Track metadata in a fictional training recording | What to carry into transcription |
| --- | --- |
| `LanguageBCP47=ja`, with legacy `Language=eng` | Preserve both for audit. The BCP 47 field takes precedence; pass Japanese only if that is the intended track and the engine accepts the hint. |
| `LanguageBCP47=und` | Record undetermined. Omit the language hint if the actual transcription endpoint documents that omission triggers detection. |
| No explicit track language exposed by your tool | Record what was absent or synthesized. A displayed `eng` may be an MKV default, not verification of the audio. Check the intended audio track. |

[Matroska's track element table](https://www.matroska.org/technical/elements.html) gives the legacy language an `eng` default and gives `LanguageBCP47` precedence when present in the same track. [RFC 5646](https://www.rfc-editor.org/rfc/rfc5646.html#section-4.1) defines `und`; it doesn't define any transcription provider's request behavior. [Faster-whisper's source documentation](https://github.com/SYSTRAN/faster-whisper/blob/master/faster_whisper/transcribe.py) describes language detection when the language isn't set; use the contract of your actual wrapper and model.

## Check the result on one authorized sample

1. Select the audio track deliberately. A commentary track, subtitle track language, or default playback setting doesn't prove the language of the target speech.
2. Compare the stored source tag, value actually sent to the engine, and resulting language or error. Avoid replacing an unknown tag with English to make the request pass.
3. If the detected language is uncertain, review a representative speech segment, not an opening sting. Keep transcript language separate from any translation destination. If a wrapper requires a known language, verify it instead of forcing a guess.

Fictional training example, not a media download, API run, or product support claim. See also [language detection on short clips](short-audio-language-detection-before-translation.md) for a different failure at the speech sampling stage.
