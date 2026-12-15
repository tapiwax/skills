# What to carry forward from the backup benchmark

## Contents

1. Source and purpose
2. Review architecture
3. Product reasoning
4. Flow and state coverage
5. Documentation architecture
6. Transferable requirements versus feature assumptions
7. Implementation limitations to improve

## 1. Source and purpose

Use this analysis of a fictional desktop workspace-backup prototype as the written benchmark. The original describes intended workspace backup and restore behaviour. It is not a current production specification or evidence that every represented capability exists. The original executable HTML is not bundled with this documentation-only skill; this analysis and the construction standard preserve its transferable patterns.

Use the function and section anchors below to inspect concrete examples. The valuable standard is the combination of product layout, executable flows, visible states, explanations, alternatives, and handoff. Avoid treating every implementation choice in the prototype as mandatory.

## 2. Review architecture

The outer shell offers Prototype, Screens and flows, Concepts, and Handoff notes. Product content is confined to `#app`; reviewer controls sit above it and notes sit beside it. `renderControls` exposes relevant scenarios, injected faults, restore contexts, stage jumps, and demonstration conveniences without adding those controls to the intended product.

`createScreens` and `restoreScreens` use the actual product renderers with deterministic state factories and ID prefixes. `frame` makes preview controls inert. The catalogue contains 19 backup frames and 30 restore frames, grouped by flow and failure context. These counts describe the benchmark, not a minimum requirement for future work.

`conceptsView` compares status-first, action-first, and timeline compositions under a shared normal/attention scenario. It recommends one structure, acknowledges its cost, and identifies a useful idea borrowed from another. The tradeoff table evaluates user jobs instead of aesthetic preference.

## 3. Product reasoning

### Preserve the last valid result

`lastSuccess`, `issues`, `verdict`, and `statusCard` distinguish the latest attempt from the most recent successful backup. Progress and failure receive prominence without erasing the last good evidence. The status card stays in the same location as the state changes.

Generalise this to imports, exports, reconciliations, forecasts, approvals, and similar operations only when there is a meaningful previous valid result. Do not invent a last-success metric for a feature that has none.

### Explain problems as decisions

`issues` produces a cause, practical effect, primary fix, and optional alternative. `readiness` supplies nearby explanations for disabled actions. The leading action changes with the problem while routine actions become secondary. Multiple issues retain a defined order.

### Summarise first; configure when asked

`autoCard` shows saved settings as concise rows. `autoForm` replaces the summary in place and orders decisions as destination, schedule, retention, closed-app operation, and password. It previews the next run, consequences of keeping fewer files, and a plain-language summary before save. `UI.draft` is separate from saved state.

### Keep action meanings distinct

Manual backup and on-demand automatic backup use different settings and retention semantics. Turning scheduling off keeps its configuration. Missing a password blocks automation without making manual backup impossible. The interface does not collapse these distinct meanings into a generic disabled state.

### Give each step one question

`chooseScreen`, `reviewScreen`, `prepareScreen`, and `applyScreen` lead with source selection, identity/effect, readiness, and operation status. `reviewScreen` compares current and incoming workspace identity and names the data affected. `prepareScreen` collects prerequisites and consequential confirmation before commitment.

## 4. Flow and state coverage

The backup path covers first use, normal operation, progress, automation off, failed and missed runs, unavailable destinations, missing runner/password, settings edits, manual creation with different password options, password management, and activity detail.

Restore has two genuinely different entry contexts: an empty installation and replacement of an existing workspace. The former needs owner/recovery setup; the latter needs a safety copy and explicit replacement confirmation. Both share file selection, unlocking, identity review, compatibility, progress, and outcome components.

`BRANCHES` exposes wrong password, unreadable file, incompatible version, blocked safety destination, owner and licence gates, missing saved password, safety-copy failure, reconnect, interrupted restart, rollback, and recovery requiring action. The file remains selected through recoverable errors.

`applyScreen` and `outcomeScreen` separate:

- A problem before any workspace change.
- Loss of communication while the same operation may still run.
- A restore that completed and was checked.
- An unsuccessful restore whose rollback was checked.
- A workspace whose availability remains unconfirmed and needs recovery.

This is the strongest model for consequential operations in the reference. Generalise the distinction between unchanged, safely recovered, and unconfirmed state; do not force backup-specific recovery machinery into simple features.

## 5. Documentation architecture

`NOTES` and `RESTORE_NOTES` attach a title, visibility classification, design explanation, and data requirement to visible components. `renderNotes` filters the sidebar to pins currently present on the page.

`createHandoff` records default/contextual visibility, verdict precedence, data requirements, and assumptions. `restoreHandoff` records each step's question, distinct unsuccessful outcomes, operation invariants, data contracts, and unresolved policy. The file explicitly admits when an expected field is inferred from the brief rather than verified against the application.

The intended handoff requires verified results and durable operation identity. Carry those requirements into the new feature's contract where relevant; distinguish them from what the simulation actually implements.

## 6. Transferable requirements versus feature assumptions

| Carry forward | Replace or confirm for each feature |
| --- | --- |
| Four complementary review sections | Exact feature navigation and number of flow steps |
| Reviewer controls outside the product | Windows title bar, picker, runner, licence and authentication examples |
| Stable landmarks with contextual emphasis | Backup-specific main-page blocks and last-success metric |
| Shared renderers and deterministic fixtures | Sample names, dates, file extensions and counts |
| Explicit actions, guards and recovery | Retention policy, cancellation boundary and concurrency policy |
| Progressive disclosure and nearby explanations | Password rules, recovery credentials and storage rules |
| Task-based concept comparison | Status/action/timeline as the particular three alternatives |
| Conditional annotations with data needs | Exact pin numbers and note inventory |
| Explicit uncertainty in handoff | Weekly Friday schedule, version strings and internet requirements |
| Restrained semantic visual system | Exact widths, density and number of cards when another task needs more space |

Treat both “Confirm before building” tables as examples of honest unresolved decisions. They are not permissions to invent a production rule. Preserve uncertainty in the new artifact until the user or implementation evidence resolves it.

## 7. Implementation limitations to improve

Do not reproduce these limitations merely because the user considers the design a gold standard:

| Observation in source | Better rule for new prototypes |
| --- | --- |
| `restoreTick` converts the final simulated stage into success, while handoff requires verified outcome | Dispatch an explicit mock verification result; keep stage progress and outcome separate; specify real authoritative verification |
| Reopen toggles an in-memory flag; the operation reference is fixed | Label simulated resume honestly; implement and test real persistence only when claiming it |
| Scenario changes preserve the separate fail-next review flag | Declare reset scope and fault defaults so a selected normal fixture behaves predictably |
| Several restore prerequisites only disable a rendered button | Recheck consequential guards in action transitions |
| “Up to date” can follow an old success without a freshness check | Tie status language to a defined evidence/freshness rule |
| Copy details copies only the operation reference | Copy what the label and visible disclosure promise, or narrow the label |
| Safety-copy results can show a folder without the exact filename | Keep actual output identity and location in the state and use them consistently |
| Inline automatic editing can leave two primary actions despite the one-primary annotation | Check hierarchy for the active edit state, not just the normal screen |
| Retention count is simulated without actual file removal/history reconciliation | State simulation boundaries; preserve consistent identities and availability in the model |
| Validation and compatibility rely on narrow fixture rules | Handle relevant edge input and unknown errors; identify product policy assumptions |
| Annotation linking is pointer-hover only and scans page pins, not dialog pins | Support keyboard and visible dialog annotations; clear highlight on exit |
| Some fields lack consistent error associations and focus restoration is incomplete | Apply labels, invalid/described-by semantics, modal focus containment and opener return consistently |
| Restore progress lacks the fuller semantics used by backup progress | Expose meaningful stage/progress state accessibly |
| Gallery previews are reduced and inert | Provide readable captions and a way to inspect the corresponding live state |
| Fixed minimum product height and browser-width breakpoints can constrain embedded views | Use the live preview viewport modes described in [the prototype standard](prototype-standard.md) and keep actions reachable in narrow and short views |
| Google Fonts and a runtime Tailwind CDN are external dependencies | Make new default artifacts dependency-free or package needed assets; verify actual loading |

Use these as quality checks, not as a reason to discard the benchmark. Preserve its design intelligence while improving the reliability and clarity of its reusable implementation patterns.
