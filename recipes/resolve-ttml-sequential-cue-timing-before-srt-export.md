# Resolve TTML sequential cue timing before SRT export

A caption file can have readable text and reasonable-looking time expressions while the exported subtitles land at the wrong moment. Before paying for a new transcript of authorized media, check whether the difference is caused by the TTML timeline, not speech recognition.

## Preserve the timing context

TTML2 supports parallel (`par`, the default) and sequential (`seq`) timing containers. In a parallel container, children are scheduled relative to the container. In a sequential container, a later child is scheduled relative to the preceding child's active end. The first child's reference is the container begin. If both an explicit end and duration constrain an element, use the earlier limit, and respect the enclosing interval. See [TTML2 §12.2 timing attributes](https://www.w3.org/TR/ttml2/#timing-attribute-timeContainer) and [time-expression semantics](https://www.w3.org/TR/ttml2/#time-expression-semantics). This is not a universal rule for resolving every profile, frame/tick time expression, animation, or nested styling.

## Fictional fixture: media-time seconds only

```xml
<tt xmlns="http://www.w3.org/ns/ttml"
    xmlns:ttp="http://www.w3.org/ns/ttml#parameter"
    ttp:timeBase="media" xml:lang="en">
  <body begin="60s" dur="8s">
    <div begin="2s" dur="6s" timeContainer="seq">
      <p begin="0.5s" end="2.5s" dur="3s">Example A</p>
      <p begin="0.25s" dur="1.25s">Example B</p>
      <p dur="3s">Example C</p>
    </div>
  </body>
</tt>
```

The body is active from 60 to 68 seconds and the division from 62 to 68 seconds. Its children use the sequential reference:

| Caption | Resolved begin | Resolved end | Explanation |
|---|---:|---:|---|
| A | 62.500 | 64.500 | Relative to 62; the explicit end at 64.500 limits the 3-second duration. |
| B | 64.750 | 66.000 | The 0.250-second offset starts after A's active end. |
| C | 66.000 | 68.000 | Starts at B's end; the enclosing division clips the nominal end at 69.000. |

A flat exporter that treats every `begin` as an absolute time would produce incorrect cue placement even though all three texts match. Changing `seq` to `par` is not a safe fix: it changes the document's intended timing.

Expected simplified SRT for this text-only fixture:

```srt
1
00:01:02,500 --> 00:01:04,500
Example A

2
00:01:04,750 --> 00:01:06,000
Example B

3
00:01:06,000 --> 00:01:08,000
Example C
```

## Acceptance checklist

1. Retain the original file, media edition, time base and enclosing interval. Verify the applicable TTML profile rather than assuming every profile permits sequential containers.
2. Resolve parent and sibling timing before converting or rounding absolute cue times; distinguish explicit start/end constraints from omitted fields.
3. Retain intended gaps and clipping. Never fill silence by stretching a cue to the next cue.
4. Compare source and exported playback at the first timestamp, transition, gap and final boundary. Formatting, positioned regions, animated spans and overlapping speakers require separate validation; SRT cannot preserve arbitrary TTML presentation.
5. If input metadata or actual media timing is unavailable, record unknown and retain the original instead of inventing times.

For authorized public YouTube sources, [TubeText YouTube Transcript & Subtitles](https://apify.com/tubetext/youtube-transcript-fast) documents text, timestamped segments and optional SRT outputs. Its listed workflow accepts YouTube inputs; it does not establish support for importing arbitrary TTML files or preserving TTML styling and timing containers. Compare the output with a separately resolved original subtitle file if one exists. Only consider a separately budgeted AI fallback when the necessary spoken content is genuinely missing; new speech recognition does not repair a source-format conversion error.

**Scope:** This is a static synthetic QA example, not a live Actor run, tested TTML renderer, supported general-purpose importer, accessibility certification, or promise about real caption accuracy. Twelve arithmetic and boundary assertions were checked for the three fictional intervals; no API call, media download, or paid transcription was performed.
