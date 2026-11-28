# Review — Mobile / Practice / Question / Checked – Incorrect (round 2)

Reviewed against: SKILL.md v1.1.0, references/keys.md, tokens.md, icons.md. Review by reading only.

## Verdict — PASS

No high or medium defects found. Four low-severity items below (polish and skill gaps).

### What was verified

**A. Brief coverage.** All brief elements are present.
- Counter: `styledText('Question 3 of 8', STYLE_CAPTION, textSecondary)`
- Time left: `Icon / clock` + `styledText('08:15', STYLE_CAPTION, textSecondary)`
- Pills 1–8: `pillStates = ['Answered', 'Answered', 'Current', 'Default', …]`, so 1–2 are answered and 3 is current.
- Question text: the exact brief string, `Mobile/Body/M`.
- Answers A–D with the brief texts. A is `Correct`, C (the student's pick) is `Incorrect`, B and D are `Disabled`. This matches the recipe "after check: chosen Correct/Incorrect, the right one Correct, others Disabled".
- Error message: `variantOf('74:762', 'Tone=Error')` + `setText(alert, 'Title', 'Not quite. The correct answer is A.')`
- Main button: `variantOf('66:184', 'Type=Primary, State=Default')` + `Label` = "Next question"
- Set name: App bar Nested, Title "Reading & Writing".

**B. Skill rules.**
- Screen frame follows the anatomy's exact order (lines 174–185).
- Top is App bar `Type=Nested`. Bottom is the Action area only, with no Tab bar (focus mode).
- Action area matches the spec exactly: fill `surface/default`, top stroke `border/subtle` 1 px INSIDE, paddings `layout/mobile-margin` / `space/16` / `layout/home-indicator`, gap `space/8`.
- Content uses the specified paddings, gap `space/24`, `clipsContent` and `overflowDirection`.
- Gaps follow the recipe: Section / Progress `space/12`, Section / Question `space/16`, Answers `space/12`, pills `space/4` with WRAP.
- Hit frames are 44 × 44, bound to `size/touch-min`, with a centered child.
- Every fill and stroke uses a Theme role. No raw values except 0 paddings and gaps.
- No Hover state, no desktop styles, no archived components, no missing icons.
- Exactly one Primary button. No invented copy: the Alert `Message` is hidden, as Hard rule 11 requires.
- The height budget is estimated (≈666 ≤ 689).

**C. Reference accuracy.** Every id matches the references exactly.
- Components: 147:3078, 73:474, 68:195, 74:762, 66:184, 65:130
- Variables: 137:2907/2906/2931/2893/2894/3020, 63:44–48, 147:2974/2975/2976, 149:2892, 137:3033
- Text styles: Caption `S:b3e857…`, Mobile/Body/M `S:bd5157…`
- Variant strings: `Type=Nested`, `State=Answered|Current|Default`, `State=Correct|Incorrect|Disabled`, `Tone=Error`, `Type=Primary, State=Default`
- Text names: `Title`, `Number`, `Letter text`, `Answer`, `Message`, `Label`
- Icon vector name: `stroke`

**D. Plugin API.**
- Fonts are loaded with exact style strings, including "Semi Bold".
- `setCurrentPageAsync` is used.
- Every `layoutSizing*` is set after `appendChild`, and FIXED/AUTO axis modes are set only before append.
- `setBoundVariableForPaint` results are assigned through `paint()`.
- TEXT property keys are resolved by `k.split('#')[0] === name && type === 'TEXT'`, with a fallback to the text layer after its font is loaded.
- `counterAxisSpacing` is bound after `layoutWrap = 'WRAP'`. `textAutoResize = 'HEIGHT'` is set after FILL.
- No `figma.notify`. Ids are returned.

**E. Visual.**
- Nothing is wider than 358: Answer options and the Alert are FILL, and the pills wrap 7 + 1 (332 px).
- Order: App bar → Progress → Question → Answers → Alert → Action area. The title is not duplicated.

## Defects

| # | severity | category | evidence | cause | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | D/E | `screen.x = page.children.length > 1 ? maxRight + 200 : 0; screen.y = 0;` puts the frame at (0,0) when page Design is otherwise empty. | SKILL GAP | The anatomy formula `x = max(child.x + child.width) + 200` does not define the empty-page case. Add: "If page Design has no other children, use x = 0 only if nothing else is there; otherwise always max right edge + 200. Never leave a new screen overlapping another frame." Or define the empty case explicitly as x = 0, y = 0. |
| 2 | low | D | `function hideLayer(instance, name) { const node = instance.findOne((n) => n.name === name); if (node) node.visible = false; }` does nothing and reports nothing if `Message` is not found. The Alert could then keep its placeholder message while the self-check says it is hidden. It also matches any node type, not only TEXT. | BUILDER ERROR (minor) | — (builder: throw or warn when the layer is not found, and match `n.type === 'TEXT'`) |
| 3 | low | A/B | Q3 pill uses `State=Current`, and "no combined Current+Incorrect pill" is listed as a gap. keys.md lists Question pill states `Correct, Incorrect`, but the recipe never says when to use them. Using Current is defensible because the brief says "3 current". | SKILL GAP | Add to the Question recipe pill states: "After check, the open question keeps `Current`; `Correct`/`Incorrect` pills are for review/results screens (or for already-checked earlier questions)". Or state the opposite rule, but state one. |
| 4 | low | B/E | The error Alert is placed inside `Section / Question` after `Answers` (`secQuestion.appendChild(alert)`). The recipe does not say where check feedback goes, and its button label is "after check: Next" while the brief says "Next question". The builder made reasonable choices, but the skill gives no rule. The Alert height (≈86) is also estimated from the default size with Message visible. | SKILL GAP | Extend the SAT question recipe: "After check: Alert (`Tone=Success` / `Tone=Error`, FILL) as the last child of `Section / Question`, under `Answers`; Title = brief feedback line, Message hidden if not given; Primary label = brief text (default "Next")." Add Alert height with Message hidden to keys.md. |

## Skill improvement suggestions

1. **SKILL.md, "SAT question (focus mode)" recipe:** add a "Checked" sub-step. Feedback Alert `Tone=Success|Error`, FILL, as the last child of `Section / Question` after `Answers`. Its Title is the brief's feedback line and `Message` is hidden unless the brief gives one. The Primary label follows the brief (default "Next").
2. **SKILL.md, recipe, Pill states line:** say explicitly which pill state the current question takes after check (`Current` vs `Correct`/`Incorrect`). Also say where the `Correct`/`Incorrect` pill states are meant to be used (e.g. results/review screen).
3. **SKILL.md, Mobile screen anatomy, placement line:** define the empty-page case for `x = max(child.x + child.width) + 200` so builders do not invent their own fallback.
4. **SKILL.md, Build workflow step 3:** add "When hiding or setting a layer by name, match `n.type === 'TEXT'` and throw if it is not found. Never skip silently, because the self-check relies on it."
5. **keys.md, Alert row:** add the height with `Message` hidden (Title only) and whether the Alert hugs its height. This makes the height-budget estimate exact.
6. **keys.md, Question pill row:** add a short usage note per state (Default / Current / Answered / Flagged / Correct / Incorrect: which screen and when).
