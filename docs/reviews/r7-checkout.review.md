# Review — Checkout (mobile, payment in progress)

Candidate: /home/claude/tests/r7/checkout.md
Skill: qadam-design-system v1.3.2 (SKILL.md, references/keys.md, references/tokens.md)

## Verdict — PASS

There are no high or medium defects. Every id, variant value, style id and variable id matches the references exactly. The script would run as written, the anatomy is correct (Nested App bar, Content, Action area with one Primary and no Tab bar), and every brief element is on screen. The defects below are all low.

### Evidence summary (checks that passed)

**A. Brief coverage**
- Opened from Plans, so the screen is nested: `variant('147:3078', 'Type=Nested')` with Title "Checkout".
- Summary: `'Premium · Yearly'` and `'39 900 ₸'` are inside `Card / Summary`.
- Payment method: `radioRow('Kaspi', true)` gives `Selected=On`, and `radioRow('Bank card', false)` gives `Selected=Off`.
- Loading button: `variant('66:184', 'Type=Primary, State=Loading')` with Label `'Pay 39 900 ₸'`.
- Warning: `variant('74:762', 'Tone=Warning')` with Message `'Do not close the app until payment is complete.'`.

**B. Skill rules**
- Screen frame: the creation order matches the anatomy snippet exactly (lines 189–200 of the candidate).
- Content: padding is `margin`/`space24`, gap is `space24`, and it has `clipsContent` and `overflowDirection = 'VERTICAL'`.
- Action area: it has `strokeTopWeight = 1` with the other sides at 0, INSIDE, padding top `space16` and bottom `homeIndicator`, and gap `space/8` (`VariableID:63:45`).
- Card rule: vertical, FILL, `surface/default`, 1 px `border/subtle`, `radius/lg` on all four corners, padding `space16`, gap `space12`. Every value matches the spec.
- Rule 8: each Radio sits in a `Row /` with `row.setBoundVariable('minHeight', touchMin)` and `counterAxisAlignItems = 'CENTER'`.
- List stacks: `Section / Methods` uses gap `space12`, as the list-stack rule asks.
- Text styles: only Mobile/Heading/H2 (section titles) and H3 (card text) are used, both with `text/primary`.
- The title is not repeated: the App bar shows "Checkout", and no H1 in Content repeats it.
- There is exactly one Primary. The builder avoided Plan card on purpose, because its CTA would add a second Primary. That reasoning is correct.
- Rule 11 (Alert): the brief's note is a full sentence, so it goes to `Message`. `Title` "Payment in progress" is 3 words taken from the brief, which is within the 1–3 word rule.

**C. Reference accuracy**
- Component ids: 147:3078, 68:105, 74:762 and 66:184 all exist in keys.md.
- Variant strings use the documented property names and values, case-sensitive.
- Theme ids: 137:2893, 2906, 2907 and 2931 all exist in tokens.md.
- Spacing, radius and size ids: 63:45, 46, 47, 48 and 54, plus 147:2974, 2975, 2976, 149:2892 and 137:3033, all exist.
- Style ids: H2 `S:685da7b5…,` and H3 `S:03892aba…,` match tokens.md, including the trailing comma.
- Text layer and property names: `Title` (App bar TEXT prop), `Label` (Radio layer, Button prop), and `Title`/`Message` (Alert layers) all match.

**D. Plugin API**
- Fonts are loaded with `'Semi Bold'` before any text is edited.
- `setCurrentPageAsync(page)` is called.
- `setBoundVariableForPaint` results are put into `fills`/`strokes` arrays.
- `layoutSizing*` is set only after `appendChild`. `*AxisSizingMode` is used only on frames before they are appended, so the two are not confused.
- TEXT props are resolved through `k.split('#')[0] === name && type === 'TEXT'`, with a fallback to the text layer and a `throw` if neither is found.
- Mixed fonts are handled.
- There is no `figma.notify`.
- All ids are returned.
- The frame's x is computed from the right edge of the other nodes plus 200 (or 200 if the page is empty), so it is never placed at (0,0).

**E. Visual soundness**
- Every Content child is FILL inside the 358 column.
- The estimate of about 404 px is well inside the 689 budget.
- Top → bottom order is App bar → Content → Action area.
- No title is duplicated.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | B | `await setText(alert, 'Title', 'Payment in progress');` follows Hard rule 11 ("Title gets a 1–3-word label"). The Catalog row for Alert says the opposite: "Title = the first clause of the brief's message … Message = the rest". With a one-sentence brief, the two rules give different results. The builder chose the correct one, but only by luck of picking the right rule. | SKILL GAP | In the SKILL.md Catalog, change the Alert row to: "Title/Message: see Hard rule 11. For a message with two or more clauses, Title = the first clause and Message = the rest." |
| 2 | low | E | The height table has `card (16 + 24 + 16 + 2 for the stroke = 58)`, but the stroke is `card.strokeAlign = 'INSIDE'`, which adds no height. The card is 56. | BUILDER ERROR | — |
| 3 | low | A/E | "Payment in progress": both Radios stay `State=Default` (`Selected=On, State=Default` / `Selected=Off, State=Default`) while the Pay button is Loading, so the user could still change the method in the middle of payment. The brief does not ask for Disabled, so this is a judgement call, and the skill gives no guidance. | SKILL GAP | In the SKILL.md Catalog, add to the "Submitting / waiting" row: "While a Button is `State=Loading`, the controls that feed it (Radios, Inputs, Chips) stay in their current value. Use `State=Disabled` only if the brief says the form is locked." Or state the opposite policy explicitly. Either way, say which one applies. |
| 4 | low | E | `Alert … 86 tall` (keys.md) is used in the height estimate. The 47-character Message at 358 FILL, minus the Alert's icon and padding, may wrap to two lines. keys.md does not say whether `Message` is FILL+HEIGHT (so the Alert grows) or fixed (so the text gets clipped). | SKILL GAP | In the Alert row of keys.md, add: "`Message` is FILL + HEIGHT (wraps; the Alert grows about 24 px per extra line). About N characters fit on one line at 358 width." Use the real behavior and number. |
| 5 | low | C | `setText(payBtn, 'Label', 'Pay 39 900 ₸')` on `State=Loading`. keys.md does not say whether the Loading variant still shows the Label next to the spinner or hides it. If it hides it, the brief's "Pay 39 900 ₸" would not be visible. | SKILL GAP | In the Button row of keys.md, add: "`State=Loading` shows a Spinner + `Label` (the label stays visible; set it to the action text)." Or say "label hidden", whichever matches the component. |

## Skill improvement suggestions

1. **SKILL.md, Catalog, Alert row.** Replace "Title = the first clause of the brief's message ('Reset link sent'), Message = the rest" with "Title/Message per Hard rule 11. For a multi-clause message, Title = the first clause, Message = the rest." This removes the conflict with rule 11.
2. **SKILL.md, Mobile screen anatomy, Content.** Add: "A note or warning that belongs to the main action (e.g. 'Do not close the app…') is an Alert as the last child of Content, directly above the Action area. The Action area holds only Buttons." This turns the builder's correct reasoning into a stated rule and keeps the brief order rule satisfied.
3. **references/keys.md, Button row.** Document what `State=Loading` shows (spinner, label visibility, width behaviour when FILL).
4. **references/keys.md, Alert row.** Document how `Message` wraps (FILL+HEIGHT or not) and the Alert height for one and two message lines, so builders can estimate the height correctly.
5. **SKILL.md, Catalog, "Submitting / waiting" row.** State the policy for sibling controls during Loading (keep them Default, or use Disabled only when the brief says so).
6. **SKILL.md, Screen recipes.** Add a short **Checkout (nested, from Plans)** recipe: App bar Nested "Checkout" → `Section / Summary` (H2 + `Card / Summary` with plan H3 and price in a SPACE_BETWEEN `Row /`) → `Section / Payment method` (H2 + Radio rows, gap `space/12`) → optional Alert → Action area with a Primary "Pay <amount>". Add: "Do not use Plan card here (its CTA adds a second Primary)."
7. **SKILL.md, Visible height budget.** Add: "Strokes with `strokeAlign = 'INSIDE'` add no height. Do not count them."
