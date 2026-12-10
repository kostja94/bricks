# Component Layers

Classify by responsibility, not file location or visual similarity. Catalog `layer` is either `presentation` (reusable arrangement, container or interaction mechanism) or `semantic` (recognizable user task, information or outcome). This is separate from `kind` (component/section/pattern/workspace) and topic family.

Semantic components compose presentation components: Benefits and UseCases may both use Card + Grid without becoming the same component; RelatedExamples can use Zigzag while retaining navigation and example responsibilities. Variants express justified differences within the same responsibility, not every historic customization.

Tokens and global typography/spacing/color rules are not components. Adapters, page compositions and export renderers are implementation roles/surfaces to record separately, not extra catalog layers. Interactions such as Modal and Tabs have accessibility semantics but are presentation mechanisms in this classification, not content responsibilities.

Do not split files or add wrapper components just to satisfy layering. Reuse project implementations and only extract a primitive when actual consumers benefit. Inventory records actual layer, composition, content owner and consumers; auditor assesses semantic duplication separately from style drift; builder finds an existing semantic owner before composing primitives. Unknown or mixed project implementations should be recorded as unresolved or composition, not forced into a new identity.

## Common semantic responsibilities

| Name | User question / responsibility | Boundary |
|---|---|---|
| Benefits | Why is this useful or worth choosing? | Outcomes and value, not a feature checklist; Why Choose is a possible heading/alias |
| Capabilities | What can this product actually do? | Supported operations and limits, not promised outcomes |
| UseCases | Who uses it, when and for which task? | Scenarios, not procedure steps or output examples |
| HowTo | What do I do to reach a result? | Ordered user actions; how the system works internally is not automatically HowTo |
| AgentComposer | What should the agent do, with which context? | Input/composition only; Conversation owns history, TaskInput owns bounded single tasks |
| Timeline | What happened or happens when? | Chronology/status, not automatically HowTo |
| Demo | Show me how it behaves | Real interaction or clearly labeled recording; never imply a mock is live |
| RelatedExamples | Show related examples and destinations | Example + explanation + navigation; preserve useful preview interactions |
| Testimonials | What do customers say? | Attributed quotes/reviews, not fabricated praise |
| CustomerStories | What happened for a customer? | Context, adoption, result and evidence; a quote alone is not a story |
| TrustedBy | Who actually uses or trusts it? | Verified relationship/logo list, not partners, integrations or certifications mislabeled as customers |
| ComparisonTable | How do alternatives differ? | Comparable criteria and limits |
| FAQ | What remaining questions need answers? | Relevant truthful questions, not mandatory filler |
| FinalCTA | What should I do at the end of this page? | Closing placement of CTA Section; reuse its contract, not a separate mandatory implementation |

Names follow project conventions; these are recognizable examples, not required modules on every page. Keep one reference per concept. Existing catalog IDs remain stable: `howto-section`, `faq-section`, `cta-section`, and `trust-signals` own their existing guidance. Benefits/Capabilities may share a visual primitive but remain distinct content responsibilities.
