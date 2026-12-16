# Verify a transcript's contents after refreshing fields in Word

A Word transcript can ship with a pre-filled contents list that looks right until someone updates the field. Check both states against the outline you intended to deliver.

1. Make a short fixture with front matter and two transcript sections. Write down which headings belong in the contents, their levels, order, and expected destinations. A visible heading doesn't automatically belong in the list.
2. Open the exported DOCX in desktop Word and record the pre-filled entries. On a copy, select the table of contents and update the entire table, not just page numbers. Check titles, levels, order, and duplicates against the approved outline. Follow each link to the intended section. Page numbers can legitimately shift when fonts or pagination change; changed membership or link targets need explanation.
3. Save and reopen the copy. If the document is edited downstream, add one legitimate section and refresh again to check that the list updates without pulling in unrelated front matter. Compare the generator's field rule and actual paragraph heading styles if the lists disagree.
4. Check Word, HTML, and Markdown metadata lines separately. If successive paragraphs continue the same speaker's turn, test that consumers can distinguish a continuation from a new turn even when the visible formatting looks the same. Don't create a new speaker or alter the approved transcript to repair a document-navigation problem.

[Quill #4458](https://github.com/Community-Access/quill/issues/4458) describes a report where a Word refresh adds front-matter headings to the pre-filled transcript contents. This static checklist does not claim that Word was tested or that a fix shipped.

*TubeText*
