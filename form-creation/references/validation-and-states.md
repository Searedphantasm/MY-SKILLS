# Validation and form states

## When to show feedback

| Situation | Behavior |
| --- | --- |
| Untouched or incomplete first attempt | Keep errors quiet. Offer early feedback when it prevents wasted effort, such as a length counter. |
| Continue or Submit | Check relevant fields together. On Continue, limit blocking errors to the active step and its prerequisites. |
| Correcting a reported error | Recheck the affected rule as the user edits. Remove resolved errors promptly. Avoid moving focus during typing. |
| Remote check | Associate results with the latest request and its dependencies. Ignore stale responses, including after clearing a field or changing branches. |
| Server rejection | Associate correctable errors with fields. Explain form-wide failures separately and retain safe answers. |

Use the visible label and a concrete recovery action. For example, replace “Invalid value” with “Enter the 10 digits of your customer number” when that is the actual rule. Use “We couldn't check the address. Try again.” for a failed lookup. A service outage tells you nothing about address validity.

For public sign-in and recovery, avoid disclosing whether an account exists. Use equivalent server responses and a useful next step. Apply the same protection to registration where account discovery is sensitive. Give an authorized operator more detail only when appropriate.

## Conditional answers

When a controlling answer changes, recompute relevant fields, required rules, derived values, and review content together. Clear obsolete errors and pending checks. Exclude inactive answers from validation and submission. For edits, use the API's explicit clearing value when omission would retain an obsolete stored value. The server independently checks the selected branch.

Example — switching from Company to Individual removes the required company ID and its errors. Preserve a safe in-memory value for switching back if useful. If the person instead changes the province, recheck whether the selected city still belongs to it.

## Loading and editing

- Distinguish initial loading, a missing record, and a load failure. Avoid showing a blank editable record that could overwrite existing data.
- Compare edits to the last confirmed values. Background refreshes and delayed saves must not overwrite newer changes. If versions conflict, preserve edits and offer comparison or reload with a clear warning.
- Explain what Cancel discards. Warn on navigation only when meaningful unsaved work is at risk. Reset the saved baseline after confirmed persistence.

## Drafts and submission

- Decide whether each step saves a draft or only the final action commits. Distinguish saving, saved, failed, and submitted. Offer retry for failed drafts. Scope persisted drafts to the right user and record, expire them appropriately, and clear them after completion.
- Keep passwords, one-time codes, and sensitive payment details out of application drafts, logs, analytics, and browser storage. Use approved storage for other sensitive data. If unavailable, protect work with a navigation warning.
- Indicate progress and prevent concurrent duplicate submissions. For operations with lasting effects, enforce idempotency on the server when in scope. For client-only work, use the existing server contract and flag any missing guarantee. Retry the same intent with the same key according to that contract.
- After a timeout, distinguish a confirmed failure from an unknown result. Check status before repeating a potentially completed operation. If status cannot be established, explain how to verify it. Never claim payment failed solely because the client timed out.
- Confirm what succeeded, what is pending, and what the user can do next. Never report a draft as a final submission.

See [GOV.UK on validation](https://design-system.service.gov.uk/patterns/validation/) and OWASP guidance on [authentication responses](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html) and [browser storage](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html).
