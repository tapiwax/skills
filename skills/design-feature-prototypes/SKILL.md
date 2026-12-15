---
name: design-feature-prototypes
description: Design, build, expand, and review interactive feature prototypes that specify the intended product view, information hierarchy, elements, user flows, states, recovery, and implementation handoff. Use when asked for a feature prototype, an annotated product interaction specification, screens and flows, or a prototype matching the bundled workspace-backup benchmark. Produce a working prototype plus a screen catalogue, design rationale, and handoff in one reviewable artifact. Especially suited to operational desktop and enterprise features. Do not apply to a marketing page, an isolated illustration, a simple copy edit, or production implementation unless the request also calls for this prototype standard.
---

# Feature Prototype Standard

Build a feature that a reviewer can operate, inspect, and reason about. Make its intended structure, behaviour, and outstanding decisions explicit. Preserve the depth of the bundled workspace-backup benchmark while adapting the product model to the new feature.

Default to one portable HTML file with embedded CSS and JavaScript, fictional data, and no live side effects. Use the requested framework or repository when specified. Treat the user's current brief and source artifacts as authoritative; use the bundled benchmark for design quality, not as proof of current product capabilities or policy.

## Resources

Read [the prototype standard](references/prototype-standard.md) before designing the feature. Read [verification](references/verification.md) before validating it.

- Use [the benchmark analysis](references/benchmark-analysis.md) to understand why the reference works, what is feature-specific, and which implementation limitations to improve.
- Use [the authoring template](references/authoring-template.md) to seed the feature map, review shell, state registry, annotations, and handoff. Replace example fields with the actual feature contract.
- When the original backup prototype is available in the current task, search for `renderPage`, `prepareScreen`, `renderControls`, `NOTES`, `createScreens`, `conceptsView`, and `restoreHandoff` to inspect concrete examples. The bundled written analysis is sufficient when the original attachment is unavailable.

## 1. Establish the feature contract

Inspect the provided prototype, brief, screenshots, and relevant current implementation when available. Identify:

- The operator, their immediate job, entry points, and successful end state.
- The objects being acted on, their identity, scope, and persistence boundaries.
- Decisions the operator must make, in their natural order.
- Existing behaviour supported by evidence, proposed changes, and unresolved decisions.
- Any consequential action, its preconditions, point of commitment, and possible recovery.

Write a compact working feature map before building. Put material assumptions and questions in Handoff notes. Distinguish **Confirmed**, **Proposed**, and **Unresolved**. Use **Existing**, **Change**, and **New** only when current implementation evidence supports those labels; otherwise say **Not verified against the app**.

Proceed with reasonable, reversible design assumptions. Ask only when missing information prevents a coherent result or materially changes the feature's scope. Do not turn every handoff question into a blocking user question.

## 2. Map flows and states before drawing screens

Define each flow by entry condition, ordered decisions, actions, transitions, commitment boundary, and return destination. Give genuinely different entry contexts their own paths; share common components.

Build a state/action matrix. For each meaningful state record its trigger, visible evidence, enabled and blocked actions, next state, preserved data, and recovery route. Consider first use, normal use, editing, validation, working, success, failure, and relevant exceptional conditions. Include partial success, unavailable dependencies, permissions, offline operation, interruption, or cancellation only where the feature makes them meaningful. Mark non-applicable families with a reason; do not invent them to fill a checklist.

Define invariants before simulation. Examples: an unsuccessful attempt does not replace the last valid result; cancelling a draft does not save it; a blocked action cannot execute; reconnecting observes the same operation; completion requires an explicit result event. Make every consequential invariant visible in both behaviour and handoff.

Separate **latest attempt**, **last valid result**, **operation phase**, and **verified outcome** whenever they answer different questions. Define a deterministic priority order when several issues coexist. Explain why a disabled action is unavailable beside the action.

## 3. Build one coherent model

Separate:

1. **Product state:** saved settings, records, attempts, durable results, operation identity and outcomes.
2. **Interaction state:** route, active step, editable draft, errors, selected row, dialog and focus return target.
3. **Review state:** chosen fixture, fault injection, jump controls, annotations, theme, preview viewport and concept comparison.

Use explicit actions or transitions and derived view models. Do not maintain contradictory status strings in separate screens. Render the live view and screen catalogue from the same components with distinct ID prefixes. Use the same data and scenario for compared concepts.

Keep editable drafts separate from saved state. Preserve input and relevant context after validation, recoverable failure, and back navigation. Discard only what the user explicitly cancels or what the specified transition invalidates.

Use deterministic fictional identities, dates, paths and results. Make mock native pickers and integrations recognisable as simulations. Keep demo credentials in review controls, not presented as a real credential scheme. Do not call live payroll, filesystem, authentication, email, or payment services to make a prototype look functional.

Give simulated operations explicit start, progress, result, and recovery events. A timer may dispatch a scripted result, but the renderer must not infer success from elapsed time or a full progress bar. Use indeterminate progress when no percentage is known. Document actual persistence versus simulated resume.

Reset scenarios completely: cancel pending timers, invalidate stale callbacks, clear transient messages and draft errors, and restore the declared fixture. Reset injected faults to the scenario's declared defaults. Review preferences such as theme and annotation visibility may persist; make that distinction explicit. Ensure repeated visits to a scenario produce the same product state. Do not let a previous simulation alter the new one.

## 4. Compose the product surface

Use the benchmark's restrained operational visual language unless the user supplies another design system. Keep the review environment outside the product frame. Give the product a credible entry location and stable visual landmarks.

Lead each screen with the question it answers. Prefer **status → relevant action → configuration → history** when the operator's first job is assessing current condition. Use a task-first or data-first composition when the job requires it, and explain that choice in Concepts. Treat the benchmark's one-column layout as a default for focused settings and guided flows, not a ban on useful tables or wider comparison views.

Keep routine information concise and expose details at the point of need. Summarise saved settings; reveal fields after an explicit edit or setup action. Promote the action that resolves the current obstacle. Avoid competing primary actions in the same active decision region, including when an inline editor is open.

Write product copy in the operator's vocabulary. For a problem, communicate **what happened → cause if known → practical effect → next action**. State what remains valid where it changes the decision. For a consequential action, identify the object, scope, effect, and available recovery before commitment. Put implementation internals in annotations or handoff unless they help the operator decide.

## 5. Deliver the four review sections

Keep these sections in one navigable artifact unless the user explicitly narrows the scope.

| Section | Required result |
| --- | --- |
| **Prototype** | A coherent working feature. Put scenario selection, path selection, fault injection, step jumps, reset, theme and annotation controls outside the product. Provide an accessible preview viewport selector with **Available space** (default), **Tablet**, and **Phone**. Keep the current screen, drafts, and running operations intact when switching. Expose all material branches without making the reviewer replay unrelated steps. |
| **Screens and flows** | A grouped, captioned catalogue of meaningful screens, steps, state variants and outcomes. Explain what changes and why. Generate snapshots from shared renderers, make them non-interactive, and provide a separate review action to open a relevant live scenario where helpful. |
| **Concepts** | A reasoned composition decision. When the structure is open, compare a recommended approach with two materially different alternatives using the same task, data and state. State benefits, costs, and job-based criteria. When the user has fixed the structure, document that constraint and the consequential decisions instead of manufacturing alternatives. |
| **Handoff notes** | Tables covering visibility rules, state priority and transitions, action guards and consequences, required data and its provenance, implementation invariants, simulation boundaries, and assumptions or decisions to confirm. Tie each important rule to a concrete screen or state. |

Ensure catalogue coverage agrees with live behaviour. Do not label a branch interactive when it exists only as a snapshot. If a required branch is not executable, implement it or explicitly identify the remaining limitation; do not describe the prototype as complete.

Make every visible in-scope control produce a coherent outcome, be disabled with a reason, or clearly stand in for a simulated external action. Do not leave plausible-looking dead controls.

## 6. Explain elements with contextual annotations

Add optional numbered annotations tied to visible product elements, including active dialogs. Each annotation must state:

- The element's name and visibility rule: default, conditional, or exception.
- The question it answers or decision it supports.
- The behavioural rationale or constraint.
- The data or capability required and any unverified assumption.

Show only annotations relevant to the current screen. Associate notes and targets visually and accessibly. Support keyboard focus or activation as well as pointer interaction. Keep the annotation sidebar outside the product; place it below the frame at narrow widths. Clear highlights when focus or pointer leaves.

## 7. Verify the result against the contract

Use [verification](references/verification.md) to select a small, consequential test set. Inspect the actual rendered artifact through available browser or preview tools. Exercise each distinct flow and its meaningful failures, including return and recovery. Check console errors, reset reliability, draft preservation, and agreement between prototype, catalogue, annotations, and handoff.

Exercise all three preview modes from the live Prototype tab, including in a narrow host window. Inspect both supported themes, keyboard operation, dialog behaviour, long content, and reduced motion. Verify external dependencies if any; prefer a fully self-contained artifact that opens without network access. Do not equate source inspection or DOM testing with visual validation.

When browser access is unavailable, perform the checks that are possible, report the missing visual or interaction evidence, and avoid claiming that it was verified. Fix observed defects before delivery. Stop adding optional tests once the material behaviours and presentation are sufficiently checked.

## 8. Deliver a reviewable feature

Follow the environment's required artifact-saving or repository workflow and provide the finished artifact. Do not publish it externally unless requested. Summarise the recommended structure, covered flows and states, consequential assumptions, and what was actually verified. Keep the complete specification in the artifact so the user can review it without the chat.

For a revision, preserve valid decisions and working branches, update shared renderers and their catalogue together, and recheck the behaviours affected by the change. Do not restart the design or remove exceptional states merely to simplify the code.

Treat the work as finished when the operator can understand the feature, a reviewer can reach its material states, and an implementer can identify the necessary behaviour and remaining decisions without inventing them.
