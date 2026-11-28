# Review — Mobile / Home / Dashboard / Loading

## Verdict — PASS

No high or medium defects. Every brief element is present: the greeting "Hi, Aigerim" as loaded H1, the metrics row, the weekly goal and the Today's plan list as Skeletons, and the error Toast. All ids, variant names, variables and text styles match the references. The script follows the anatomy and the Plugin API rules. Only low-severity issues remain.

Verified, with evidence:
- A. Brief coverage:
  - Greeting: `await styledText(greeting, 'Hi, Aigerim', STYLE_H1, ...)`.
  - Metrics row: 2 × `variantOf('74:855', 'Type=Card')` in `Row / Stats`.
  - Weekly goal: `variantOf('74:855', 'Type=Line')`.
  - Today's plan: H2 plus 3 × Skeleton Card.
  - Toast: `variantOf('74:784', 'Tone=Error')` with Message set to the brief text.
  - Leaving out the streak Badge and the Alert from the Home recipe is correct under hard rule 11, because the brief does not mention them.
- B. Skill rules:
  - Top is `App bar (mobile)` `Type=Root` and bottom is `Tab bar` `Active=Home`. There is no Action area and no Primary button (catalog: "root dashboards may have none").
  - Loading uses Skeleton in the final layout (catalog row "Loading").
  - Toast is absolute, centered and 16 px above the Tab bar: `toast.y = 844 - 90 - 16 - toast.height`.
  - Content gap is `space/24`, section gap is `space/16`, and the list and stats gaps are `space/12`.
  - Text styles are mobile only (H1, H2), and the fill is `text/primary`.
  - Hand-made frames are transparent with no radius or stroke.
  - The screen frame is created in the exact order the anatomy gives.
- C. References:
  - Components: 147:3078, 147:3059, 74:855, 74:784 and page 0:1 all exist.
  - Variant strings `Type=Root`, `Active=Home`, `Type=Card`, `Type=Line`, `Tone=Error` match keys.md exactly.
  - Variables 137:2907, 137:2893, 147:2974/2975/2976, 63:46/47/48 match tokens.md.
  - Style ids for H1 and H2, including the trailing comma, match tokens.md.
  - Toast layers `Message` and `Action` match keys.md.
- D. Plugin API:
  - Fonts are loaded with `'Semi Bold'`, and `setCurrentPageAsync` is called.
  - Every `layoutSizing*` is set after `appendChild`.
  - The `setBoundVariableForPaint` result is used through `paint()`.
  - TEXT prop lookup uses `k.split('#')[0] === name && props[k].type === 'TEXT'`, with a findOne fallback and a `throw`.
  - Mixed fonts are handled.
  - There is no `figma.notify`, ids are returned, and the frame is placed at `maxRight + 200`, not (0,0).
  - `resize()` on the Skeletons only fixes the height that is wanted. Horizontal FILL is set afterwards.
- E. Visual:
  - Everything is FILL inside the 358 column, and the Toast has a guard: `if (toast.width > 358) throw`.
  - The order is greeting → stats → goal → plan, the same as the brief and the recipe.
  - No title appears twice.

## Defects

| # | severity | cat | evidence | cause | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | E | Plan line 40: "= **648** ≤ 698 … the last skeleton ends at y 704 … The Toast (y 690–738) … covers the lower 14 px of the third plan skeleton". The terms actually add up to 24+36+24+130+24+36+24+28+16+258+24 = **624**, so the last skeleton ends at y 680 and the Toast (690–738) does **not** overlap it. The plan states a wrong total and a false overlap. The screen itself is fine. | BUILDER ERROR (arithmetic) | — |
| 2 | low | A | `setText(toast, 'Message', 'Couldn’t refresh. Retrying…')` uses a typographic apostrophe (’). The brief has a straight `'`. The node name uses the straight one, so the two are inconsistent. This is acceptable typography, but it is not exactly the brief's text. | SKILL GAP (no rule on typographic punctuation) | Add to SKILL.md → Text: "Copy brief text verbatim; typographic quotes/apostrophes (’ “ ”) and the ellipsis character … are allowed — choose one and use it consistently in node names and characters." |
| 3 | low | E | `goalSk = variantOf('74:855', 'Type=Line'); goalSk.resize(goalSk.width, 36)`: a `Line` skeleton is stretched to 36 px to stand in for the whole Progress bar (label row plus track). It may read as a block rather than a line, and the Line variant's real height is not documented. | SKILL GAP (keys.md gives only the set size 320×40, not per-variant sizes or how to mirror composite components) | In keys.md Skeleton row, give per-variant default sizes (Line H, Card H), and in SKILL.md catalog "Loading" add: "Size each Skeleton to the height of the component it replaces (Stat card 130, Progress bar 36, Task row 86, Alert 86); use `Type=Card` for blocks ≥ 60 px tall, `Type=Line` for text lines and bars." |
| 4 | low | D | `const action = toast.findOne(n => n.name === 'Action'); action.visible = false;`. keys.md lists `Action` only as a "text layer". If it is a text inside a padded button frame, hiding only the text may leave empty padding or a gap in the Toast. This cannot be checked from the references. | SKILL GAP (Toast internals undocumented) | In keys.md Toast row, state the structure, e.g. "`Action` is a TEXT layer, direct child of the Toast auto-layout; hide it with `visible = false` when the brief gives no action (Toast hugs to message only)". If the structure is different, name the frame to hide instead. |

## Skill improvement suggestions

1. In SKILL.md, catalog row "Loading", add: "Mirror the final layout 1:1: one Skeleton per final component, resized to that component's height (Stat card 130, Progress bar 36, Task row 86). Keep loaded parts (e.g. the greeting) and the section titles that come from the brief as real text. Use 3 rows as the default placeholder count for lists."
2. In references/keys.md, Skeleton row: replace "320×40" with each variant's own default size and corner radius (e.g. "Line 320×16, Card 320×80"). Say that the height is set with `resize(w, h)` before FILL.
3. In references/keys.md, Toast row: document the internal structure (icon per Tone, `Message` wrap or no-wrap, `Action` layer type) and the rule "hide `Action` when the brief gives no action". Also give the max width / wrap behaviour, so builders know whether a long message can exceed 358.
4. In SKILL.md, "Visible height budget": add a worked example for the Home dashboard. Content = top pad 24 + sum of section heights + 24 × (sections − 1). The bottom pad is excluded, matching the existing note. This would have prevented the 624 vs 648 miscount.
5. In SKILL.md → Text, add the verbatim-copy / typographic-punctuation rule from defect 2.
6. In SKILL.md, Screen recipes: add a short "Loading / error variant of any screen" recipe. Keep the same top, bottom and section frames, swap data components for Skeletons, keep the brief's section titles, and put the error as a Toast `Tone=Error` absolute 16 px above the bottom bar (or an Alert `Tone=Error` in Content if the brief says "inline").
