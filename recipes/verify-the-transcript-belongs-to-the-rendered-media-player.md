# Verify the transcript belongs to the rendered media player

A transcript can be visible beside the correct player and still contain another recording's words. Check the source of the text as well as where the page displays it.

## Test in the saved page that readers will open

1. **Identify the expected player and track.** Record the player or media ID, source revision, language, and track ID or file. Use the actual association in the parsed document, not the first VTT link or the first player.
2. **Use that same association for the text and its placement.** Confirm that the rendered transcript is visible outside the player's fallback content, beside the intended player. Check a distinctive line from the correct track against the displayed words. Don't substitute a neighbor's or detached track when the intended one is missing.
3. **Use controls that can fail for the right reasons.** Open the normal saved-page route with its usual security settings. Test a plain single-player page first, then a page with two players, an unrelated earlier VTT link, and an unclosed player. Record separately whether the words are correct and whether the transcript is still visible. Check the orphan-only case also stays in standards mode without inventing a player association.

| Fictional fixture | Expected saved-page behavior |
| --- | --- |
| Player A owns “North gate”; player B owns “South dock” | Each player's transcript shows its own words once |
| A detached VTT link before player B says “Old station” | Player B's transcript still says “South dock” |
| Player B has no usable associated track | No transcript for B, or an explicit unavailable state; no borrowed text |
| Existing track with an unclosed player tag | Check the actual route: words should be readable outside player fallback |

The [HTML Standard's track element](https://html.spec.whatwg.org/multipage/media.html#the-track-element) defines the association with the media element. In this [Lastbook review](https://github.com/Immortal-Protocols/lastbook/pull/669), passing unit tests did not catch the wrong words next to the right player on the saved page. That's a reason to check the rendered route, not a claim that the proposed patch fixes it.

If the correct track already exists, fix the association rather than re-transcribing. If a correctly identified recording genuinely lacks usable timed text and you're authorized to process it, [TubeText Any Video's output schema](https://apify.com/tubetext/any-video-podcast-transcript/output-schema) describes timed drafts you can review. Bind the reviewed output to the exact player and revision. Transcription doesn't fix a page's track association.
