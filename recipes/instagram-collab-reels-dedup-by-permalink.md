# Count a collab Reel once without dropping either profile

Instagram [documents that accepted Collabs can appear on each collaborator's profile grid](https://about.fb.com/news/2023/08/music-and-collabs-on-instagram/). If you merge two separately collected profile exports, the same Reel may be present twice. That is two profile observations, not necessarily two uploads or two transcripts to buy.

## Keep two tables, for different questions

This is made-up data. `CLIP_A` and `CLIP_B` are fictional identifiers, not links. All rows are from successful observations.

| Requested profile | Reel shortcode | Observed author |
| --- | --- | --- |
| studio-demo | CLIP_A | studio-demo |
| cafe-demo | CLIP_A | studio-demo |
| cafe-demo | CLIP_B | cafe-demo |

- **Reel table:** two unique IDs. Store one current transcript artifact per Reel, language and chosen version. If the merged rows contain conflicting artifacts, keep the provenance and inspect rather than discarding one silently.
- **Profile observation table:** three relationships: `studio-demo → CLIP_A`, `cafe-demo → CLIP_A`, and `cafe-demo → CLIP_B`. This records where you found the content. It does not prove which account posted first, who owns the video, or what each collaborator's audience saw.

[TubeText Instagram Reels Transcript's output schema](https://apify.com/tubetext/instagram-reels-transcript/output-schema) documents `shortcode`, `url`, `ownerUsername`, and `profileUsername`. Use a verified nonempty shortcode, or verify that URLs resolve to the same Reel before merging them. Don't match on a repeated caption or a similar hook. Keep an unresolved row separate when its ID cannot be confirmed. `profileUsername` describes the profile processed, not a complete collaborator list. For direct URL rows without that profile context, don't fill it from the observed author.

Keep the observation table when you report per-profile coverage; count unique Reel IDs when estimating new material. If you are starting from a vetted list of public links you may process, deduplicate the shortlist before deciding what to transcribe. Don't infer a billing refund or exact platform reach from deduplication of exported rows.

The synthetic table was checked offline. No Instagram profile, media, or Actor run was tested. TubeText Labs maintains the Actor.
