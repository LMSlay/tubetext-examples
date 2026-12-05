# Check an Airtable sample against the CSV you intend to share

A filtered presentation is useful for showing a few transcript rows. It is not a privacy boundary or evidence that the download contains the same rows.

1. Start with a synthetic fixture or build a standalone sample containing only records and fields everyone with the link may see. Verify attachments and linked fields, too. Do not share a view of private transcript data and try to hide it in the URL.
2. Open the sample without a signed-in session. Compare the record IDs for the ordinary link and the URL-filtered link. [Airtable documents](https://support.airtable.com/articles/3784973334-shared-view-url-filters) that the filter loads the original shared view, then applies a removable condition.
3. If downloads are enabled, check the downloaded CSV against the intended IDs. [Airtable's share guidance](https://support.airtable.com/articles/4130354023-Using-the-view-share-menu-in-Airtable) distinguishes the original shared view from a filter a viewer applies on the shared page. If the file must contain just the shortlist, save a separate CSV built from that shortlist and inspect it before delivering it.

**Synthetic example:** The public fixture has `demo-01`, `demo-02` and `demo-03`. A link filter makes only `demo-02` visible. That presentation alone does not guarantee a one-row download. If one row is the agreed deliverable, verify that the exported file contains exactly `demo-02` and only the intended columns.

[TubeText YouTube Transcript Fast](https://apify.com/tubetext/youtube-transcript-fast) documents transcript exports for supported inputs. This checklist works on already saved exports with no new Actor run; it does not imply an Airtable integration or validate permissions. TubeText Labs maintains the Actor. No live share or permissions were changed for this example.
