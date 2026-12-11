# Keep the requested and returned subtitle locales separate

A file labeled `zh-TW` can contain Simplified Chinese if the importer picked the first `zh` match. Check the selected track before you name the exported SRT or cache the result.

1. Retain the requested tag, the source's returned tag, and the track ID. If available, keep whether the provider labeled the track original, generated, or translated.
2. Compare language tags case-insensitively without dropping script or region. For a strict request, use an exact match or return “requested locale unavailable.” If the caller accepts a fallback, record why: for example, an explicitly Traditional track with no Taiwan region. Do not silently select an explicitly Simplified track or relabel a bare `zh` track as Traditional.
3. Check a few cues when labels conflict with the text. Flag a mismatch for review rather than inferring a full locale from a single cue. An embedded or burned-in subtitle may not be offered as a separate downloadable track.

| Requested | Available tags | Expected under this policy |
| --- | --- | --- |
| `zh-Hant-TW` | `zh-hant-tw`, `zh-Hans` | Exact match; retain the returned tag and ID |
| `zh-Hant-TW` | `zh-Hant`, `zh-Hans` | Only if allowed: return `zh-Hant`, marked as a fallback |
| `zh-Hant-TW` | `zh`, `zh-Hans-CN` | No automatic match under this script requirement |
| `pt-PT` | `pt-BR` | No exact match; pick only if this regional fallback was explicitly allowed |
| `en-GB` | `en` | If generic fallback allowed, return `en`; do not rename it `en-GB` |

These are synthetic examples of an application policy, not TubeText run results. [RFC 4647](https://www.rfc-editor.org/rfc/rfc4647.html#section-3.4) defines language lookup separately from the application's default behavior; [W3C's guide](https://www.w3.org/International/questions/qa-choosing-language-tags) explains why script and region are distinct. If you are comparing YouTube caption inputs, check the [TubeText Actor's current input schema](https://apify.com/tubetext/youtube-transcript-fast/input-schema) separately; this recipe does not promise an exact locale option or that the source has the requested track.
