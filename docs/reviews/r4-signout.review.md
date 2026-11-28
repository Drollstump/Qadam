# Review — Profile / Sign-out confirmation (mobile)

Candidate: /home/claude/tests/r4/signout.md
Source of truth: qadam-design-system SKILL.md v1.3.0, references/keys.md, references/tokens.md

## Verdict

PASS

I found no high or medium defects. Four low (polish) items are listed below.

### What was verified (evidence)

**A. Brief coverage.** Every brief element is in the script:
- Avatar "AS": `variantOf('73:97', 'Size=L')` + `setText(avatar, 'Initials', 'AS')`.
- Name: `styledText('Aigerim Sarsen', stH1, textPrimary)`.
- Email: `styledText('aigerim@mail.kz', stBodyS, textSecondary)`.
- Premium status label: `variantOf('73:111', 'Tone=Primary')` + `setText(badge, 'Label', 'Premium')`. The catalog says "Status label → Badge (Tone)".
- Sign out button: `variantOf('66:184', 'Type=Destructive, State=Default')` + Label "Sign out".
- Dialog: `variantOf('74:830', 'Type=Destructive')`, `setText(modal, 'Title', 'Sign out of Qadam?')`, `setText(modal, 'Body', "You'll need your email and password to sign in again.")`, and the nested Secondary button is set to "Cancel" and the Destructive one to "Sign out".
- There is no invented copy.

**B. Skill rules.**
- The screen frame is created in exactly the anatomy order (lines 143–151).
- The top is App bar `Type=Root` because Profile is a logged-in root. The bottom is only Tab bar `Active=Profile`, with no Action area.
- Content has FILL×FILL, `layout/mobile-margin` L/R, `space/24` top/bottom and gap, clip, and `overflowDirection = 'VERTICAL'`.
- Sections use gap `space/16`.
- This matches the Profile recipe: Avatar L, H1 name, Body/S email in `text/secondary`, a Badge, and `Section / Actions` with a Destructive FILL button.
- The Scrim follows the Dialogs snippet exactly. It is the last child, ABSOLUTE at 0,0, bound W/H, uses `surface/inverse` with paint opacity 0.6, is centered, and has margin padding. The Modal is FILL/HUG.
- Only mobile or shared text styles are used. There is no Hover state, Top bar, Back link or archived item.
- The one-Primary rule is met: there is no Primary button. The dialog's buttons count separately, per Dialogs.

**C. Reference accuracy.**
- Component ids match keys.md: 147:3078, 147:3059, 66:184, 73:97, 73:111, 74:830.
- Variable ids match tokens.md: 137:2907, 137:2909, 137:2893, 137:2894, 63:47, 63:48, 147:2974, 147:2975, 147:2976.
- Text-style ids match: H1 `S:54908f…,` and Body/S `S:e4ad21…,`.
- Variant names match case-sensitively: `Type=Root`, `Active=Profile`, `Size=L`, `Tone=Primary`, `Type=Destructive, State=Default`, `Type=Destructive`.
- Text layers and props match: `Initials`, `Label`, `Title`, `Body`.

**D. Plugin API.**
- Fonts are loaded with "Semi Bold" (with the space) before any text work, and `setCurrentPageAsync(page)` is called.
- `setBoundVariableForPaint` results are used in the fills arrays, with opacity on the paint.
- `layoutSizing*` is set only after `appendChild`. The `*AxisSizingMode` calls are used only on frames the script owns, before they are appended.
- TEXT props are resolved by `k.split('#')[0] === propName && type === 'TEXT'`, with a layer fallback, and the script throws if neither is found.
- Mixed fonts are handled. There is no `figma.notify`, and the script returns `{ screenId, createdNodeIds }`. The frame is placed at max right + 200, y 0, never at (0,0).

**E. Visual.**
- Nothing in Content is wider than 358: texts and the Button are FILL, Avatar is 64, the Badge hugs. The Modal is FILL inside a Scrim with 16 + 16 padding, so it is 358.
- The height budget is correct: 24 + 200 + 24 + 48 = 296 against 698.
- There is no duplicated title and the order is correct.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | D | Lines 141–142 compute `maxX`, which is never used. Line 152 sets `screen.x = page.children.length > 1 ? maxX + 200 : 200; // page.children now includes screen itself`, and lines 157–161 then overwrite it ("fix placement"). The final x is correct, but the first two steps are dead code. | SKILL GAP (partly) | The anatomy gives only the formula `x = max(child.x + child.width) + 200`, with no code, and does not say that `createFrame()` already appends the frame to the page. Add a snippet: "Compute the placement **before** `figma.createFrame()`: `const others = page.children; const x = others.length ? Math.max(...others.map(c => c.x + c.width)) + 200 : 200;`, then set `screen.x = x; screen.y = 0;`." |
| 2 | low | B | `layoutFrame()` sets `f.cornerRadius = 0;` (line 123), but self-check line 287 says "No radii are set on hand-made frames". Hard rule 3 lists raw 0 as an exception only for padding and gap. Visually this is harmless because 0 is the default. | SKILL GAP | In Hard rule 3, change the exception to: "*Only exception:* a padding, gap or corner radius of **0** stays raw; transparent layout frames keep the default radius 0 (do not set it)." |
| 3 | low | B | "Missing in system: none … The Modal's built-in `Close` icon in `Head` is kept…". The explanation sits under "Missing in system", but the skill says that section "lists only what you could not build with system parts — rules you satisfied … belong in the plan". | SKILL GAP | Dialogs does not say what to do with the `Close` icon when the brief does not mention it, so builders hedge. Add to Dialogs: "The `Close` icon in `Head` is part of the component. Keep it visible; it is not invented content and is not reported." |
| 4 | low | E | "The Modal (≈ 232 px, HUG)". 232 is the height at the default width of 480. At 358 the Title and Body wrap more, so the Modal will probably be a little taller. It is still centered and fits easily in 844, so nothing breaks. | SKILL GAP | Modal in keys.md lists only 480×232. Add "≈ 256 tall at 358 wide with a two-line Body; HUG absorbs it", or the measured value. |

## Skill improvement suggestions

1. **SKILL.md › Mobile screen anatomy, after "Place it to the right of everything…":** add a 3-line placement snippet that reads `page.children` *before* `figma.createFrame()`. Note that `createFrame()` appends the frame to the current page immediately.
2. **SKILL.md › Hard rules › 3:** extend the "0 stays raw" exception to corner radius. Say that transparent layout frames should leave `cornerRadius` untouched rather than set it.
3. **SKILL.md › Dialogs:** add "Keep the Modal's `Close` icon visible; do not report it under Missing in system."
4. **SKILL.md › Dialogs:** add a vetted helper for the nested buttons, since every builder writes its own: `const btns = modal.findAll(n => n.type === 'INSTANCE' && n.componentProperties.Type); const cancel = btns.find(b => b.componentProperties.Type.value === 'Secondary');` and then set `Label` via the `name#id` key.
5. **references/keys.md › Modal:** state the approximate HUG height at FILL 358 (Title one line, Body two lines) so height budgets are not based on the 480-wide default. Also state explicitly that `Title` and `Body` are TEXT **layers** and not component properties. Today "`Body` (FILL+HEIGHT)" can be read as a frame name.
6. **SKILL.md › Dialogs snippet:** `figma.createAutoLayout(...)` is the only helper in the skill that is not a long-standing Plugin API call. Add a one-line fallback (`figma.createFrame()` + `layoutMode = 'VERTICAL'`, `fills = []`) in case the runtime lacks it, so builders do not fail on older plugin runtimes.
