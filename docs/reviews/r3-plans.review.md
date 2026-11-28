# Review — r3 / plans.md (Mobile Plans root screen)

Reviewed against: SKILL.md v1.2.0, references/keys.md, references/tokens.md, references/icons.md. Read-only review; no Figma calls.

## Verdict — PASS

No high or medium defects. Five low-severity defects (documentation and estimate accuracy, plus polish risks), listed below.

### What was checked and holds

**A. Brief coverage.** Every brief item is present:
- Title: `title.characters = 'Choose your plan';` in `Mobile/Heading/H1`.
- Monthly option: `await setText(radioMonthly, 'Label', 'Monthly · 4 990 ₸');` with `Selected=Off`.
- Yearly option, selected: `await setText(radioYearly, 'Label', 'Yearly · 39 900 ₸');` with `Selected=On`.
- Savings label next to Yearly: `variantOf('73:111', 'Tone=Success')` + `'Save 33%'`, placed in the same `Row / Yearly`.
- Free plan as current: `variantOf('74:696', 'Type=Free, State=Current')`.
- Premium plan as selected: `variantOf('74:696', 'Type=Premium, State=Selected')`.
- Main button: `premiumCta.setProperties({ [ctaKey]: 'Continue with Premium' })`.
- Low-emphasis button: `variantOf('66:184', 'Type=Text, State=Default')` + `'Restore purchase'`.

**B. Skill rules.**
- Top: App bar `Type=Root`, as required for a logged-in root screen.
- Bottom: Tab bar `Active=Plans`, with no Action area. This follows the anatomy rule for a root screen with a main action and the Plans recipe.
- Content padding/gap: `layout/mobile-margin` and `space/24`; `clipsContent`, `overflowDirection = 'VERTICAL'`.
- Billing period follows the catalog row:
  - Radio at HUG next to the Badge (`radioYearly.layoutSizingHorizontal = 'HUG'`).
  - Row gap `space/8`.
  - Each row has `minHeight` bound to `size/touch-min` and `counterAxisAlignItems = 'CENTER'` (rule 8).
- Plan cards are in brief order (Free, then Premium) with gap `space/12`. The selected card's CTA label is the main action; the Current card keeps its own label.
- No hover state, desktop component, desktop style, archived component or icon is used.
- Only one hand-made text node, styled `Mobile/Heading/H1` and filled `text/primary`.
- Transparent layout frames have no fill, stroke or effects.
- Every non-zero padding/gap is bound to a variable; zeros are raw (allowed exception).

**C. Reference accuracy.** All ids match the references exactly:

| Kind | Value | Matches |
|---|---|---|
| Page | `0:1` | Design page |
| Component | `147:3078` | App bar (mobile) |
| Component | `147:3059` | Tab bar (mobile) |
| Component | `68:105` | Radio |
| Component | `73:111` | Badge |
| Component | `74:696` | Plan card |
| Component | `66:184` | Button |
| Variable | `VariableID:137:2907` | surface/subtle |
| Variable | `VariableID:137:2893` | text/primary |
| Variable | `VariableID:147:2974` / `147:2975` / `147:2976` | layout/mobile-width / -height / -margin |
| Variable | `VariableID:63:45` / `63:46` / `63:48` | space/8 / 12 / 24 |
| Variable | `VariableID:137:3033` | size/touch-min |
| Text style | `S:54908f57462b16198738610a6518c153e99efe92,` | Mobile/Heading/H1, trailing comma kept |

- Variant property names and values match keys.md, case included: `Type=Root`, `Active=Plans`, `Selected=Off/On, State=Default`, `Tone=Success`, `Type=Free/Premium, State=Current/Selected`, `Type=Text, State=Default`.
- Text layer names match keys.md: `Label`, `Amount`, `Period`.

**D. Plugin API correctness.**
- Fonts: all four Inter styles are loaded before any text edit, with the exact string `'Semi Bold'`.
- `setCurrentPageAsync(page)` is called.
- Variables are fetched with `getVariableByIdAsync` and throw if missing.
- `setBoundVariableForPaint` results are used directly as `fills = [paint(...)]`.
- Every `layoutSizing*` value is set after `appendChild`. Frame-level `*AxisSizingMode` is only set before parenting.
- TEXT property keys are resolved by `k.split('#')[0] === propName && props[k].type === 'TEXT'`.
- Missing variants, layers and properties `throw`.
- Mixed-font text layers are handled.
- No `figma.notify`. Ids are returned (`{ screenId, createdNodeIds }`).
- Frame placement: `maxX` is computed before the screen exists, then x = maxX + 200 (or 200 on an empty page), y = 0. It is never placed at (0,0).

**E. Visual soundness.**
- Every component that is wider by default (Plan card 400, Radio) is set to FILL inside FILL sections, so nothing exceeds the 358 px column.
- Yearly row width estimate: radio about 28 + gap 8 + label about 140 + gap 8 + badge about 85 ≈ 270 px, which is under 358.
- No duplicated title, and the order is correct: H1 → Billing → Plans → Actions.
- The bottom area is correct.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | B | Missing in system: "No sticky action above the Tab bar, so "Continue with Premium" is the CTA inside the selected Premium Plan card … Not a request for a sticky button — noted for visibility only." SKILL.md anatomy says: "do not list it as missing unless the brief explicitly asks for a sticky button". The brief does not ask for one. | BUILDER ERROR | — |
| 2 | low | E | Height budget says: "Below the fold … the Premium card with "Continue with Premium"". The Premium card's top in Content is 24+36+24+100+24+374+12 = 594, which is under the 698 budget, so about 104 px of the Premium card is visible above the fold. The CTA itself is below it. The "upper ~466 px of the Free card" figure also wrongly subtracts the bottom padding (the correct figure is 698 − 208 = 490). | SKILL GAP (partly) | The budget text does not say whether Content's bottom padding counts in the visible area while scrolling. Add to "Visible height budget": "When estimating what is above the fold, count only the top padding; the bottom 24 is reached only at the end of the scroll." |
| 3 | low | B | `await setText(premiumCard, 'Period', '/ year');` This string is not in the brief. It is inferred from "Yearly" and is reasonable, but its format may not match the card's default Period copy. | SKILL GAP | keys.md Plan card row: list the default `Amount`/`Period` strings (e.g. "4 990 ₸" / "/ month"). In SKILL.md known gaps, add: "for Yearly set `Period` in the same format as the default, e.g. `/ year`". |
| 4 | low | E | `Type=Free, State=Current` keeps its built-in CTA (catalog: "the Current card keeps its own label"). keys.md does not say which Button Type/label the Current and Selected cards carry. If the Current card's CTA is also `Type=Primary`, the screen would show two Primary buttons, breaking "At most one Primary button". The builder could not verify this from the references. | SKILL GAP | keys.md Plan card row: state the nested Button's Type and default Label for each State. For example: "Default/Selected → Primary 'Start free'/'Get Premium'; Current → Secondary/Disabled 'Current plan'". If Current is Primary, add the rule "hide the Current card's Button". |
| 5 | low | D/E | `radioYearly.layoutSizingHorizontal = 'HUG';` keys.md says Radio may be HUG but does not say whether its `Label` text layer auto-resizes WIDTH. If it is fixed width, the longer label "Yearly · 39 900 ₸" could wrap or truncate inside a hugging Radio. | SKILL GAP | keys.md Radio row: add "Label text is `textAutoResize = 'WIDTH_AND_HEIGHT'`, so HUG grows with the label". If it is not, add: "set the Label layer's `textAutoResize = 'WIDTH_AND_HEIGHT'` after setting characters". |

## Skill improvement suggestions

1. **SKILL.md → Mobile screen anatomy → Visible height budget:** add "When you list what falls below the fold, measure each element's top offset inside Content (top padding 24 + preceding heights + gaps). An element whose top is under the budget is partly visible — say 'partly visible', not 'below the fold'. Do not subtract the bottom padding."
2. **references/keys.md → Plan card row:**
   - Add the nested CTA Button's `Type` and default `Label` for each `State` (Default / Selected / Current).
   - Add the default `Amount` and `Period` strings.
   - Then add to the SKILL.md Plans recipe: "If the Current card's CTA is Primary, hide it (`visible = false`) so the screen keeps exactly one Primary."
3. **SKILL.md → Plans recipe:** add "Optional, to bring the selected card and its CTA closer to the fold: none. Do not hide system Feature lists on your own; report 'main CTA below the fold' in the plan." This closes the question every builder faces. Alternatively, explicitly allow hiding `Features` on the Free `Current` card (the 296-height variant is already documented for Premium) and state which one is preferred.
4. **SKILL.md → "When the system has no component":** after the known-gaps list add "Do not repeat a known gap in 'Missing in system' just because it applies. List it only when the brief explicitly asks for that missing thing (e.g. 'sticky button', 'settings gear')." This reinforces the anatomy line the builder ignored.
5. **SKILL.md → Mobile screen anatomy → Content:** clarify the gap rule for a section that is only a list. Add: "A `Section /` that contains only a list (Radio rows, Plan cards) and no title uses the list gap `space/12`; a section with a title uses `space/16` between title and list, and the list inside keeps `space/12`." The current text ("Section gap `space/16`; list stacks use `space/12`") is ambiguous for title-less list sections. The builder picked 12, which is defensible.
6. **references/keys.md → Radio row:** state the Label text layer's `textAutoResize` mode so HUG-next-to-Badge is guaranteed not to wrap.
7. **SKILL.md → Rule 11:** add "Text derived directly from a brief value is allowed (e.g. `Period` '/ year' when the brief selects Yearly); state the derivation in the plan." This turns a judgment call into a rule.
