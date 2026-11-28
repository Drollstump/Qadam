# Review — Mobile / Onboarding / Welcome / Default (r7)

## Verdict — PASS

No high or medium defects. Three low-severity items, all traced to under-specified skill text.

### What was checked (evidence)

**A. Brief coverage — complete.**
- Logo: `const logoComp = await getComponent('65:214');` → appended first in Content.
- Heading: `styledText(intro, 'Heading', "Let's build your SAT plan", stH1, textPrimary, 'CENTER')`.
- Text: `styledText(intro, 'Body', "Answer 4 quick questions and we'll create a study plan for you.", stBody, textSecondary, 'CENTER')`.
- Main button: `getComponent('66:184', 'Type=Primary, State=Default')` + `setTextProp(primary, 'Label', 'Get started')`.
- Low-emphasis button: `getComponent('66:184', 'Type=Text, State=Default')` + `setTextProp(later, 'Label', "I'll do it later")`. This matches the catalog ("`Type=Text` for low emphasis").
- "Step 1 of 5": `getComponent('73:460', 'Step=1')`. The label is built into the component, so no copy was invented.
- "No back step": there is no App bar, as the anatomy requires for pre-login without a back step. "Missing in system: none" is correct.

**B. Skill rules — met.**
- The screen frame is built in the exact anatomy order (lines 147–157): FIXED/FIXED, `resize(390, 844)`, width/height bound, fill `surface/subtle`, `clipsContent`, `itemSpacing = 0`.
- Content: FILL×FILL, L/R `layout/mobile-margin`, top/bottom `space/24`, gap `space/24`, `clipsContent`, `overflowDirection = 'VERTICAL'`.
- `Section / Intro` is transparent (`fills = []`, `strokes = []`, radius 0, padding 0) with gap `space/16`. Allowed hand-made frame.
- Action area: fill `surface/default`, stroke `border/subtle` INSIDE with top 1 and others 0, L/R margin, top `space/16`, bottom `layout/home-indicator`, gap `space/8`. It has Primary plus one Text button, both FILL.
- One Primary; no Tab bar; no Hover, Top bar, Back link, archived parts or icons.
- Text styles are `Mobile/Heading/H1` (centered, under the logo, per the Text section) and `Mobile/Body/M`. Colors are `text/primary` and `text/secondary`.
- The height budget (two buttons ≈ 689; Content ≈ 282) is consistent with the skill's numbers.

**C. Reference accuracy — all exact.**
- Variables: 137:2907, 137:2906, 137:2931, 137:2893, 137:2894, 147:2974, 147:2975, 147:2976, 149:2892, 63:45, 63:47, 63:48. All match tokens.md names.
- Styles: `S:54908f57…99efe92,` and `S:bd515783…c5e81313,`, including the trailing comma exactly as in tokens.md.
- Components: 66:184, 73:460, 65:214. Variant strings `Type=Primary, State=Default`, `Type=Text, State=Default` and `Step=1` match keys.md, case included. The TEXT prop `Label` is resolved via `k.split('#')[0] === propName && … .type === 'TEXT'`.

**D. Plugin API — would run.**
- Fonts are loaded with exact strings (`'Semi Bold'`) before any text edit.
- `setCurrentPageAsync(page)` is used.
- `setBoundVariableForPaint` results are used as the fill (`t.fills = [paint(colorVar)]`).
- Every `layoutSizing*` is set after `appendChild` (content, intro, texts, stepper, actions, buttons). `*AxisSizingMode` appears only on the screen.
- The x position is computed before the screen is created, so the new frame does not count itself. The frame is never at (0,0).
- No `figma.notify`. All ids are returned. Missing nodes, variants and props `throw`.

**E. Visual soundness — fine.**
- Everything in Content is ≤ 358: texts and Stepper are FILL, and the Logo is 135.
- There is one title (no App bar, so no duplication). Order is Logo → H1 → body → Stepper. The bottom is the Action area only, and everything is above the fold.

## Defects

| # | severity | category | evidence | cause | concrete fix to the skill text |
|---|---|---|---|---|---|
| 1 | low | B/E | `// Stepper, Step=1 …` `content.appendChild(stepper);` comes after `Section / Intro`, so the progress indicator sits at the bottom of Content. In the only onboarding recipe it is the first Content element ("App bar Nested → Stepper → question H1"). | SKILL GAP: the "pre-login without back step" bullet and the recipes never say whether a step-1 welcome screen shows the Stepper, or where it goes. | In SKILL.md "Mobile screen anatomy → 1. Top", pre-login *without* back step, add: "If the brief says this is step 1 of a multi-step onboarding, place Stepper `Step=1` (FILL) as the first element of Content above the Logo (or omit it — pick one and state it)." Add a matching "Onboarding welcome (step 1, no back step)" recipe. |
| 2 | low | B | `content.counterAxisAlignItems = 'CENTER';` is used to center the Logo. This works here because every other child is FILL, but the anatomy does not specify it, so another builder might wrap the logo in a `Row /` instead. | SKILL GAP: "`Logo / Qadam` centered at the top of Content" does not say how to center it. | In the Content spec, add: "Pre-login: center the Logo with `Content.counterAxisAlignItems = 'CENTER'` (all other children FILL), or put it in a `Row / Logo` with `primaryAxisAlignItems = 'CENTER'`." |
| 3 | low | B | The plan derives "two buttons ≈ 689" itself. The skill gives only "pre-login with Action area ≈ 745", which implicitly assumes one button. | SKILL GAP (minor): the pre-login budget is given only for one button. | In "Visible height budget", change to: "pre-login with Action area ≈ 745 (one button), ≈ 689 (two buttons)". |

## Skill improvement suggestions

1. SKILL.md, Mobile screen anatomy → Top → pre-login *without* back step: add one sentence on whether a Stepper `Step=1` is shown on a welcome/step-1 screen and its position, e.g. "first child of Content, above the Logo".
2. SKILL.md, Screen recipes: add **"Onboarding welcome (pre-login, step 1, no back step)"**: Content = [Stepper `Step=1`] → `Logo / Qadam` centered → `Section / Intro` (H1 centered, `Mobile/Body/M` `text/secondary` centered, gap `space/16`) → Action area: Primary + Button `Type=Text`.
3. SKILL.md, Content spec: state the centering method for the pre-login Logo (`counterAxisAlignItems = 'CENTER'` on Content, all other children FILL).
4. SKILL.md, Visible height budget: give pre-login values for both one button (≈ 745) and two buttons (≈ 689).
5. SKILL.md, Text: add "Pre-login centered intro text under the H1 is `Mobile/Body/M`, `text/secondary`, `textAlignHorizontal = 'CENTER'`, FILL + HEIGHT". The builder inferred this correctly, but the skill leaves it implicit.
