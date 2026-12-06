# Match a podcast clip to its episode before using the transcript

An import can attach a working video to the wrong episode. `Episode 6` is a display label, not a join key: another season or a different show can also have an Episode 6.

## Match the source in this order

1. Start with the authoritative show feed or platform show ID. Within that show, identify the exact episode by its feed GUID or platform episode ID. Preserve the publisher's season, episode, and episode type as context; don't fall back to a number or title alone.
2. Keep the episode identifier and the media identifier in separate columns. A publisher may link a video for the same episode, but a working media URL or matching episode number doesn't prove that relationship. Verify the publisher's link, or independently check title, date and the spoken intro against the target episode. If they conflict, leave the video or transcript unlinked pending review.
3. After finding the correct relationship, pin the media version used for cue times. A replacement edit can change timings even if the editorial episode is the same. Correct the association before doing another export; do not delete or overwrite the source record just to remove an incorrect link.

## Static example

| Imported candidate | Target: Show A, season 2, episode 6 | Decision |
| --- | --- | --- |
| Show A, season 1, episode 6 | Same show and display number, different GUID/season | Do not attach |
| Show B, season 2, episode 6 | Same season and number, different show | Do not attach |
| Show A, season 2, episode 6, same publisher GUID, linked by publisher | Exact intended episode and a documented media link | Attach; confirm the chosen media's timing |
| Video title only says `Episode 6` | No reliable correspondence | Leave unlinked |

[Apple's show-order documentation](https://podcasters.apple.com/support/3143-how-to-set-the-order-of-podcast-episodes) explains how season and episode metadata affect catalog presentation. It does not make those numbers identifiers across shows. A transcript for a different edit of the right episode can still have wrong cue times.

Maintained by the author of the [TubeText Podcast Transcript Actor](https://apify.com/tubetext/podcast-transcript). For a known Apple Podcasts episode use its exact link; for RSS output check the documented episode title, URL and date against your intended source. The Actor does not establish a cross-platform identity for an arbitrary video or import. No actual feed, video or Actor run was used for this fixture.
