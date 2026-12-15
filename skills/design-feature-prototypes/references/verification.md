# Verification and acceptance

## Contents

1. Choose a bounded verification set
2. Review consistency and coverage
3. Behavioural checks
4. Presentation and accessibility
5. Portability and evidence
6. Completion rubric

## 1. Choose a bounded verification set

Use the feature's state/action matrix to choose checks. Exercise every distinct flow, each consequential transition, and one representative instance of each distinct recovery mechanism. Add a combined-condition check where precedence or concurrency matters. Do not test every permutation of equivalent copy variants.

For a small feature, a useful set is: first use; ordinary completion; invalid input and correction; cancel/back; one blocked action and its repair; one unsuccessful operation and retry; reset during an operation. Add partial completion, reconnect, rollback, or actual resume only when designed into the feature.

Use available browser or preview tools to operate the saved artifact. Prefer existing test tooling; do not introduce a large test framework for a reversible prototype. Temporary scripted checks and screenshots are inspection evidence, not extra user deliverables unless requested.

Keep a small verification record: scenario, initial state, action, expected result, observed result, and unresolved issue. Do not claim a path was tested because its markup exists.

## 2. Review consistency and coverage

Check the same material state in the live prototype, catalogue, annotations, and handoff. Confirm that:

- The same fixture produces the same meaning, status, data and available actions.
- Every major promised branch has a direct review route or ordinary product route.
- The catalogue includes meaningful outcomes as well as starting screens.
- Captions describe what the frame actually shows.
- Annotations refer to visible elements, including relevant dialog content.
- Compared concepts use the same scenario and facts.
- Handoff tables describe actual prototype behaviour or explicitly proposed production behaviour.
- Sample values and assumptions have not become unsupported claims about the product.
- Unimplemented or snapshot-only branches are labelled accurately.

Count coverage by meaningful state/behaviour, not raw screen count. The benchmark's many frames reflect that feature's complexity; they are not a quota.

## 3. Behavioural checks

| Risk | Meaningful check |
| --- | --- |
| Stale fixture work | Start a simulated operation, reset to another scenario, wait beyond the old callback, and confirm the new fixture remains unchanged |
| Draft accidentally saved | Edit, cancel, and reopen; compare saved state with the original |
| Lost context after error | Submit invalid input, correct it, and confirm unaffected values and the selected object remain |
| Disabled control as sole guard | Invoke the action through its transition layer with unmet prerequisites and confirm no operation starts |
| Conflicting issues | Combine relevant blockers and confirm priority, secondary issues, and the leading action |
| False current/available claim | Use stale or missing evidence and confirm the status follows the defined freshness/availability rule |
| Attempt overwrites valid result | Fail a new operation and confirm the prior valid result remains correct |
| Premature success | Reach full displayed progress without a result event and confirm success is not inferred |
| Ambiguous retry | Retry and verify whether the design creates a new attempt, resumes one, or retries failed items only |
| Cancellation timing | Exercise cancel before and after the commitment boundary; verify availability and resulting state |
| Duplicate operation | Attempt to start another operation while one is active and confirm the specified guard |
| Misleading external action | Activate Copy/Open/Download and verify its actual result or clearly labelled simulation |
| Snapshot side effects | Interact with catalogue previews and confirm they do not trigger live actions |
| Repeated fixture entry | Reopen the same scenario twice and compare deterministic starting state |
| Ambiguous reset | Confirm injected faults return to declared defaults and document which review preferences persist |

Select only relevant rows. When using direct state inspection or action calls, ensure they supplement normal user traversal rather than replace it.

For recovery flows, test unchanged, successfully undone, and unconfirmed/unavailable outcomes separately if present. Verify that uncertain results do not offer actions requiring confirmed availability. If actual page reload is claimed to resume an operation, perform the reload; a review toggle that retains in-memory state does not demonstrate persistence.

## 4. Presentation and accessibility

Use the review selector to switch between Available space, Tablet, and Phone while the browser window stays wide. Verify that the product reflows at each preview width, including dialogs and fixed or sticky controls. Resize the host window to confirm that Available space follows it and that Tablet and Phone fit when the host is narrower than their preset widths. Check a short host window for reachable actions and usable scrolling.

Operate the selector by keyboard and confirm the active choice is apparent. Switch modes with a draft open and, where applicable, during a simulated operation. Verify that the route, draft, and operation continue across the switch. Inspect light and dark themes and long names, paths, or field values.

Check that:

- Product and review controls remain clearly separated.
- The main decision and leading action are apparent without reading every card.
- There is no accidental horizontal page overflow; wide tables scroll within their own container.
- Dialogs, sticky action bars, dropdowns, annotations, and feedback do not cover required controls.
- Text remains readable in catalogue frames; there is a way to inspect details at useful size.
- Semantic colours are legible and complemented by words/icons.
- Keyboard focus is visible, logical, and preserved or deliberately moved after transitions.
- Controls have accessible names; invalid fields point to their error messages.
- Modal focus is contained and returns to the opener on close.
- Step indicators and progress expose meaningful state; announcements are not excessively frequent.
- Annotation highlighting works without a pointer and clears on exit.
- Reduced motion disables unnecessary animation and script-driven smooth movement.

Use native elements and browser accessibility checks where available. Do not label the artifact WCAG-compliant based on this limited review.

## 5. Portability and evidence

Open the exact delivered file. Check JavaScript syntax and browser console errors. Confirm that declared CSS, fonts, icons, images, and scripts loaded. If claiming offline portability, block external network requests or open without network and verify that structure, styling and interactions still work.

Keep evidence levels distinct:

| Evidence | Supports | Does not establish |
| --- | --- | --- |
| Source inspection | Declared structure, branches, copy, data model and code-level invariants | Actual rendering or successful interaction |
| Syntax/static check | Parseability and selected structural constraints | Correct behaviour or appearance |
| DOM/runtime interaction | Executed transitions and observable DOM outcomes | Faithful visual appearance if styles did not load |
| Rendered browser inspection | Observed layout, actual interactions, visible states at tested sizes | Production backend correctness or broad accessibility certification |
| Real reload/resume test | Persistence demonstrated within the tested prototype environment | Production durability under every failure |

If the browser is unavailable, complete source/syntax checks and state the missing verification. If CDN dependencies fail, do not describe an unstyled page as a faithful visual review. Prefer eliminating the dependency in new work. Preserve reference artifacts when analysing them; do not silently repair the user's source and call it the original.

## 6. Completion rubric

Treat these as acceptance criteria, not a scoring exercise:

| Dimension | Ready when |
| --- | --- |
| Product clarity | Entry, identity, present condition, next action, and consequence are understandable |
| Flow completeness | Each meaningful path has a beginning, transitions, outcome, and return/recovery |
| State truthfulness | Labels, results and availability follow evidence; material failures stay distinct |
| Reviewability | Important states are directly reachable; catalogue and annotations explain them |
| Design reasoning | The chosen structure has task-based rationale and honest tradeoffs |
| Handoff usefulness | Data, guards, invariants, simulation boundaries and unresolved decisions are explicit |
| Visual consistency | Hierarchy, tokens and components are coherent across surfaces and tested sizes |
| Interaction quality | Inputs, focus, keyboard, errors, reset and feedback behave coherently |
| Portability | The exact artifact runs in its declared environment with dependencies accounted for |

Fix observed material defects before delivery. If a criterion is blocked by unavailable information or tooling, state the precise remaining limitation. Do not claim complete verification or production readiness. Stop optional testing once the feature's material risks and declared quality bar are sufficiently covered.
