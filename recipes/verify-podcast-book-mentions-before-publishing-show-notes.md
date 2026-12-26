# Verify books mentioned in a podcast before publishing show notes

Start with an episode transcript, not a list of titles guessed by an AI. A useful draft lets an editor jump to the evidence, tell whether the speaker actually recommended a book, and choose a verified link for the correct edition.

This is a static editorial checklist and fictional example, not a live catalog lookup, generated show notes, or a test of any external service.

## 1. Keep an evidence row for every mention

Use a publisher-provided transcript when authorized and available. Otherwise, [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) accepts supported RSS and Apple Podcasts links and can return text with timestamps and optional segments. Keep the original episode URL and audio/version reference, and enable timestamped text. The current Actor has usage-based pricing; see [Pricing](https://apify.com/tubetext/podcast-transcript/pricing) for all applicable events. Optional speaker labels are beta and should be checked against the audio. The Actor does not verify book identities, choose retail links, or publish show notes.

Store one record per mention: episode identity, timestamp, transcript excerpt, title as heard, author as heard, whether the statement is a recommendation or merely a mention, and review state. Preserve corrections separately rather than replacing the evidence.

## 2. Separate a work from an edition

[Open Library's Search API](https://openlibrary.org/dev/docs/api/search) returns works by default; use the [book and edition documentation](https://openlibrary.org/dev/docs/api/books) when an exact edition or ISBN matters. A language preference in search is not an exclusion filter. Matching title and author identifies a candidate work, not necessarily a specific physical or digital edition.

- Search by title and author; check an edition's publisher, language, format and identifier if the episode specifies them.
- If there are multiple plausible editions, leave the edition field unresolved. A verified work-level link can be acceptable when the host mentions only the work and the editor agrees.
- If the publisher or retailer page does not match the intended edition, do not use that link just because the title matches. Check again at publication time. Do not infer availability, price or affiliate attribution from catalog metadata.

## 3. Review a fictional excerpt

These made-up titles, people, catalog IDs and edition labels are placeholders, not real books or URLs:

| Audio timestamp | Evidence as heard | Work candidate | Intent | Decision |
| --- | --- | --- | --- | --- |
| 00:02:15 | We recommend *Quiet Rivers* by A. Vale. | W-01 (fictional verified work) | Recommend | Work link may be approved; edition unknown |
| 00:08:10 | I went back to *Quiet Rivers*. | W-01 (context confirmed) | Mention | Keep occurrence, no second show-notes listing |
| 00:12:00 | There's a book called *Crossing*. | W-02 or W-03 | Mention | Hold; author missing and candidate ambiguous |
| 00:18:40 | The revised edition of *Quiet Rivers* has a new chapter. | W-01; E-01 or E-02 | Mention | Hold exact-edition link until verified |
| 00:22:35 | The title sounded like *Clear Skies*. | Unknown | Unclear | Replay audio; hold |
| 00:26:05 | *The Long Road* by B. Rowan is not a recommendation. | W-04 (fictional verified work) | Explicit non-recommendation | Don't label as recommended |

There are six mentions, one clearly recommended work, two occurrences of W-01 plus a third edition-specific mention, one ambiguous title, and one uncertain transcription. Do not publish six shopping links. The work-level W-01 candidate is not permission to use either edition. Review the quoted audio and actual catalog/retailer evidence before marking it approved.

## 4. Avoid duplicate publications

Keep a review record keyed by stable episode ID + transcript/audio version + occurrence. Group only verified work identities and retain all timestamps. Store approved edition/link separately. A source correction can invalidate a specific link without requiring retranscription of the whole episode. Store each destination's published item ID; after human approval, a corrected draft should update the intended destination, not schedule a second post. If the previous item cannot be found, stop and reconcile manually.

Acceptance checklist: every published item has evidence and reviewer approval; ambiguous names stay pending; work and edition IDs are distinct; negations are not recommendations; repeated mentions do not duplicate the approved listing; published link resolves to the right item; an episode correction preserves evidence and doesn't generate a duplicate post. Measure time spent checking, corrections and actual successful updates on the same episode across tools before deciding whether a paid workflow is worth keeping. No live test or purchase was made for this guide.
