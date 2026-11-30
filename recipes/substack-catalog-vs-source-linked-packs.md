# Choose a Substack post catalog or a source-linked research archive

*Disclosure: I maintain TubeText. The examples here are fictional; I did not run either Actor for this comparison.*

Decide what a usable delivery looks like before choosing a scraper. For a publishing-cadence chart, a dated list of titles and URLs may be enough. For citation review, you may need the observed body, a precise access label and an audit of the selected date range.

| What you need | What to check before running |
| --- | --- |
| A post catalog for titles, cadence or observed engagement | Look for a bounded table export. The [WebDataTools Substack Actor](https://apify.com/webdatatools/substack-scraper) documents a metadata-only mode, optional body fetching and limited Apify permissions. Its documented RSS fallback can leave the post ID and engagement fields null. Treat missing counts as unknown, not zero. |
| A handoff bundle for already-public text you have rights to use | [TubeText Substack Research Archive](https://apify.com/tubetext/substack-research-archive) documents source-linked Markdown packs, an article index and coverage. Its Apify `FULL_PERMISSIONS` requirement is broad and applies even to a fresh run. Skip this option if you cannot approve that scope. |
| A backup of your own newsletter | Start with [Substack’s publisher export](https://support.substack.com/hc/en-us/articles/360037466012-How-do-I-export-my-posts). Keep any private subscriber records out of a shared research bundle. |

## Make a three-row acceptance check

For an illustrative monthly corpus, suppose your selected feed gives you one public article with a usable body, one subscriber preview and one row whose access cannot be established.

- Keep all three source links in a catalog. Where available, retain the observed publication date and access label.
- Only the first row counts toward the full-text research corpus. Keep the preview and unknown row labeled separately. Do not substitute the preview for the full article or imply an entitlement to collect more.
- If you require every expected source, check the coverage manifest for unresolved requests and pending pages. A ready package can still be partial; even a completed traversal does not prove the publisher exposed every historical post.

On TubeText's documented Free plan at 512 MB, if that one full article is newly delivered, those rows represent $0.005 startup + $0.004 for one full delivery = $0.009 before credit. A preview and an unknown row do not add an article fee. A different scraper can bill by saved row instead, so compare the cost per **usable delivery**, including startup and any follow-up processing. These amounts are an illustration, not a bill.

Already have saved rows but no ZIP? [Check the original run before retrying](substack-archive-recover-unfinished-export.md).
