# Field patterns

Choose the control by what the answer means. Use the platform's native controls and autofill conventions. The attributes below apply to the web.

| Answer | Recommended behavior |
| --- | --- |
| Short or long text | Use a text input or textarea. Show a meaningful limit before the user reaches it. |
| Email or phone | Use `type="email"` or `type="tel"` with matching autocomplete tokens. Accept common formatting allowed by the contract. |
| Digit-only ID or postal code | Keep a string. Use `type="text" inputmode="numeric"` and preserve leading zeros. Allow letters where the format requires them. |
| Quantity | Use a numeric control if incrementing makes sense. Set meaningful bounds and precision. |
| Money | Show the currency and unit beside the value. Support editing and paste. Preserve precision and caret position while formatting. |
| Password or one-time code | Use `current-password`, `new-password`, or `one-time-code` as appropriate. Prefer one logical code input with full-code paste and autofill. Keep numeric codes as strings. |
| Known date, such as a birthday | Support direct entry and make the expected format clear. Avoid forcing navigation across decades. |
| Date chosen by availability | Offer an accessible calendar with unavailable dates explained and keyboard navigation. |
| One of a few options | Let users compare visible radio choices. A segmented control needs equivalent selection semantics. |
| Independent choices | Use checkboxes. For a required explicit yes/no decision, provide both choices with no preselection. |
| Longer list | Use a native select for a manageable list. For large datasets, use a searchable combobox with loading, empty, error, and retry states. Search remotely when needed. |
| File | Show limits and accepted formats before selection. Support removal and retry. Enforce restrictions on the server. |

Use field-specific hints for formats, consequences, or where to find a value. Masks must support deletion, selection, editing in the middle, paste, and autofill. A keyboard hint does not validate the answer.

## Repeated entry

Keep the common path fast for operators. Show the most useful columns, preserve Tab order, and provide keyboard-accessible Add and Remove actions. Identify each row in labels and errors. Keep errors attached to the right record after reordering. Make it clear whether Save applies to one row or the batch. If partial success is supported, keep failed rows editable without resubmitting successful ones.

See the [HTML input specification](https://html.spec.whatwg.org/multipage/input.html#number-state-(type=number)) and [one-time code guidance](https://web.dev/articles/sms-otp-form).
