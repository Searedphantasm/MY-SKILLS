# Persian and RTL forms

Apply the conventions of the product's locale. An RTL layout alone does not determine the calendar, currency, or accepted identifiers.

## Direction and text

- Set the correct language and direction for the surrounding UI, e.g. `lang="fa" dir="rtl"` for Persian. Use logical spacing and alignment. Preserve logical DOM and focus order.
- Keep labels and errors in the interface language. For phone numbers with a country prefix, email, URLs, and fixed-format Latin codes, set the value direction to LTR where appropriate. Isolate embedded values in summaries with `bdi` or an explicit direction. Use `dir="auto"` for free text of unknown direction.
- Where the search contract treats equivalent Persian and Arabic characters alike, normalize `ي/ی` and `ك/ک` consistently for matching. Preserve the user's spelling and meaningful half-spaces in stored names and prose.

## Digits, dates, and amounts

- For digit-based fields in Persian products, accept Persian, Arabic-Indic, and ASCII digits, including pasted mixtures. Map them to the agreed representation before format validation, consistently across client and server. Keep identifiers, phone numbers, and codes as strings. Restrict transformations to the fields that allow them. Never rewrite passwords or opaque tokens.
- Use the product's calendar component and date utilities. If the interface uses Solar Hijri (Jalali), label the format, validate in that calendar, and convert at the API boundary only as required. Keep date-only values independent of timezone shifts.
- Show ریال or تومان next to the amount and in confirmation. Check the API unit, scale, and rounding rules first. Convert exactly once per boundary. Keep grouping separators out of the submitted value. Preserve caret position, selection, and partial edits during formatting.

## High-value checks

- A digit-only code pasted as `۰١2۳` yields `0123` for an ASCII contract, including its initial zero.
- For a UI in تومان and an API in ریال, `۱۲٬۵۰۰` تومان maps to `125000` ریال and displays as the original amount after reload.
- A mixed-direction summary keeps the plus sign in `+98` next to the digits. An RTL label stays readable beside an LTR input.
- Prefer a precise error such as «کد ملی را با ۱۰ رقم وارد کنید» over «مقدار نامعتبر است» for a length error. A correct length alone does not establish a valid ID.

See [W3C guidance on direction in HTML](https://www.w3.org/International/questions/qa-html-dir).
