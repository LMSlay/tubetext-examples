# Verify thumbnail WebVTT tracks separately from subtitles

A video can ship with two `.vtt` files: words shown during playback and images shown while hovering or scrubbing the seek bar. A missing thumbnail sprite isn't a missing transcript. File extension alone doesn't tell you which track you're looking at.

1. Identify the intended track in the player configuration or delivery manifest first. Keep captions and thumbnail tracks separate in your inventory. If the player uses sprite thumbnails with pixel rectangles, check only cues whose entire payload is an image URL plus an `#xywh=x,y,width,height` fragment. Don't count cue identifiers, NOTE or STYLE blocks, or dialogue as image references. If your player uses another thumbnail format, verify against that player's documentation instead.
2. Resolve relative image paths from the delivered VTT URL, not from the video URL or your workspace. Keep the query string for the fetch, separate the fragment for cropping, and check that the delivery player can load the image. If two cues reference different crops of one missing sprite, record one failed asset and list both cue times and source locations.
3. Check that width and height are positive and that the rectangle fits inside the actual image. For a 320 × 180 sheet, `#xywh=160,90,160,90` fits exactly; starting at x=161 does not. A successful fetch alone doesn't validate the crop.
4. In the delivered player, scrub to the first and last covered intervals and two timestamps that use different crops on the same sprite. Confirm each shows the intended frame. Then enable captions and check one cue independently. Static packaging checks don't prove hover or playback behavior.

[PackReady issue #24](https://github.com/Foxy9795/packready/issues/24) requests a missing-sprite check for this kind of thumbnail track. This standalone checklist does not claim the feature shipped or that any particular player was tested.

*TubeText*
