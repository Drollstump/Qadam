# Review — Personal info (saved), Qadam mobile

Candidate: /home/claude/tests/r7/personal.md
Skill: qadam-design-system v1.3.2 (SKILL.md, references/keys.md, references/tokens.md)

## Verdict — PASS

I found no high or medium defects. Every brief element is on screen, every id, variant and layer name matches the references, and the script follows the anatomy and the Plugin API rules. Only low-severity polish items remain.

### Evidence summary

**A. Brief coverage**
- Screen opened from Profile → `variantOf('147:3078', 'Type=Nested')` with Title "Personal info".
- Full name / email → `addInput('Full name', 'Aigerim Sarsen')`, `addInput('Email', 'aigerim@mail.kz')` (Input `Type=Text, State=Filled`).
- City (pick from a list) → `addDropdown('City', 'Almaty')`, which is the catalog's "One of a long list → Dropdown".
- Test date (pick from a list) → `addDropdown('Test date', 'March 14, 2027')`, and the "no date picker" gap is listed under Missing in system. This follows the catalog row "Time / date value (no picker in system)".
- "Changes saved" brief confirmation → Toast `Tone=Success`, absolute, last child. This follows the catalog row "Short confirmation → Toast, absolute, centered, 16 px above the bottom bar".
- "Save changes" → Button `Type=Primary, State=Default`, FILL, in the Action area.

**B. Skill rules**
- Screen frame is created in the exact anatomy order (lines 135–146). It is placed with `maxRight + 200`, or x = 200 on an empty page, with y = 0. It is never at (0,0).
- Top is App bar Nested and bottom is the Action area only. There is no Tab bar.
- Content uses padding `layout/mobile-margin` / `space/24`, gap `space/24`, `clipsContent`, `overflowDirection = 'VERTICAL'`, FILL × FILL.
- `Form` is an allowed transparent frame: fills and strokes `[]`, padding 0, gap `space/16`. It is a single titleless section, so it may sit directly in Content.
- The Action area matches the spec: `surface/default`, top stroke `border/subtle` with weights 1/0/0/0 and INSIDE, padding L/R `margin`, T `space/16`, B `homeInd`, gap `space/8`.
- No raw values except padding 0. No free-standing text. No Hover, no desktop parts, no archived parts.
- Input `Helper text` is hidden (`hideLayer(input, 'Helper text')`), as the Text rules require when the brief gives no helper.
- Exactly one Primary button.

**C. Reference accuracy**
- Component ids:
  - App bar `147:3078`
  - Input `67:243`
  - Dropdown `68:163`
  - Button `66:184`
  - Toast `74:784`
- Variable ids:
  - `137:2907` surface/subtle
  - `137:2906` surface/default
  - `137:2931` border/subtle
  - `63:45` / `63:47` / `63:48` space/8, 16, 24
  - `147:2974` / `147:2975` / `147:2976` layout/mobile-width, -height, -margin
  - `149:2892` layout/home-indicator
- Variant values: `Type=Nested`, `Type=Text, State=Filled`, `State=Filled`, `Type=Primary, State=Default`, `Tone=Success`. All exist with the right case.
- Text and layer names: `Title` (App bar TEXT prop), `Label` / `Value` / `Helper text` (Input), `Label` / `Value` (Dropdown), `Label` (Button prop), `Message` / `Action` (Toast). All match keys.md.

**D. Plugin API**
- Fonts are loaded first with the exact strings, including `'Semi Bold'`.
- `setCurrentPageAsync(page)` is called.
- Variables are resolved with `getVariableByIdAsync` and throw if missing.
- The `setBoundVariableForPaint` result is used in fresh paint arrays.
- `layoutSizing*` is set only after `appendChild` everywhere: appBar, content, form, inputs, dropdowns, actionArea, saveBtn.
- TEXT prop keys are resolved through `k.split('#')[0] === name && type === 'TEXT'`. The fallback finds the TEXT layer and loads mixed fonts.
- Missing layers and props throw instead of being skipped.
- `layoutPositioning = 'ABSOLUTE'` is set after the Toast is appended.
- No `figma.notify`. Ids are returned.

**E. Visual**
- Content ≈ 24 + 4 × (≤94) + 3 × 16 ≤ 448, against the 689 budget. Everything is above the fold.
- All fields FILL to 358. The Toast "Changes saved" HUGs and is far narrower than 358.
- The Toast bottom sits 16 px above the Action area, over empty Content space below the Form (Form ends ≈ y 504, Toast at ≈ y 682).
- There is no duplicated title in Content.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | E | Plan line 35: "Toast sits at y ≈ 844 − 99 … = 681". The script computes `844 - actionArea.height`, where `actionArea.height` = 16 + 48 + 34 = 98, which gives y = 682. The script is right; only the plan's estimate is 1 px off. | SKILL GAP: the budget text "≈ 844 − 56 − 99" mixes in a 99 that does not match the Action area spec, which adds up to 98. | In SKILL.md "Visible height budget", write the Action area height out: "Action area with one button = 16 + 48 + 34 = 98". |
| 2 | low | D | Line 245: `toast.constraints = { horizontal: 'CENTER', vertical: 'MAX' };`. This is harmless and valid on an ABSOLUTE child, but the skill does not mention it. `x`/`y` are computed by hand from the current `actionArea.height` and `toast.width`, so the position goes stale if the Toast text changes later. | SKILL GAP: the skill gives a Scrim snippet but no Toast placement snippet. Builders improvise. | Add a Toast snippet under the catalog or Text section: append as last child of the screen → `layoutPositioning='ABSOLUTE'` → set `Message`, hide `Action` → `toast.x = Math.round((390 - toast.width)/2)`; `toast.y = 844 - bottomBar.height - 16 - toast.height`; `constraints = {horizontal:'CENTER', vertical:'MAX'}`. |
| 3 | low | B | Line 240: `hideLayer(toast, 'Action')` uses `findOne(n => n.name === 'Action')`, which matches any node type. keys.md lists `Action` only as a "text layer" and does not say whether the Toast action is a TEXT node, a nested Button or a frame, or whether to hide it when the brief gives none. | SKILL GAP | In keys.md, Toast row: "`Action` is a TEXT layer (layer name `Action`); hide it (`visible = false`) when the brief gives no toast action." |
| 4 | low | A | Missing-in-system says "No date picker". The catalog row reads "report 'no time picker'", while Known gaps say "no time/date picker". The builder chose the correct wording, but the skill is inconsistent. | SKILL GAP | In SKILL.md, catalog row "Time / date value": change "report 'no time picker'" to "report 'no time/date picker'". |
| 5 | low | B | Content holds a single `Form` frame, and Content's gap `space/24` has no effect. This is allowed ("A section with a single child and no title … may sit directly in Content"), but the skill does not say whether `Form` counts as a section frame or should be wrapped in `Section / <name>`. | SKILL GAP (minor ambiguity) | In SKILL.md anatomy, Content: "A `Form` frame (gap `space/16`) counts as a section and may sit directly in Content." |

## Skill improvement suggestions

1. In SKILL.md "Visible height budget", replace "≈ 844 − 56 − 99 = 689" with "844 − 56 − 98 (Action area = 16 + 48 + 34) = 690 ≈ 689". Then the Toast and budget arithmetic agree with the Action area spec.
2. In SKILL.md, add a "Toast" code snippet next to the Dialogs snippet. It should cover:
   - append as the last child of the screen;
   - `layoutPositioning = 'ABSOLUTE'`;
   - set `Message` and hide `Action` before measuring;
   - `x = Math.round((390 - toast.width) / 2)`;
   - `y = 844 - <Action area or Tab bar>.height - 16 - toast.height`;
   - `constraints = { horizontal: 'CENTER', vertical: 'MAX' }`.
3. In references/keys.md, Toast row: state the node type of `Action`, and add "hide `Action` when the brief gives no toast action; Tone=Success uses surface/inverse with an icon in icon/on-inverse-*".
4. In SKILL.md, catalog row "Time / date value (no picker in system)": change "report 'no time picker'" to "report 'no time/date picker'" so it matches "When the system has no component".
5. In SKILL.md anatomy, Content: add "`Form` (gap `space/16`) is a section frame and may sit directly in Content when it is the only section."
6. In SKILL.md catalog, add a "Saved" recipe line: "Form saved state: keep the fields in `State=Filled` with saved values, Primary stays `State=Default`, and show a Toast `Tone=Success` with the brief's text." This removes any doubt over Toast vs Alert vs a Disabled button after saving.
