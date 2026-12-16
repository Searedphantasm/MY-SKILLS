---
name: form-creation
description: Design, review, or implement web and mobile forms, including field selection, validation, accessible error recovery, and single-page or multi-step flows. Use for tasks such as checkout, sign-up, settings, and admin data entry.
---

# Form Creation

Minimize the user's total effort. Choose the simplest structure that fits the task's frequency, dependencies, and cost of mistakes.

## Understand the task

Infer who fills this out, how often, what they need to accomplish, and what happens after submission. Check existing flows, product language, design system, and data contract. Ask only when a missing fact materially changes the outcome.

For each field, identify why the answer is needed now. Remove or defer unnecessary questions. Reuse trusted answers or derive values where possible. Let users reuse information already supplied in the same process, unless re-entry is essential, needed for security, or the value is stale. Explain why sensitive data is needed.

## Choose the structure

| User need | Starting point |
| --- | --- |
| Complete one short task, such as signing in | One page, one clear action |
| Enter customer records frequently or compare related values | One grouped page with a predictable keyboard path |
| Follow distinct stages in order, such as delivery and payment | Steps with Back, Next, and a clear final action |
| Manage independent settings in any order | Sections or tabs with explicit save scope |
| Answer follow-up questions only when relevant | Reveal dependent fields near the controlling answer |
| Enter many similar records | Repeatable rows or keyboard-friendly inline editing with row-level errors |
| Occasionally adjust advanced options | Progressive disclosure with a summary of active overrides |
| Complete a task across sessions | Safe draft and resume where the product supports it |

Field count and multiple headings alone do not justify a wizard. Avoid stacking unrelated large forms on one page. Keep information users must compare visible together.

For ordered flows, name the current stage. Show the total only when reliable. Let users revisit completed steps without losing safe input. When editing from a review page, return there after any newly required questions. If using accordions, summarize completed answers and reveal sections containing errors.

## Design the interaction

- Group controls by the user's decisions. Start with one column, especially on mobile. Pair short, closely related inputs only when reading and focus order stay clear.
- Use visible, associated labels, short hints where needed, and consistent required or optional markers. Keep placeholders supplemental. Use native controls or accessible equivalents.
- Give each form or step one clear primary action that names its effect. Keep Back, Cancel, and Save draft distinct. Avoid unexplained disabled actions.
- Default only safe, likely answers. Never preselect consent, paid extras, destructive actions, or privacy-sensitive choices. For payments and other high-stakes submissions, let users review and correct the details before committing. Make irreversible effects explicit and offer undo when feasible.
- Validate the active path on Continue or Submit by default. Preserve safe input, explain how to fix errors, and distinguish failure from an unknown outcome. Make successful completion and the next step clear.

## Use the relevant guidance

Read only the references that affect the requested work.

- Choosing inputs, keyboards, defaults, or repeated rows — [Field patterns](references/field-patterns.md)
- Conditional logic, validation, edits, drafts, submission, or recovery — [Validation and form states](references/validation-and-states.md)
- Designing or checking labels, focus, errors, mobile interaction, or custom controls — [Accessibility](references/accessibility.md)
- Persian, RTL, or mixed-direction forms — [Persian and RTL](references/persian-rtl.md)
- Writing or reviewing form code, schemas, types, or tests — [Implementation](references/implementation.md)

Before implementing a form, check the target package's dependencies and nearby forms. Reuse its installed validation and form libraries, shared schemas, and field components when they fit the task. If several libraries are available, follow the pattern used in similar forms. Avoid duplicating existing validation logic. Add a dependency only when existing tools cannot meet a concrete requirement, and explain the gap.

## Deliver the requested work

- **For design work**, show the flow, fields, primary action, and meaningful alternate states. Explain any consequential tradeoff briefly.
- **For reviews**, prioritize concrete issues by user impact. Identify the affected field or step, what goes wrong, and the smallest effective fix. Keep reviews read-only unless changes are requested.
- **For implementation**, follow project conventions. Check the main path and the most consequential failure or correction path within the authorized scope. Report what was verified and what remains untested.
