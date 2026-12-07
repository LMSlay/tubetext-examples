# Fix a transcript highlight when the search index returns UTF-8 byte offsets

A transcript search can find the right cue but highlight the wrong part of the line. Before adjusting timestamps, check whether the index counts bytes and your page counts JavaScript string positions.

[ECMAScript](https://tc39.es/ecma262/multipage/ecmascript-data-types-and-values.html#sec-ecmascript-language-types-string-type) indexes strings by UTF-16 code units. This is not a UTF-8 byte index or a count of Unicode code points. Read your search engine's offset contract instead of guessing from an English-only test.

## Synthetic example: highlight the cat character

Use the exact line `A😀é猫Z` and search for `猫`. All ranges below start at zero and exclude the end.

| Offset unit | Range for 猫 |
| --- | --- |
| UTF-8 bytes | `[7, 10)` |
| Unicode code points | `[3, 4)` |
| JavaScript UTF-16 code units | `[4, 5)` |

In JavaScript, `line.slice(7, 10)` is empty, while `line.slice(4, 5)` gives `猫`. The line contains one emoji spanning two code units and multi-byte text.

```js
const line = "A😀é猫Z";
const bytes = new TextEncoder().encode(line);
const decoder = new TextDecoder("utf-8", { fatal: true, ignoreBOM: true });
const [start, end] = [7, 10]; // index explicitly reports UTF-8
const at = (n) => {
  if (!Number.isInteger(n) || n < 0 || n > bytes.length) {
    throw new RangeError("Invalid byte offset");
  }
  return decoder.decode(bytes.slice(0, n)).length;
};
if (end < start) throw new RangeError("Reversed range");
console.assert(line.slice(at(start), at(end)) === "猫");
```

Fatal decoding rejects offsets that land inside a multibyte sequence. For repeated hits in a long document, build the offset map once for that indexed text instead of repeatedly decoding prefixes. This example does not map grapheme clusters or search-specific inclusive ends.

Keep the cue ID, its media timestamp, and the indexed text revision together. Do not apply offsets from normalized, translated, or whitespace-collapsed text directly onto a different display string. For example, under [Unicode NFD](https://www.unicode.org/reports/tr15/) `é` in this line becomes two code points and the JavaScript start of `猫` moves from 4 to 5. Either show the indexed text or maintain a mapping to the display text. Fixing the highlight does not change the cue's playback time.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) can supply timed transcript text for eligible videos. Search offsets in this guide belong to your downstream index, not the Actor output. Only the fictional string above was tested; there was no Actor run or live search integration.
