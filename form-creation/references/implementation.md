# Implementing forms in a project

## Work with the existing stack

Inspect the owning package's manifest, a comparable form, shared validators and controls, and the receiving API. Check how that project handles parsing, errors, translations, and submission. A transitive package or a dependency in another workspace is insufficient evidence that it is available here.

Reuse compatible installed tooling and conventions. If no form library is needed, native controls and the existing submission path may suffice. Keep business rules independent of layout. Extract shared code when a real repeated responsibility appears. A single form rarely needs a generic form builder, a state machine, or separate files for each concern.

## Data flow and types

- Represent incomplete edits faithfully. Parse at a clear boundary. Distinguish an empty input from zero, a missing value from an explicit clear, and a displayed label from its submitted ID.
- Use the project's schema or parser to validate client input for feedback and server input for correctness. Share compatible rules. Keep authorization, ownership, and authoritative business checks on the server. Validate only the fields allowed for the active branch and operation.
- In TypeScript, infer input and output types from the existing schema where supported. For a Zod transformation, for example, `z.input<typeof schema>` can represent raw data and `z.output<typeof schema>` the parsed result. Use the actual library's equivalent. Avoid duplicate interfaces, `any`, and casts that hide mismatches.
- Keep one source of truth for edits. Derive totals, visibility, and required status from current inputs. Map validated values to the API's expected payload. Avoid sending the entire UI state.
- On the web, preserve native submit and Enter behavior. Set non-submit buttons to `type="button"`. Disabled controls are omitted from native form submission. Preserve progressive enhancement where supported.

## Focused verification

Use the project's configured package manager and existing test conventions. Pick the checks justified by the change. Verify observable outcomes, including the final payload, with harmless local fixtures or mocks.

| Scenario | Expected result |
| --- | --- |
| Operator repeatedly creates customers | One clear save path, no needless stages, and no previous customer's values in a new record |
| Company becomes Individual during an edit | No obsolete required error. The saved record follows the API's clear semantics |
| A slow lookup finishes after a newer query | Only the current result can change the displayed options or validation |
| Background refresh arrives during editing | Unsaved edits survive and conflicts are visible |
| Checkout times out after submission | The user can establish the outcome without a duplicate charge |
| Screen reader user corrects an error inside a collapsed group | The target is revealed, receives focus, and has an associated explanation |

Keep verification within the user's authorization. If a necessary interaction or backend behavior cannot be exercised, state the gap.
