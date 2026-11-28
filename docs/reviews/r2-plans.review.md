# Review — Mobile / Plans / Choose plan (r2)

Reviewed by reading only: SKILL.md v1.1.0, references/keys.md, tokens.md, changelog.md, and the candidate `/home/claude/tests/r2/plans.md`.

## Verdict

**FAIL** (no high-severity defects, but 2 medium).

Summary of what passes:
- **A. Brief coverage:** every brief element is present. Title (l.212), Monthly and Yearly radios with prices (l.252–253), Yearly selected, Badge "Save 33%" (l.253), Free `State=Current` (l.277), Premium `State=Selected` (l.268), Primary "Continue with Premium" (l.295) and Text "Restore purchase" (l.301). The prices add up: 4 990 × 12 = 59 880, and 39 900 / 59 880 is about 0.67, so "save 33%" is right.
- **C. References:** every id is copied exactly from the references.
  - Variables: 137:2907, 137:2893, 63:45, 63:46, 63:48, 147:2974, 147:2975, 147:2976, 137:3033.
  - H1 style id `S:54908f57…92,`.
  - Components: 147:3078, 147:3059, 68:105, 73:111, 74:696, 66:184.
  - Every variant name matches keys.md, case included (`Selected=On, State=Default`, `Type=Premium, State=Selected`, `Type=Free, State=Current`, `Active=Plans`, `Tone=Success`, `Type=Text, State=Default`).
- **D. Plugin API:** the script should run.
  - The four Inter fonts are loaded with `'Semi Bold'` spelled correctly (l.66–69), and `setCurrentPageAsync` is called (l.73).
  - The result of `setBoundVariableForPaint` is assigned to `fills` through `paint()` (l.91–92, 176, 213).
  - `layoutSizing*` is set only after `appendChild` everywhere.
  - TEXT property keys are resolved by name before `#` and `type === 'TEXT'` (l.118–125). Mixed fonts are loaded before text is changed (l.127–134).
  - There is no `figma.notify`. The ids are returned (l.311), and x is set to maxRight + 200 (l.179).
- **B. Rules:**
  - The screen frame follows the exact order in the anatomy (l.170–178).
  - Top is App bar `Type=Root` and bottom is Tab bar `Active=Plans`.
  - Content padding and gap are 24, and the list stacks use `space/12`.
  - There is one Primary button, nothing uses Hover, the title is H1, nothing is hand-drawn and all fills use Theme roles.

## Defects

| # | severity | cat | evidence | cause | concrete fix to the skill text |
|---|---|---|---|---|---|
| 1 | medium | B / E | l.286 `// Section / Actions (in Content: root screen keeps the Tab bar)`. The Plan says "~1120 vs 698 budget … 'Continue with Premium' and 'Restore purchase' [below the fold]". The catalog says the main action goes "FILL, in Action area". The anatomy says "Action area on screens with a main action" and also "Never Tab bar + Action area together". The budget rule says "the brief's key element … must be above the fold". | **SKILL GAP.** The skill contradicts itself for a root screen that has a main action (Plans). Every option breaks one rule. The builder chose one, explained it and left the self-check box unticked, which is correct behaviour. | Add a rule to the anatomy under Bottom, like the one in suggestion 1: one fixed choice for root screens that have a main action, plus a Plans recipe. |
| 2 | medium | C / B (rule 11) | l.261–265 `card.findAll((n) => /feature/i.test(n.name)).forEach(... visible = false)`. keys.md lists the Plan card text layers only as "`Plan name`, `Amount`, `Period`, feature lines", without exact layer names. If the layers are not named "*feature*", the placeholder feature text stays visible, which is invented content (Hard rule 11). The builder cannot verify this. The height estimate (374 per card) has the same problem: it is unknown how tall the card is once the lines are hidden. | **SKILL GAP.** The reference does not give the layer names. | In keys.md, Plan card row: list the exact feature-line layer names (or the name of their container), the default placeholder texts, whether the card has a built-in button or "Current plan" label, and its height with the feature lines hidden. |
| 3 | low | E | l.238–246: the Radio is set to `FILL` (l.239), then the Badge is appended after it in the same row. The Badge ends up at the far right edge (x ≈ 358), not next to the "Yearly" label as the brief asks ("a 'Save 33%' label next to Yearly"). | **SKILL GAP** (minor). Nothing says how to put a Badge next to a control label. The builder could have left the Radio at HUG. | In the catalog or Text section, add: "Badge next to a Radio/Checkbox label: put both in a `Row / <name>`, leave the control at HUG (not FILL), gap `space/8`, center-aligned." |
| 4 | low | B (rule 8) | l.231 `row.setBoundVariable('minHeight', touchMin)`. The Radio instance itself stays 28 tall inside the 44 px row, so only the transparent row reaches 44. | **SKILL GAP.** The skill says "row ≥ 44 tall" only for Checkbox and gives no rule for Radio. | In keys.md, Radio and Switch rows: add "row ≥ 44 tall: give the instance `minHeight` bound to `size/touch-min` (or wrap it in a 44-high Row with the instance set to `layoutSizingVertical = 'FILL'`)". |
| 5 | low | A / E | Plan l.29: Premium is placed before Free, the reverse of the brief's order ("Free (current plan) and Premium (selected)"). The builder gave a reason (keep the selected card above the fold). | **SKILL GAP** (minor). There is no rule on ordering plan cards. | Add to the catalog row "Subscription option": "Plan cards in the brief's order; if a card has to move up because of the fold, say so in the plan." |
| 6 | low | D | l.295, 301: the `setTextProp(primary, 'Label', …)` result is ignored. If the TEXT property is not found, the Button keeps its default label and nothing reports it. (The Radio, Badge and Plan card calls go through `setLayerText`, which has a fallback.) | **BUILDER ERROR** (robustness). The skill's step 3 describes both paths. | — |
| 7 | low | A | l.273 Period `"/ year"`. This restates the brief's "Yearly" and is fine, but the Premium card does not react to the Monthly/Yearly choice. The builder reported this correctly under Missing in system. | **SKILL GAP** (system gap, reported). | Add to the "Known gaps" list in SKILL.md: "Plan card has no billing-period variant; set Amount/Period by hand to the selected period." |

## Skill improvement suggestions

1. **SKILL.md › Mobile screen anatomy › 3. Bottom:** add "Root screen with a main action (e.g. Plans): keep the Tab bar. Put the Primary (and at most one Text/Secondary) in a `Section / Actions` placed **directly after the key choice**, so the Primary falls inside the 698 budget. Never add an Action area above the Tab bar. Report 'no sticky action above Tab bar' under Missing in system." (Or pick the opposite rule: Plans counts as a focus screen with Action area and no Tab bar. Either is fine, but there must be one rule.)
2. **SKILL.md › Catalog › Main action:** change "FILL, in Action area" to "FILL, in Action area (on root screens with a Tab bar, see anatomy rule for root + main action)".
3. **SKILL.md › Screen recipes:** add a **Plans (root)** recipe. App bar Root → H1 → `Section / Billing period` (Radio stack gap `space/12`, Badge next to the selected period's label) → `Section / Plans` (Plan cards gap `space/12`) → actions, as in suggestion 1. Tab bar `Active=Plans`. Include a height estimate.
4. **references/keys.md › Plan card:** give the exact feature-line layer names, the placeholder texts, any built-in button or label, and the height with feature lines hidden. Also say whether Amount/Period are TEXT props or plain layers.
5. **references/keys.md › Radio / Switch:** add the "row ≥ 44" rule and say exactly how to get it (minHeight bound to `size/touch-min` on the instance or its row).
6. **SKILL.md › Catalog:** add a row "Billing period (Monthly/Yearly) → Radio stack, or Tab ×2 in `Row / Tabs` if it must be one line; savings label = Badge `Tone=Success`, not inside the Radio label". This removes the guesswork about a segmented control.
7. **SKILL.md › Build workflow step 3:** add "Check the boolean result of every text set (property or layer). If it is false, add the layer to the 'Missing in system' list instead of failing silently."
8. **SKILL.md › When the system has no component › Known gaps:** add "no sticky action above Tab bar" and "Plan card has no Monthly/Yearly variant".
