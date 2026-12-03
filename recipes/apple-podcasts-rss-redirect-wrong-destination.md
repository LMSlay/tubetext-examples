# Check what an Apple Podcasts RSS redirect actually serves

After moving a show, a successful redirect and a final HTTP 200 do not prove that podcast apps receive the new feed. The destination might be a promotional webpage, an HTML login screen, or a different show’s valid RSS.

## Check the old public feed through to the final response

Save the headers and body separately. Substitute an owned public feed URL; don't put private feed tokens in shared logs.

```bash
curl -sS -L --max-redirs 5 -D feed-headers.txt -o feed-body.xml \
  -w 'final_status=%{http_code} final_url=%{url_effective}\n' \
  'https://old-host.example/show/rss'
```

1. Look at the status and Location of each hop in `feed-headers.txt`, not just the final status. If you control the old server, [Apple documents a 301 and a new-feed tag](https://podcasters.apple.com/support/837-change-the-rss-feed-url), kept for at least four weeks. For a managed host, check its migration instructions. The Apple Podcasts Connect update path is different when the old host is unavailable.
2. Check that the body is RSS for the intended show, not merely a response with XML in its filename. Compare the channel metadata and a few known old episode GUIDs with a pre-move feed snapshot. A channel title on its own is not an identity check. A recognized GUID also does not guarantee unchanged audio.
3. Compare the redirect target with the exact new canonical feed, not a public show page or the Apple Podcasts Connect Mirror URL. If the redirect is misrouted, fix it at the host before asking a transcription tool to retry.

## Two fictional final-200 responses

- Old RSS → 301 → `/shows/field-notes` → **200 HTML**: human landing page; stop, even when the show name in the page is right.
- Old RSS → 301 → `/feeds/field-notes.xml` → **200 RSS** with known show and sample GUIDs: correct destination for the sampled items. Follow up with an archive count and current authorized media test; this is not proof every episode has migrated or that a directory already refreshed.

Once the feed points to the intended show, [check whether saved transcripts match the current recording](podcast-host-migration-deduplicate-episodes.md) before regenerating anything. [TubeText Podcast Transcript](https://apify.com/tubetext/podcast-transcript/input-schema) accepts supported podcast inputs but does not repair a host redirect. This is a fictional diagnostic; no feed was moved or Actor run.
