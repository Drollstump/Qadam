# Review — r4 / Mobile practice results (Math set)

Skill: qadam-design-system v1.3.0. Candidate: /home/claude/tests/r4/results.md. Reviewed by reading only (no Figma calls).

## Verdict — PASS

No high or medium defects found. Four low-severity polish / semantics issues follow, and three of them come from gaps in the skill.

### What was verified (evidence)

A. Brief coverage
- Score "8 / 10": `styledText('Score', '8 / 10', STYLE_DISPLAY, textPrimary)`. It uses Mobile/Display, which tokens.md describes as "big score numbers".
- Status "Great job" in success style: `variantOf('73:111', { Tone: 'Success' })` + `setText(statusBadge, 'Label', 'Great job')`. This matches the catalog row "Status label → Badge (Tone)".
- Metrics: two Stat cards `74:504` in `Row / Stats` (gap `space12`, each FILL), with `Label`/`Value`/`Delta text` = Accuracy/80%/+10% and Time/11 min/−2 min.
- Question review 1–10: `const incorrect = new Set([4, 9]);` sets `State: incorrect.has(n) ? 'Incorrect' : 'Correct'`. 4 and 9 are Incorrect and the rest are Correct, which is right.
- Buttons: Primary "Review mistakes" and Secondary "Back to practice", both FILL, in the Action area.

B. Skill rules
- Top: App bar `Type=Nested` (results is listed under "Any screen opened from another (question, results, …)"). Bottom: Action area only, with no Tab bar.
- Screen frame is built in the prescribed order (lines 165–175). Placement is `max(c.x + c.width) + 200`, y = 0, and the default is x = 200, never (0,0).
- Content has FILL×FILL, padding `margin`/`space24`, gap `space24`, clipsContent, and overflowDirection VERTICAL.
- Action area has fill `surface/default`, a top-only INSIDE stroke `border/subtle`, padding `margin`/`space16`/`homeIndicator`, gap `space8`, one Primary and one Secondary.
- Pills: each sits in its own `Hit / Q<n>` 44×44 frame bound to `size/touch-min`. The container is WRAP with `itemSpacing` and `counterAxisSpacing` set to `space4` and FILL width, so the layout is 7 + 3 = 332 ≤ 358.
- Results states follow the recipe: "`Correct`/`Incorrect` pills are for review / results screens".
- No hex values, no Primitives and no hand radii. Raw values are only 0. Every free text uses a mobile style (Display, H2). There is no Hover, Top bar, Back link, archived component or icon.
- The title is not repeated in Content. The H2 "Question review" is a section title, and the wording comes from the brief.
- Height: 24 + 88 + 24 + 130 + 24 + 136 = 426 ≤ 633 (budget with two buttons), so everything is above the fold.

C. Reference accuracy. All of these ids match keys.md / tokens.md exactly:
- Components: 147:3078, 73:111, 74:504, 73:474, 66:184.
- Variants: Type Nested; Tone Success; Trend Up/Down; State Correct/Incorrect; Type Primary/Secondary, State Default.
- Variables: 137:2907/2906/2931/2893; 63:44–48; 147:2974/2975/2976; 149:2892; 137:3033.
- Styles: Mobile/Display `S:49b0…163,` and Mobile/Heading/H2 `S:685d…0e0,`.
- Text names: Title, Label, Value, Delta text, Number.

D. Plugin API
- Fonts are loaded first with "Semi Bold" spelled correctly. `setCurrentPageAsync` is called. `getVariableByIdAsync` is checked and throws if missing.
- `setBoundVariableForPaint` results are assigned into `fills`/`strokes`.
- `layoutSizing*` is set only after `appendChild`. The `*AxisSizingMode` properties are used only on non-child frames and before resize.
- TEXT props are resolved by `k.split('#')[0] === name && props[k].type === 'TEXT'`, with a fallback to the layer and a throw if neither exists. Mixed fonts are handled.
- There is no `figma.notify`, and `{ screenId, createdNodeIds }` is returned.

## Defects

| # | severity | category | evidence | SKILL GAP or BUILDER ERROR | concrete fix to the skill text (if SKILL GAP) |
|---|---|---|---|---|---|
| 1 | low | A/B | `await setText(appBar, 'Title', 'Results');` — "Results" is not in the brief, and the brief's "Math set" context appears nowhere on screen (only in the frame name `Math results`). Rule 11 says "Use only text from the brief"; the SAT question recipe uses the set name ("Math practice") as the title. | SKILL GAP | Add a Results recipe: "App bar Nested, Title = set name from the brief + 'results' (e.g. 'Math results'), or the set name alone if no screen name is given." |
| 2 | low | E/A | `variantOf('74:504', { Trend: 'Down' })` for "Time 11 min, −2 min". The time went down, which is an improvement, but `Down` is probably styled as negative (red). The screen would then show a good result as a bad one. The builder reported this under Missing in system. | SKILL GAP | In keys.md Stat card row, describe what each Trend looks like (arrow + color) and add: "Trend follows meaning, not sign: a decrease that is an improvement (time, errors) → `Trend=Up` with the brief's '−' delta text; report 'no lower-is-better variant'." |
| 3 | low | E | Stat cards are 280 wide by default and FILL to about 173 each (`statAccuracy.layoutSizingHorizontal = 'FILL'`). keys.md does not say whether Label/Value/Delta text wrap or truncate at that width, so "11 min" + "−2 min" could clip. The builder's estimate assumed a fixed height of 130. | SKILL GAP | keys.md Stat card: give the minimum safe width and the text resize mode of `Value`/`Delta text`, and confirm that the height stays 130 when two cards share a 358 row. |
| 4 | low | B | `secScore` uses a raw `counterAxisAlignItems = 'CENTER'` on the score block, while the Stats and Review sections below are left-aligned. The page mixes a centered hero with left-aligned sections, and no rule covers this. | SKILL GAP (minor) | Add to Text/anatomy: "A results/hero score block (Display number + status Badge) is centered in `Section / Score`; the sections below stay left-aligned." This makes the builder's choice the documented pattern. |

No BUILDER ERRORs were found.

## Skill improvement suggestions

1. SKILL.md › Screen recipes: add a **Practice results (nested)** recipe:
   - App bar Nested, Title = "<Set> results" from the brief.
   - `Section / Score` (centered: number `Mobile/Display` `text/primary` + Badge `Tone=Success`/`Warning`/`Error` for the status).
   - `Row / Stats` (2 Stat cards).
   - `Section / Question review` (H2 + `Question pills` in `Hit /` frames, `Correct`/`Incorrect`, 7 + 3 wrap).
   - Action area: Primary + at most one Secondary.
   - Height ≈ 426 of a 633 budget, so nothing scrolls.
2. keys.md › Stat card: list the visual of each `Trend` (icon direction and color role). Add the rule "Trend encodes good/bad; for lower-is-better metrics (time, mistakes) a negative delta uses `Trend=Up`; report the missing lower-is-better variant under Missing in system."
3. keys.md › Stat card: state the text resize behaviour of `Label`/`Value`/`Delta text` and the minimum width that keeps 130 px height. Warn that two FILL cards in 358 give about 173 px each.
4. SKILL.md › Hard rule 11: clarify App bar titles. "A nested screen's App bar Title may be a short generic screen name (Results, Settings) when the brief gives none; prefer including the brief's subject (Math)."
5. SKILL.md › Catalog: add a row "Result status ('Great job', 'Keep practicing') → Badge (Tone by meaning), centered under the score; use Alert only when the status is a full sentence." This removes the Badge-vs-Alert ambiguity for one-line status text.
