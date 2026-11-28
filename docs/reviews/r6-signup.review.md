# Review — Mobile / Auth / Sign up / Email error

## Verdict — PASS

No high or medium defects. Every brief element is present. Every id, variant value, style name and variable matches the references. The script follows the Plugin API rules. The only findings are low-severity polish items, and most of them come from gaps in the skill.

Checks passed (evidence):
- A. Brief coverage. Title `title.characters = 'Create your account'`. Name `setLayerText(nameInput, 'Value', 'Aigerim')`. Email Error `setLayerText(emailInput, 'Helper text', 'This email is already registered.')`. Password `{ Type: 'Password', State: 'Default' }`. Checkbox `{ Checked: 'On', State: 'Default' }` with its label. Primary `'Create account'`. Text button `'Already have an account? Sign in'`. Everything is in the brief's order.
- B. Skill rules. The screen is pre-login with no back step, so there is no App bar and `Logo / Qadam` sits centered above a centered H1 (`header.counterAxisAlignItems = 'CENTER'`, `title.textAlignHorizontal = 'CENTER'`). The bottom is the Action area only, with no Tab bar. There is exactly one Primary, and the second button is `Type=Text` with the whole sentence as its Label (catalog "Inline prompt with link"). The Checkbox is in `Row / Terms` with `setBoundVariable('minHeight', touchMin)` (Hard rule 8). Helper text is set on Error and hidden elsewhere (Text rule). There are no desktop styles, no Hover state and no raw values (raw 0 is only used for paddings/gaps). The screen frame is built in the exact anatomy order.
- C. References. 65:214, 67:243, 68:90 and 66:184 are correct. The variant values Text/Password/Filled/Error/Default/On are correct. All 12 VariableIDs match tokens.md: 137:2907, 2906, 2931, 2893, 63:45/47/48, 147:2976/2974/2975, 149:2892 and 137:3033. The text style is resolved by the exact name `Mobile/Heading/H1`. The layer names `Label`, `Value` and `Helper text` and the Button TEXT prop `Label` are correct.
- D. Plugin API.
  - Fonts are loaded first, including "Semi Bold".
  - `setCurrentPageAsync` is called.
  - The `setBoundVariableForPaint` result goes straight into the `fills`/`strokes` arrays.
  - `layoutSizing*` is set only after `appendChild`.
  - The TEXT prop key is resolved via `k.split('#')[0]` and `type === 'TEXT'`.
  - Missing nodes, props and layers throw.
  - Fonts of mixed text are handled.
  - `maxRight` is computed before `createFrame`, so the new frame does not count itself. An empty page gives x = 200.
  - There is no `figma.notify` call, and the ids are returned.
- E. Visual. Every Content child is FILL inside the 358 column. The checkbox label is made to wrap. Content is about 470 tall against a budget of about 745. No title is duplicated.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | A/E | `findText(passInput, 'Value'); // must exist; placeholder left as is (field is empty)`. The Value text of the Input in `State=Default` is not documented anywhere. It could be a generic string ("Value", "Placeholder") that looks wrong in the mock, or it could be copy the brief never gave. | SKILL GAP | keys.md, Input row: list the default `Value` text per state (e.g. "Default: placeholder 'Enter …' in text/muted"). In SKILL.md Text, add: "Empty field with no placeholder in the brief → `State=Default`, set `Value` to the field label as placeholder (e.g. 'Password') or hide it — never leave the component's sample text." |
| 2 | low | D | `if (termsLabel.parent && 'layoutMode' in termsLabel.parent && termsLabel.parent.layoutMode !== 'NONE') { termsLabel.layoutSizingHorizontal = 'FILL'; } termsLabel.textAutoResize = 'HEIGHT';`. The builder had to guess how the Checkbox label resizes. If the parent is not auto-layout, HEIGHT keeps the old 305-based width, so the label will not use the full 358 (it does not overflow). | SKILL GAP | keys.md, Checkbox row: state the label's resize mode and parent layout, as the Radio row does ("label text is WIDTH_AND_HEIGHT inside a horizontal auto-layout; for long labels set label FILL + HEIGHT after the instance is FILL"). |
| 3 | low | B | The email error went to the Input's `Helper text`, which matches the Sign-in recipe and the Text rule. The catalog row "Inline message … (errors in a form) → Alert" could also be read as asking for an Alert. The builder resolved this correctly, but the skill contradicts itself. | SKILL GAP | SKILL.md catalog, Alert row: change "errors in a form" to "form-level errors not tied to one field (e.g. 'Couldn't sign up, try again'); a field's own error → Input `State=Error` + `Helper text`". |

## Skill improvement suggestions

1. SKILL.md, Screen recipes: add **Sign up (pre-login, error)**. Content: `Logo / Qadam` → H1 centered → `Form` (gap `space/16`) with the brief's Inputs in order (the errored one `State=Error` + Helper text, empty ones `State=Default`) → terms Checkbox in `Row / Terms` (minHeight `size/touch-min`) as the last Form child. Action area: Primary "Create account" + Button Text "Already have an account? Sign in". No App bar, no Tab bar.
2. keys.md, Input row: document the default text of `Value` in each State, especially `Default` (placeholder) and `Password` (masked or not). Add one line on how to show an empty field.
3. keys.md, Checkbox row: document the label's `textAutoResize` and whether the instance root is horizontal auto-layout. Add: "long label (> ~30 chars): instance FILL, then label `layoutSizingHorizontal = 'FILL'` + `textAutoResize = 'HEIGHT'`".
4. SKILL.md catalog, Alert row: separate field-level errors (Input Error helper text) from form-level errors (Alert) so the two rows no longer conflict.
5. SKILL.md Hard rule 11 or Text: state that link words inside a Checkbox label ("Terms", "Privacy Policy") stay plain text. The Checkbox has no inline-link support, and this is not a "Missing in system" item unless the brief explicitly asks for links.
6. SKILL.md anatomy, height budget: give the Input height with the helper hidden (e.g. "Input with helper hidden ≈ 70") so builders do not have to estimate it.
