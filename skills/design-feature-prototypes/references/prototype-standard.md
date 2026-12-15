# Prototype construction standard

## Contents

1. Review artifact and product boundary
2. Visual system and composition
3. State and action contracts
4. Content and disclosure
5. Catalogue and annotation schema
6. Concept comparison
7. Handoff schema
8. Implementation and simulation boundaries

## 1. Review artifact and product boundary

Make a feature prototype an executable design specification. Give a reviewer four ways to understand the same feature: operate it, inspect its coverage, evaluate the design decision, and read the implementation contract.

Use this default structure:

- Review header: feature title, short purpose, example-data disclosure, four-section navigation.
- Review controls: current flow/path, scenario, relevant fault, reset, optional step jump, theme, annotations. Reveal uncommon branches in a secondary selector when necessary.
- Product frame: credible application context, feature content, product navigation, dialogs, feedback.
- Annotation region: optional contextual notes outside the product.
- Screens and flows: grouped snapshots and captions.
- Concepts: comparable alternative structures and a recommendation.
- Handoff notes: precise behavioural, data, and decision tables.

Make navigation and controls specific to the current review area. Preserve live user progress when navigating between product views unless that navigation explicitly cancels it. Loading a review fixture deliberately resets product state; label and implement that distinction.

Do not turn scenario selectors, fault injection, sample-password buttons, or implementation notes into shipped controls. Show a prototype boundary notice for mocked native/system operations where the distinction would otherwise be unclear. Keep detailed simulation explanations in review controls or handoff rather than repeating them throughout the product.

## 2. Visual system and composition

Use these measured benchmark values as starting points for a similar operational feature, not universal acceptance thresholds:

| Primitive | Default |
| --- | --- |
| Outer review shell | Use the available width for the live preview; give surrounding controls comfortable gutters |
| Product frame | Width follows the selected preview mode; fine border; 12 px radius; restrained shadow |
| Focused product content | Maximum width 640 px; approximately 20 px side padding, 24 px vertical padding, 16 px section gaps |
| Annotation column | Approximately 300 px; stack below the product when space is limited |
| Dialog | Maximum width 460 px; contained scrolling; visible actions |
| Base typography | Inter when locally available, otherwise system UI; approximately 13 px with 1.5 line height |
| Hierarchy | 12 px secondary labels, 14–15 px section titles, 20 px page title, 24 px principal result |
| Controls | Desktop buttons around 32 px high and inputs 36 px; increase targets for touch contexts |
| Shape | 6 px control radii, 12 px card/dialog radii, 1 px neutral borders |
| Icons | Simple consistent line icons; decorative icons hidden from assistive technology |
| Technical values | Monospace for paths, filenames, codes, and operation references |

Use semantic tokens rather than scattering literal colours:

| Role | Reference light value | Reference dark value |
| --- | --- | --- |
| Canvas | `#f4f4f5` | `#0d0e10` |
| Surface | `#ffffff` | `#151619` |
| Subtle surface | `#f6f7f8` | `#1c1e22` |
| Foreground | `#17181c` | `#eceef1` |
| Muted foreground | `#656a73` | `#9aa0aa` |
| Border | `#e6e7ea` | `#272a30` |
| Strong border | `#d5d7dc` | `#353941` |
| Primary / text | `#1b1c20` / `#ffffff` | `#eceef1` / `#141518` |
| Focus ring | `#3565e8` | `#7096ff` |
| Success / soft surface | `#137a3d` / `#ecf7f0` | `#5ccf86` / `#12251a` |
| Warning / soft surface | `#96500a` / `#fdf5e8` | `#e8ad55` / `#2a1f0f` |
| Error / soft surface | `#bd2f28` / `#fdf0ef` | `#f48078` / `#2c1716` |
| Information / soft surface | `#2c58cc` / `#eef2fd` | `#88a8ff` / `#172038` |

Check actual contrast and legibility in the rendered composition; copied tokens alone do not prove accessibility. Provide an explicit theme control in the review shell, even when the operating-system theme is also supported.

Keep neutral surfaces dominant. Use semantic colour for meaning and include text or icons so meaning does not depend on colour. Avoid decorative dashboards, oversized headings, gratuitous gradients, or cards around every sentence. Preserve space for the decision the user is making.

### Preview viewport

Place the viewport selector in the live Prototype tab's review controls. **Available space** fills the preview region as it grows or shrinks, with no benchmark-derived frame width or height cap. **Tablet** and **Phone** use representative widths for the target devices, such as 768 px and 390 px. Treat these widths as upper bounds when the host is narrower. Let each layout use the height it needs and keep content and actions reachable through scrolling.

Make the product respond to its actual preview width using container queries or an equivalent isolated viewport. Switch layouts at normal text and control sizes. Keep the viewport choice in review state so resizing preserves the active route, form drafts, and in-flight operations. Keep the selector reachable outside the product and let annotations stack below it when space is tight.

Adapt content widths for the feature. A bulk-data editor may need a broad table; a comparison may need two columns. Give wide tables their own scroll container. At small widths, wrap controls, break long paths, and stack form groups.

## 3. State and action contracts

Prepare a matrix with these columns before implementation:

| Field | Meaning |
| --- | --- |
| State ID and label | Stable internal key and truthful user-facing status |
| Entry condition | User action, fixture, result event, or environmental condition |
| Evidence | Facts that justify the headline and status |
| Visible difference | Blocks, values, warnings, and contextual controls that change |
| Leading action | Label, guard, and next state |
| Secondary actions | Back, cancel, retry, inspect, or alternative route |
| Preserved state | Selection, draft, previous good result, operation identity, and data that remain valid |
| Exit and recovery | Exact transition and destination, including unsuccessful outcomes |

Assess these families without mechanically adding every one:

| Family | Design question |
| --- | --- |
| First use / empty | What useful action is possible before history or configuration exists? |
| Normal / ready | What evidence answers the operator's main question? |
| Configured but off | Does disabled scheduling differ from missing configuration or an unmet prerequisite? |
| Editing | What is a draft, when is it saved, and what does cancel discard? |
| Invalid input | Which field needs correction, and what valid input is preserved? |
| Blocked | What prevents the next action, and what resolves it? |
| Running | Which phase is active, what remains usable, and is cancellation still available? |
| Success | What result has actually been confirmed and what can the operator do next? |
| Failure before change | What did not start, and can the user retry without rebuilding context? |
| Partial completion | Which items succeeded, which failed, and what can safely be retried? |
| Interruption / uncertainty | Is contact lost while work may still continue? How is the same operation found? |
| Recovery / rollback | What was restored or undone, what has been verified, and what still needs action? |
| Stale / missing evidence | Can the system still justify claims such as current, available, complete, or protected? |

Separate configuration, enablement, readiness, and operational health when they differ. A switched-off schedule is not a broken schedule. A missed attempt is not necessarily a failed attempt. “Up to date” needs a freshness rule; merely finding an old success is insufficient.

Give each action a contract: preconditions, immediate feedback, state changes, longer operation, success, failure, cancel/back semantics, and affected records. Recheck consequential guards in the transition/action handler as well as the rendered button. Treat a disabled button as explanation and guidance, not the only guard.

Resolve multiple simultaneous problems deterministically. Document precedence, retain secondary issues, and avoid hiding a relevant valid result. Use state-derived labels and actions; never force contradictory views by editing text independently.

For long operations, model at least operation identity, phase, progress or indeterminate status, cancellation permission, connection status when relevant, and explicit result. Distinguish a newly attempted operation from reconnecting to the current one. Specify the point after which cancellation becomes unavailable. Do not claim rollback succeeded until the required checks have passed.

## 4. Content and disclosure

Lead each screen with a clear question. Example questions: What is the current position? Which records? Is this the right source? What will change? Am I ready? What is happening? What can I do now?

Distinguish three information levels:

- **Default:** identity, current status or principal evidence, leading action, necessary context.
- **Conditional:** validation, a warning caused by a selected option, missing prerequisite, running state, result, confirmation.
- **On request:** record detail, expanded history, diagnostics, advanced settings.

Use summaries for saved settings and forms for an active decision. Collect a prerequisite in the flow that needs it, then offer management when it becomes an ongoing concern. Preserve stable landmarks while replacing or expanding the relevant block.

Use these copy patterns with the actual feature's facts:

| Situation | Pattern |
| --- | --- |
| Recoverable problem | State the event, known cause, effect, and specific next action |
| Unknown cause | Say what is known; avoid pretending the cause is diagnosed; provide a useful next check |
| Invalid input | Name the correction at the affected field; keep unrelated input |
| Disabled action | Put the unmet prerequisite and route to resolving it beside the action |
| Configuration | Preview the resulting behaviour in a plain sentence before saving |
| Consequential action | Name the object, scope, changes, and available recovery before confirmation |
| Completion | Show the actual result, relevant identity/count/path, and next action |
| Interruption | Distinguish loss of contact from a known failure; explain whether work may continue |

Use verbs that describe the action: “Review changes”, “Apply to 24 employees”, “Choose another file”, “Retry failed rows”. Prefer specific facts over generic reassurance. Do not overuse neutral “Continue” when a label can clarify what happens next.

Put error codes and service details in support disclosures unless the operator needs them to act. When offering Copy details or Open result, make the action match its label and the displayed data. Never show a success toast for an action that did not occur; label a simulated external action accurately.

## 5. Catalogue and annotation schema

Group catalogue frames by flow or decision context. Include each materially distinct entry path, major step, default state, meaningful error/blocker, and terminal/recovery outcome. Reuse the live renderer and state fixtures. Use unique IDs and radio groups in repeated frames. Freeze snapshot timers and prevent snapshot controls from mutating live state.

Give each frame an ID, a title, a short explanatory caption, the fixture/step used, and a coverage classification: interactive, snapshot-only, or specified-only. Avoid independent mockup markup that can silently drift. Use readable snapshots; if the gallery is reduced or inert, provide a useful text description and a review control to inspect the live state. Do not describe an inert screenshot as fully accessible by itself.

Use this annotation shape:

| Field | Example meaning |
| --- | --- |
| Target | Stable element or component identifier |
| Title | Latest attempt |
| Visibility | Conditional: running or unsuccessful attempt |
| Purpose | Explains the current operation without replacing the previous valid result |
| Behaviour | Promotes the repair action while preserving stable page structure |
| Data need | Attempt outcome, reason, timestamp, supported remediation |
| Confidence | Proposed data contract; not verified against the existing app |

Generate notes from the currently visible page and dialog. Keep numbering clear and avoid covering controls. Support mouse, keyboard focus, and click/tap activation; remove highlighting on exit. Do not depend on hover alone.

## 6. Concept comparison

Compare information architecture, not colour themes. Examples of meaningful differences include status-led versus task-led versus history-led; guided wizard versus in-place editing; grouped work queue versus item-by-item review.

Keep task, fixture, content and visual language comparable. Show the recommended concept and two alternatives when the structure is genuinely open. Include normal and problem states when the recommendation depends on state behaviour.

For each concept state its organising idea, where it works well, its cost, and why it is or is not recommended. Compare against concrete jobs such as understanding current position, completing the main action, resolving a blocker, and handling first use. Name any useful idea adopted from an alternative.

If a layout is already fixed, state the constraint and explain the remaining choices. Do not add decorative alternatives or force backup-specific status/action/timeline layouts onto another feature.

## 7. Handoff schema

Use concise tables tied to named states or components. Supply the following content, adapting headings to the feature:

| Table | Suggested columns |
| --- | --- |
| Screen questions and visibility | Screen/element; question; default content; conditional content; trigger |
| State priority | Priority; condition; evidence; status; leading action; secondary issues |
| Transitions and actions | From; action/event; guard; changes; to; preserved state; cancel/back/retry rule |
| Data contract | Field; shape; origin; screen usage; confirmed/proposed/unresolved; existing/change/new/not verified |
| Invariants and operation rules | Rule; observable behaviour; required authoritative evidence |
| Simulation boundaries | Capability; implemented in prototype / simulated / specified only; real integration required |
| Decisions to confirm | Question; current assumption; affected state/copy; consequence of a different answer |

Include sample data shapes only when they clarify behaviour. Distinguish user-visible business facts from transient UI flags. Keep persisted record identity, timestamps, scope, result/verification, and provenance explicit where the feature depends on them.

Do not invent existing APIs, encryption guarantees, legal requirements, permissions, retention rules, or integration capabilities. If a claim depends on external current information, verify it through the available authoritative sources and cite it. Otherwise label it as a design assumption.

## 8. Implementation and simulation boundaries

Use embedded CSS and plain JavaScript by default for portable review. The exact framework is secondary to shared rendering, reproducible fixtures, and coherent behaviour. Package runtime dependencies when portability requires them. An HTML file with CDN scripts is a single file but is not fully self-contained.

Keep fixture factories, derived state, renderers, transitions, simulation adapters, and review registries identifiable. Expose a small read-only state inspection/reset interface for verification when useful; do not build an unnecessary framework.

Escape interpolated input and use semantic controls. Preserve focus and selection while editing. Do not rebuild focused inputs on every keystroke. In modal flows, label the dialog, contain focus, prevent interaction with the blocked product surface, provide valid dismissal, and return focus to the opener. Decide explicitly whether external reviewer controls remain available for scenario reset.

Report only demonstrated behaviour. A scripted reconnect is not durable resume. A simulated check is not backend verification. A prototype can fully specify production behaviour without implementing the production system, provided that boundary is explicit.
