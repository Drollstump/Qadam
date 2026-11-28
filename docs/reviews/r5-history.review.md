# Review — Practice history, empty state (mobile)

Candidate: /home/claude/tests/r5/history.md
Skill: qadam-design-system v1.3.1 (SKILL.md, references/keys.md, references/tokens.md)

## Verdict — PASS

No high or medium defects. The script should run. Every id, variant name and variable matches the references exactly, and every brief element is on screen. The only findings are low-severity, and most come from places where the skill is ambiguous or leaves information out.

### What was verified (evidence)

**A. Brief coverage**
- Nested screen opened from Profile: line 149 `variantInstance('147:3078', 'Type=Nested')` and the Title is set to "Practice history" (line 155). There is no Tab bar.
- Filter "All" / "Math" / "Reading & Writing" with All active: lines 186-190 use `{ label: 'All', state: 'Selected' }`, then Default, Default.
- "No practice history yet": line 208 `setText(empty, 'Title', 'No practice history yet')`.
- "Start practice": line 223 `setText(cta, 'Label', 'Start practice')`.

**B. Skill rules**
- Top: App bar Nested for a screen opened from another (anatomy 1). The title is not repeated as a heading (Text rule).
- Bottom: none. The only action is the Empty state's built-in CTA, so the screen has exactly one Primary (lines 220-222 force `Type=Primary`, `State=Default`). This is not Tab bar + Action area together.
- Content: VERTICAL, FILL × FILL, `layout/mobile-margin` L/R, `space/24` top/bottom/gap, clip, `overflowDirection = 'VERTICAL'` (lines 160-170). Matches anatomy 2.
- Rule 7: Empty state (480 wide) is appended and then `layoutSizingHorizontal = 'FILL'` (lines 204-205). The chip row is FILL + WRAP.
- Rule 8: chips (42) sit in a `Row / Filter` with `minHeight` bound to `size/touch-min` and `counterAxisSpacing` set to `space/4` (lines 180-181). Both are allowed by rule 8, third bullet.
- Rule 5: no `State=Hover` is used. Rule 10: no archived components or icons are used.
- Rule 11: Description is hidden because the brief gives none (line 212). No text was invented.
- Allowed frames: `Content` and `Row / Filter` are transparent. `transparentFrame()` sets fills/strokes to [] and padding to 0, and gaps are bound to `space/*`.
- Screen frame is created in the exact anatomy order (lines 135-143). Placement is `max(x+width)+200`, `y = 0`, or 200 on an empty page (lines 129-132). It is never at (0,0).

**C. Reference accuracy** (all exact matches)
- Components: App bar 147:3078 (`Type=Nested`), Chip 68:206 (`State=Selected`, `State=Default`), Empty state 74:831 (no variants; the script handles COMPONENT and COMPONENT_SET).
- Variables: surface/subtle 137:2907, layout/mobile-width 147:2974, layout/mobile-height 147:2975, layout/mobile-margin 147:2976, space/24 63:48, space/8 63:45, space/4 63:44, size/touch-min 137:3033. All carry the `VariableID:` prefix.
- Text layers and props: App bar TEXT prop `Title`; Chip `Label`; Empty state `Title`, `Description`, button `Label`.

**D. Plugin API**
- Inter Regular, Medium, "Semi Bold" and Bold are loaded up front, and `loadFontsOf` handles `figma.mixed` (lines 96-104).
- `setCurrentPageAsync(page)` is called (line 59).
- `setBoundVariableForPaint` result is used as the paint (lines 78-81, 141).
- `layoutSizing*` is set only after `appendChild` into an auto-layout parent (lines 150-151, 161-163, 175-178, 204-206). `*AxisSizingMode` is used only on the screen frame before `resize`.
- TEXT prop keys are resolved by name before `#` and `type === 'TEXT'` (line 107). Variant props on the nested Button use the plain `Type`/`State` keys (lines 220-222), which is correct.
- `layoutWrap = 'WRAP'` is set before `counterAxisSpacing` is bound (lines 176, 180). `counterAxisSpacing` and `minHeight` are bindable fields.
- Missing nodes cause a `throw` (lines 58, 66, 86, 93, 114, 154, 202, 211). There is no `figma.notify`. Ids are returned (line 236).

**E. Visual**
- Chip widths come to about 321 px, under 358, so nothing is cut off. Height is about 24 + 44 + 24 + ≤346 ≈ 438, under the 788 visible (844 − 56 App bar), so everything is above the fold.
- There is one title (the App bar), and the order is filter → empty state (filters above the list).

## Defects

| # | severity | cat | evidence | cause | concrete fix to the skill text |
|---|---|---|---|---|---|
| 1 | low | B | Line 27-29: "Used a single-select **Chip** row rather than `Tab ×3 FILL`". The catalog routes "Switch views on one screen" to Tab ×N FILL, and Known gaps says "no segmented control (Radio stack or Tabs)". The builder picked a Chip row under "One of 2–5 short options". The choice is defensible (Tab FILL ≈ 119 px each risks truncating "Reading & Writing"), but the skill gives three different routes for a "filter switch". | SKILL GAP | Add a catalog row: "List filter / filter switch (All · Math · …) → Chip wrap row in `Row / Filter`, one `State=Selected`, `itemSpacing` `space/8`, `minHeight` `size/touch-min`; use Tabs only when every label fits in (358 − gaps)/N". Change Known gaps to "no segmented control (Chip row for filters, Tabs for view switching, Radio stack for form choices)". |
| 2 | low | B | Line 5-7 and line 24: "no Action area (bottom = none)", and the main action is the Empty state CTA. Anatomy 3 says "Action area on screens with a main action". The only built-in-CTA exception the skill names is for root screens (Plan card). The builder's choice is right (it avoids two Primaries), but the skill does not say so for nested or empty-state screens. | SKILL GAP | Add to anatomy 3: "If the only main action is the CTA built into Empty state (or another component), bottom = none on nested screens. Do not add an Action area duplicating it; set the nested Button to `Type=Primary`." |
| 3 | low | C | Lines 214-228: the builder had to discover the Empty state's nested Button by searching for an INSTANCE with a `Label` property, then force `Type=Primary` "if needed", with a fallback branch. keys.md row for Empty state (74:831) gives only "`Title`, `Description`, button `Label`". It gives no nested Button Type/State default, no internal sizing (does Title wrap at FILL 358? is the button HUG or FILL?), no height with Description hidden, and no mention of an icon/illustration. | SKILL GAP | In keys.md, extend the Empty state row: nested Button default `Type=…, State=Default`, label default text, whether Title/Description are FILL + HEIGHT, the button's sizing, the height with Description hidden, and any icon slot. Do the same for its `Label` being a TEXT prop on the nested Button. |
| 4 | low | A | Line 43-44: "Missing in system: none … (Note: there is no segmented control …)". The skill lists "no segmented control" as a known gap, but line 300 says Missing lists "only what you could not build with system parts". It is unclear whether a substituted pattern should be listed. The note in parentheses is reasonable, but reviewers may expect an entry. | SKILL GAP | Add to "When the system has no component": "A known gap that you replaced with the documented substitute (e.g. segmented control → Chips/Tabs) goes as one line in Missing in system: '<gap> — used <substitute>'." |
| 5 | low | B | Lines 175 and 204: `Row / Filter` and the Empty state sit directly in Content with gap `space/24`. The anatomy says sections go in `Section / <name>` with gap `space/16`, and a single-child section may sit in Content. Filter and its (empty) list are arguably one section, so 16 between them would read tighter. It is not a rule violation. | SKILL GAP | Add to anatomy 2: "A filter row and the list (or Empty state) it filters form one `Section / <list name>` (gap `space/16`)", or state explicitly that they are separate Content children (gap 24). |

## Skill improvement suggestions

1. SKILL.md, Catalog table: add a row "List filter (All / subject …) → Chip wrap row `Row / Filter`, first chip `State=Selected`, gap `space/8`, `minHeight` `size/touch-min`". Next to the "Switch views" Tab row, add: "only if each label fits in (358 − (N−1)·gap)/N px at Label/M + 24 px padding; otherwise use Chips".
2. SKILL.md, "When the system has no component" → Known gaps: replace "no segmented control (Radio stack or Tabs)" with "no segmented control (filters → Chip row; view switch → Tabs; form choice → Radio stack)".
3. SKILL.md, Mobile screen anatomy item 3: add the bullet "Nested screen whose only action is a component's built-in CTA (Empty state, Plan card) → bottom = none. That CTA is the single Primary (set nested Button `Type=Primary`). Never repeat it in an Action area."
4. references/keys.md, Empty state row: document the nested Button (default Type/State/Label text, HUG or FILL), whether `Title`/`Description` wrap (FILL + HEIGHT), the height with Description hidden, and any icon/illustration layer and its icon id.
5. SKILL.md, Screen recipes: add an "Empty list (nested)" recipe: "App bar Nested (Title = screen name) → optional `Section / <list>` with `Row / Filter` (Chips) + Empty state FILL/HUG (Title from brief, Description hidden if not given, CTA = brief's action as Primary) → bottom none."
6. SKILL.md, line 300 ("Missing in system" lists only …): add "a known gap that you covered with its documented substitute is listed as one line '<gap> — used <substitute>'", so outputs are consistent.
7. SKILL.md, Visible height budget: add "Nested without Action area = 844 − 56 = **788**" to the list of budgets. The builder had to derive it.
