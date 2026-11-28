# Review — Home dashboard (r1/home.md)

Reviewed by reading only. Source of truth: qadam-design-system SKILL.md + references/keys.md, tokens.md, icons.md, changelog.md (v1.0.0). No Figma or MCP tools were called.

## Verdict — PASS

No high or medium defects. Every brief element is present, and the one element the system can't show (the flame icon) is listed under "Missing in system". All ids, variant values, style ids, variable ids and text-layer names match the references exactly. The script would run as written. The defects found are all low severity: polish, documentation accuracy, and places where the skill is ambiguous.

### Evidence summary

**A. Brief coverage**
- Greeting: `styledText('Greeting', 'Hi, Aigerim', 'Mobile/Heading/H1', ...)`
- Streak: `instanceOf('73:111', 'Tone=Warning')` + `'7-day streak'`
- Metrics side by side: `statsRow` HORIZONTAL with 2 × `74:504 Trend=Up`, values "1380"/"+40 this week" and "214"/"+32"
- Weekly goal: `instanceOf('73:143', 'Value=75')` + "Weekly goal"/"75%"
- Today's plan: H2 + 3 × `74:714` with `Done=On` ×1 and `Done=Off` ×2
- Hint: `instanceOf('74:762', 'Tone=Info')` with Title "Mock test unlocks on Saturday"
- The flame icon has no slot in Badge (keys.md: Badge text layers `Label` only). It is reported under "Missing in system".

**B. Skill rules**
- Frame setup: 390×844, bound to `layout/mobile-width/height`; fill `surface/subtle`; `clipsContent = true`; vertical auto-layout, padding 0, gap 0.
- Order: App bar `Type=Root` first (Home is a root screen), then Content (FILL×FILL, padding `layout/mobile-margin`/`space/24`), then Tab bar `Active=Home`. No Action area.
- Text and components: no Hover, no Top bar, no Back link, no desktop styles. H1 is used for the greeting on a Root screen and H2 for the section title, as the Text section says. Wide components (Task row 560, Alert 560, Progress 320, Stat card 280) are FILL inside the 358 column. The stat cards follow the catalog ("2 per row, each FILL, gap space/12").

**C. Reference accuracy**
- Components: 147:3078, 147:3059, 73:111, 74:504, 73:143, 74:714, 74:762
- Variables: VariableID:137:2907, 137:2893, 63:46/47/48, 147:2974/2975/2976
- Text styles: S:54908f…, S:685da7…
- Variant strings: `Type=Root`, `Active=Home`, `Tone=Warning`, `Trend=Up`, `Value=75`, `Done=On/Off`, `Tone=Info`
- Text layers: `Label`, `Value`, `Delta text`, `Title`, `Meta`, `Message`

All of these match keys.md and tokens.md exactly, including case.

**D. Plugin API**
- Fonts: loaded with exact strings (`'Semi Bold'`).
- Page and placement: `setCurrentPageAsync(page)` is used, and the frame is placed at `maxRight + 100`, not at (0,0).
- Paint binding: the `setBoundVariableForPaint` result is assigned to `fills`.
- FILL sizing: FILL is set only after `appendChild` into auto-layout parents (`appendFill`).
- Sizing APIs: `layoutSizing*` (children) and `*AxisSizingMode` (wrappers and the screen) are used correctly.
- TEXT properties: resolved via `k.split('#')[0]` with `type === 'TEXT'`, so the Progress bar's VARIANT prop `Value` is not hit by mistake.
- Output: no `figma.notify`; `return { screenId, createdNodeIds }`.

**E. Visual**
- Widths: no horizontal overflow; the greeting row is H1 FILL + hug badge inside 358.
- Vertical overflow: content is taller than the viewport and scrolls, which the skill allows ("Content scrolls"). See defect 1 for the miscounted height.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | E | Plan: "content ≈ 24 + 234 + 24 + **294** + 24 + 86 + 24 ≈ 710 … Alert bottom sits ~12 px under the fold". The Today's plan section is really 28 (H2) + 3×86 + 3×12 = **322**, so content ≈ **738** against a 698 viewport. About 40 px of the 86 px Alert is clipped in the static frame: the title is visible but the message is likely cut. The self-assessment understates this. | BUILDER ERROR (arithmetic). It is partly a SKILL GAP too: the skill says "Content scrolls" but doesn't say how to handle a static frame whose content is taller than 698. | SKILL.md › Mobile screen anatomy › Content: add "Viewport between bars is 698 (Root: 844 − 56 − 90) or 788 (Nested, no bottom area). If content is taller, keep the frame at 844 and let Content clip/scroll, and state in the plan which element crosses the fold. Don't change gaps or the frame height to make it fit." |
| 2 | low | B | Four hand-made frames are used: `layoutFrame('Overview' …)`, `'Greeting'`, `'Stats'`, `"Section / Today's plan"`. Cards and grouping says a `Card /` frame "is the only hand-made container allowed", and self-check item 2 lists only "system instance or a `Card /` frame / styled text". The builder's choice is reasonable, because the catalog requires a row for 2 Stat cards and the anatomy asks for 16 vs 24 gaps, but the skill text forbids it literally. | SKILL GAP (rule contradicts the catalog and anatomy) | SKILL.md › Cards and grouping: add "Transparent layout frames (no fill, stroke, radius or effects; padding 0; gap bound to `space/*`) are allowed only to arrange system instances, e.g. the Stat card row, a heading + badge row, or a section wrapper holding a 24 gap between sections and 16/12 inside. Name them `Row / <name>` or `Section / <name>`." Update self-check item 2 to match. |
| 3 | low | B | Self-check: "[ ] Exactly one Primary button per screen — intentionally zero". The skill rule is unconditional, but the anatomy gives root screens a Tab bar and no Action area, and the brief has no main action. The builder did the right thing and was open about it. | SKILL GAP (rule is wrong for root and dashboard screens) | SKILL.md › Self-check: change the item to "At most one Primary button per screen; exactly one when the screen has a main action (forms, nested screens, quiz 'Check'/'Next'). Root dashboards may have none." Mirror this in Catalog row 1. |
| 4 | low | A | `setText(alert, 'Message', "Finish this week's plan to take a full-length practice test.")` invents an unlock condition the brief doesn't state, which could mislead the product team. | SKILL GAP (no guidance for a one-line brief message going into a two-field component) | SKILL.md › Text: add "When the brief gives a single message line for a Title + Message component (Alert, Toast, Empty state), put the brief text in Title and write a neutral Message that adds no new product rules (e.g. 'You'll get a reminder that morning.'), or flag it as placeholder copy." |
| 5 | low | D | The screen frame is resized and its width/height bound **before** `screen.layoutMode = 'VERTICAL'` and the sizing modes are set to FIXED: `screen.resize(390, 844); screen.setBoundVariable('width', …); … screen.layoutMode = 'VERTICAL'; screen.primaryAxisSizingMode = 'FIXED'`. If the default primary sizing is AUTO when layoutMode turns on, the empty frame may hug and collapse for a moment, which could disturb the bound height. This is unlikely to break, but the order is fragile. | SKILL GAP (Build workflow step 3 doesn't give the order) | SKILL.md › Build workflow step 3: "Create frame → set `layoutMode` → set `primaryAxisSizingMode = counterAxisSizingMode = 'FIXED'` → `resize(390, 844)` → bind width/height/fill → append children." |
| 6 | low | A | "Missing in system" includes "Stat card with a custom delta caption — not missing per se". This isn't a missing item and adds noise. The Badge entry is also shaky: it says "There is no dedicated streak/'Highlight' Badge tone", yet tokens.md has `highlight/default · tint` for "streak" and `text/warning` for "Warning text, streak", so the skill itself is unclear about which tone a streak should use. | BUILDER ERROR (the noise entry); SKILL GAP (which tone means streak) | keys.md › Badge › Mobile column: add "Streak → `Tone=Warning` (no Highlight tone; no icon slot, so the flame can't be shown inside a Badge — report it as missing)." |
| 7 | low | E | The text node `greeting.name = 'Greeting'` has the same name as its parent row `layoutFrame('Greeting', …)`, which makes the layers ambiguous. | BUILDER ERROR | — |

## Skill improvement suggestions

1. **SKILL.md › Mobile screen anatomy › Content.** Add the viewport budget: "Visible content height: Root 698 (844 − 56 − 90), Nested with Action area ≈ 844 − 56 − (16 + 48 + 34 + 1) ≈ 689, Nested without a bottom area 788. Taller content clips and scrolls inside `Content` (`clipsContent = true`, `overflowDirection = 'VERTICAL'`). Say in the plan what crosses the fold."
2. **SKILL.md › Cards and grouping.** Explicitly allow transparent layout frames (no fill, stroke, radius or effect; padding 0; gap bound to `space/*`) for rows and sections. Rename self-check item 2 to "Every element is a system instance, a `Card /` frame, a transparent layout frame, or styled text."
3. **SKILL.md › Mobile screen anatomy › Content.** Replace "gap `space/16` between related items and `space/24` between sections" with a concrete recipe: "Content gap = `space/24` (between sections). Wrap each section in a transparent `Section / <name>` frame with gap `space/16` (or `space/12` for list items such as Task rows and Answer options)."
4. **SKILL.md › Self-check and Catalog.** Change "Exactly one Primary button per screen" to "At most one Primary; exactly one when the screen has a main action. Root dashboards may have none."
5. **SKILL.md › Build workflow step 3.** Give the exact order for the screen frame: layoutMode → FIXED sizing modes → resize → bind width/height/fill → append children.
6. **keys.md › Badge.** Note "no icon slot; streak = `Tone=Warning`". In tokens.md, make `highlight/*` say "Logo mark, flagged pill, streak icon" so it doesn't seem to compete with Badge tones.
7. **SKILL.md › Text.** Add a rule for filling a two-field component (Title + Message) from a one-line brief without inventing product rules.
8. **SKILL.md › Catalog.** Add a "Home dashboard" pattern row: "Greeting H1 + streak Badge row → Stat card row → Progress bar → `Today's plan` H2 + Task rows → Alert Info; Tab bar Active=Home; no Primary button." Future builders then won't have to work out the grouping themselves.
