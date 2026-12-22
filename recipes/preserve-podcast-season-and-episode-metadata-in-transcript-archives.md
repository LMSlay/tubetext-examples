# Preserve season and episode metadata when archiving podcast transcripts

For a serialized podcast, episode numbers are usually meaningful within a season, not across the entire show. A transcript export sorted by episode number can interleave seasons or lose bonus episodes. This matters when building research collections and sequential reading lists.

## The source metadata is separate from the transcript

Apple's [episode ordering documentation](https://podcasters.apple.com/support/3143-how-to-set-the-order-of-podcast-episodes) explains how serial shows, seasons, and bonus episodes are grouped. For a seasonal serial show it puts episodes without season metadata in an unknown-season group. A bonus may share an episode number with a full episode.

In [MinusPod issue #1257](https://github.com/ttlequals0/MinusPod/issues/1257), a reviewer reported losing season grouping when a processed feed omitted the source season tag. The maintainer closed the issue on December 21, 2026; the [2.105.3 pre-release](https://github.com/ttlequals0/MinusPod/releases/tag/v2.105.3) describes preserving relevant source metadata, with limits. This is evidence of a workflow requirement in a different application, not a reported TubeText bug.

## A small illustrated archive

These are invented rows for a single fictional serial show, not results from an Actor:

| Source item ID | Season | Episode | Type | Transcript state |
| --- | ---: | ---: | --- | --- |
| item-A | 1 | 1 | full | available |
| item-B | 1 | 2 | full | available |
| item-C | 2 | 1 | full | available |
| item-D | 2 | 1 | bonus | available |
| item-E | unknown | 3 | full | available |
| item-F | 2 | 2 | full | not retrieved |

Deduplicating by episode number alone collapses A, C and D into one row. Deduplicating by season and episode alone still collapses C and D. Keep all six distinct source items, and count five available transcripts, not six. A missing season is not season 1. An unavailable transcript is not evidence that an episode has no speech.

## Build a season-specific reading list

1. Save the original public RSS item metadata, including a feed-scoped stable item identifier, source episode URL when present, season, episode, type, publication date and retrieval time.
2. Select the intended season and specific episodes from that inventory before requesting transcripts. Preserve bonus episodes as distinct items or exclude them explicitly based on your research goal. Keep unclassified rows separate.
3. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript) documents RSS and Apple Podcasts links, newest-N selection, episode-level text, optional timestamps and subtitle exports. The public example contains `episodeUrl`, `feedUrl` and `publishedAt`; it does **not** document a season selector or a season field. Don't assume a newest-N request covers an entire season.
4. Join retrieved transcripts to the saved inventory only where the source episode association is unambiguous. A source episode URL scoped to the correct feed can help when unique; if the association is ambiguous, flag it for review rather than guessing by title or episode number. Keep the audio version and the metadata snapshot separate when those change.
5. Report selected vs retrieved counts, and group by source season plus episode order. Keep unclassified episodes and skipped or missing results visible; never silently relabel or discard them.

Check the current Actor input and pricing before requesting any transcription. This is an archive design example, not a live Actor run, a guarantee that every episode is accessible or a claim that TubeText transforms RSS feeds.

