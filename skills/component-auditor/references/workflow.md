# Audit and Migration

## Evidence before decisions

Establish source revision, known baseline failures, affected routes, actual content and current visual/interaction behavior. When inventory is missing, enumerate page entries and trace direct/indirect consumers, dynamic selections and inline sections; save these relationships in the project's existing component system document before decisions.

For every semantic family record:

- all candidate files, symbols and equivalent inline blocks;
- actual consuming pages and content sources;
- a name-independent sentence: who uses this, when, for which task, information and result;
- differences in responsibility, DOM/headings, schema, interaction, accessibility, style and responsive behavior;
- evidence that differences reflect a real task/design contract, adapter boundary, or accidental drift;
- merge, stable variant, shared primitive only, retain independent, or insufficient evidence;
- final display owner, adapters, content owner, migration and retirement plan.

Names and similar markup are clues. A wrapper may be a legitimate adapter, and similar cards may have different discovery or action responsibilities. Do not preselect canonical names or variant counts before analysis.

After establishing responsibility, use [recognizable component naming](../../component-builder/references/component-naming.md) for canonical-name proposals and any authorized renames.

If project rules, recorded decisions or implementation evidence conflict, record the competing positions and their source/version. Preserve the conflicting implementations and seek resolution for that family rather than silently selecting one; continue unaffected analysis or authorized work.

### Audit article media across boundaries

For each affected placement, follow one reader task from the authored asset through parsing, component selection and rendered output. Compare a working case with a missing or blocked resource. Check headings, paragraphs and links immediately before and after the block, including consecutive embeds and translated content.

- **Image** — Compare the authored original with the narrow view. Can a reader identify both the selected item and the action? If enlargement is offered, follow it by keyboard and return to the same passage. Check the caption and text equivalent with images unavailable.
- **X post** — Start with embeds disabled. Then block the shared script, allow it on a later mount and stall one of two posts. Verify independent source links, adjacent prose and cleanup when a post changes. Distinguish a mounted frame from readable content. A linked image pointing to a post must retain its image and destination.

**Automate the boundary check in the host test suite.** Place a linked thumbnail before two distinct source posts, a qualification, an inline citation, a heading and a final link. Run the same input with embeds on and off. Compare visible text, roles and destinations in order. Scope each caption and original link to its figure and each post ID to its own block. Ignore theme classes and attribute order. Count occurrences to detect duplicate passages.

Use swapped IDs, a wrong original and a deleted qualification as negative controls. Keep code samples and lookalike domains as ordinary content. Static rendering can verify fallback markup but cannot establish remote availability, focus return or actual legibility.

When replaying a real passage, record any format conversion. Compare the authored image URL, the browser-selected resource at each viewport and the navigation target independently. A working original can mask a broken preview. Check the accessible name even when the linked image fails.

Compare occurrences in reading order across disabled, blocked and live states. A repeated inline citation, two consecutive replies and a later correction can refer to one account. Match each visible post to its intended ID after scrolling. Neither a first-frame height of zero nor a successful script response settles the outcome. Keep live checks separate from deterministic regression tests.

Record the first divergence and the evidence in the existing audit. Missing parsed text belongs to the content adapter. Lost fields at render time belong to the renderer. Broken controls belong to the component. Send disputed meaning to editorial review. Keep a host-specific adapter local. Propose a shared change only when the interaction or data contract warrants it. A catalog match or a passing file check alone cannot verify the reader experience.

## Decide module necessity separately

Shared availability does not require every page to use FAQ, steps, scenarios, comparison or CTA. Check real page intent, useful information and supported behavior. Omit modules with no truthful relevant content. Do not invent tasks, fill slots, repeat generic copy with renamed subjects, or mechanically match word counts. Preserve meaningful facts and limits.

Keep project decisions project-local: eyebrow policy, hero layouts, CTA counts, FAQ quantity, fonts and widths are not universal Bricks rules. Distinguish webpage and export-renderer contracts.

## Compare a reference implementation

When a user names an existing project as a model, inspect its actual consumers, content contracts and styles. Compare the ownership of shell mounting, display components, business adapters, page compositions, content/metadata projections and interaction state. Classify each difference as already aligned, useful to adopt, required by the target domain, or reference-project debt. A mature reference is evidence, not a specification to copy wholesale.

Define the intended simplification before extracting code. Fewer editing owners, parallel implementations, independent style rules and migration-only layers are useful measures; a lower file count alone is not. Moving inline JSX into new files without changing ownership does not demonstrate consolidation.

## Design a bounded contract

Choose the clearest implementation after evidence. Define minimal semantic fields, stable item identity, optional-module absence, and project-native link/media types. Keep facts in the existing content layer. Do not create a second JSON/TS/CMS truth source or expose page-name flags.

Choose the lowest genuinely shared boundary: a display component may own markup and presentation, a business adapter may map domain records and actions, a page composition may choose modules and order, and an interaction workspace may own execution state. A thin adapter is not a competing display implementation; distinct interactive tasks need not share an entire component. Consolidate unexplained style drift rather than preserving every accidental variation. Retain a named variant only for a real task/design difference that cannot reasonably be expressed by responsive rules, data or composition and has actual consumers or an explicitly approved use. Different responsibilities may share a primitive while retaining independent components.

## Migrate and verify

For discussion mode, handle one family at a time, presenting real evidence and contract choices. Do not implement undecided families. For authorized behavior-equivalent work, proceed within scope without unnecessary confirmation.

Capture relevant text/link/order and visual/interaction baselines. Migrate one representative consumer, verify, then migrate by family. Shared implementations should have one editing owner if parallel work is explicitly used. Remove old files only after consumers, exports and registries migrate; search for old symbols, classes, fields and duplicate content sources.

Validate real consumers across variants, locales, narrow/wide viewports, long/short content, absent media/links/CTA, keyboard/focus behavior and schema ownership as relevant. Fixtures may cover missing states without inventing production content. Run relevant project type/lint/tests/build checks; record baseline versus new failures. Logical checks are not visual or keyboard evidence.

Close each migrated family by checking its editing owner and remaining style rules, not only its new imports. Where page copy and metadata or structured data describe the same facts, derive their projections from the existing content owner and retire obsolete snapshots. Do not redesign the entire content model as an incidental component change. Record intentionally retained compatibility boundaries and what would permit their removal.

Update the project's component system document: decisions, canonical display and adapters, content source, consumers, status, commits, verification and unresolved exceptions. A successful build alone does not prove all consumers migrated or production deployed. Cleanup may follow only with explicit consumer evidence; do not make unrelated fixes part of consolidation.

## Layer and responsibility

Read [component layers](../../component-builder/references/component-layers.md) to distinguish presentation mechanisms from semantic responsibilities and record their composition without forcing code extraction.
