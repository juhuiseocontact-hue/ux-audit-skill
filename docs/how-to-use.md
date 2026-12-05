# How to use the UX Audit Skill

## 1. Provide evidence
Provide screenshots or exported frames, a Figma file accessible through a connected integration, Claude Design exports/code, a live URL when a browser tool is available, local interface code, or a clearly labelled written description.

A URL or design link alone is not evidence unless an available tool can open it successfully.

## 2. Add context
Where possible, include product purpose and stage, target users, platform/device, one to three key user tasks, and known constraints or design-system references.

Ask for missing context only when it materially changes the evaluation. Otherwise, label assumptions.

## 3. Request an audit
Example:

> Evaluate the supplied desktop sign-up flow for first-time customers. Focus on account creation and form recovery. Separate observed issues from potential issues, and list what cannot be assessed from these screenshots.

For live sites, specify whether the environment is staging or production and what interactions are permitted. Ask before consequential actions. Never submit payments, enter real identity details, or bypass authentication and bot checks.

## 4. Review the report
Check evidence, user impact, heuristic mapping, severity reasoning, assumptions, unobservable areas, and recommendation specificity.

Severity is a reasoned judgement, not a measured score. A single AI evaluator's ratings should be reviewed by the product team.

## 5. Validate
Use representative-user research or usability testing to investigate important potential findings. Heuristic evaluation predicts likely problems; it does not establish how real users behave.
