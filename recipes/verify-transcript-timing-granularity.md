# Verify transcript timing at the requested granularity

A successful transcript response does not prove it contains word timings. Distinguish plain text, timed caption cues and timed words before exporting subtitles or highlighting a transcript.

| Request | Expected result | Do not accept as equivalent |
| --- | --- | --- |
| Text only | Transcript string; no need for timing fields. | Treating absent timing as an error for a plain-text job. |
| Cue timing | Each cue has text and usable start/end bounds. | Calling a whole cue's interval the timing of each word. |
| Word timing, supported | Each returned word or token has valid bounds supplied by the timed source; verify with a known fixture. | Repeating the cue bounds or dividing its duration evenly and claiming measured word times. |
| Word timing, unsupported | A documented error or an explicitly documented downgrade that reports the actual granularity. | Silent text-only success, or an empty word list for known speech presented as a valid timed result. |

Here are four synthetic payloads in order. The field names and error code are illustrative, not a platform API contract.

```json
[
  {
    "text": "Two words"
  },
  {
    "text": "Two words",
    "cues": [
      {
        "startMs": 100,
        "endMs": 800,
        "text": "Two words"
      }
    ]
  },
  {
    "text": "Two words",
    "words": [
      {
        "word": "Two",
        "startMs": 100,
        "endMs": 300
      },
      {
        "word": "words",
        "startMs": 350,
        "endMs": 750
      }
    ]
  },
  {
    "error": "word_timing_unsupported"
  }
]
```

Check start/end units, finite values, and mapping back to the actual transcript and source revision. Check ordering against the endpoint's contract without treating all overlapping intervals as errors. For a fixture with known speech, a client requesting word timing should reject cue-only and empty-word outputs as word-level data. If the provider documents a fallback, make that distinction visible to the caller instead of hiding it behind a success code.

A [public file-transcription proposal](https://github.com/hzexe/doubaoime-asr/issues/4) motivates these cases. This is a synthetic output check, not a test of that service or a claim of faster-whisper compatibility. For a TubeText source, consult the specific tool's documented fields before choosing a downstream workflow.
