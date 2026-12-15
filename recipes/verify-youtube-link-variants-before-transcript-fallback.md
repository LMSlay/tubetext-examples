# Verify YouTube link variants before transcript fallback

A transcript workflow should know whether it identified the intended video before deciding that captions are missing. A link the resolver doesn't support should return a link error, not start a paid transcription or tell the user the recording has no captions.

[StudyKing issue #2326](https://github.com/TomiWebPro/StudyKing/issues/2326) reports that ordinary watch links reached caption lookup, while other URLs including Shorts, embeds and live links could fail earlier and display a missing-transcript or ASR message. This guide uses the reported scenario to define checks. It does not reproduce the issue or assert support for all formats in any product.

## Separate the checks

1. Select one approved recording with a known video ID and a known caption track. Build an offline fixture for each documented input shape: watch, short link, Shorts, embed, and live replay when applicable. Use the same ID so the test measures parsing instead of caption availability. Keep start-time or playlist handling separate from identity.
2. Record a structured result for the input stage: supported and normalized to an ID; unsupported shape; invalid host or identifier; or different valid video. If the link doesn't identify an approved video, stop before caption lookup or transcription. Don't remove characters blindly to make invalid URLs pass.
3. Mock caption lookup with distinct results: matched approved track, confirmed missing track in the tested source, access denied, rate limit, or temporary provider failure. Don't label a failed request as no captions. When captions exist but not in the requested language, report that separately.
4. Permit transcription only when the input and media permissions are verified, relevant captions are absent or explicitly unusable, and cost and fallback policy authorize it. Otherwise surface the stage and reason. Don't offer paid ASR for a parse error, inaccessible media, or an ambiguous provider response.
5. Re-run the fixture for equivalent links. Verify the same source ID and selected language, count how many lookup and fallback submissions happen, and check that start offsets aren't accidentally treated as new recordings. A fixture can verify decision logic without hitting a live service.

## Synthetic acceptance cases

No actual videos or remote providers were used in these checks. Shape support is a declared test configuration, not a current compatibility claim.

| Fixture | Expected result |
| --- | --- |
| Standard watch link resolves and an approved track exists | Return that track without ASR |
| Supported short link reaches the same approved ID | Reuse the matching result |
| Supported Shorts shape has the same source ID | Look up captions for that ID |
| Supported embed shape has the same source ID | Look up captions for that ID |
| Live replay shape isn't supported by this resolver | Explain unsupported input; zero ASR submissions |
| Legacy shape points at a different valid ID | Do not reuse the first recording's transcript |
| Playlist-only input doesn't identify a video | Request a specific video; zero ASR submissions |
| Valid source has captions but not in the requested language | Report the language mismatch |
| Caption lookup is temporarily rate-limited | Report the provider failure; not missing captions |
| Media access is denied | Preserve the access error; zero ASR submissions |
| Caption absence is confirmed but no fallback budget is authorized | Return the missing-track result without ASR |
| Caption absence is confirmed and media use and fallback cost are approved | Allow only the authorized fallback for the confirmed ID |

Keep the normalized video ID, source language, lookup result, and fallback decision separate. A test that returns the correct error without starting a billable job is a passing test.
