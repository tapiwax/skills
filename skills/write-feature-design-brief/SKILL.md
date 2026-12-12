---
name: write-feature-design-brief
description: Draft or refine exploratory UX design briefs for a software feature, screen, or workflow. Ground the brief in real product capabilities, user decisions, and consequential states while leaving designers room to propose the experience.
---

# Write a feature design brief

Give the design team a real product problem and enough context to explore it independently. The brief should let them propose a better experience and let the product team judge whether the resulting prototype can work with the product.

## Establish what the team is designing for

- Start with the user's desired outcome, the surface in scope, what is working today, and the friction or opportunity that motivated the brief. State the brief's boundaries, including adjacent work that is outside scope or is being kept. Carry forward only the design constraints the requester chose or that the product requires.
- Use the smallest amount of evidence needed to understand the feature. Read the user's materials and, where accessible, verify consequential behaviour against the product, code, tests, or product documentation. Treat screenshots and prototypes as evidence of the experience they show. Verify functional claims separately when the distinction matters.
- Describe capabilities through users' tasks and decisions. For each major area, explain what the user can do, any prerequisite or dependency that matters to the interaction, and what changes after the action. Explain how related capabilities fit together when that affects a design decision. Include permissions, edition differences, or exceptional states where they materially change the experience. Flag important unverified behaviour as a product question.
- Preserve the existing business rules, safeguards, and core workflows the prototype will eventually need to support. Treat current display payloads, copy, navigation, field order, and component choices as flexible unless explicitly retained. Identify meaningful backend or display-data dependencies for the handoff.

## Leave space for exploration

- Frame the challenge in terms of decisions. Ask what users need on arrival, what warrants attention now, what should surface only during a decision or troubleshooting, and what can stay out of the normal view. Ask how users recover when a task is blocked.
- Use current UI evidence to understand the friction. For an open exploration, translate observations into user needs and give designers a capability brief that can stand on its own. Use current screenshots in the handoff only when they convey necessary context or the requester wants them included. Let the design team decide how to group information, arrange the layout, and guide interactions. Use a reference design as a requirement only when the requester explicitly asks for parity or retains a specific pattern.
- Give a few scenarios that exercise materially different states. Use evidence from the feature to make each scenario concrete enough to prototype. Choose scenarios for the feature instead of adding a standard list of states to every brief.
- Match the handoff to the scope. A narrow brief may need one connected prototype journey. A larger redesign may benefit from a proposed information architecture, representative journeys, consequential states, and implementation notes. Define success through what users can find, understand, decide, or complete.

## Shape the handoff

Use these elements to produce a recognisable brief across features. Combine sections when the scope is small and give each element enough detail for the team to act on it.

- **Purpose and scope.** Name the feature, the people it serves, and what should become easier. State any boundaries the requester has set.
- **Product context.** Explain the capabilities that influence the design through the user's tasks, decisions, and constraints. Give consequential workflows enough detail to show how they fit together.
- **Exploration priorities.** Identify the open design questions and the scenarios that will help the team explore them. Use scenarios from this feature and name what each scenario should help the team learn or demonstrate.
- **Handoff and success.** State what the team should return and what reviewers should be able to assess. Record open product questions where they affect a design decision.

## Review before delivery

Read the brief as a designer who has never seen the product. Check that you could explain what the user is trying to do, which product behaviours the design must support, and which decisions you can explore. Check that a designer could prototype two distinct approaches from the same brief, within the constraints the requester actually set. Cut any inventory or prescribed layout that does not help answer those questions. Write the brief as an audience-ready handoff.
