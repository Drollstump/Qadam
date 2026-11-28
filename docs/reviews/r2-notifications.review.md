# Review — Notifications settings (mobile) — /home/claude/tests/r2/notifications.md

## Verdict — PASS

No high or medium defects. The script would run. Every id, variant value and variable it uses matches the references, and every brief element is either on screen or listed under "Missing in system". The low-severity items below are polish, and most of them come from gaps in the skill.

### What was checked (evidence)

**A. Brief coverage**
- Three toggles in the brief's states: `{ label: 'Daily practice reminder', on: 'On' }`, `{ label: 'Weekly progress report', on: 'On' }`, `{ label: 'Mock test announcements', on: 'Off' }`.
- Time picker: `setText(timePicker, 'Label', 'Remind me at')` and `setText(timePicker, 'Value', '19:00')`, using Dropdown as a stand-in. This is reported as missing.
- Note: `setText(alert, 'Title', 'We send at most one reminder a day.')`.
- Main button: `setText(saveBtn, 'Label', 'Save changes')`.
- Header "plus": correctly left out and reported. The Nested App bar has no trailing slot and `Icon / plus` is archived. Both are listed under Known gaps and Hard rule 10.

**B. Skill rules**
- Top is right for a screen opened from Profile: `instanceOf('147:3078', { Type: 'Nested' })` with Title "Notifications". The title is not repeated as a heading.
- Bottom is an Action area only, with no Tab bar. It follows the anatomy:
  - padding `margin` / `space16` / `homeIndicator`
  - gap `space8`
  - `strokeTopWeight = 1`, the other weights 0, `strokeAlign = 'INSIDE'`
  - exactly one Primary button.
- Content matches the anatomy: padding `layout/mobile-margin` and `space/24`, gap `space/24`, FILL × FILL, clip, `overflowDirection = 'VERTICAL'`.
- The Card follows the Card rule: `surface/default`, `border/subtle` 1 px, `radius/lg`, padding `space/16`, gap `space/12`.
- Switches are used as the catalog says ("On/off setting → Switch … gap space/12, wrap in a Card").
- No hand-made text nodes, no Hover state, no desktop components and no hex values.
- Alert `Message` is hidden, which satisfies Hard rule 11 (no invented text).
- Dropdown in State=Filled has no Helper text (keys.md), so no helper needs handling.
- The height estimate (~456 px against a ~689 px budget) is plausible. Everything is above the fold.

**C. Reference accuracy** — all of the following match keys.md and tokens.md exactly:
- Components: 147:3078, 68:122, 68:163, 74:762, 66:184
- Variant props: `Type: 'Nested'`; `On: 'On'|'Off'`, `State: 'Default'`; `State: 'Filled'`; `Tone: 'Info'`; `Type: 'Primary', State: 'Default'`
- Variables: 137:2907, 137:2906, 137:2931, 147:2974, 147:2975, 147:2976, 149:2892, 137:3033, 63:45–48, 63:54
- Text names: `Title` (App bar prop and Alert layer), `Label`, `Value`, `Message`

**D. Plugin API correctness**
- Fonts are loaded first with `'Semi Bold'`, and `setCurrentPageAsync(page)` is called.
- `setBoundVariableForPaint` results are used inside the fills/strokes arrays.
- Every `layoutSizing*` is set after `appendChild`. `primaryAxisSizingMode` is used only on the frames' own axes.
- The TEXT property key is resolved with `k.split('#')[0] === name && props[k].type === 'TEXT'`.
- `minHeight` is a bindable field.
- No `figma.notify`. The script returns its ids.

**E. Visual soundness**
- Every instance wider than 358 px (Dropdown 360, Alert 560) is set to FILL in auto-layout parents. The Switch is also FILL.
- Order is top → content → bottom, with no duplicate titles.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | B | `row.setBoundVariable('minHeight', touchMin); // 44 px tap row around the 28 px Switch`. The skill's only tap-target recipe for small components is a FIXED 44 × 44 `Hit /` frame, which cannot hold a FILL-width Switch. So the builder made up a `Row /` frame with `minHeight`, which the transparent-frame spec does not mention. keys.md gives "row ≥ 44 tall" for Checkbox but says nothing for Switch or Radio. | SKILL GAP | Hard rule 8: add "Full-width controls shorter than 44 (Switch, Checkbox, Radio, all 28) each sit in a transparent `Row / <label>` frame: horizontal, FILL width, HUG height, `minHeight` bound to `size/touch-min`, `counterAxisAlignItems = 'CENTER'`, control FILL." Add "row ≥ 44 tall (Row with minHeight)" to the Switch and Radio rows in keys.md. |
| 2 | low | B / self-check | The "Missing in system" list has item 3, "Switch tap target … Each Switch sits in a transparent Row frame … so each row's tap area is ≥ 44 px". This was solved, so it is not a gap. Listing it makes the gap list noisy. | SKILL GAP (follows from #1: the skill has no sanctioned pattern, so the builder was unsure whether this counts as a gap) | Fixed by #1. Also add to "When the system has no component": "List only what you could not build with system parts. A rule you met with an allowed wrapper is not a gap." |
| 3 | low | D | `screen.x = page.children.length > 1 ? maxX + 200 : 0; screen.y = 0;`. On an empty Design page the frame lands at (0,0). In this file the page already has screens, so this is an edge case. | SKILL GAP (the formula `x = max(child.x + child.width) + 200` does not cover an empty page) | Anatomy, placement line: "If page Design has no other children, use x = 200. Never place the screen at (0,0)." |
| 4 | low | B / E | `setText(alert, 'Title', 'We send at most one reminder a day.'); hideText(alert, 'Message');`. A full explanatory sentence goes into the bold Alert Title. Rule 11 says "main field" but does not say which field is main for Alert, and a sentence-style note arguably fits `Message` better. | SKILL GAP (ambiguous "main field") | Hard rule 11: name the main field per component, e.g. "Alert: a short heading-like line → `Title` (hide `Message`); a full sentence → `Message` (hide `Title`). Empty state: `Title`." |
| 5 | low | B | `Section / Notifications` wraps only the Card, with no section title, so its `space/16` gap is never used. The extra nesting is harmless. | SKILL GAP (the anatomy says "group each section in a transparent Section frame" without saying what to do for a single-child, untitled section) | Anatomy, Content: "A section with no title and a single child (e.g. one Card) may be appended to Content directly. Use a `Section /` frame when it has a heading or two or more children." |
| 6 | low | A | The time picker is built as `instanceOf('68:163', { State: 'Filled' })`. This is a reasonable stand-in and it is reported, but the skill does not list "no time/date picker" among its known gaps. Other builders may choose differently, e.g. Input Text. | SKILL GAP | "When the system has no component" → Known gaps: add "no time/date picker. Use Dropdown `State=Filled` with Label = field name and Value = time/date, and report it." Add a catalog row "Time / date value → Dropdown (stand-in)". |

## Skill improvement suggestions

1. **SKILL.md, Hard rule 8:** add "Full-width controls shorter than 44 px (Switch, Checkbox, Radio) each go in a transparent `Row / <label>` frame: horizontal, FILL width, HUG height, `minHeight` bound to `size/touch-min`, children centered vertically. Use `Hit /` 44 × 44 frames only for fixed-size small controls (pills, icon buttons)."
2. **SKILL.md, Allowed hand-made frames table:** in the transparent layout frames row, add "may bind `minHeight` to `size/touch-min`".
3. **keys.md, Switch and Radio rows:** change the Mobile column to "FILL width; row ≥ 44 tall (`Row /` with `minHeight` = `size/touch-min`)", matching Checkbox.
4. **SKILL.md, Mobile screen anatomy, placement line:** add "If page Design has no other children, x = 200, y = 0. The screen is never at (0,0)."
5. **SKILL.md, Hard rule 11:** say which field is main per component: "Alert: heading-like line → `Title`, sentence → `Message`, hide the other. Empty state: `Title`, hide `Description`."
6. **SKILL.md, Mobile screen anatomy, Content:** add "Untitled single-child sections (e.g. one settings Card) may sit directly in Content without a `Section /` wrapper."
7. **SKILL.md, "When the system has no component" → Known gaps, and the Catalog:** add "no time/date picker → Dropdown `State=Filled` (Label = field, Value = time), report it".
8. **SKILL.md, add a Settings screen recipe:** "App bar Nested (Title = screen name) → `Card / <group>` with Switch rows (`Row /` with minHeight 44, gap `space/12`) → optional `Section /` with Dropdown and Alert `Tone=Info` → Action area with Primary 'Save changes'. A requested header '+' is a known gap (no trailing slot, `Icon / plus` archived)."
9. **SKILL.md, "When the system has no component":** add "List only what you could not build with system parts. A rule you met with an allowed wrapper belongs in the plan, not in 'Missing in system'."
