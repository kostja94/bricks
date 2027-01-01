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

For a screenshot, identify the control and the scope of its action. For a dense map, locate a group at reading width and inspect a label at full size. Reuse a linked original when it suffices. If an overlay is needed, provide a named trigger, keyboard dismissal and focus return to that trigger. Keep the caption associated with the correct image. Provide equivalent group names or values in readable text.

For an X post, distinguish an inline citation from a request to show the post in place. Keep attribution, essential context and a descriptive source link outside the provider-controlled area. Check that the intended post appears and keyboard navigation can continue to the next paragraph. If the source itself disappears, flag the claim for the author.

## Verify

Test short and long content, missing metadata, long titles, narrow screens, keyboard navigation, heading anchors, code and table overflow, media failure, embeds, and print or reader modes where relevant.
