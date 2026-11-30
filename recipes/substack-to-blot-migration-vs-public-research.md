# Move your own Substack to Blot without publishing paid posts

**Migrating your own newsletter?** Start with the [Substack owner export](https://support.substack.com/hc/en-us/articles/360037466012-How-do-I-export-my-posts) and [Blot’s native importer](https://blot.im/how/configure/import/substack), not with a paid public scrape. The importer converts posts to Markdown, keeps the original post paths and dates, and can copy images, linked PDFs, and podcast episodes. It does **not** recreate Substack’s paywall: the audience line in Markdown identifies paid posts but does not restrict who can read them.

## Check the files before you sync

1. Keep the original export ZIP private. It may contain a subscriber list even though Blot’s importer says it does not read that list.
2. Extract the converted bundle into a private staging folder outside the published site folder. Inventory pages and their linked files. Move only explicitly public material into the sync folder. Keep paid posts, drafts you don’t want public, and their nonpublic files outside it. Check the files themselves, not just links or menu visibility.
3. Before switching your domain, check the staged site signed out. The public post and its intended public files should load. A previously paid post and any file you meant to keep private should not be readable at their direct URLs. If you intend to keep subscribers-only access, verify a separate access-control setup rather than treating the metadata as protection.

For example, if a paid post links to `bonus.pdf`, excluding the Markdown alone is not enough if you also copy `bonus.pdf` to a public folder. This is a synthetic check, not a live migration.

**Researching publicly accessible newsletters instead?** [TubeText Substack Research Archive](https://apify.com/tubetext/substack-research-archive) takes public article or publication URLs, not subscriber credentials. It produces source-linked research files with `contentStatus` labels and media references, not copies of the audio/PDF library or an owner migration bundle. Keep `preview` as preview even when `OUTPUT.complete=true`: that flag describes the selected collection finishing, not whether every article was returned in full. See [current event pricing](https://apify.com/tubetext/substack-research-archive/pricing) before running it.

No live import, publication, or Actor run was performed for this guide.
