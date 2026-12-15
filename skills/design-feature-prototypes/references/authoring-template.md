# Authoring template

Use this written template to start a new prototype. Fill the feature-specific sections before building the interface. The template is a design scaffold; no fields imply that a capability already exists in the product.

## Feature map

| Item | Fill in |
| --- | --- |
| Feature and operator | Who uses it, and what immediate job are they doing? |
| Entry and return | Where does the flow start, and where does completion or cancellation lead? |
| Objects and scope | Which organisation, records, files, period, or other objects are affected? |
| Successful outcome | What observable result establishes completion? |
| Main decisions | What does the operator decide, and in what order? |
| Preconditions | Which input, permission, configuration, or environmental conditions matter? |
| Commitment boundary | When do effects begin, and when does cancellation stop being available? |
| Recovery | What can remain unchanged, partially succeed, be retried, or require further action? |
| Confidence | What is confirmed, proposed, or unresolved? |

## Review shell composition

Use the following hierarchy as the default. Adapt its dimensions using the construction standard.

| Region | Content |
| --- | --- |
| Header | Feature title, purpose, fictional-data disclosure |
| Navigation | Prototype; Screens and flows; Concepts; Handoff notes |
| Prototype controls | Relevant flow, scenario, fault, step jump, reset, theme, annotation toggle |
| Product frame | Application context, active screen, product actions, dialog/feedback layer |
| Annotation region | Notes for visible targets; beside the frame or below it on narrow screens |
| Catalogue | Flow groups, captions, snapshots, readable descriptions, optional links to live scenarios |
| Concepts | Recommended composition, meaningful alternatives, benefits/costs, user-job comparison |
| Handoff | Visibility, states, transitions, data, invariants, simulation boundaries, open decisions |

Keep the prototype controls outside the product frame. Include a viewport selector with Available space as the default, plus Tablet and Phone. Store the choice as a review preference and apply it to the live frame without resetting product or interaction state. Keep the product understandable with annotations turned off.

## State registries

Keep these categories separate in the implementation:

| Registry | Suggested contents |
| --- | --- |
| Product | Persisted or simulated saved settings; records; latest attempt; last valid result; operation; explicit outcome |
| Interaction | Route; step; draft; selected item; validation errors; expanded detail; dialog; focus return target |
| Review | Selected fixture; injected fault; jump destination; annotation preference; theme; concept scenario |
| Fixtures | Stable example identities, timestamps, values, and declared starting conditions |
| Derived view | Current status; ordered issues; action readiness; visible blocks; labels and explanations |
| Transitions | User/result event; precondition; state update; next view; feedback |

Omit entries that do not serve the feature. Do not invent operational history or a previous valid result when neither is meaningful.

Give each fixture a stable ID, label, purpose, complete starting state, reachable paths, and intended outcome. Give shared rendering functions an ID prefix so repeated catalogue frames do not collide. Keep examples deterministic and distinguish product navigation from loading a new review fixture.

## Flow and action matrix

Use a row per meaningful transition:

| From | Event/action | Preconditions | State changes | Preserved state | To | Feedback/recovery |
| --- | --- | --- | --- | --- | --- | --- |
| Fill with a real starting state | Name a user action or result event | Define actual guard | Describe the mutation | Name useful retained context | Name the resulting state | Explain what the operator sees and can do |

Pay particular attention to submit, save, apply, cancel, back, retry, reconnect, and open-result actions. Similar labels may have different semantics: retrying a new attempt, resuming an existing operation, and reapplying failed items are distinct decisions.

## Screen and annotation records

Define each screen with a stable ID, leading question, default blocks, conditional blocks, main action, alternatives, and return destination. Link its meaningful state variants to fixtures.

Define each annotation with a target ID, number, element title, visibility rule, purpose, behavioural rationale, data requirement, and confidence. Show notes only for visible targets. Support keyboard focus and activation in addition to pointer interaction.

For each catalogue frame record its group, title, explanatory caption, fixture, screen/step, coverage status, and readable text description. Build the frame using the same renderer as the live view. Mark snapshots as non-interactive and distinguish any snapshot-only or specified-only coverage.

## Concept decision record

State the operator's most important jobs, then assess different compositions against them. Keep content, scenario and style comparable.

| Concept | Organising idea | Works well for | Cost | Decision |
| --- | --- | --- | --- | --- |
| Recommended | Describe the information architecture | Concrete job | Honest tradeoff | Explain why it leads |
| Alternative one | A materially different approach | Concrete job | Honest tradeoff | Record useful ideas retained |
| Alternative two | Another materially different approach | Concrete job | Honest tradeoff | Record useful ideas retained |

If the user has already fixed the structure, replace artificial alternatives with the constraint and remaining consequential design decisions.

## Handoff decision record

For each unresolved point, write the question, the current proposed answer, affected screens/actions/data, and what would change if the answer differs. Keep product policy separate from example values.

For each behaviour, identify whether it is implemented within the prototype, simulated, or specified only. Name the real integration or evidence required where relevant. Do not claim production verification from a simulated result.

## Final review

Use the verification reference to inspect the actual saved artifact. Check meaningful paths, exact result semantics, draft/context preservation, stale callback cancellation, action guards, accessibility, themes and narrow layouts. Compare the live view with its catalogue, annotations and handoff. Record the checks actually performed and the precise limits of any unavailable evidence.
