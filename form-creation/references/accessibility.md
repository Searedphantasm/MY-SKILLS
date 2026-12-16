# Accessible form interactions

Use the platform's accessibility APIs. These checks cover selected parts of WCAG 2.2 AA for web forms. A full conformance assessment requires additional checks.

## Labels and controls

- Associate each control with a visible label. On the web use `label` with a unique matching `id`, or wrap the control. Include the visible wording in the accessible name. Put related radio buttons or checkboxes in a `fieldset` with a concise `legend`.
- Convey required status in text and programmatically. Explain any symbols. Use `required` for native controls where appropriate. Use specific `autocomplete` tokens for known personal data.
- Keep keyboard order aligned with reading order. Prefer native controls. For custom controls, check name, role, value, state, keyboard interaction, focus handling, and dismissal. Support password managers, paste, and autofill.

## Errors and focus

1. Show corrective text beside the field. For custom validation, set `aria-invalid="true"` after an error is identified. Associate the message with `aria-describedby` while keeping any hint IDs. Clear the invalid state and obsolete message reference on correction.
2. After an unsuccessful submit, focus the first invalid control or a focusable error summary. Summarize multiple errors with links using the same wording as the inline messages. Reveal the correct tab, step, or accordion before focusing a hidden target.
3. Give new steps an informative heading and move focus deliberately on navigation. Announce asynchronous results such as “Draft saved” using a status region when focus stays in place. Avoid duplicate announcements and focus changes on each keystroke.

## Mobile, zoom, and contrast

- Keep labels, fields, and error messages usable at 320 CSS pixels wide without two-dimensional scrolling, except content genuinely requiring a two-dimensional layout. Check zoom and long translated text.
- Keep focus visible. Ensure sticky actions and the on-screen keyboard leave the active field and its error readable. Aim for comfortable touch areas. WCAG 2.2 AA uses 24 × 24 CSS pixels as the target minimum, with spacing and other [defined exceptions](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html).
- For web text, aim for at least 4.5:1 contrast, or 3:1 for large text. Essential visual cues for active controls and states need 3:1 against adjacent colors where applicable. Pair color with text or another perceivable cue.

Consult [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and the [WAI forms tutorials](https://www.w3.org/WAI/tutorials/forms/) for detailed criteria. Distinguish code inspection from interaction or assistive technology checks actually performed.
