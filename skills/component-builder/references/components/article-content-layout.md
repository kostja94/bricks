# Article Content Layout

## Responsibility

An article content layout composes the reading region and its closely bound supporting elements. It can be placed inside article, documentation, news, or resource pages; it does not own the route, global page shell, or editorial truth.

## Composition

Select from title context, metadata, cover media, summary, table of contents, prose and rich blocks, references, author information, sharing, and related-content handoff according to the parent page and content type.

## Constraints

- Keep the main content visually and semantically dominant.
- Support headings, paragraphs, lists, tables, code, media, embeds, quotations, and references without forcing every item into every article.
- Keep heading anchors, visible content, metadata, and structured publishing data consistent.
- Treat rich HTML and embeds as a security boundary.

## Media handoff

Start with the reader's task, the asset and the intended position. Check the host's existing primitives and content model before choosing a component. Keep author-controlled meaning separate from display variants. Record decisions in the existing project inventory.

| Reader task | Reuse first | Check before accepting |
| --- | --- | --- |
| Inspect a category map | A figure with an accessible original and nearby group descriptions | Small labels remain inspectable. Group order does not imply a ranking. |
| Compare outputs | Aligned images or a [comparison table](comparison-table.md) for shared criteria | Keep input, scale and labels comparable. A [carousel](carousel.md) that hides the other result may defeat comparison. |
| Check an external statement | Attributed context and a source link, with an approved embed if needed | Sharing the article and viewing its source are separate actions. Keep the article usable when loading is denied. |
| Follow a timed demonstration | Existing player with language-appropriate alternatives | Verify placement, controls, captions or transcript and a recoverable failure path. |

Distinguish inline, standalone, article-level and cover positions. If only a different position is supported, return the mismatch to the author. A fallback must preserve the task. A poster alone cannot demonstrate motion. Use the host format without introducing a required CMS dependency.

### Inspect a figure or a source post

Keep inline images inside their sentence. Preserve authored link destinations even when a provider recognizes that URL. For an unlinked figure, prefer a native original link. Enhance it with a [modal](modal.md) only when inspection benefits from staying in place. Retain the caption with the figure and return focus to the trigger. Preserve a text equivalent for dense maps and charts.

Keep inline citations as links. For an embedded post, place the source link and essential context outside the provider-owned subtree. Share the loader, isolate each mount and cancel stale work on replacement. A missing or late response must leave a usable source link. Refer inaccessible evidence to the author.

## Verify

Test short and long content, missing metadata, long titles, narrow screens, keyboard navigation, heading anchors, code and table overflow, media failure, embeds, and print or reader modes where relevant.
